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

## Setup on Ubuntu 16

### Install CORE

You need to first [install CORE](http://coreemu.github.io/core/install.html) like normal.

#### Setup REST API

> **NOTE: the address below can be for an external interface, but you will be exposing root access through the API**

The nest step is to install what is needed for the REST API and run it, this will be using the same python environment you would normally run CORE in.

```bash
# install dependencies
#ubuntu
sudo apt install python-pip
#centos
sudo yum install python-pip
pip install flask flask-socketio

# run rest api
cd $REPO/webapp
sudo python app.py 127.0.0.1
```

#### Setup GUI

Finally setup and run the GUI.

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
java -DcoreAddress=127.0.0.1 -jar *.jar
```
