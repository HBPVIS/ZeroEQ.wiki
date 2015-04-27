The process to build zeq on Linux/Mac OS X is based on the superproject feature in the [CMake/common](https://github.com/Eyescale/CMake) subtree. Using this, several CMake subprojects (which typically depend on each other) can be build. In this case, the main dependencies are FLATBuffers and Lunchbox.
```
git clone https://github.com/HBPVIS/zeq.git
mkdir zeq/build
cd zeq/build
cmake .. 
make
```
This process will clone all the dependent projects under zeq/, and build them in the build directory.
In the configuration step, the INSTALL_PACKAGES definition can be specified as:
```
cmake -DINSTALL_PACKAGES=1 ..
```
to automatically install the system packages required (boost, zmq...), or install them manually (e.g. apt in Ubuntu/Debian; Macports in OS X).
