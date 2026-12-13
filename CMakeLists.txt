cmake_minimum_required(VERSION 3.24)
project(port_fluidsynth C CXX)

option(PORT_FLUIDSYNTH_BUILD_BY_DEFAULT "Build libfluidsynth as part of this wrapper's default target" ON)
option(PORT_FLUIDSYNTH_ENABLE_NETWORK "Enable FluidSynth network support" ON)
option(PORT_FLUIDSYNTH_ENABLE_OPENSL_ES "Enable FluidSynth OpenSL ES driver on Android" ${__ANDROID__})
option(PORT_FLUIDSYNTH_SHARED "Build libfluidsynth as a shared library" ON)

function(port_fluidsynth_cache_default name type value description)
    if(NOT DEFINED ${name})
        set(${name} ${value} CACHE ${type} "${description}")
    endif()
endfunction()

if(DEFINED BUILD_SHARED_LIBS)
    set(port_fluidsynth_parent_BUILD_SHARED_LIBS "${BUILD_SHARED_LIBS}")
    set(port_fluidsynth_restore_BUILD_SHARED_LIBS ON)
else()
    set(port_fluidsynth_restore_BUILD_SHARED_LIBS OFF)
endif()

set(BUILD_SHARED_LIBS ${PORT_FLUIDSYNTH_SHARED})
set(osal cpp11 CACHE STRING "FluidSynth OS abstraction layer")

get_filename_component(default_external_root
    "${CMAKE_CURRENT_SOURCE_DIR}/../../../../operating_system/external_build" ABSOLUTE)
set(EXTERNAL_BUILD_ROOT "${default_external_root}" CACHE PATH "Shared external build storage")
set(FLUIDSYNTH_SOURCE_DIR "" CACHE PATH "Optional unmodified FluidSynth source directory")
set(FLUIDSYNTH_VERSION 2.6.3)
include("${CMAKE_CURRENT_LIST_DIR}/../../base/cmake/ExternalPort.cmake")
external_port_source(fluidsynth "${FLUIDSYNTH_SOURCE_DIR}"
    "https://codeload.github.com/FluidSynth/fluidsynth/tar.gz/refs/tags/v${FLUIDSYNTH_VERSION}"
    c51ebe04c8a445f4a7dd5a86e09a27b5c5af547756574edc52fc61c88ebe8427 upstream_source)
if(NOT GCEM_INCLUDE_DIR)
    external_port_source(fluidsynth-gcem ""
        "https://codeload.github.com/kthohr/gcem/zip/012ae73c6d0a2cb09ffe86475f5c6fba3926e200"
        28159274c54e9640354852e172d10d88eb159f4e7f2fea42edbcd20105ed3526 gcem_source)
    set(GCEM_INCLUDE_DIR "${gcem_source}/include")
endif()

port_fluidsynth_cache_default(enable-alsa BOOL OFF "Compile ALSA support")
port_fluidsynth_cache_default(enable-aufile BOOL ON "Compile audio file renderer support")
port_fluidsynth_cache_default(enable-dbus BOOL OFF "Compile D-Bus support")
port_fluidsynth_cache_default(enable-dsound BOOL OFF "Compile DirectSound support")
port_fluidsynth_cache_default(enable-jack BOOL OFF "Compile JACK support")
port_fluidsynth_cache_default(enable-ladspa BOOL OFF "Compile LADSPA support")
port_fluidsynth_cache_default(enable-libinstpatch BOOL OFF "Compile libinstpatch support")
port_fluidsynth_cache_default(enable-libsndfile BOOL OFF "Compile libsndfile support")
port_fluidsynth_cache_default(enable-midishare BOOL OFF "Compile MidiShare support")
port_fluidsynth_cache_default(enable-native-dls BOOL ON "Compile native DLS support")
port_fluidsynth_cache_default(enable-network BOOL ${PORT_FLUIDSYNTH_ENABLE_NETWORK} "Enable network support")
port_fluidsynth_cache_default(enable-oboe BOOL OFF "Compile Oboe support")
port_fluidsynth_cache_default(enable-openmp BOOL OFF "Compile OpenMP support")
port_fluidsynth_cache_default(enable-opensles BOOL ${PORT_FLUIDSYNTH_ENABLE_OPENSL_ES} "Compile OpenSL ES support")
port_fluidsynth_cache_default(enable-oss BOOL OFF "Compile OSS support")
port_fluidsynth_cache_default(enable-pipewire BOOL OFF "Compile PipeWire support")
port_fluidsynth_cache_default(enable-portaudio BOOL OFF "Compile PortAudio support")
port_fluidsynth_cache_default(enable-pulseaudio BOOL OFF "Compile PulseAudio support")
port_fluidsynth_cache_default(enable-readline BOOL OFF "Compile readline support")
port_fluidsynth_cache_default(enable-sdl3 BOOL OFF "Compile SDL3 support")
port_fluidsynth_cache_default(enable-signalsmith BOOL OFF "Compile Signalsmith limiter and reverb support")
port_fluidsynth_cache_default(enable-systemd BOOL OFF "Compile systemd support")
port_fluidsynth_cache_default(enable-wasapi BOOL OFF "Compile WASAPI support")
port_fluidsynth_cache_default(enable-waveout BOOL OFF "Compile WaveOut support")
port_fluidsynth_cache_default(enable-winmidi BOOL OFF "Compile Windows MIDI support")

if(CMAKE_SYSTEM_NAME STREQUAL "Haiku")
    # Apply the same Haiku executable flags to targets and try_compile probes.
    set(CMAKE_USER_MAKE_RULES_OVERRIDE_CXX "${CMAKE_CURRENT_LIST_DIR}/haiku-cxx.cmake")
    include("${CMAKE_USER_MAKE_RULES_OVERRIDE_CXX}")
    unset(HAVE_CXX_THREAD_PRIMITIVES CACHE)
endif()

if(CMAKE_SYSTEM_NAME STREQUAL "Darwin")
    set(enable-framework OFF CACHE BOOL "Build the ca2 dylib instead of a framework" FORCE)
endif()

set(upstream_binary "${CMAKE_CURRENT_BINARY_DIR}/upstream")
add_subdirectory("${upstream_source}" "${upstream_binary}" EXCLUDE_FROM_ALL)

if(port_fluidsynth_restore_BUILD_SHARED_LIBS)
    set(BUILD_SHARED_LIBS "${port_fluidsynth_parent_BUILD_SHARED_LIBS}")
else()
    unset(BUILD_SHARED_LIBS)
endif()

if(PORT_FLUIDSYNTH_SHARED AND CMAKE_SYSTEM_NAME STREQUAL "Darwin")
    include(macos.cmake)
elseif(PORT_FLUIDSYNTH_BUILD_BY_DEFAULT)
    add_custom_target(port_fluidsynth_default ALL DEPENDS libfluidsynth)
endif()

if(WIN32 AND PORT_FLUIDSYNTH_SHARED)
    set_target_properties(libfluidsynth PROPERTIES
        OUTPUT_NAME libfluidsynth ARCHIVE_OUTPUT_NAME libfluidsynth
        PREFIX "" IMPORT_PREFIX "" DEBUG_POSTFIX "")
    install(FILES "$<TARGET_FILE:libfluidsynth>" DESTINATION binary)
    install(FILES "$<TARGET_LINKER_FILE:libfluidsynth>" DESTINATION library)
endif()

if(PORT_FLUIDSYNTH_SHARED)
    install(DIRECTORY "${upstream_source}/include/fluidsynth/" DESTINATION include/fluidsynth
        FILES_MATCHING PATTERN "*.h")
    install(FILES "${upstream_binary}/include/fluidsynth.h" DESTINATION include)
    install(FILES "${upstream_binary}/include/fluidsynth/version.h" DESTINATION include/fluidsynth)
endif()

# The Windows helper builds the default target and expects the SDK in storage.
if(WIN32 AND PORT_FLUIDSYNTH_SHARED AND DEFINED EXTERNAL_BUILD_HEADER_STORAGE_ROOT)
    if(CMAKE_VS_PLATFORM_NAME STREQUAL "ARM64" OR CMAKE_C_COMPILER_ARCHITECTURE_ID STREQUAL "ARM64")
        set(storage_arch arm64)
    elseif(CMAKE_SIZEOF_VOID_P EQUAL 8)
        set(storage_arch x64)
    else()
        set(storage_arch Win32)
    endif()
    add_custom_target(fluidsynth_stage ALL
        COMMAND "${CMAKE_COMMAND}" --install "${CMAKE_CURRENT_BINARY_DIR}" --config "$<CONFIG>"
            --prefix "${EXTERNAL_BUILD_HEADER_STORAGE_ROOT}/${storage_arch}/$<CONFIG>"
        DEPENDS libfluidsynth VERBATIM)
endif()

if(NOT TARGET port_libfluidsynth)
    add_library(port_libfluidsynth ALIAS libfluidsynth)
endif()
