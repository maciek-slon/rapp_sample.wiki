### RAPP Cloud interface

Using robot capabilities only provides a lot of possibilities and allows developers to create awesome applications, but using services provided in RAPP Cloud can make those apps even more outstanding. There are a lot of useful services running in the cloud, allowing you to do magic things, like detect faces, recognize objects or plan robots path, just to name the few.

### Detecting dangerous situations

In this short tutorial we will focus on hazard detection task. There is a [`hazard_detection`](https://github.com/rapp-project/rapp-platform/wiki/RAPP-Hazard-Detection) service, which is able to detect two possibly dangerous situations - door left open and light left switched on. For both checks it is required to use robots `lookAtPoint` behavior, available through [`rapp::robot::navigation`](https://github.com/rapp-project/rapp-robots-api/tree/cpp/cpp/includes/rapp-robots-api/navigation) module. To focus only on cloud part, let's assume, that both points of interest are close to each other, thus robot can just sit and look around, without moving.

Scenario is as follows:
* look at first point, where the door frame touches the floor
* take a photo using automatic camera settings
* call cloud service to estimate door opening angle
* look directly at the lamp
* take a photo with short exposure
* call cloud service to estimate light level

### Coding time

Let's dive directly into important code parts. Headers for cloud interaction can be found in `rapp-cloud-api` directory. We need two of them:

```c++
#include <rapp-cloud-api/hazard_detection_door_check.hpp>
#include <rapp-cloud-api/hazard_detection_light_check.hpp>
```

We also need some other modules, like robot capabilities and some system dependencies:

```c++
#include <map>
#include <string>

#include <rapp/objects/picture/picture.hpp>
#include <rapp-robots-api/info/info.hpp>
#include <rapp-robots-api/vision/vision.hpp>
#include <rapp-robots-api/communication/communication.hpp>
#include <rapp-robots-api/navigation/navigation.hpp>

// convenience alias for camera parameters
using cp = rapp::robot::vision::camera_params;
using cr = rapp::robot::vision::camera_resolution;
```

At the start of the application we have to create robot-related objects:

```c++
int main(int argc, char* argv[]) {
    rapp::robot::info info(argc, argv);
    rapp::robot::vision vis(argc, argv);
    rapp::robot::communication comm(argc, argv);
    rapp::robot::navigation nav(argc, argv);
}
```

Assuming we know exactly global position of our points of interest, we can just hardcode it. Look at first point, take the photo and call cloud service:

```c++
    std::map<int, int> camera_params;

    // change camera parameters
    camera_params[cp::auto_exposure] = 1;
    vis.set_camera_params(0, camera_params);

    // capture image
    rapp::object::picture::Ptr pic = vis.capture_image(0, cr::vga, "png");

    // call cloud service
    int door_angle = rapp::cloud::hazard_detection_door_check(pic);
```

If returned value is greater than 1, it means that door are probably opened:

```c++
    if (door_angle > 1)
        comm.text_to_speech("You've left the door open!");
```

Another possible hazard is light source. We have to change camera parameters to very low exposure to register only the light, without any background:

```c++
    // change camera parameters
    camera_params[cp::auto_exposure] = 0;
    camera_params[cp::exposure] = 10;
    vis.set_camera_params(0, camera_params);

    // capture image
    pic = vis.capture_image(0, cr::vga, "png");

    // call cloud service
    int light_level = rapp::cloud::hazard_detection_light_check(pic);
```

If light level is greater than 30 it means, that light is probably left switched on:

```c++
    if (light_level) > 30
        comm.text_to_speech("Don't forget to turn off the lights!");
```