# Boost 

at least Boost 1.41.0 
 * for zeq: unit_test_framework
 * for lunchbox: regex serialization filesystem system thread unit_test_framework
 * e.g. pre-build: http://boost.teeks99.com 
 * environment variables: BOOST_LIBRARYDIR, BOOST_ROOT

Note: The version that is automatically found by CMake will be used. Manual changes in CMake have no influences?!


# ZMQ

at least libzmq 4.0
 * need to install the zmq project in order to receive correct directory structure (libaries in */lib)
 * environment variable: LIBZMQ_ROOT_DIR