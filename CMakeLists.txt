cmake_minimum_required(VERSION 3.22)

#
# This file is generated only once,
# and is not re-generated if converter is called multiple times.
#
# User is free to modify the file as much as necessary
#

# Set MODEs
# Select mode by commenting or value
# set(MODE "ranging_single")
set(MODE "ranging_double")

# MODE is passed to compiler and source is set
if(MODE STREQUAL "ranging_single")
    add_compile_definitions(RANGING_SINGLE)
    set(SRC_SENSOR Src/vl53l5cx_ranging.c)
    set(INC_SENSOR Inc/ranging)
elseif(MODE STREQUAL "ranging_double")
    add_compile_definitions(RANGING_DOUBLE)
    set(SRC_SENSOR Src/vl53l5cx_ranging_twosensors.c)
    set(INC_SENSOR Inc/ranging_twosensors)
else()
    message([FATAL_ERROR] "ERROR: CMake MODE was not set properly")
endif()


# Setup compiler settings
set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_C_EXTENSIONS ON)


# Define the build type
if(NOT CMAKE_BUILD_TYPE)
    set(CMAKE_BUILD_TYPE "Debug")
endif()

# Set the project name
set(CMAKE_PROJECT_NAME ST_ToF_VL53L5CX)

# Include toolchain file
include("cmake/gcc-arm-none-eabi.cmake")

# Enable compile command to ease indexing with e.g. clangd
set(CMAKE_EXPORT_COMPILE_COMMANDS TRUE)

# Enable CMake support for ASM and C languages
enable_language(C ASM)

# Core project settings
project(${CMAKE_PROJECT_NAME})
message("Build type: " ${CMAKE_BUILD_TYPE})

# Create an executable object type
add_executable(${CMAKE_PROJECT_NAME})

# Add STM32CubeMX generated sources
add_subdirectory(cmake/stm32cubemx)

# Link directories setup
target_link_directories(${CMAKE_PROJECT_NAME} PRIVATE
    # Add user defined library search paths
)

# Add sources to executable
target_sources(${CMAKE_PROJECT_NAME} PRIVATE
    # Add user sources here
    ${SRC_SENSOR}

    #Drivers/VL53L4CD/Src/VL53L4CD_api.c
    #Drivers/VL53L4CD/Src/VL53L4CD_calibration.c
    #Drivers/VL53L4CD/Src/platform.c
    Drivers/VL53L5CX/Src/VL53L5CX_platform.c
    Drivers/VL53L5CX/Src/vl53l5cx_api.c

    Middlewares/ST/STM32_USB_Device_Library/Core/Src/usbd_core.c
    Middlewares/ST/STM32_USB_Device_Library/Core/Src/usbd_ctlreq.c
    Middlewares/ST/STM32_USB_Device_Library/Core/Src/usbd_ioreq.c
    Middlewares/ST/STM32_USB_Device_Library/Class/CDC/Src/usbd_cdc.c
)


# Add include paths
target_include_directories(${CMAKE_PROJECT_NAME} PRIVATE
    # Add user defined include paths
    ${INC_SENSOR}
    Drivers/VL53L5CX/Inc
    Inc
    Middlewares/ST/STM32_USB_Device_Library/Class/CDC/Inc
    Middlewares/ST/STM32_USB_Device_Library/Core/Inc
)

# Add project symbols (macros)
target_compile_definitions(${CMAKE_PROJECT_NAME} PRIVATE
    # Add user defined symbols
)

# Add linked libraries
target_link_libraries(${CMAKE_PROJECT_NAME}
    stm32cubemx

    # Add user defined libraries
)
