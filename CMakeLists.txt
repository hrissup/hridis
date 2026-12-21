cmake_minimum_required(VERSION 3.16)
project(hridis VERSION 0.1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(MAKE_CXX_EXTENSIONS OFF)

add_executable(
    hridis-server src/main.cpp
)

target_include_directories(hridis-server PRIVATE include)
target_compile_options(hridis-server PRIVATE -Wall -Wextra -Wpedantic)