cmake_minimum_required(VERSION 3.12)
project(depth-anything-tensorrt VERSION 0.1 LANGUAGES CXX)

# Use a reasonable C++ standard
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# Sources
set(SOURCES
	main.cpp
	utils.cpp
	depth_anything.cpp
)

# Headers (optional to list here)
set(HEADERS
	utils.h
	depth_anything.h
)

# Find OpenCV
find_package(OpenCV REQUIRED)

# Try to find CUDA (optional)
find_package(CUDA QUIET)

# Try to locate TensorRT libraries (optional)
find_library(NVINFER_LIB nvinfer)
find_library(NVINFER_PLUGIN_LIB nvinfer_plugin)
find_library(NVONNXPARSER_LIB nvonnxparser)
find_library(NV_PARSERS_LIB nvparsers)

set(TENSORRT_LIBS)
if(NVINFER_LIB)
	list(APPEND TENSORRT_LIBS ${NVINFER_LIB})
endif()
if(NVINFER_PLUGIN_LIB)
	list(APPEND TENSORRT_LIBS ${NVINFER_PLUGIN_LIB})
endif()
if(NVONNXPARSER_LIB)
	list(APPEND TENSORRT_LIBS ${NVONNXPARSER_LIB})
endif()
if(NV_PARSERS_LIB)
	list(APPEND TENSORRT_LIBS ${NV_PARSERS_LIB})
endif()

if(TENSORRT_LIBS)
	message(STATUS "Found TensorRT libraries: ${TENSORRT_LIBS}")
else()
	message(STATUS "TensorRT libraries not found on this system. Continuing without TensorRT link. If you need TensorRT, install it or set CMAKE_PREFIX_PATH so CMake can find it.")
endif()

# Create executable
add_executable(${PROJECT_NAME} ${SOURCES} ${HEADERS})

# Include directories
target_include_directories(${PROJECT_NAME} PRIVATE ${OpenCV_INCLUDE_DIRS})
if(CUDA_FOUND)
	target_include_directories(${PROJECT_NAME} PRIVATE ${CUDA_INCLUDE_DIRS})
endif()

# Link libraries: OpenCV, optionally CUDA and TensorRT
target_link_libraries(${PROJECT_NAME} PRIVATE ${OpenCV_LIBS})
if(CUDA_FOUND)
	target_link_libraries(${PROJECT_NAME} PRIVATE ${CUDA_LIBRARIES})
endif()
if(TENSORRT_LIBS)
	target_link_libraries(${PROJECT_NAME} PRIVATE ${TENSORRT_LIBS})
endif()

# Helpful user messages
message(STATUS "OpenCV include dirs: ${OpenCV_INCLUDE_DIRS}")
message(STATUS "OpenCV libs: ${OpenCV_LIBS}")