cmake_minimum_required(VERSION 3.10)
project(wasm-git)
add_subdirectory(libgit2)
set_target_properties(lg2 PROPERTIES OUTPUT_NAME $ENV{LG2_OUTPUT_NAME})
