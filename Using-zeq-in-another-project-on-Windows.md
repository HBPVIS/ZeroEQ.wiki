## CMakelists.txt

`find_package(ZEQ REQUIRED)`
`include_directories(${ZEQ_INCLUDE_DIRS})`
`message(${ZEQ_INCLUDE_DIRS})`
`link_directories(${ZEQ_LIBRARIES})`

add `${ZEQ_LIBRARIES}` to `target_link_libraries`

## CMake

 * set `ZEQ_DIR` to `$zeq_install_dir$/zeq/CMake`
 * set `Lunchbox_DIR` to `$zeq_install_dir$/Lunchbox/CMake`

## Run the Application
copy the following libraries to the location of the executable:
boost_filesystem, boost_regex, boost_system, libzmq, lunchbox, pthread, zeq, zeqHBP 

