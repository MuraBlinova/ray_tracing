cmake_minimum_required(VERSION 3.10)
project(raytracing-qt)

set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_executable(inOneWeekend main.cc)
target_include_directories(inOneWeekend PRIVATE ${CMAKE_CURRENT_SOURCE_DIR})