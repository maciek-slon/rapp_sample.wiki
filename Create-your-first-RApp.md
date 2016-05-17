### Build and install API packages

#### Directory structure

To compile RApps only `rapp-api` and `rapp-robots-api` repositories are needed. First of all, source space should be created, where all the rapp-related repositories will be kept. To keep things consistent in this tutorial, let's start with directory structure. Everything will be kept inside `rapp` directory in your home (e.g. `/home/[your home directory]/rapp`), and we will call this directory `RAPP_BASE` for the rest of the tutorial. Structure of folders inside `RAPP_BASE` is as follows:

* `RAPP_BASE`
   * `rapp-api` - API headers and libraries
      * `src` - sources 
         * `rapp-api` - common API for all projects
         * `rapp-robots-api` - robot-related API (vision, navigation, communication etc.)
         * `rapp-cloud-api` - API for cloud services
      * `build` - build space, where all the compilation artifacts are kept
      * `install` - place, where API will be installed after successfull build
   * `rapp-apps` - RAPP applications will be kept here
      * `src` - all the sources
         * `rapp-sample` - sample RAPP applications along with some utility scripts
         * `your-awesome-app` - some breathtaking apps
      * `build` - build space
      * `install` - install space

Directory structure is similar to this found in **catkin** ROS packages. In particular, everything can be build using **catkin tools**, if ROS is installed and available. Following instructions will show both ways of building RApps - using only **cmake** and using **catkin**.

#### Prepare source space

To create all the directories described above and download repositories, following instructions can be used. First of all, open up terminal and type:

```bash
export RAPP_BASE=$HOME/rapp
mkdir -p $RAPP_BASE 
```

to define RAPP_BASE variable to use in other commands and create RAPP base directory.

##### Download sources

Next you have to prepare directories for RAPP API and download it from git repositories:

```bash
mkdir -p $RAPP_BASE/rapp-api/src 
cd $RAPP_BASE/rapp-api/src
git clone -b wut https://github.com/rapp-project/rapp-api.git
git clone -b cpp https://github.com/rapp-project/rapp-robots-api.git
git clone https://github.com/maciek-slon/rapp-cloud-api.git
```

##### CMake

To build APIs using only **cmake** you have to create all the folders by hand:

```bash
mkdir -p $RAPP_BASE/rapp-api/build/rapp-api
cd $RAPP_BASE/rapp-api/build/rapp-api
cmake $RAPP_BASE/rapp-api/src/rapp-api -DCMAKE_INSTALL_PREFIX=$RAPP_BASE/rapp-api/install
make
make install
```

After successful build of API you can compile robots API:

```bash
mkdir -p $RAPP_BASE/rapp-api/build/rapp-robots-api
cd $RAPP_BASE/rapp-api/build/rapp-robots-api
cmake $RAPP_BASE/rapp-api/src/rapp-robots-api -DCMAKE_INSTALL_PREFIX=$RAPP_BASE/rapp-api/install -DRapp_DIR=$RAPP_BASE/rapp-api/install/share/Rapp -DBUILD_ALL=ON
make
make install
```

and cloud API:

```bash
mkdir -p $RAPP_BASE/rapp-api/build/rapp-cloud-api
cd $RAPP_BASE/rapp-api/build/rapp-cloud-api
cmake $RAPP_BASE/rapp-api/src/rapp-cloud-api -DCMAKE_INSTALL_PREFIX=$RAPP_BASE/rapp-api/install -DRapp_DIR=$RAPP_BASE/rapp-api/install/share/Rapp -DBUILD_ALL=ON
make
make install
```

##### Catkin

If ROS indigo is installed and available, and **catkin tools** are installed, whole build process is a little bit easier:

```bash
source /opt/ros/indigo/setup.bash
cd $RAPP_BASE/rapp-api
catkin init
catkin config --cmake-args -DBUILD_ALL=ON
catkin config --install
catkin build
```

After successful build all the required directories should be created in `RAPP_BASE` dir.

### Build and install sample RApp

#### Preparing source tree

Again, first step is to prepare source tree and download code from repository.

```bash
mkdir -p $RAPP_BASE/rapp-apps/src
cd $RAPP_BASE/rapp-apps/src
git clone https://github.com/maciek-slon/rapp_sample.git rapp-samples
```

##### CMake

To compile RApp using pure **cmake**, some environment vars should be set:

```bash
export Rapp_DIR=$RAPP_BASE/rapp-api/install/share/Rapp
export RappRobots_DIR=$RAPP_BASE/rapp-api/install/share/RappRobots
export LD_LIBRARY_PATH=$RAPP_BASE/rapp-api/install/lib:$LD_LIBRARY_PATH
```

Now sample RApps can be built:

```bash
mkdir -p  $RAPP_BASE/rapp-apps/build/rapp_sample
cd $RAPP_BASE/rapp-apps/build/rapp_sample
cmake  $RAPP_BASE/rapp-apps/src/rapp-samples/rapp_sample -DCMAKE_INSTALL_PREFIX=$RAPP_BASE/rapp-apps/install/rapp_sample
make install
```

##### Catkin

Whole process is a little bit easier, if **catkin** is used. First, environment variables must be set by invoking:

```bash
source $RAPP_BASE/rapp-api/install/setup.bash
```

After this step instructions are similar to those for building API:

```bash
cd $RAPP_BASE/rapp-apps
catkin init
catkin config --install
catkin config --isolate-install
catkin build
```

### Create your own RApp

#### Create package

The easiest way to create your own RAPP application is to copy sample and change few names in files.

```bash
cd $RAPP_BASE/rapp-apps/src
cp rapp-samples/rapp_sample tutorial -r
```

There are four important files you have to take a look at:
* `CMakeLists.txt` contains instructions for build system
* `package.xml` keeps some information of package for **catkin**
* `run.sh` will be used by core agent to run your app
* `main.cpp` is a main source file for your app

##### CMakeLists.txt

Instructions on how to build and install your application are kept in `CMakeLists.txt` file. It is used by both **cmake** and **catkin**. Let's take a look inside. Remember to change names according to your RApp name.

File begins with some CMake requirements and project name:

```cmake
cmake_minimum_required (VERSION 2.8)
project (tutorial)
```

Next step is to find both API libraries:

```cmake
find_package(Rapp REQUIRED)
find_package(RappRobots REQUIRED)
```

**Note:** it is required to either set environment variables `Rapp_DIR` and `RappRobots_DIR` or source `setup.bash` from `rapp-api/install` directory.

When API modules are found we can import RAPP macros, that will enable us to build RApps with just few lines of CMake code:

```cmake
set(CMAKE_MODULE_PATH ${CMAKE_MODULE_PATH} ${Rapp_DIR})
include(RappMacros)
```

First of those macros is `setup_rapp`, which includes all required header files for compiler and sets directories for linker. 

```cmake
setup_rapp()
```

**Note:** It is required to either set `LD_LIBRARY_PATH` or source `bash.rc` from `rapp-api/install` directory to set proper linker paths.

Last macro instructs build system to create new RApp with the same name as a project (in our case it will be `tutorial`) from specified source files:

```cmake
create_rapp(
	NAME ${PROJECT_NAME}
	SRCS main.cpp
)
```

After compilation, binaries will be put inside `bin` subdirectory. This macro can do more, and its syntax is:

```cmake
create_rapp(
	NAME rapp_name
	SRCS file1 [, file2, ...]
	[LIBS lib1, lib2, ...]
	[FILES file1, file2, ...]
)
```

* `NAME` specifies name of the application. Final executable name will be set to this variable.
* `SRCS` is a list of one or more source files that will be compiled to create application.
* `LIBS` is an optional list of additional libraries that should be linked to final executable.
* `FILES` is an optional list of files, that should be copied to `share/NAME` subdirectory in `install` directory.

##### package.xml

This file stores information for **catkin** build tool. It's short and rather easy to understand:

```xml
<package format="2">
  <name>tutorial</name>
  <version>0.2.0</version>
  <description>Sample RAPP application</description>
  <maintainer email="mail@domain">Your Name</maintainer>
  <license>BSD</license>

  <buildtool_depend>cmake</buildtool_depend>

  <build_depend>rapp-robots-api</build_depend>
</package>
```

The most important parts are:
* `name` - should be the same as project name in `CMakeLists.txt` and folder name
* `description` - should summarize in few words what this application will do
* `maintainer` - put your name and email there
* `buildtool_depend` - instruct **catkin** to treat this as a **cmake** package
* `build_depend` - instruct **catkin** to search for dependencies before build

##### run.sh

When your application will be deployed on the robot, this script will be used to launch it. IT will be called by **core agent** and absolute path to the application directory will be passed as first argument, i.e.

```bash
run.sh /home/nao/rapps/tutorial
```

This path should be used when invoking binary and to open all other files. Basic `run.sh` should look as follows:

```bash
#!/bin/bash

$1/bin/tutorial --base_path $1
```

It will call `tutorial` binary from `bin` subdirectory and pass path to the application root dir as the `--bae_path` argument.

##### main.cpp

Now let's take a look at `main.cpp` with source of out application (at last):

```c++
#include <iostream>

#include <rapp-robots-api/info/info.hpp>

int main(int argc, char * argv[]) {
	rapp::robot::info info(argc, argv);
	std::cout << "Hello world! Application is run from: " << info.base_path() << "\n";
	return 0;
}
```

It does almost nothing. First object, [`rapp::robot::info`](https://github.com/rapp-project/rapp-robots-api/tree/cpp/cpp/includes/rapp-robots-api/info), is used to store some general information about application. When constructed, `argc` and `argv` should be passed, and all commandline arguments will be parsed. For us the most important one is `--base_path`, which is then available through `info.base_path()` method. 

#### Build your app

At this moment, your application is ready to be built. Again, **cmake** or **catkin** could be used to automate this process.

##### cmake

For **cmake**, make sure you have all the environment variables set at first place:

```bash
export Rapp_DIR=$RAPP_BASE/rapp-api/install/share/Rapp
export RappRobots_DIR=$RAPP_BASE/rapp-api/install/share/RappRobots
export LD_LIBRARY_PATH=$RAPP_BASE/rapp-api/install/lib:$LD_LIBRARY_PATH
```

Then create build space for your application and compile it:

```bash
mkdir -p  $RAPP_BASE/rapp-apps/build/tutorial
cd $RAPP_BASE/rapp-apps/build/tutorial
cmake  $RAPP_BASE/rapp-apps/src/tutorial -DCMAKE_INSTALL_PREFIX=$RAPP_BASE/rapp-apps/install/tutorial
make install
```

You can then find your application in `$RAPP_BASE/rapp-apps/install/tutorial` directory. There should be `run.sh` script, and binary should be inside `bin` subdirectory.

##### catkin

For **catkin** it is required to source proper files from API:

```bash
source $RAPP_BASE/rapp-api/install/setup.bash
```

Then you just have to reinvoke **catkin** in your already created package:

```bash
cd $RAPP_BASE/rapp-apps
catkin build
```