cmake_minimum_required(VERSION 3.13)
project(soem)

find_package(ament_cmake REQUIRED)

# SOEM is, by default, built with position-dependent code as a static library.
# To be able to include SOEM in a dynamic library (default ROS convention),
# it needs to be built with position-independent code.
# Thus, we add -fPIC here.
# This allows us to still include this in any shared libraries we create.
add_compile_options(-fPIC)
# removed any pre-defined `WIN32_LEAN_AND_MEAN`.
# Otherwise, many symbols will be reported as missing.
remove_definitions(-DWIN32_LEAN_AND_MEAN)
add_subdirectory(SOEM)

# Keep SOEM's build and header installation rules; export its existing target
# so downstream ament packages receive its headers and link dependencies.
target_include_directories(soem INTERFACE
  $<INSTALL_INTERFACE:include>
  $<INSTALL_INTERFACE:include/soem>)
install(TARGETS soem EXPORT soemTargets
  ARCHIVE DESTINATION lib
  LIBRARY DESTINATION lib
  RUNTIME DESTINATION bin)
ament_export_targets(soemTargets HAS_LIBRARY_TARGET)
ament_package()
