### Ubuntu 14.04

At the moment, only Ubuntu 14.04 is supported to work with RAPP infrastructure. As other versions and distros may work, it is highly recommended to use Ubuntu 14.04.

### Build essentials

To compile RAPP API and sample applications, at lest C++ compiler (g++), some external libraries (Boost) and tools (CMake) are required. To test vision samples, OPenCV library is also required.

```bash
sudo apt-get install libboost-all-dev build-essential cmake libopencv-dev
```

### ROS and Elektron robot simulator

If you want to use simulator of Elektron mobile robot, you have to install ROS as well as a lot of dependencies. Detailed instructions are available on [[Elektron Wiki]](https://github.com/dudekw/elektron/wiki#compilation-and-installation).
