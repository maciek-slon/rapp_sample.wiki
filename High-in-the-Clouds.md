### Cloud overview

Using robot capabilities only provides a lot of possibilities and allows developers to create awesome applications, but using services provided in RAPP Cloud can make those apps even more outstanding. There are a lot of useful services running in the cloud, allowing you to do magic things, like detect faces, recognize objects or plan robots path, just to name the few.

### Available services

#### General service structure

Every cloud service has three common arguments:

* `host` - hostname of the RAPP Cloud server
* `port` - port of the RAPP Cloud server
* `debug` - if set, query and response JSON structures are printed (useful when debugging new services)

If there is an `user` field int he call, it is used to select data folder for stored files. 

#### Object recognition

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
