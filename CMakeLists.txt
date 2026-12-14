
cmake_minimum_required(VERSION 3.25)

project(CMPackXbox360 LANGUAGES CXX)

add_executable(CMPackXbox360
    src/main.cpp
)

set_target_properties(CMPackXbox360 PROPERTIES
    CXX_STANDARD 23
    CXX_STANDARD_REQUIRED ON
    CXX_EXTENSIONS ON
)

xsdk_add_xex(CMPackXbox360)
