cmake_minimum_required(VERSION 3.10)

# Set project name
project(GopherLink LANGUAGES CXX)

# Set C++ standard
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Enable floating point support for printf (harmless here, can keep)
set(CMAKE_EXE_LINKER_FLAGS "${CMAKE_EXE_LINKER_FLAGS} -u _printf_float")

# Add include paths (NO COMMAS, use CMAKE_SOURCE_DIR)
include_directories(
    ${CMAKE_SOURCE_DIR}/inc
    ${CMAKE_SOURCE_DIR}/inc/bridge
    ${CMAKE_SOURCE_DIR}/inc/common
    ${CMAKE_SOURCE_DIR}/inc/error
)

# Set output directory
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin)

# Find and add all src files
file(GLOB SOURCES "${CMAKE_SOURCE_DIR}/src/*.cpp")

# Add executable

add_executable(GopherLink ${SOURCES})

if (WIN32)
    target_link_libraries(GopherLink PRIVATE Shlwapi)

    add_custom_command(TARGET GopherLink POST_BUILD
        COMMAND ${CMAKE_COMMAND} -E copy_if_different
            ${CMAKE_SOURCE_DIR}/inc/STLinkUSBDriver.dll
            $<TARGET_FILE_DIR:GopherLink>
    )
elseif (UNIX)
    # Root of your STM32CubeCLT install
    set(STM32CUBECLT_ROOT "/home/julia/st/stm32cubeclt_1.16.0")

    # Directory containing libSTLinkUSBDriver.so
    set(STM32CUBEPROG_LIB_DIR "${STM32CUBECLT_ROOT}/STM32CubeProgrammer/lib")

    # Link directly against the shared library
    target_link_libraries(GopherLink PRIVATE
        "${STM32CUBEPROG_LIB_DIR}/libSTLinkUSBDriver.so"
    )

    # Make the loader find the .so at runtime without needing LD_LIBRARY_PATH
    set_target_properties(GopherLink PROPERTIES
        BUILD_RPATH "${STM32CUBEPROG_LIB_DIR}"
        INSTALL_RPATH "${STM32CUBEPROG_LIB_DIR}"
    )
endif()
