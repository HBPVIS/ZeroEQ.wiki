# Prerequisites
 
## Boost 

 * at least Boost 1.41.0 
 * for zeq: unit_test_framework
 * for lunchbox: regex serialization filesystem system thread unit_test_framework
 * e.g. pre-build: http://boost.teeks99.com 
 * environment variables: BOOST_LIBRARYDIR, BOOST_ROOT

Note: The version that is automatically found by CMake will be used. Manual changes in CMake have no influences?!


## ZMQ

 * at least libzmq 4.0
 * when compiling zmq on your own, you need to install the zmq project in order to receive correct directory structure (libraries in */lib)
 * pre-built binaries: http://zeromq.org/distro:microsoft-windows
 * environment variable: LIBZMQ_ROOT_DIR

## Git

 * make sure git is installed 
 * check if path to git executable is in PATH environment variable (if Lunchbox and Flatbuffers should be automatically downloaded during the build process)

## Python
 * e.g. version 2.7.9
 * e.g. from http://continuum.io/downloads
 * add it to your PATH environment variable

## Flatbuffers and Lunchbox

still need to check how this works to pre-build flatbuffers and Lunchbox -> then it could be found automatically by CMake for ZEQ?!?!?!?!?
**Re-check everything in CMake for this**

## ZEQ
Clone zeq from https://github.com/HBPVIS/zeq with the git tool of your choice
 * GitBash:
   * cd to desired directory
   * git clone https://github.com/HBPVIS/zeq 

# CMake ZEQ

 * configure
 * be sure do have write rights to the install directory
 * generate

# Build ZEQ

## Without pre-build Flatbuffers and Lunchbox

 * run in a visual studio command line 
 
`msbuild ALL_BUILD.vcxproj /m /v:m `
and
`msbuild INSTALL.vcxproj /m /v:m `

## With pre-build Flatbuffers and Lunchbox
 * you can simply build the project within the Visual Studio IDE

???
