## CORE GUI

Below is a list of the current libraries being used and some other basics. Jung was the best open source library I could find that seemed to fit a lot of what would be needed, unfortunately it is not JavaFX native and must embed it within a SwingNode. The best thing I can find that is JavaFX native is [yFiles](https://www.yworks.com/products/yfiles-for-javafx), but it is not open source. It may be ideal to built out our own native JavaFX component eventually and [this](https://github.com/sirolf2009/fxgraph) library may be worth looking at to leverage as the basis for it.

### Language and libraries being used
* Java 8 / JavaFX
* [Jung](https://github.com/jrtom/jung) - network graphing library to help visualize the network
* [JFoenix](http://www.jfoenix.com/) - JavaFX library that provides better looking widgets
* [log4j](https://logging.apache.org/log4j/2.x/) - logging
* [Jackson](https://github.com/FasterXML/jackson) - json serialization
* [socket.io](https://github.com/socketio/socket.io-client-java) - websocket client

## Maven used for building

```bash
# build jar
mvn clean jfx:jar

# run
cd ./target/jfx/app
java -jar *.jar
```

## CORE API

* Python flask and flask-io (websockets)
