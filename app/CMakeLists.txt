# Copyright (c) 2026 Nikolaos Spanidis
# SPDX-License-Identifier: Apache-2.0

cmake_minimum_required(VERSION 3.28.0)

# Make this repository (the parent folder) visible to Zephyr as a module,
# so no -DEXTRA_ZEPHYR_MODULES=... is needed on the command line.
list(APPEND EXTRA_ZEPHYR_MODULES ${CMAKE_CURRENT_SOURCE_DIR}/..)

find_package(Zephyr REQUIRED HINTS $ENV{ZEPHYR_BASE})
project(knx_baos_app)

target_sources(app PRIVATE src/main.c)
