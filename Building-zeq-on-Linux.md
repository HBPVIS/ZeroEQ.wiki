### Dependencies
* ZeroMQ (libzmq 4.0)
* Boost 1.41 (unit_test_framework component is required)
* Git (to clone the CMake/common subtree and project dependencies)

### General
The process to build zeq on Linux/Mac OS X is based on the superproject feature in the [CMake/common](https://github.com/Eyescale/CMake) subtree. Using this, several CMake subprojects (which typically depend on each other) can be build. In this case, the main dependencies are **FlatBuffers** and **Lunchbox**.
```
git clone https://github.com/HBPVIS/zeq.git
mkdir zeq/build
cd zeq/build
cmake .. 
make -j8  # parallel build, splitting the task into 8 jobs
```
This process will clone all the dependent projects (FlatBuffers and Lunchbox) under zeq/, and build them in the build directory.
In the configuration step, the INSTALL_PACKAGES definition can be specified as:
```
cmake -DINSTALL_PACKAGES=1 ..
```
to automatically install the system packages required (boost, zmq...), or install them manually (e.g. apt in Ubuntu/Debian; Macports in OS X).

After the build process is finished, the libraries will be created under build/lib and binaries under build/bin. The installation of the built artifacts can be achieved by make install, and they will be placed in the directory specified in the CMAKE_INSTALL_PREFIX. This applies to zeq and also its dependencies.

