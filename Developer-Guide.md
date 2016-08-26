# Overview

This guide describes how to build and run Admiral from source. See [[Contributing Guide|Contributing-guide]] for up to date information on how to contribute to Admiral.

# Prerequisites

Admiral is build on top of Xenon, and [Xenon prerequisites](https://github.com/vmware/xenon/wiki/Developer-Guide#prerequisites) for Java and Maven apply here.

# Building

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

# Debugging

Please refer to the [Xenon debugging page](https://github.com/vmware/xenon/wiki/Debugging-and-Troubleshooting) for information on how to effectively debug a decentralized, 100% asynchronous system based on Xenon.

# Code Style

Please refer to the [[Code Style page|Code-style]]