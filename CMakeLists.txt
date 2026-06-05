cmake_minimum_required(VERSION 3.15)
project(SoundTouch VERSION 2.3.3 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 14)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_library(SoundTouch STATIC
    source/SoundTouch/AAFilter.cpp
    source/SoundTouch/FIFOSampleBuffer.cpp
    source/SoundTouch/FIRFilter.cpp
    source/SoundTouch/InterpolateCubic.cpp
    source/SoundTouch/InterpolateLinear.cpp
    source/SoundTouch/InterpolateShannon.cpp
    source/SoundTouch/PeakFinder.cpp
    source/SoundTouch/RateTransposer.cpp
    source/SoundTouch/SoundTouch.cpp
    source/SoundTouch/TDStretch.cpp
    source/SoundTouch/cpu_detect_x86.cpp
)

# Float samples (default). No SIMD — pure C++ path for cross-platform compatibility.
# Phase 7 R&D track will introduce platform-specific optimizations.
target_compile_definitions(SoundTouch
    PUBLIC SOUNDTOUCH_FLOAT_SAMPLES
)

target_include_directories(SoundTouch
    PUBLIC  $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
    PRIVATE source/SoundTouch
)
