# Headless Ubuntu/Xfce containers with VNC/noVNC (Generation 3)

[ **DRAFT** ]

Updated: 2020-12-22

## accetto/ubuntu-vnc-xfce-g3

[Docker Hub][this-docker] - [Git Hub][this-github] - [Changelog][this-changelog] - [Readme][this-readme]

***

This Wiki contains supplementary documentation for the GitHub repository [accetto/ubuntu-vnc-xfce-g3][this-github]. The repository contains resources for building Docker images based on [Ubuntu 20.04 LTS][docker-ubuntu] with [Xfce][xfce] desktop environment and [VNC][tigervnc]/[noVNC][novnc] servers for headless use.

It is the **third generation** (G3) of my headless images. The general description of the main changes and features can be found in the project's [README][this-readme]. The more technical information for developers and image builders will be available in this Wiki.

***

### Table of Contents

- [Project goals](Project-goals.md)
- Concepts
  - [Concepts of Dockerfiles](Concepts-of-dockerfiles.md)
  - [Concepts of building](Concepts-of-building.md)
  - [Concepts of README files](Concepts-of-readme-files.md)
- [Building stages](Building-stages.md)
- [How building works](How-building-works.md)
- [How CI works](How-ci-works.md)
- [How to build images](How-to-build-images.md)
- [How to fork this repository](How-to-fork.md)

***

Please note that this Wiki ist still under construction.

New content is coming soon!

***

[this-docker]: https://hub.docker.com/u/accetto/
[this-github]: https://github.com/accetto/ubuntu-vnc-xfce-g3
[this-changelog]: https://github.com/accetto/ubuntu-vnc-xfce-g3/blob/master/CHANGELOG.md
[this-readme]: https://github.com/accetto/ubuntu-vnc-xfce-g3/blob/master/README.md

[docker-ubuntu]: https://hub.docker.com/_/ubuntu/

[novnc]: https://github.com/kanaka/noVNC
[tigervnc]: http://tigervnc.org
[xfce]: http://www.xfce.org
