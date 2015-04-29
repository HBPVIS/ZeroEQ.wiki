## CMakelists.txt

`find_package(ZEQ REQUIRED NO_CMAKE_BUILDS_PATH)` # the `NO_CMAKE_BUILDS_PATH` argument skips the search of project build tress recently configured in a cmake-gui (Windows only)

`include_directories(${ZEQ_INCLUDE_DIRS})`

`link_directories(${ZEQ_LIBRARIES})`

add `${ZEQ_LIBRARIES}` to `target_link_libraries`

## CMake

 * set `CMAKE_PREFIX_PATH` to `$zeq_install_dir$`

## Run the Application
copy the following libraries to the location of the executable:
boost_filesystem, boost_regex, boost_system, libzmq, lunchbox, pthread, zeq, zeqHBP 

