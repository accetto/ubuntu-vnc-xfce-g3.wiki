# Concepts of Dockerfiles

Updated: 2020-12-27

- [Concepts of Dockerfiles](#concepts-of-dockerfiles)
  - [Introduction](#introduction)
  - [Concept of features](#concept-of-features)
  - [Concept of version stickers](#concept-of-version-stickers)
  - [Concept of building graph](#concept-of-building-graph)

## Introduction

This page describes the concepts, that should help by understanding the specifics of the used Dockerfiles.

This page does not describe the common and well-known concepts of [Dockerfiles][docker-doc-dockerfiles], as for example [build arguments][docker-doc-build-arguments] or [multi-stage builds][docker-doc-multistage-builds].

The concepts described here are specific to this project and they help by achieving the [project goals][this-wiki-project-goals].

This page should also help by understanding how the actual implementation works.

## Concept of features

One of the consequences of having fewer Dockerfiles and dependencies between them is the increased complexity of Dockerfile. On the other hand, more complex Dockerfile could be also more flexible.

**Features** are any properties of Docker images, that have some particular significance for the developer or the user of the images. For example, *slim build* or *novnc included* could be features.

In the source code are the **features** expressed as variables.

**Feature variables** could be translated to **build arguments**.

**Feature variables** set in Dockerfiles are persisted in the images as environment variables.

## Concept of version stickers

The **version sticker** is a description of the **feature set** of a particular image build. It is somehow looser concept as the usual *version* used in programming. However, it is tight enough to be conceptually a *fingerprint* of a particular image.

There are two forms of version stickers.

**Verbose version sticker** is essentially a list of **feature variables** and **versions of essential software** contained in the image. What is *essential* can be freely defined by the developer of the image.

The intended usage of the verbose version stickers is for comparison of two image builds. If the verbose version stickers match, then the images are considered to be the same in the meaning, that no re-build is required.

**Short version sticker** is a compact string describing the **versions of important software** included in the image. What is *important* can be freely defined by the developer of the image.

The intended usage of the short verbose sticker is for the image metadata (labels) and for the badges, that are usually included in readme files.

## Concept of building graph

This concept has not been invented in this project, but it is utilized by it.

The [BuildKit][docker-doc-buildkit] follows this well-known concept and it analyses the Dockerfile before building the image. It finds out, which stages in the Dockefile are actually required for the current build.

In other words, not all Dockerfile stages must be necessarily used during the building. This allows to have several possible *building graphs* in one Dockerfile. The path, which the [BuildKit][docker-doc-buildkit] will actually take, is configurable by using variables in `FROM` statements.

In reality, the limits of practicability are reached pretty soon, but some flexibility can still be achieved.

***

[this-wiki-project-goals]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/Project-goals

[docker-doc-build-arguments]: https://docs.docker.com/engine/reference/builder/#arg
[docker-doc-dockerfiles]: https://docs.docker.com/engine/reference/builder/
[docker-doc-multistage-builds]: https://docs.docker.com/develop/develop-images/multistage-build/
[docker-doc-buildkit]: https://docs.docker.com/develop/develop-images/build_enhancements/
