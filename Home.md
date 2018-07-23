# Getting Started

Admiral™ container image is available on Docker Hub.

To get the latest stable release run:
```
docker run -d -p 8282:8282 --name admiral vmware/admiral
```

To get the latest development release with all beta features run:
```
docker run -d -p 8282:8282 --name admiral vmware/admiral:dev
```

To access the UI point your browser to:
```
http://<docker_host_ip>:8282
```

Note that authentication is disabled by default. To enable it, please refer to the [Configuration Guide](https://github.com/vmware/admiral/wiki/Configuration-guide).

# Overview

Admiral is Highly scalable and very lightweight Container Management platform deploying and managing container based applications. Admiral is built based on [Xenon](https://vmware.github.io/xenon/) framework and represents a set of services and management UI that can compose, provision and manage the lifecycle of the containers.

Admiral management layer uses adapters to reach container hosts ([Docker Host](https://docs.docker.com/engine/understanding-docker/) or [VIC](https://vmware.github.io/vic/)) remote APIs. Beside remote API calls, Admiral installs a container agent on every managed host in order to gather more statistics from the host and provide SSH access to a particular provisioned container.

The main deployment components are:
- Java based service hosts in a cluster. The service is written in Java and based on [Xenon framework](https://vmware.github.io/xenon/).
- [Go Lang](https://golang.org) based agent with the use of [Shell-in-a-box](https://github.com/shellinabox/shellinabox) tool. The Agents are the components installed on each Docker Host managed by the Admiral, that provide the required functionality to manage containers (through Docker API) within that host. An Agent is a small program written in Go and deployed inside the Docker Host itself as yet another container.
- Management UI - Javascript based UI using [Vue.js](http://vuejs.org), [Reflux](https://github.com/spoike/refluxjs), [Bootstrap](http://getbootstrap.com/) and [more...](https://github.com/vmware/admiral/wiki/UI-Application)

### Next
* [Development Guide](https://github.com/vmware/admiral/wiki/Developer-guide)
* [Configuration Guide](https://github.com/vmware/admiral/wiki/Configuration-guide)
* [User Guide](https://github.com/vmware/admiral/wiki/User-guide)
* [CLI Guide](https://github.com/vmware/admiral/wiki/CLI-guide)

### Links
* [Getting started with Admiral Container Service](http://www.vmtocloud.com/getting-started-with-vmware-admiral-container-service-on-photon-os/)
* [Container As A Service with Admiral](http://www.vmcloud.fr/2016/09/container-as-a-service-with-vmware-admiral.html)
* [Photon Admiral How-to with docker-cloud-media-scripts Bonus](https://www.reddit.com/r/PlexACD/comments/6vgzpw/photon_admiral_howto_with_dockercloudmediascripts/)
