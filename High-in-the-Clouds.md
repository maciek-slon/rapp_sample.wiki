### Cloud overview

Using robot capabilities only provides a lot of possibilities and allows developers to create awesome applications, but using services provided in RAPP Cloud can make those apps even more outstanding. There are a lot of useful services running in the cloud, allowing you to do magic things, like detect faces, recognize objects or plan robots path, just to name the few.


### General service structure

Every cloud service has three common arguments:

* `host` - hostname of the RAPP Cloud server
* `port` - port of the RAPP Cloud server
* `debug` - if set, query and response JSON structures are printed (useful when debugging new services)

If there is an `user` field int he call, it is used to select data folder for stored files. 

### Hazard detection

Hazard detection services are created to check for possibly dangerous situations, caused by forgetfullnes. More details can be found at [hazard detection description](https://github.com/rapp-project/rapp-platform/wiki/RAPP-Hazard-Detection)

**Door check**

```c++
int hazard_detection_light_check(
        rapp::object::picture::Ptr pic,
        const std::string & host = "localhost",
        const std::string & port = "9090",
        bool debug = false
)
```

Arguments:
* `pic` - picture taken while looking at the point, where door frame touches the floor

Returns estimated door opening angle.

**Light check**

```c++
int hazard_detection_light_check(
        rapp::object::picture::Ptr pic,
        const std::string & host = "localhost",
        const std::string & port = "9090",
        bool debug = false)
```

Arguments:
* `pic` - picture taken whille looking directly into light source, with camera exposure set to low value

Returns estimated light level, between 0 (light off) to 100 (light on).

### Object recognition

**Learn new object models**

Models are stored in persistent location on the platform. After learning, models can be loaded to working database to select possible objects to recognize.

```c++
bool rapp::cloud::object_recognition_learn (
        const std::string & user,
        rapp::object::picture::Ptr pic,
        const std::string & name,
        const std::string & host = "localhost",
        const std::string & port = "9090",
        bool debug = false
)
```

Important parameters are:
* `pic` - picture of the object to learn; can be captured from camera or loaded from file
* `name` - name of the presented object; should be unique among user models, as new calls with the same combination of `user`/`name` will overwrite previously learnt model

**Load previously learnt models to working database**

```c++
bool object_recognition_load (
        const std::string & user,
        const std::vector<std::string> & names,
        const std::string & host = "localhost",
        const std::string & port = "9090",
        bool debug = false
)
```

Important parameters are:
* `names` - vector of model names to load; those should be previously created by calling `object_recognition_learn`

**Clear models working database**

```c++
bool object_recognition_clear (
        const std::string & user,
        const std::string & host = "localhost",
        const std::string & port = "9090",
        bool debug = false
)
```

**Recognize known objects on image**

```c++
std::vector<ro::object> object_recognition_detect(
        const std::string & user,
        rapp::object::picture::Ptr pic,
        int limit,
        const std::string & host = "localhost",
        const std::string & port = "9090",
        bool debug = false
)
```

Important parameters are:
* `pic` - picture to search the objects on; can be captured from camera or loaded from file
* `limit` - limit result to contain no more than set count

Service returns list of detected objects (`rapp::object::object`)

### Path planning

Rapp_path_planning is used in the RAPP case to plan path from given pose to given goal. User can upload his own map to use in further calls. More information can be found on [path planning wiki](https://github.com/rapp-project/rapp-platform/wiki/RAPP-Path-planner). For sample code, look at [`lets_go`](https://github.com/maciek-slon/rapp_sample/tree/master/lets_go) application.

**Upload map**

```c++
int path_planning_upload_map(
        const std::string & yaml_name, 
        const std::string & png_name, 
        const std::string & user_name, 
        const std::string & map_name,
        const std::string & host = "localhost",
        const std::string & port = "9090",
        bool debug = false
)
```

Arguments:
* `yaml_name` - path to the `*.yml` file with map description
* `png_name` - path to the `*.png` file with map obstacles
* `map_name` - name to store the map with

**Plan path**

```c++
std::vector<ro::pose_stamped> path_planning_plan(
        const std::string & user,
        const std::string & map,
        const std::string & robot,
        const std::string & algorithm,
        const ro::pose_stamped & start,
        const ro::pose_stamped & goal,
        const std::string & host = "localhost",
        const std::string & port = "9090",
        bool debug = false
)
```

Arguments:
* `map` - name of the map to use
* `robot` - type of the robot to plan the path for
* `algorithm` - path planning algorithm
* `start` - starting point of the path
* `goal` - desired goal

Returns the planned path, as a vector of successive robot poses.

### Face detection and recognition

**Face detection**

```c++
std::vector<ro::face> face_detection(
        rapp::object::picture::Ptr pic,
        bool fast,
        const std::string & host = "localhost",
        const std::string & port = "9090",
        bool debug = false
)
```

Arguments:
* `pic` - picture to look for faces at
* `fast` - if set, faster, but less precise method is used to search for faces

Returns list of faces found on the picture.

**Face recognition**

```c++
std::vector<int> face_recognition (
        const std::string & user,
        rapp::object::picture::Ptr pic,
        const std::string & model,
        const std::vector<ro::face> & faces,
        const std::string & host = "localhost",
        const std::string & port = "9090",
        bool debug = false
)
```

Arguments:
* `pic` - picture to recognize face at
* `model` - existing model name
* `faces` - list of faces detected on picture `pic`

Returns list of recognized identifiers for each face.

### Automated speech recognition

Automated speech recognition using Sphinx module. More information, along with arguments description, can be found at [speech detection wiki](https://github.com/rapp-project/rapp-platform/wiki/RAPP-Speech-Detection-using-Sphinx4).

```c++
std::vector<std::string> speech_detection_sphinx4(
        const std::string & fname,
        const std::string & language,
        const std::vector<std::string> & words,
        const std::vector<std::string> & grammar,
        const std::vector<std::string> & sentences,
        const std::string & audio_source,
        const std::string & user,
        const std::string & host = "localhost",
        const std::string & port = "9090",
        bool debug = false
)
```

Arguments:
* `fname` - path to the recording
* `language` - recognition language
* `words` - list of words to recognize

Returns list of recognized words.

### Send email

```c++
bool send_email (
        const std::string & user,
        const std::string & pass,
        const std::string & server,
        const std::string & mport,
        const std::vector<std::string> & recipients,
        const std::string & subject,
        const std::string & body,
        const std::vector<std::string> & files,
        const std::string & host = "localhost",
        const std::string & port = "9090",
        bool debug = false
)
```