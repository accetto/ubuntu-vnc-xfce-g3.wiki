# Project goals and requirements

Updated: 2020-12-29

- [Project goals and requirements](#project-goals-and-requirements)
  - [Project goals](#project-goals)
  - [Project requirements](#project-requirements)
    - [Efficient re-building and re-publishing](#efficient-re-building-and-re-publishing)
    - [Up-to-date metadata](#up-to-date-metadata)
    - [Fewer Dockerfiles and dependencies](#fewer-dockerfiles-and-dependencies)
    - [Separated and more flexible readme files](#separated-and-more-flexible-readme-files)
    - [Separated building and readme publishing](#separated-building-and-readme-publishing)
  - [Building pipeline requirements](#building-pipeline-requirements)
    - [Common building pipeline](#common-building-pipeline)
    - [Supporting automated building](#supporting-automated-building)
    - [Supporting private resources](#supporting-private-resources)
    - [Building on Linux and Windows](#building-on-linux-and-windows)

## Project goals

The main project goal is to create a small automated engine for building sets of configurable Docker images and for publishing them on Docker Hub.

## Project requirements

### Efficient re-building and re-publishing

Images should be re-built and re-published only if something essential has changed.

It should be possible to enforce image re-building and re-publishing.

New releases of explicitly installed products should be auto-detected.

### Up-to-date metadata

Embedded image metadata (labels) should be up-to-date.

Up-to-date metadata should be also available independently from images.

### Fewer Dockerfiles and dependencies

Image sets should be built from fewer, but more flexible Dockerfiles.

Images should be less dependent on each other.

### Separated and more flexible readme files

Readme files for GitHub and Docker Hub should be separated.

Readme files for GitHub should be more static and always up-to-date. They should not require any processing before displaying them.

Readme files for Docker Hub could be dynamic and they could require processing before publishing.

Readme file templates should be supported.

Readme file composition should be supported.

### Separated building and readme publishing

Publishing of readme files should be separated from image building.

It should be possible to update readme files with up-to-date metadata before publishing them on Docker Hub.

It should be possible to re-publish readme files without re-building the images.

Automatic readme publishing, which is part of image building on Docker Hub, should still be supported.

Readme file should not be automatically re-published if the image has not been also re-published.

It should be possible to enforce the readme file re-publishing during auto-building on Docker Hub, even if the image will not be actually re-published.

## Building pipeline requirements

### Common building pipeline

The same building code should be used for building images locally and on Docker Hub.

By building locally it should be possible to execute the complete building pipeline or only part of it.

It should be possible to test and debug the complete building pipeline locally.

### Supporting automated building

Building pipeline should support automated building (CI).

Automated building should minimize dependencies on external resources.

Automated building should not depend on paid resources.

### Supporting private resources

Using private GitHub and Docker Hub repositories should be supported.

### Building on Linux and Windows

Development, debugging and building on Linux and Windows should be supported.

Only Linux containers should be supported.
