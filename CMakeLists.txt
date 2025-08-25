cmake_minimum_required(VERSION 3.10)

set(CMAKE_TOOLCHAIN_FILE
    ${CMAKE_CURRENT_SOURCE_DIR}/vcpkg/scripts/buildsystems/vcpkg.cmake
    CACHE STRING "Vcpkg toolchain file")

project(sdlplay)

find_package(SDL3 CONFIG REQUIRED)
find_package(yaml CONFIG REQUIRED)

add_executable(sdlplay sdlplay.c)
target_link_libraries(sdlplay PRIVATE SDL3::SDL3 yaml)
