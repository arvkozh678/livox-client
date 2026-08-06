cmake_minimum_required(VERSION 3.16)
project(mid360_client LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_executable(mid360_client
    main.cpp
)

target_include_directories(mid360_client PRIVATE
    /usr/local/include
)

target_link_directories(mid360_client PRIVATE
    /usr/local/lib
)

target_link_libraries(mid360_client PRIVATE
    livox_lidar_sdk_shared
    pthread
)