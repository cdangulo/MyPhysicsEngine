cmake_minimum_required(VERSION 3.20)
project(MyPhysicsEngine LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(SFML 3 COMPONENTS Window Graphics System REQUIRED)

add_executable(MyPhysicsEngine main.cpp)

target_link_libraries(MyPhysicsEngine PRIVATE SFML::Window SFML::Graphics SFML::System)