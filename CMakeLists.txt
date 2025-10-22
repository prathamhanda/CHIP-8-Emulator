cmake_minimum_required(VERSION 3.5)
project(CHIP_8_Emulator)

set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -std=c++11")

set(SOURCE_FILES src/main.cpp src/chip8.cpp)
add_executable(chip8 ${SOURCE_FILES})

# SDL2 configuration for Windows with MinGW
set(SDL2_DIR "C:/SDL2/i686-w64-mingw32")
set(SDL2_INCLUDE_DIR "${SDL2_DIR}/include")
set(SDL2_LIBRARY "${SDL2_DIR}/lib/libSDL2.dll.a")
set(SDL2MAIN_LIBRARY "${SDL2_DIR}/lib/libSDL2main.a")

include_directories(${SDL2_INCLUDE_DIR})
target_link_libraries(chip8 mingw32 ${SDL2MAIN_LIBRARY} ${SDL2_LIBRARY})