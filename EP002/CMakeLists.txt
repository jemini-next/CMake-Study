cmake_minimum_required(VERSION 4.4)
project(HelloWorld
    VERSION 1.0
    DESCRIPTION "A simple Hello World project"
    LANGUAGES CXX)

add_executable(hello_world main.cpp)
target_compile_features(hello_world PRIVATE cxx_std_20)
