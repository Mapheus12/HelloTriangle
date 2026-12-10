cmake_minimum_required(VERSION 3.20)
project(HelloTriangle_OpenGL)

add_executable(Hello src/main.c)
include(FetchContent)

set(GLFW_BUILD_EXAMPLES OFF CACHE BOOL "" FORCE)
set(GLFW_BUILD_TESTS    OFF CACHE BOOL "" FORCE)
set(GLFW_BUILD_DOCS     OFF CACHE BOOL "" FORCE)

if(EXISTS ${CMAKE_SOURCE_DIR}/vendor/glfw-3.5.1/CMakeLists.txt)
  add_subdirectory(vendor/glfw-3.5.1)          # use the local copy
else()
  FetchContent_Declare(
        glfw
        GIT_REPOSITORY https://github.com/glfw/glfw.git
        GIT_TAG        3.5.1                      # pin a version!
        GIT_SHALLOW    TRUE                       # don't clone the full history
    )
  FetchContent_MakeAvailable(glfw)              # download + add_subdirectory
endif()
target_link_libraries(Hello PRIVATE glfw)
set_property(TARGET Hello PROPERTY C_STANDARD 99)
