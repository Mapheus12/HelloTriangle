cmake_minimum_required(VERSION 3.20)
project(HelloTriangle_OpenGL)

add_executable(Hello src/main.c)

target_compile_options(Hello PRIVATE -Wall -Wextra)

add_library(glad STATIC src/glad.c)
target_include_directories(glad PUBLIC include)
include(FetchContent)

set(GLFW_BUILD_EXAMPLES OFF CACHE BOOL "" FORCE)
set(GLFW_BUILD_TESTS    OFF CACHE BOOL "" FORCE)
set(GLFW_BUILD_DOCS     OFF CACHE BOOL "" FORCE)

FetchContent_Declare(
      glfw
      GIT_REPOSITORY https://github.com/glfw/glfw.git
      GIT_TAG        3.5.1                      # pin a version!
      GIT_SHALLOW    TRUE                       # don't clone the full history
  )
FetchContent_MakeAvailable(glfw)              # download + add_subdirectory
target_link_libraries(Hello PRIVATE glfw glad)
set_property(TARGET Hello PROPERTY C_STANDARD 99)
