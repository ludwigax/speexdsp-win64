cmake_minimum_required(VERSION 3.16)

project(
  SpeexDSP
  VERSION 1.2.1
  LANGUAGES C
)

option(SPX_BUILD_SHARED "Build the shared SpeexDSP library" ON)
option(SPX_BUILD_STATIC "Build the static SpeexDSP library" OFF)
option(SPX_INSTALL_HEADERS "Install public headers when running install" ON)

if(NOT SPX_BUILD_SHARED AND NOT SPX_BUILD_STATIC)
  message(FATAL_ERROR "Enable at least one of SPX_BUILD_SHARED/SPX_BUILD_STATIC.")
endif()

set(SPX_SOURCES
    libspeexdsp/buffer.c
    libspeexdsp/fftwrap.c
    libspeexdsp/filterbank.c
    libspeexdsp/jitter.c
    libspeexdsp/kiss_fft.c
    libspeexdsp/kiss_fftr.c
    libspeexdsp/mdf.c
    libspeexdsp/preprocess.c
    libspeexdsp/resample.c
    libspeexdsp/scal.c
    libspeexdsp/smallft.c
)

# Generate the tiny config header that used to come from autotools.
set(SPX_GENERATED_INCLUDE_DIR "${CMAKE_BINARY_DIR}/generated/include")
file(MAKE_DIRECTORY "${SPX_GENERATED_INCLUDE_DIR}/speex")
set(INCLUDE_STDINT "#include <stdint.h>")
set(SIZE16 "int16_t")
set(USIZE16 "uint16_t")
set(SIZE32 "int32_t")
set(USIZE32 "uint32_t")
configure_file(
  "${CMAKE_CURRENT_SOURCE_DIR}/include/speex/speexdsp_config_types.h.in"
  "${SPX_GENERATED_INCLUDE_DIR}/speex/speexdsp_config_types.h"
  @ONLY
)

function(speexdsp_configure_target target_name)
  target_sources("${target_name}" PRIVATE ${SPX_SOURCES})
  target_include_directories(
    "${target_name}"
    PUBLIC
      "$<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>"
      "$<BUILD_INTERFACE:${SPX_GENERATED_INCLUDE_DIR}>"
      "$<INSTALL_INTERFACE:include>"
    PRIVATE
      "${CMAKE_CURRENT_SOURCE_DIR}/libspeexdsp"
      "${CMAKE_CURRENT_SOURCE_DIR}/win32"
  )
  target_compile_definitions("${target_name}" PRIVATE HAVE_CONFIG_H)
  set_target_properties(
    "${target_name}"
    PROPERTIES
      C_STANDARD 99
      C_STANDARD_REQUIRED ON
  )
  if(MSVC)
    target_compile_definitions("${target_name}" PRIVATE _CRT_SECURE_NO_WARNINGS)
    target_compile_options("${target_name}" PRIVATE /permissive- /MP /W3)
  else()
    target_compile_options("${target_name}" PRIVATE -Wall -Wextra -Wpedantic)
  endif()
endfunction()

if(SPX_BUILD_SHARED)
  add_library(speexdsp SHARED)
  speexdsp_configure_target(speexdsp)
  set_target_properties(
    speexdsp
    PROPERTIES
      OUTPUT_NAME "speexdsp"
      WINDOWS_EXPORT_ALL_SYMBOLS OFF
  )
  if(MSVC)
    target_link_options(
      speexdsp
      PRIVATE
        "/DEF:${CMAKE_CURRENT_SOURCE_DIR}/win32/libspeexdsp.def"
    )
  endif()
endif()

if(SPX_BUILD_STATIC)
  add_library(speexdsp_static STATIC)
  speexdsp_configure_target(speexdsp_static)
  set_target_properties(
    speexdsp_static
    PROPERTIES
      OUTPUT_NAME "speexdsp_static"
  )
endif()

include(GNUInstallDirs)

if(SPX_BUILD_SHARED)
  install(
    TARGETS speexdsp
    RUNTIME DESTINATION "${CMAKE_INSTALL_BINDIR}"
    LIBRARY DESTINATION "${CMAKE_INSTALL_LIBDIR}"
    ARCHIVE DESTINATION "${CMAKE_INSTALL_LIBDIR}"
  )
endif()

if(SPX_BUILD_STATIC)
  install(
    TARGETS speexdsp_static
    ARCHIVE DESTINATION "${CMAKE_INSTALL_LIBDIR}"
  )
endif()

if(SPX_INSTALL_HEADERS)
  install(
    DIRECTORY "${CMAKE_CURRENT_SOURCE_DIR}/include/"
    DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}"
    FILES_MATCHING
      PATTERN "*.h"
  )
  install(
    FILES "${SPX_GENERATED_INCLUDE_DIR}/speex/speexdsp_config_types.h"
    DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}/speex"
  )
endif()
