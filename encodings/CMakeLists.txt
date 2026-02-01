cmake_minimum_required(VERSION 3.10)

project("Encodings" VERSION 1.0.0 LANGUAGES CXX)

if(NOT CMAKE_CXX_COMPILER_ID STREQUAL "GNU")
  message(
    FATAL_ERROR
    "This project requires GCC (g++). Detected compiler: ${CMAKE_CXX_COMPILER_ID}"
  )
endif()

set(sources src/main.cpp)

add_executable(quirk)
target_sources(quirk PRIVATE ${sources})
set_target_properties(
  quirk
  PROPERTIES
    CXX_STANDARD 20
    CXX_STANDARD_REQUIRED ON
    CXX_EXTENSIONS OFF
    RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}
)

add_executable(expected)
target_sources(expected PRIVATE ${sources})
target_compile_features(expected PRIVATE cxx_std_17)
set_target_properties(
  expected
  PROPERTIES
    CXX_STANDARD 20
    CXX_STANDARD_REQUIRED ON
    CXX_EXTENSIONS OFF
    RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}
)
target_compile_options(expected PRIVATE -finput-charset=CP936)
