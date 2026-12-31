# Copyright (C) 2026 VLC authors and VideoLAN
# SPDX-License-Identifier: MIT

cmake_minimum_required(VERSION 3.21)

# clang-cl with Ninja can pick llvm-rc and then miss mt.exe. Find a
# manifest tool before project() so the compiler ABI check can link.
if(WIN32 AND (NOT CMAKE_MT OR CMAKE_MT MATCHES "NOTFOUND"))
    find_program(UDFREAD_MT_TOOL
        NAMES mt llvm-mt
        HINTS
            "$ENV{WindowsSdkVerBinPath}/x64"
            "$ENV{WindowsSdkVerBinPath}/x86"
            "$ENV{WindowsSdkVerBinPath}"
            "$ENV{WindowsSdkBinPath}/x64"
            "$ENV{WindowsSdkBinPath}/x86"
            "$ENV{WindowsSdkBinPath}")
    if(UDFREAD_MT_TOOL)
        set(CMAKE_MT "${UDFREAD_MT_TOOL}" CACHE FILEPATH "Windows manifest tool" FORCE)
    endif()
endif()

project(libudfread
    VERSION 1.3.0
    DESCRIPTION "UDF filesystem access library"
    LANGUAGES C)

include(CheckCCompilerFlag)
include(CheckCXXCompilerFlag)
include(CheckIncludeFile)
include(CheckLanguage)
include(GNUInstallDirs)

check_language(CXX)
if(CMAKE_CXX_COMPILER)
    enable_language(CXX)
endif()

option(BUILD_SHARED_LIBS "Build libudfread as a shared library" ON)
option(UDFREAD_BUILD_STATIC "Also build a static libudfread library" ON)
option(UDFREAD_BUILD_EXAMPLES "Build libudfread examples" OFF)
option(UDFREAD_BUILD_TESTS "Build libudfread tests" OFF)

set(LIBUDFREAD_SOVERSION 3)

#
# Latest C / C++ language standards
#

function(udfread_check_flag lang flag result_var)
    string(MAKE_C_IDENTIFIER "UDFREAD_${lang}_${flag}" cache_name)
    if(lang STREQUAL "C")
        check_c_compiler_flag("${flag}" ${cache_name})
    else()
        check_cxx_compiler_flag("${flag}" ${cache_name})
    endif()
    set(${result_var} "${${cache_name}}" PARENT_SCOPE)
endfunction()

function(udfread_select_std_flag lang out_var)
    if(MSVC)
        if(lang STREQUAL "C")
            set(candidates /std:clatest /std:c23 /std:c17 /std:c11)
        else()
            set(candidates /std:c++latest /std:c++23 /std:c++20 /std:c++17)
        endif()
    else()
        if(lang STREQUAL "C")
            set(candidates -std=c2y -std=c23 -std=c2x -std=c17 -std=c11)
        else()
            set(candidates -std=c++26 -std=c++2c -std=c++23 -std=c++20 -std=c++17)
        endif()
    endif()

    foreach(flag IN LISTS candidates)
        udfread_check_flag(${lang} "${flag}" supported)
        if(supported)
            set(${out_var} "${flag}" PARENT_SCOPE)
            return()
        endif()
    endforeach()

    message(FATAL_ERROR "No supported ${lang} language standard flag found")
endfunction()

udfread_select_std_flag(C UDFREAD_C_STD_FLAG)
message(STATUS "libudfread C standard flag: ${UDFREAD_C_STD_FLAG}")

if(CMAKE_CXX_COMPILER)
    udfread_select_std_flag(CXX UDFREAD_CXX_STD_FLAG)
    message(STATUS "libudfread C++ standard flag: ${UDFREAD_CXX_STD_FLAG}")
endif()

#
# config.h
#

check_include_file(unistd.h HAVE_UNISTD_H)
check_include_file(fcntl.h HAVE_FCNTL_H)
if(WIN32)
    set(HAVE_PTHREAD_H FALSE)
else()
    check_include_file(pthread.h HAVE_PTHREAD_H)
endif()

configure_file(
    ${CMAKE_CURRENT_SOURCE_DIR}/cmake/config.h.in
    ${CMAKE_CURRENT_BINARY_DIR}/config.h
    @ONLY)

#
# Public headers
#

set(UDFREAD_GENERATED_INCLUDE_DIR ${CMAKE_CURRENT_BINARY_DIR}/include)
set(UDFREAD_GENERATED_HEADER_DIR ${UDFREAD_GENERATED_INCLUDE_DIR}/udfread)

file(MAKE_DIRECTORY ${UDFREAD_GENERATED_HEADER_DIR})
configure_file(${CMAKE_CURRENT_SOURCE_DIR}/src/udfread.h
    ${UDFREAD_GENERATED_HEADER_DIR}/udfread.h COPYONLY)
configure_file(${CMAKE_CURRENT_SOURCE_DIR}/src/blockinput.h
    ${UDFREAD_GENERATED_HEADER_DIR}/blockinput.h COPYONLY)

file(READ ${CMAKE_CURRENT_SOURCE_DIR}/src/udfread-version.h.in UDFREAD_VERSION_HEADER)
string(REPLACE "@UDFREAD_VERSION_MAJOR@" "${PROJECT_VERSION_MAJOR}"
    UDFREAD_VERSION_HEADER "${UDFREAD_VERSION_HEADER}")
string(REPLACE "@UDFREAD_VERSION_MINOR@" "${PROJECT_VERSION_MINOR}"
    UDFREAD_VERSION_HEADER "${UDFREAD_VERSION_HEADER}")
string(REPLACE "@UDFREAD_VERSION_MICRO@" "${PROJECT_VERSION_PATCH}"
    UDFREAD_VERSION_HEADER "${UDFREAD_VERSION_HEADER}")
file(WRITE ${UDFREAD_GENERATED_HEADER_DIR}/udfread-version.h "${UDFREAD_VERSION_HEADER}")

#
# Common compile settings
#

set(LIBUDFREAD_SOURCES
    src/default_blockinput.c
    src/ecma167.c
    src/udf_volume.c
    src/udf_fs.c
    src/udfread.c
    src/udfread-version.c)

function(udfread_apply_compile_settings target)
    target_include_directories(${target}
        PRIVATE
            ${CMAKE_CURRENT_BINARY_DIR}
            ${CMAKE_CURRENT_SOURCE_DIR}/src
            ${UDFREAD_GENERATED_HEADER_DIR})

    target_compile_definitions(${target} PRIVATE HAVE_CONFIG_H=1)

    target_compile_options(${target} PRIVATE
        $<$<COMPILE_LANGUAGE:C>:${UDFREAD_C_STD_FLAG}>)

    if(MSVC)
        target_compile_definitions(${target} PRIVATE
            _CRT_SECURE_NO_WARNINGS
            _CRT_NONSTDC_NO_WARNINGS)
        target_compile_options(${target} PRIVATE /W3 /utf-8)
    else()
        target_compile_options(${target} PRIVATE
            -Wall -Wextra -Wdisabled-optimization -Wpointer-arith
            -Wredundant-decls -Wcast-qual -Wwrite-strings -Wundef
            -Wshadow -Wmissing-prototypes)
    endif()

    set_target_properties(${target} PROPERTIES
        C_VISIBILITY_PRESET hidden
        VISIBILITY_INLINES_HIDDEN ON
        POSITION_INDEPENDENT_CODE ON)
endfunction()

function(udfread_add_library target type export_api)
    add_library(${target} ${type} ${LIBUDFREAD_SOURCES})
    udfread_apply_compile_settings(${target})

    target_include_directories(${target}
        PUBLIC
            $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/src>
            $<BUILD_INTERFACE:${UDFREAD_GENERATED_INCLUDE_DIR}>
            $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>)

    if(export_api)
        target_compile_definitions(${target} PRIVATE UDFREAD_API_EXPORT)
    endif()

    set_target_properties(${target} PROPERTIES
        OUTPUT_NAME udfread
        VERSION ${PROJECT_VERSION}
        SOVERSION ${LIBUDFREAD_SOVERSION})

    if(WIN32 AND type STREQUAL "SHARED")
        set_target_properties(${target} PROPERTIES PREFIX "")
    endif()
endfunction()

if(BUILD_SHARED_LIBS)
    udfread_add_library(udfread SHARED TRUE)
    set(UDFREAD_MAIN_TARGET udfread)
    add_library(udfread::udfread ALIAS udfread)
endif()

if(UDFREAD_BUILD_STATIC OR NOT BUILD_SHARED_LIBS)
    if(BUILD_SHARED_LIBS)
        udfread_add_library(udfread_static STATIC FALSE)
        set_target_properties(udfread_static PROPERTIES OUTPUT_NAME udfread_static)
        add_library(udfread::udfread_static ALIAS udfread_static)
        if(NOT UDFREAD_MAIN_TARGET)
            set(UDFREAD_MAIN_TARGET udfread_static)
        endif()
    else()
        udfread_add_library(udfread STATIC FALSE)
        set(UDFREAD_MAIN_TARGET udfread)
        add_library(udfread::udfread ALIAS udfread)
    endif()
endif()

if(NOT UDFREAD_MAIN_TARGET)
    message(FATAL_ERROR "Enable BUILD_SHARED_LIBS and/or UDFREAD_BUILD_STATIC")
endif()

if(CMAKE_CXX_COMPILER)
    add_library(udfread_headers_cxx OBJECT cmake/udfread_headers.cpp)
    target_include_directories(udfread_headers_cxx PRIVATE
        ${CMAKE_CURRENT_SOURCE_DIR}/src
        ${UDFREAD_GENERATED_HEADER_DIR})
    target_compile_options(udfread_headers_cxx PRIVATE ${UDFREAD_CXX_STD_FLAG})
    if(MSVC)
        target_compile_options(udfread_headers_cxx PRIVATE /W3 /utf-8)
    endif()
    add_dependencies(${UDFREAD_MAIN_TARGET} udfread_headers_cxx)
endif()

#
# Examples
#

if(UDFREAD_BUILD_EXAMPLES)
    foreach(example udfcat udfls)
        add_executable(${example} examples/${example}.c)
        target_link_libraries(${example} PRIVATE ${UDFREAD_MAIN_TARGET})
        target_compile_options(${example} PRIVATE ${UDFREAD_C_STD_FLAG})
        if(MSVC)
            target_compile_definitions(${example} PRIVATE
                _CRT_SECURE_NO_WARNINGS
                _CRT_NONSTDC_NO_WARNINGS)
            target_compile_options(${example} PRIVATE /W3 /utf-8)
        endif()
    endforeach()
endif()

#
# Tests
#

if(UDFREAD_BUILD_TESTS)
    enable_testing()

    function(udfread_add_test name)
        add_executable(${name} ${ARGN})
        target_include_directories(${name} PRIVATE
            ${CMAKE_CURRENT_SOURCE_DIR}/src
            ${CMAKE_CURRENT_SOURCE_DIR}/tests
            ${UDFREAD_GENERATED_HEADER_DIR})
        target_compile_definitions(${name} PRIVATE HAVE_CONFIG_H=0)
        target_compile_options(${name} PRIVATE ${UDFREAD_C_STD_FLAG})
        if(MSVC)
            target_compile_definitions(${name} PRIVATE
                _CRT_SECURE_NO_WARNINGS
                _CRT_NONSTDC_NO_WARNINGS)
            target_compile_options(${name} PRIVATE /W3 /utf-8)
        endif()
        add_test(NAME ${name} COMMAND ${name})
    endfunction()

    udfread_add_test(test_ecma167 tests/test_ecma167.c)
    udfread_add_test(test_udf_volume tests/test_udf_volume.c)
    udfread_add_test(test_udf_fs tests/test_udf_fs.c src/ecma167.c src/udf_volume.c)
    udfread_add_test(test_udfread
        tests/test_udfread.c
        src/ecma167.c
        src/udf_volume.c
        src/udf_fs.c
        src/default_blockinput.c)
    target_compile_definitions(test_udfread PRIVATE HAVE_FCNTL_H=1)
    if(HAVE_UNISTD_H)
        target_compile_definitions(test_udfread PRIVATE HAVE_UNISTD_H=1)
    endif()

    udfread_add_test(test_udfread_api tests/test_udfread_api.c tests/udf_image.c)
    target_link_libraries(test_udfread_api PRIVATE ${UDFREAD_MAIN_TARGET})

    udfread_add_test(test_udf_conformance tests/test_udf_conformance.c tests/udf_image.c)
    target_link_libraries(test_udf_conformance PRIVATE ${UDFREAD_MAIN_TARGET})
endif()

#
# Install
#

install(TARGETS ${UDFREAD_MAIN_TARGET}
    EXPORT libudfreadTargets
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR})

if(TARGET udfread_static)
    install(TARGETS udfread_static
        EXPORT libudfreadTargets
        ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR})
endif()

install(FILES
    ${UDFREAD_GENERATED_HEADER_DIR}/udfread.h
    ${UDFREAD_GENERATED_HEADER_DIR}/blockinput.h
    ${UDFREAD_GENERATED_HEADER_DIR}/udfread-version.h
    DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/udfread)

install(EXPORT libudfreadTargets
    FILE libudfreadTargets.cmake
    NAMESPACE udfread::
    DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/libudfread)
