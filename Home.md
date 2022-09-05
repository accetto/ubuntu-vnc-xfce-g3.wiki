# Headless Ubuntu/Xfce containers with VNC/noVNC (Generation 3)

Updated: 2022-09-05

## accetto/ubuntu-vnc-xfce-g3

[Docker Hub][this-docker] - [Git Hub][this-github] - [Changelog][this-changelog] - [Readme][this-readme]

***

This Wiki contains the supplementary documentation for the GitHub repository [accetto/ubuntu-vnc-xfce-g3][this-github].

The repository contains resources for building Docker images based on [Ubuntu 20.04 LTS][docker-ubuntu] with [Xfce][xfce] desktop environment and [VNC][tigervnc]/[noVNC][novnc] servers for headless use.

This is the **third generation** (G3) of my headless desktop images. The general description of the changes and features comparing to the previous generations is in the main [README][this-readme]. On the other hand, the information provided here is more technical and it's intended for developers and image builders.

If you are looking for more information about the main concepts of **features** or **version stickers**, then check the page [Concepts of Dockerfiles][this-wiki-concepts-of-dockerfiles].

***

### Table of Contents

- [Project goals][this-wiki-project-goals]
- Concepts
  - [Concepts of Dockerfiles][this-wiki-concepts-of-dockerfiles]
  - [Concepts of building][this-wiki-concepts-of-building]
  - [Concepts of README files][this-wiki-concepts-of-readme-files]
- [Building stages][this-wiki-building-stages]
- [How building works][this-wiki-how-building-works]
- [How CI works][this-wiki-how-ci-works]
- [How to fork this repository][this-wiki-how-to-fork]
- [How to build images][this-wiki-how-to-build-images]
  - [Check if image refresh is needed][this-wiki-scenario-check-refresh-need]
  - [Build new image releases][this-wiki-scenario-build-new-releases]
- Utilities
  - [Utility `util-readme.sh`][this-wiki-utility-util-readme]

***

[this-wiki-home]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki
[this-wiki-project-goals]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/Project-goals
[this-wiki-concepts-of-dockerfiles]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/Concepts-of-dockerfiles
[this-wiki-concepts-of-building]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/Concepts-of-building
[this-wiki-concepts-of-readme-files]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/Concepts-of-readme-files
[this-wiki-building-stages]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/Building-stages
[this-wiki-how-building-works]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/How-building-works
[this-wiki-how-ci-works]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/How-CI-works
[this-wiki-how-to-fork]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/How-to-fork
[this-wiki-utility-util-readme]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/Utility-util-readme
[this-wiki-how-to-build-images]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/How-to-build-images
[this-wiki-scenario-check-refresh-need]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/Scenario-check-refresh-need
[this-wiki-scenario-build-new-releases]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/Scenario-build-new-releases

[this-docker]: https://hub.docker.com/u/accetto/
[this-github]: https://github.com/accetto/ubuntu-vnc-xfce-g3
[this-changelog]: https://github.com/accetto/ubuntu-vnc-xfce-g3/blob/master/CHANGELOG.md
[this-readme]: https://github.com/accetto/ubuntu-vnc-xfce-g3/blob/master/README.md

[docker-ubuntu]: https://hub.docker.com/_/ubuntu/

[novnc]: https://github.com/kanaka/noVNC
[tigervnc]: http://tigervnc.org
[xfce]: http://www.xfce.org
