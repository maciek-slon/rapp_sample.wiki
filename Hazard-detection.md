### RAPP Cloud interface

Using robot capabilities only provides a lot of possibilities and allows developers to create awesome applications, but using services provided in RAPP Cloud can make those apps even more outstanding. There are a lot of useful services running in the cloud, allowing you to do magic things, like detect faces, recognize objects or plan robots path, just to name the few.

### Detecting dangerous situations

In this short tutorial we will focus on hazard detection task. There is a [`hazard_detection`](https://github.com/rapp-project/rapp-platform/wiki/RAPP-Hazard-Detection) service, which is able to detect two possibly dangerous situations - door left open and light left switched on. For both checks it is required to use robots `lookAtPoint` behavior, available through [`rapp::robot::navigation`](https://github.com/rapp-project/rapp-robots-api/tree/cpp/cpp/includes/rapp-robots-api/navigation) module.