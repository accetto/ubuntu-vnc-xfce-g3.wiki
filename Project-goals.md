# Project goals and requirements

Updated: 2022-09-05

- [Project goals and requirements](#project-goals-and-requirements)
  - [Project goals](#project-goals)
  - [Project requirements](#project-requirements)
    - [Efficient re-building and re-publishing](#efficient-re-building-and-re-publishing)
    - [Up-to-date metadata](#up-to-date-metadata)
    - [Fewer Dockerfiles and dependencies](#fewer-dockerfiles-and-dependencies)
    - [Separated and more flexible readme files](#separated-and-more-flexible-readme-files)
    - [Separated building od images and publishing of readme files](#separated-building-od-images-and-publishing-of-readme-files)
  - [Building pipeline requirements](#building-pipeline-requirements)
    - [Common building pipeline](#common-building-pipeline)
    - [Supporting automated building](#supporting-automated-building)
    - [Supporting private resources](#supporting-private-resources)
    - [Building on Linux and Windows](#building-on-linux-and-windows)

## Project goals

The main project goal is to create a small automated engine for
- building sets of configurable Docker images
- publishing them to Docker Hub

## Project requirements

### Efficient re-building and re-publishing

- Images should be re-built and re-published only if something essential has changed.

- It should be possible to enforce or disable the re-building and re-publishing.

- New releases of the essential parts of the images should be auto-detected.

### Up-to-date metadata

- Embedded image metadata (labels) should be up-to-date.

- Up-to-date metadata should be also available outside the images.

### Fewer Dockerfiles and dependencies

- Sets of images should be built from fewer, but more flexible Dockerfiles.

- Dockerfiles and the images should be less dependent on each other.

### Separated and more flexible readme files

- Readme files for the **GitHub** and **Docker Hub** repositories should be separated.

- Readme files for the **GitHub** repository should be more static and always up-to-date. They should not require any processing before displaying them.

- Readme files for the **Docker Hub**  repository can be more dynamic and they can require some processing before publishing.

- Readme file templates should be supported.

- Readme file composition should be supported.

### Separated building od images and publishing of readme files

- Publishing of readme files should be separated from the building of images.

- It should be possible to update the readme files with the up-to-date metadata before publishing them to the **Docker Hub**.

- It should be possible to re-publish the readme files without re-building the images.

- The automatic readme publishing, which is a part of the image building on the **Docker Hub**, should still be supported.

- Readme files should not be automatically re-published if the images have not been also re-published.

- It should be possible to enforce the re-publishing of the readme file during the auto-building on the **Docker Hub**, even if the built image will not be eventually re-published.

## Building pipeline requirements

### Common building pipeline

- The same building code should be used for building images locally and on the **Docker Hub**.

- By building locally, it should be possible to execute the complete building pipeline or only a part of it.

- It should be possible to test and to debug the complete building pipeline locally.

### Supporting automated building

- Building pipeline should support automated building (CI).

- Automated building should minimize dependencies on external resources.

- Automated building should not depend on paid resources.

### Supporting private resources

- Using private **GitHub** and **Docker Hub** repositories should be supported.

### Building on Linux and Windows

- Development, debugging and building on Linux and Windows should be supported.

- Only Linux containers should be supported.
