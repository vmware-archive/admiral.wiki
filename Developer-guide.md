# Overview

This guide describes how to build and run Admiral from source. See [[Contributing Guide|Contributing-guide]] for up to date information on how to contribute to Admiral.

# Prerequisites

Admiral is build on top of Xenon, and [Xenon prerequisites](https://github.com/vmware/xenon/wiki/Developer-Guide#prerequisites) for Java and Maven apply here.
- JDK **1.8**
- Maven **> 3.3.9**

### Java Cryptography Extension

To enable strong cryptography within Admiral (e.g. encryption/decryption of passwords and so on), it's required to have installed JCE in you JDK/JRE. You can download the JCE ZIP file from [Oracle site](http://www.oracle.com/technetwork/java/javase/downloads/index.html) and install it following the Oracle instructions. 

# Building

When executing maven build, it downloads [node](https://nodejs.org) locally, downloads dependencies and executes build tasks. It will build all necessary JS, CSS and HTML and package them in a jar, ready to be server by the Xenon UI service.

_Note: On Windows environment you may need to start `maven` commands as Administrator. Make sure that you have `git` in your `PATH` set:_
```shell
set PATH=%PATH%;"C:\Program Files\Git\bin";"C:\Program Files\Git\cmd"
```

### Quick build

Run maven with skip tests option to compile the code

```shell
mvn clean install -DskipTests
```

### Running tests

Build with unit tests
```shell
mvn clean install -DskipTests
```

### Running integration tests

First, file `integration-test.properties` in folder `test-integration/src/test/resources/` should be filled with correct values in order to execute the integration tests.

```shell
mvn clean install -DskipTests -f pom-integration.xml
```

### Run Admiral

```shell
java -jar host/target/admiral-host-*-jar-with-dependencies.jar --bindAddress=0.0.0.0 --port=8282
```
Got to: http://localhost:8282 

# Debugging

Please refer to the [Xenon debugging page](https://github.com/vmware/xenon/wiki/Debugging-and-Troubleshooting) for information on how to effectively debug a decentralized, 100% asynchronous system based on Xenon.

# Code Style

Please refer to the [[Code Style page|Code-style]]