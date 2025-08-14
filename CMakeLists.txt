cmake_minimum_required(VERSION 3.10)
project(RotatingCube)

set(CMAKE_CXX_STANDARD 17)

# GLFW
find_package(glfw3 REQUIRED)
# GLAD
add_subdirectory(external/glad)
# GLM
find_package(glm REQUIRED)

include_directories(
    external/glad/include
    include
)

add_executable(RotatingCube main.cpp)

target_link_libraries(RotatingCube
    glfw
    glad
    ${GLM_LIBRARIES}
    ${CMAKE_DL_LIBS}
)
