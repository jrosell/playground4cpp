cmake_minimum_required(VERSION 3.20)

project(playground4cpp VERSION 0.0.1 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_executable(app
    src/main.cpp
)

add_executable(test_basic
    tests/test_basic.cpp
)

enable_testing()

add_test(NAME test_basic COMMAND test_basic)