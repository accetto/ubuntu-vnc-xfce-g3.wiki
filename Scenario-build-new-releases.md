# Build new image releases

Updated: 2022-09-10

- [Build new image releases](#build-new-image-releases)
  - [Introduction](#introduction)
  - [Quick and simple](#quick-and-simple)
  - [Current version-sticker labels](#current-version-sticker-labels)

## Introduction

This is a **local stage** scenario. It's assumed that you have already prepared the local stage as it is described on the page [How to build images][this-wiki-how-to-build-images].

Our goal is to build a new release of an existing image.

This scenario could be performed after the scenario [Check if image refresh is needed][this-wiki-scenario-check-refresh-need], but it depends on it only in some cases.

Typically it is necessary to execute the hook script `pre_build` first only in the following cases:

- If you first want to check, if the image needs to be refreshed.

- If you want, that the new image has the current `version-sticker` label value.

- If you want to simulate the complete [building pipeline][this-wiki-how-building-works].

Let's build a new release of the image with Firefox. It would be the image [accetto/ubuntu-vnc-xfce-g3-firefox][accetto-dockerhub-ubuntu-vnc-xfce-firefox-g3].

However, on our current local stage the image will be named `accetto/wiki-g3-examples:latest-firefox`.

Why this name? It is explained on the page [Check if image refresh is needed][this-wiki-scenario-check-refresh-need].

They are actually only two simple scenarios in this case, because building images using this [building pipeline][this-wiki-how-building-works] is really easy.

## Quick and simple

In this case we are interested only in quick building of a new image locally.

We do not care about the value of the `version-sticker` label. We are also not interested in the publishing the image or its README file on the **Docker Hub**.

Building the image in this case is really simple. We don't need to do any additional configuration and we also don't need to execute the `pre_build` hook script first.

We can execute the hook script `build` straight away. We will assume that the builder's cache has already been refreshed, so we will not use the additional argument `--no-cache`:

```shell
wiki-g3-examples> ./docker/hooks/build dev latest-firefox
```

That's all. We've got our new image `accetto/wiki-g3-examples-builder:latest-firefox`.

Why this name? It is explained on the page [Check if image refresh is needed][this-wiki-scenario-check-refresh-need].

The building itself should be really quick and its output log is not so interesting. Maybe only the first line, which shows the actual building time:

```shell
Current timestamp: 2020-12-31T13:05:03Z
```

Let's check, if this value is indeed stored in the label `created` of the image:

```shell
wiki-g3-examples> docker inspect accetto/wiki-g3-examples-builder:latest-firefox
```

Scroll down to the `Labels` part of the output:

```json
"Labels": {
    "any.accetto.version-sticker": "null",
    "org.label-schema.vcs-ref": "a38cc3f",
    "org.label-schema.vcs-url": "https://github.com/accetto/ubuntu-vnc-xfce-g3",
    "org.opencontainers.image.authors": "accetto",
    "org.opencontainers.image.created": "2020-12-31T13:05:03Z",
    "org.opencontainers.image.description": "Headless Ubuntu/Xfce containers with VNC/noVNC and Firefox Browser",
    "org.opencontainers.image.documentation": "https://github.com/accetto/ubuntu-vnc-xfce-g3",
    "org.opencontainers.image.source": "https://github.com/accetto/ubuntu-vnc-xfce-g3",
    "org.opencontainers.image.title": "accetto/ubuntu-vnc-xfce-g3",
    "org.opencontainers.image.url": "https://github.com/accetto/ubuntu-vnc-xfce-g3",
    "org.opencontainers.image.vendor": "https://github.com/accetto",
    "org.opencontainers.image.version": "latest-firefox"
}
```

You can see, that the correct building time is stored in the image metadata even by the *straight-away* building.

On the other hand, the value of the `version-sticker` label is currently `null`. Let's fix it in the next scenario.

## Current version-sticker labels

This scenario is almost identical to the previous one, with the difference that we want to persist the correct current `version-sticker` label value.

We can get it by executing the hoot script `pre_build` first. It will generate the necessary helper files as it is described on the page [Check if image refresh is needed][this-wiki-scenario-check-refresh-need].

Next we will execute the hook script `build` exactly as described above.

Let's skip the repetition and inspect the `Labels` of the new image:

```json
"Labels": {
    "any.accetto.version-sticker": "ubuntu20.04.1-firefox84.0",
    "org.label-schema.vcs-ref": "a38cc3f",
    "org.label-schema.vcs-url": "https://github.com/accetto/ubuntu-vnc-xfce-g3",
    "org.opencontainers.image.authors": "accetto",
    "org.opencontainers.image.created": "2020-12-31T13:36:18Z",
    "org.opencontainers.image.description": "Headless Ubuntu/Xfce containers with VNC/noVNC and Firefox Browser",
    "org.opencontainers.image.documentation": "https://github.com/accetto/ubuntu-vnc-xfce-g3",
    "org.opencontainers.image.source": "https://github.com/accetto/ubuntu-vnc-xfce-g3",
    "org.opencontainers.image.title": "accetto/ubuntu-vnc-xfce-g3",
    "org.opencontainers.image.url": "https://github.com/accetto/ubuntu-vnc-xfce-g3",
    "org.opencontainers.image.vendor": "https://github.com/accetto",
    "org.opencontainers.image.version": "latest-firefox"
}
```

We can see, that the `version-sticker` label really contains the value `ubuntu20.04.1-firefox84.0`, which is the correct current value at the time of writing this text.

***

[this-wiki-how-building-works]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/How-building-works
[this-wiki-how-to-build-images]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/How-to-build-images
[this-wiki-scenario-check-refresh-need]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/Scenario-check-refresh-need

[accetto-dockerhub-ubuntu-vnc-xfce-firefox-g3]: https://hub.docker.com/r/accetto/ubuntu-vnc-xfce-firefox-g3
