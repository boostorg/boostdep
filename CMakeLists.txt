# Copyright 2018, 2026 Peter Dimov
# Distributed under the Boost Software License, Version 1.0.
# https://www.boost.org/LICENSE_1_0.txt

cmake_minimum_required(VERSION 3.8...4.5)

project(boostdep LANGUAGES CXX)

add_executable(boostdep src/boostdep.cpp)

target_compile_features(boostdep PRIVATE cxx_std_17)

install(TARGETS boostdep)
