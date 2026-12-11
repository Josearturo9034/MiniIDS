cmake_minimum_required(VERSION 3.16)

project(MiniIDS
    VERSION 0.1.0
    LANGUAGES CXX
)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

add_executable(miniids
    src/main.cpp
    src/analyzer.cpp
    src/capture.cpp
    src/detector.cpp
    src/logger.cpp
)

target_include_directories(miniids PRIVATE include)

target_compile_options(miniids PRIVATE
    -Wall
    -Wextra
    -Wpedantic
)
