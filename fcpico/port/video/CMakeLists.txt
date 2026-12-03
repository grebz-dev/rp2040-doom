# SPDX-License-Identifier: BSD-3-Clause
add_library(fcvideo STATIC fcvideo.c fcui.c fcworld.c)
target_include_directories(fcvideo PUBLIC ${CMAKE_CURRENT_LIST_DIR} ${CMAKE_CURRENT_LIST_DIR}/../../fcbus)
target_link_libraries(fcvideo PUBLIC m)
target_compile_options(fcvideo PRIVATE -Wall -Wextra -Werror)
if(PICO_ON_DEVICE)
    target_compile_definitions(fcvideo PRIVATE FCWORLD_RAM_FUNCTIONS=1)
    # The device build is MinSizeRel. At -Os GCC spills the converter's inner
    # loops to the stack; -O2 for this one file runs it about 17% faster
    # (tools/perf/m33_convert_cost.py) for about 1 KB of flash.
    set_source_files_properties(fcvideo.c PROPERTIES COMPILE_OPTIONS -O2)
endif()
