cmake_minimum_required(VERSION 3.21)
project(Jade VERSION 0.1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

if (NOT DEFINED ENV{GEODE_SDK})
    message(FATAL_ERROR "GEODE_SDK is not set. Build this project with the Geode SDK.")
endif()

include("$ENV{GEODE_SDK}/cmake/GeodeFile.cmake")

# GeodeFile.cmake expects this variable, but the mod build action does not
# always expose it to the parent project. Keep it aligned with mod.json.
if (NOT DEFINED GEODE_VERSION_FULL OR GEODE_VERSION_FULL STREQUAL "")
    set(GEODE_VERSION_FULL "5.11.2")
endif()

# GeodeFile.cmake reads this value to select gd.android or gd.win
# from mod.json. Set it explicitly for each CI target.
if (GEODE_TARGET_PLATFORM STREQUAL "Android64" OR GEODE_TARGET_PLATFORM STREQUAL "Android32")
    set(GEODE_TARGET_PLATFORM_JSON "android")
elseif (GEODE_TARGET_PLATFORM STREQUAL "Win64")
    set(GEODE_TARGET_PLATFORM_JSON "win")
else()
    message(FATAL_ERROR "Unsupported GEODE_TARGET_PLATFORM: ${GEODE_TARGET_PLATFORM}")
endif()

message(STATUS "Jade target platform: ${GEODE_TARGET_PLATFORM}")
message(STATUS "Jade mod.json platform key: ${GEODE_TARGET_PLATFORM_JSON}")

add_library(${PROJECT_NAME} SHARED
    src/main.cpp
)

setup_geode_mod(${PROJECT_NAME})
