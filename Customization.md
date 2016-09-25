# Intro

This page covers different options for customizing Admiral

## Container icons

Change the default container and container image icons

### How it works?

For every image search, template definition, container instance or application, Admiral will look up for a resource in `container-images` folder of the defined user resources path based on the image's "namespace/reponame", so for example if you provision a container based on the `vmware/photon:1.0` image, it will lookup for a file `{user-resources-path}/container-icons/vmware/photon.png` and display it if such exists, otherwise it will default to an auto-generated identicon.

### How to use?

Using it, is as simple as creating a local folder named `container-images` and adding icons to it, following the pattern described above, where for the namespace of the image you create a folder and inside that folder a .png file named as the name of the container repository.
For example if we want to provide icons for the official `alpine` and `vmware/photon-controller` images from <https://hub.docker.com/> we would create the following files
* container-images/library/alpine.png (notice that we use **library** as namespace, this is the namespace of the official repositories)
* container-images/vmware/photon-controller.png

Once this is done, based on your setup there are 2 options:
1. If running the Admiral Java process, copy `container-images` folder to your Admiral user resource folder (configured with the `container.user.resources.path` property, defaults to `/etc/xenon/user-resources/`).
2. If running as container, run the Admiral container with:

    `docker run -d -P -v {full-path-to-container-icons-folder}/:/etc/xenon/user-resources/container-icons/ vmware/admiral`

Next time you open Admiral you will see the new icons in all places that are referenced by a container image name.

**Note** If your browser has already cached the auto-generated identicons icons, make sure to clean up the cache in order to see the new icons.
