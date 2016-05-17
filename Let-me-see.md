### RAPP vision module

Most of the robots, that are designed to interact with people, are equipped with one or more video cameras. Interfacing with this sensors is done via [rapp::robot::vision](https://github.com/rapp-project/rapp-robots-api/tree/cpp/cpp/includes/rapp-robots-api/vision) class and some API objects, e.g. rapp::object::picture.

### Color recognition

Simple, yes useful, application using vision module could be color recognition app. Person puts an object in front of a robot and, after image acquisition, robot recognizes dominant color and tells its name. We will be using OpenCV library to accomplish the task.

The algorithm is rather short and easy to understand:
* capture image
* convert it to cv::Mat representation
* convert image to HSV color space
* cut middle part to further analysis
* calculate number of pixels for each of the color ranges
  * H <= 18 - Red
  * H <= 40 - Orange
  * H <= 69 - Yellow
  * H <= 168 - Green
  * H <= 251 - Blue
  * H <= 318 - Violet
  * H <= 360 - Red
* tell the name of the color

### Coding time!

After [creating a new application](Create your first RApp), you have to include few headers. We need rapp::robot::vision module along with OpenCV headers, as well as rapp::robot::communication for user interaction. In header section add:

```c++
#include <rapp-robots-api/communication/communication.hpp>
#include <rapp-robots-api/vision/vision.hpp>

#include <opencv2/opencv.hpp>
```

and after `info` object add new one:

```c++
int main(int argc, char * argv[]) {
    rapp::robot::info info(argc, argv);
    // create communication module
    rapp::robot::communication comm(argc, argv);
    // create vision module
    rapp::robot::vision vis(argc, argv);
```