### Build and install API packages

#### Directory structure

To compile RApps only `rapp-api` and `rapp-robots-api` repositories are needed. First of all, source space should be created, where all the rapp-related repositories will be kept. To keep things consistent in this tutorial, let's start with directory structure. Everything will be kept inside `rapp` directory in your home (e.g. `/home/[your home directory]/rapp`), and we will call this directory `RAPP_BASE` for the rest of the tutorial. Structure of folders inside `RAPP_BASE` is as follows:

* `RAPP_BASE`
   * `rapp-api` - API headers and libraries
      * `src` - sources 
         * `rapp-api` - common API for all projects
         * `rapp-robots-api` - robot-related API (vision, navigation, communication etc.)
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
mkdir -p  $RAPP_BASE/rapp-apps/build/rapp-samples
cd $RAPP_BASE/rapp-apps/build/rapp-samples
cmake  $RAPP_BASE/rapp-apps/src/rapp-samples -DCMAKE_INSTALL_PREFIX=$RAPP_BASE/rapp-apps/install/rapp-samples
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