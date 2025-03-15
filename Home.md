# Headless Ubuntu/Xfce containers with VNC/noVNC (Generation 3v2)

## accetto/ubuntu-vnc-xfce-g3

[Docker Hub][this-docker] - [Git Hub][this-github] - [Changelog][this-changelog] - [Readme][this-readme]

***

Version: G3v7

Updated: 2025-03-15

***

### Table of Contents

- [Project goals][this-wiki-project-goals]
- [Project versions][this-wiki-project-versions]
- [How to fork this repository][this-wiki-how-to-fork]
- Concepts
  - [Concepts of Dockerfiles][this-wiki-concepts-of-dockerfiles]
  - [Concepts of building][this-wiki-concepts-of-building]
  - [Concepts of README files][this-wiki-concepts-of-readme-files]
  - [Concepts of `g3-cache`][this-wiki-concepts-of-g3-cache]
- How it works
  - [Building stages][this-wiki-building-stages]
  - [How building works][this-wiki-how-building-works]
  - [How CI works][this-wiki-how-ci-works]
  - [How `g3-cache` works][this-wiki-how-g3-cache-works]
- How to build images
  - [Check if image refresh is needed][this-wiki-scenario-check-refresh-need]
  - [Build new image releases][this-wiki-scenario-build-new-releases]
- Utilities
  - [Script `util-readme.sh`][this-wiki-utility-util-readme]

This Wiki contains the supplementary documentation for the **GitHub** repository [accetto/ubuntu-vnc-xfce-g3][this-github] and the following sibling projects:

- [accetto/headless-drawing-g3][accetto-github-headless-drawing-g3]
- [accetto/debian-vnc-xfce-g3][accetto-github-debian-vnc-xfce-g3]
- [accetto/headless-coding-g3][accetto-github-headless-coding-g3]

The repository contains resources for building Docker images based on [Ubuntu 20.04 LTS][docker-ubuntu] with [Xfce][xfce] desktop environment and [VNC][tigervnc]/[noVNC][novnc] servers for headless use.

It is the **third generation** (G3) of my headless desktop images. The general description of the changes and features comparing to the previous generations is in the main [README][this-readme]. On the other hand, the information provided here is more technical and it's intended for developers and image builders.

It's the **seventh version** (G3v7) of the project that is described here.

The version `G3v2` of the building pipeline brought a significantly higher performance by building sets of images or by repeated builds.

It has been achieved by utilizing the local `g3-cache`, which is described separately.

The `G3v7` pipeline builds the images even faster, because a temporary helper image is used as an external cache.

See the page [Concepts of building][this-wiki-concepts-of-building] for more information.

If you still need the description of the first version of the project, you have to clone the branch `archived-generation-g3v1` of this Wiki:

```shell
git clone --branch archived-generation-g3v1 https://github.com/accetto/ubuntu-vnc-xfce-g3.wiki.git
```

If you are looking for more information about the main concepts of **features** or **version stickers**, then check the page [Concepts of Dockerfiles][this-wiki-concepts-of-dockerfiles].

***

[this-wiki-project-goals]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/Project-goals
[this-wiki-project-versions]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/Project-versions
[this-wiki-concepts-of-dockerfiles]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/Concepts-of-dockerfiles
[this-wiki-concepts-of-building]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/Concepts-of-building
[this-wiki-concepts-of-readme-files]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/Concepts-of-readme-files
[this-wiki-concepts-of-g3-cache]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/Concepts-of-g3-cache
[this-wiki-building-stages]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/Building-stages
[this-wiki-how-building-works]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/How-building-works
[this-wiki-how-ci-works]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/How-CI-works
[this-wiki-how-g3-cache-works]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/How-g3-cache-works
[this-wiki-how-to-fork]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/How-to-fork
[this-wiki-utility-util-readme]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/Utility-util-readme
[this-wiki-scenario-check-refresh-need]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/Scenario-check-refresh-need
[this-wiki-scenario-build-new-releases]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/Scenario-build-new-releases

[this-docker]: https://hub.docker.com/u/accetto/
[this-github]: https://github.com/accetto/ubuntu-vnc-xfce-g3
[this-changelog]: https://github.com/accetto/ubuntu-vnc-xfce-g3/blob/master/CHANGELOG.md
[this-readme]: https://github.com/accetto/ubuntu-vnc-xfce-g3/blob/master/README.md

[accetto-github-headless-drawing-g3]: https://github.com/accetto/headless-drawing-g3
[accetto-github-debian-vnc-xfce-g3]: https://github.com/accetto/debian-vnc-xfce-g3
[accetto-github-headless-coding-g3]: https://github.com/accetto/headless-coding-g3

[docker-ubuntu]: https://hub.docker.com/_/ubuntu/

[novnc]: https://github.com/kanaka/noVNC
[tigervnc]: http://tigervnc.org
[xfce]: http://www.xfce.org
