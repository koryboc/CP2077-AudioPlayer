cmake_minimum_required(VERSION 3.25)

project(AudioPlayer VERSION 2.51.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_WINDOWS_EXPORT_ALL_SYMBOLS OFF)
add_compile_definitions(NOMINMAX WIN32_LEAN_AND_MEAN UNICODE _UNICODE)

# SYSTEM keeps warnings from the SDK headers out of the build output. Our own code still gets all of them.
add_subdirectory(deps/red4ext.sdk SYSTEM)

get_target_property(SDK_TYPE RED4ext.SDK TYPE)

# The SDK sources compile with hundreds of warnings that are not ours to fix.
if(NOT SDK_TYPE STREQUAL "INTERFACE_LIBRARY")
  target_compile_options(RED4ext.SDK PRIVATE /w)
endif()

# build.sh fills this with symlinks for SDK includes whose case does not match the files on disk.
set(SDK_CASE_FIX_DIR ${CMAKE_BINARY_DIR}/sdk-case-fix)
if(EXISTS ${SDK_CASE_FIX_DIR})
  if(SDK_TYPE STREQUAL "INTERFACE_LIBRARY")
    target_include_directories(RED4ext.SDK SYSTEM INTERFACE ${SDK_CASE_FIX_DIR})
  else()
    target_include_directories(RED4ext.SDK SYSTEM PUBLIC ${SDK_CASE_FIX_DIR})
  endif()
endif()

# FMOD Core (Windows prebuilt from the FMOD Engine installer).
set(FMOD_DIR "" CACHE PATH "Root of the FMOD Core API ('api/core')")
set(_FMOD_HINTS "${FMOD_DIR}" "$ENV{FMOD_DIR}" "${CMAKE_SOURCE_DIR}/deps/fmod")
find_path(FMOD_INCLUDE_DIR
  NAMES fmod.hpp
  HINTS ${_FMOD_HINTS}
  PATH_SUFFIXES inc include
  REQUIRED)
find_library(FMOD_LIBRARY
  NAMES fmod_vc fmod
  HINTS ${_FMOD_HINTS}
  PATH_SUFFIXES lib/x64 lib
  REQUIRED)
find_file(FMOD_RUNTIME_LIBRARY
  NAMES fmod.dll
  HINTS ${_FMOD_HINTS}
  PATH_SUFFIXES lib/x64 lib)

add_library(FMOD::Core SHARED IMPORTED)
set_target_properties(FMOD::Core PROPERTIES
  IMPORTED_IMPLIB "${FMOD_LIBRARY}"
  INTERFACE_INCLUDE_DIRECTORIES "${FMOD_INCLUDE_DIR}")
if(FMOD_RUNTIME_LIBRARY)
  set_target_properties(FMOD::Core PROPERTIES IMPORTED_LOCATION "${FMOD_RUNTIME_LIBRARY}")
endif()

# Regenerate the REDscript declaration from main.cpp on every build so the
# .reds stays in sync with the registered RTTI signatures.
find_package(Python3 COMPONENTS Interpreter REQUIRED)
set(_reds_out "${CMAKE_SOURCE_DIR}/bin/r6/scripts/AudioPlayer/AudioPlayer.reds")
set(_reds_src "${CMAKE_SOURCE_DIR}/src/red4ext/main.cpp")
set(_reds_gen "${CMAKE_SOURCE_DIR}/scripts/gen_reds.py")
add_custom_command(
  OUTPUT "${_reds_out}"
  COMMAND ${Python3_EXECUTABLE} "${_reds_gen}" "${_reds_src}" "${_reds_out}"
  DEPENDS "${_reds_src}" "${_reds_gen}"
  COMMENT "Generating AudioPlayer.reds from main.cpp"
  VERBATIM)
add_custom_target(AudioPlayer_reds ALL DEPENDS "${_reds_out}")

add_library(AudioPlayer SHARED src/red4ext/main.cpp)
add_dependencies(AudioPlayer AudioPlayer_reds)

if(WIN32)
  target_sources(AudioPlayer PRIVATE ${CMAKE_SOURCE_DIR}/src/red4ext/version.rc)

  # Only version.rc gets the build time. As a target-wide define it would change every minute
  # and force main.cpp to recompile on every build.
  string(TIMESTAMP AUDIOPLAYER_BUILD_YEAR "%Y")
  string(TIMESTAMP AUDIOPLAYER_BUILD_STAMP "%Y%m%d%H%M")
  set_source_files_properties(${CMAKE_SOURCE_DIR}/src/red4ext/version.rc PROPERTIES COMPILE_DEFINITIONS
    "AUDIOPLAYER_BUILD_YEAR_STR=\"${AUDIOPLAYER_BUILD_YEAR}\";AUDIOPLAYER_BUILD_STAMP_STR=\"${AUDIOPLAYER_BUILD_STAMP}\"")
endif()

# The version above is the only place to change it. main.cpp and version.rc read these.
target_compile_definitions(AudioPlayer PRIVATE
  AUDIOPLAYER_VERSION_MAJOR=${PROJECT_VERSION_MAJOR}
  AUDIOPLAYER_VERSION_MINOR=${PROJECT_VERSION_MINOR}
  AUDIOPLAYER_VERSION_PATCH=${PROJECT_VERSION_PATCH}
  AUDIOPLAYER_VERSION_STR="${PROJECT_VERSION}"
)

target_link_libraries(AudioPlayer PRIVATE RED4ext::SDK FMOD::Core)

set_target_properties(AudioPlayer PROPERTIES
  OUTPUT_NAME AudioPlayer
  RUNTIME_OUTPUT_DIRECTORY ${CMAKE_SOURCE_DIR}/bin/red4ext/plugins/AudioPlayer)

if(FMOD_RUNTIME_LIBRARY)
  add_custom_command(TARGET AudioPlayer POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E copy_if_different
      "${FMOD_RUNTIME_LIBRARY}"
      "${CMAKE_SOURCE_DIR}/bin/red4ext/plugins/AudioPlayer/")
endif()
