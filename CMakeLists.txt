cmake_minimum_required(VERSION 3.21)
project(Jade VERSION 0.1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

if (NOT DEFINED ENV{GEODE_SDK})
    message(FATAL_ERROR "GEODE_SDK is not set. Build this project with the Geode SDK.")
endif()

# The CI SDK cache can expose these variables as empty; force the GD 2.2081
# values used by the Geode 5.11.2 SDK before loading GeodeFile.cmake.
set(GEODE_GD_VERSION "2.2081" CACHE INTERNAL "Geode GD Version" FORCE)
set(GEODE_COMP_GD_VERSION "22081" CACHE INTERNAL "Geode Comparable GD Version" FORCE)

include("$ENV{GEODE_SDK}/cmake/GeodeFile.cmake")

# Keep the SDK version aligned with mod.json.
if (NOT DEFINED GEODE_VERSION_FULL OR GEODE_VERSION_FULL STREQUAL "")
    set(GEODE_VERSION_FULL "5.11.2")
endif()

# Select gd.android or gd.win from mod.json.
if (GEODE_TARGET_PLATFORM STREQUAL "Android64" OR GEODE_TARGET_PLATFORM STREQUAL "Android32")
    set(GEODE_TARGET_PLATFORM_JSON "android")
elseif (GEODE_TARGET_PLATFORM STREQUAL "Win64")
    set(GEODE_TARGET_PLATFORM_JSON "win")
else()
    message(FATAL_ERROR "Unsupported GEODE_TARGET_PLATFORM: ${GEODE_TARGET_PLATFORM}")
endif()

message(STATUS "Jade target platform: ${GEODE_TARGET_PLATFORM}")
message(STATUS "Jade mod.json platform key: ${GEODE_TARGET_PLATFORM_JSON}")
message(STATUS "Jade Geometry Dash SDK version: ${GEODE_GD_VERSION}")

add_library(${PROJECT_NAME} SHARED
    src/main.cpp
)

setup_geode_mod(${PROJECT_NAME})
