
cmake_minimum_required(VERSION 3.22.1)

project(glesmod_native C)

add_library(gl_gles SHARED
    src/core.c
    src/custom.c
    src/enum.c
    src/generated_forwarders.c
    src/probe.c
    src/shader.c
)

target_include_directories(gl_gles
    PRIVATE
        "${CMAKE_CURRENT_SOURCE_DIR}/include"
        "${CMAKE_CURRENT_SOURCE_DIR}/src"
)

set_target_properties(gl_gles PROPERTIES
    C_STANDARD 11
    C_STANDARD_REQUIRED YES
    C_EXTENSIONS YES
    OUTPUT_NAME "gl_gles"
    C_VISIBILITY_PRESET hidden
    VISIBILITY_INLINES_HIDDEN YES
)

target_compile_options(gl_gles PRIVATE
    -Wall
    -Wextra
)

target_link_libraries(gl_gles PRIVATE
    android
    log
    dl
    m
)
