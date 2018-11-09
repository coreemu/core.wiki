# Overview

What's available is very Alpha and to play with what exists for now, you would need to run the CORE web app first, then you can run the new GUI to connect to it using the supplied configuration.

## CORE GUI

Below is a list of the current libraries being used and some other basics. 

### Problems

Jung was the best open source library I could find that seemed to fit a lot of what would be needed, unfortunately it is not JavaFX native and must embed it within a SwingNode. The best thing I can find that is JavaFX native is [yFiles](https://www.yworks.com/products/yfiles-for-javafx), but it is not open source. It may be ideal to build out our own native JavaFX component eventually and [this](https://github.com/sirolf2009/fxgraph) library may be worth looking at to leverage as the basis for it.

A native library would eliminate some threading issues and likely be faster and have the capability for more and better features supported by JavaFX.

### Language and libraries being used
* Java 8 / JavaFX
* [Jung](https://github.com/jrtom/jung) - network graphing library to help visualize the network
* [JFoenix](http://www.jfoenix.com/) - JavaFX library that provides better looking widgets
* [log4j](https://logging.apache.org/log4j/2.x/) - logging
* [Jackson](https://github.com/FasterXML/jackson) - json serialization
* [socket.io](https://github.com/socketio/socket.io-client-java) - websocket client

### Ubuntu 16 

#### GUI Setup and Run

```bash
# install needed packages
sudo apt install openjdk-8-jdk openjfx maven

# clone and switch branches
git clone https://github.com/coreemu/core.git
cd core
git checkout rel/5.3
cd corefx

# build
mvn clean jfx:jar

# run
cd target/jfx/app
java -Dcore-rest=http://127.0.0.1:5000 -jar *.jar
```

### Building and running

Using maven for building and dependency management. Can run from IDE using the main class **com.core.Main**. Or build and run as noted below.

There is a configuration file within the projects resources that should be modified to connect to the CORE web app, depending on if you are not running them together locally.

**src/main/resources/config.properties**
```INI
core-rest=http://127.0.0.1:5000
```

```bash
# build jar
mvn clean jfx:jar

# run and override configuration for connection, if needed
cd ./target/jfx/app
java -Dcore-rest=http://127.0.0.1:5000 -jar *.jar
```

## CORE Web App REST API

The API updates would hopefully make it easier to interface with CORE in general, beyond helping provide a better way for a new GUI to interface with CORE. Currently the thought is a REST based API with JSON.

### Language and libraries being used
* python 2.7
* [flask](http://flask.pocoo.org/) - framework for building web apps
* [flask-socketio](https://flask-socketio.readthedocs.io/en/latest/) - websocket functionality to push message out

### Running

```bash
sudo python app.py
```
