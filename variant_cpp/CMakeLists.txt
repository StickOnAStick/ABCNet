cmake_minimum_required(VERSION 4.2.0)
project(NetWorkSwitch VERSION 0.1 LANGUAGES CXX C)

set(CMAKE_CXX_STANDARD 26)
set(CMAKE_CXX_STANDARD_REQUIRED ON)


add_executable(
    NetworkMux
    src/main.cpp
)
