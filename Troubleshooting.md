# Problems

1. [Error running agent container](#1-error-running-agent-container)


# 1. Error running agent container

##### Symptoms

- Docker hosts do not have memory and cpu statistics displayed.
- Admiral agent container is in state **ERROR**
- Admiral agent container logs contains:

```
Admiral Agent started successfully!
panic: runtime error: invalid memory address or nil pointer dereference
[signal 0xb code=0x1 addr=0x0 pc=0x401310]

goroutine 1 [running]:
panic(0x7f4920, 0xc82000a0b0)
    /usr/local/go/src/runtime/panic.go:464 +0x3e6
main.startDockerEventListener()
    /go/src/containerproxymapper/containerproxymapper.go:33 +0x1d0
main.main()
    /go/src/containerproxymapper/containerproxymapper.go:21 +0x108
```

##### Description

Admiral agent uses unix socket file for communication with docker daemon. The path to it should be **/var/run/docker.sock**

##### Solution

Add (or edit) docker starting arguments to contain following option

```
-H unix:///var/run/docker.sock'
```

##### Resources

- [Configuring and running Docker](https://docs.docker.com/engine/admin/)