cmake_minimum_required(VERSION 3.21)
project(Jade VERSION 0.1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

if (NOT DEFINED ENV{GEODE_SDK})
    message(FATAL_ERROR "GEODE_SDK is not set. Build this project with the Geode SDK.")
endif()

set(GEODE_GD_VERSION "2.2081" CACHE INTERNAL "Geode GD Version" FORCE)
set(GEODE_COMP_GD_VERSION "22081" CACHE INTERNAL "Geode Comparable GD Version" FORCE)

include("$ENV{GEODE_SDK}/cmake/GeodeFile.cmake")

if (NOT DEFINED GEODE_VERSION_FULL OR GEODE_VERSION_FULL STREQUAL "")
    set(GEODE_VERSION_FULL "5.11.2")
endif()

if (GEODE_TARGET_PLATFORM STREQUAL "Android64")
    set(GEODE_TARGET_PLATFORM_JSON "android")
    set(GEODE_TARGET_PLATFORM_SHORT "android64")
elseif (GEODE_TARGET_PLATFORM STREQUAL "Android32")
    set(GEODE_TARGET_PLATFORM_JSON "android")
    set(GEODE_TARGET_PLATFORM_SHORT "android32")
elseif (GEODE_TARGET_PLATFORM STREQUAL "Win64")
    set(GEODE_TARGET_PLATFORM_JSON "win")
    set(GEODE_TARGET_PLATFORM_SHORT "windows")
else()
    message(FATAL_ERROR "Unsupported GEODE_TARGET_PLATFORM: ${GEODE_TARGET_PLATFORM}")
endif()

message(STATUS "Jade target platform: ${GEODE_TARGET_PLATFORM}")
message(STATUS "Jade mod.json platform key: ${GEODE_TARGET_PLATFORM_JSON}")
message(STATUS "Jade CLI platform: ${GEODE_TARGET_PLATFORM_SHORT}")
message(STATUS "Jade Geometry Dash SDK version: ${GEODE_GD_VERSION}")

add_library(${PROJECT_NAME} SHARED
    src/main.cpp
)

setup_geode_mod(${PROJECT_NAME})
