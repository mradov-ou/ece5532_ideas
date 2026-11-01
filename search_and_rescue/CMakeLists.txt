cmake_minimum_required(VERSION 3.20)
project(search_and_rescue)

find_package(ament_cmake REQUIRED)

install(
  DIRECTORY
    launch
    rviz
    worlds
  DESTINATION share/${PROJECT_NAME}
)
ament_package()