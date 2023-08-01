cmake_minimum_required(VERSION 3.0.0)
project(sdl VERSION 0.1.0 LANGUAGES C)

include(CTest)
enable_testing()

add_executable(sdl main.c)
target_link_libraries(sdl mingw32)
target_link_libraries(sdl SDL2main)
target_link_libraries(sdl SDL2)

set(CPACK_PROJECT_NAME ${PROJECT_NAME})
set(CPACK_PROJECT_VERSION ${PROJECT_VERSION})
include(CPack)
