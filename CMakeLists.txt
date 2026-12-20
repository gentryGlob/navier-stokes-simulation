cmake_minimum_required(VERSION 3.24)

set(CMAKE_C_COMPILER /usr/bin/gcc-14)
set(CMAKE_CXX_COMPILER /usr/bin/g++-14)
set(CMAKE_CUDA_COMPILER /opt/cuda-12.9/bin/nvcc)
set(CMAKE_CUDA_HOST_COMPILER /usr/bin/g++-14)

project(Navier-Stokes VERSION 0.1.0 LANGUAGES C CXX CUDA)

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

set(CMAKE_CUDA_STANDARD 17)
set(CMAKE_CUDA_STANDARD_REQUIRED ON)

set(CMAKE_CUDA_ARCHITECTURES native)

find_package(SFML 3 REQUIRED COMPONENTS Graphics Window System)

add_executable(Navier-Stokes
    main.cpp
    kernel.cu
)

target_link_libraries(Navier-Stokes
    PRIVATE
        SFML::Graphics
)

