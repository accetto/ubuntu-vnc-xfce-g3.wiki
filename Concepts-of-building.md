# Concepts of building

Updated: 2022-09-05

- [Concepts of building](#concepts-of-building)
  - [Introduction](#introduction)
  - [Concepts of building process](#concepts-of-building-process)
    - [Concept of building a single image](#concept-of-building-a-single-image)
      - [Building helper image](#building-helper-image)
      - [Building final image](#building-final-image)
    - [Concept of building sets of images](#concept-of-building-sets-of-images)
  - [Concept of separated image repositories](#concept-of-separated-image-repositories)
    - [Concept of a builder repository](#concept-of-a-builder-repository)
    - [Concept of deployment repositories](#concept-of-deployment-repositories)
  - [Concept of metadata stores](#concept-of-metadata-stores)
  - [Other building concepts](#other-building-concepts)
    - [Concept of building branches](#concept-of-building-branches)
    - [Concept of building blends](#concept-of-building-blends)

## Introduction

This page describes the concepts that should help to understand the specifics of the used building process.

The page does not describe the common and well-known concepts of building Docker images.

The concepts described here are specific to this project and they should help by achieving the [project goals][this-wiki-project-goals].

The page should also help to understand how the actual implementation works.

It can help to read about the [Concepts of Dockerfiles][this-wiki-concepts-of-dockerfiles] first.

## Concepts of building process

There are actually two different building process concepts. The first one is about **building a single image** and the other one is about **building and publishing sets of images** into the **Docker Hub** repositories.

### Concept of building a single image

Building a single image is generally a two step process.

#### Building helper image

In the first step a **helper image** is built. It is used only for getting the current values of the **version stickers**. The concept of the **version stickers** is described on the page [Concepts of Dockerfiles][this-wiki-concepts-of-dockerfiles].

The current value of the **verbose version sticker** is then compared to the **verbose version sticker** of the previously published image. If there is no change, then there is no need to refresh the image and the other parts of the building pipeline can be skipped.

For this concept to work, there is a need of persisting the **verbose version sticker** values somewhere outside the image. The current implementation of the pipeline uses the **GitHub Gists**.

Strictly speaking, the building of the helper image is necessary only if the final image needs to include the updated value of the **short version sticker** in its metadata (labels). Otherwise the first building step can be skipped completely.

On the other hand, only this step is required for checking if the image refresh is needed.

#### Building final image

If the value of the **verbose version sticker** has changed since the last release, then the **final image** is built in the second step.

This time also its labels `created` and `version-sticker` are set to the updated values from the helper image.

### Concept of building sets of images

Building and publishing sets of images involves two **Docker Hub** repositories that play two different roles described below.

The reasons for this decision include the following:

- Having more freedom for experimenting by developing new images
- Possibility to use repositories of different visibility (private or public)
- **Docker Hub** does not support renaming of repositories
- Dockerfiles and README files published automatically on **Docker Hub** are not always the correct ones
- Automatic publishing of README files on **Docker Hub** is not flexible

In practice, both repository roles could be played by a single **Docker Hub** repository. This would require a few adjustments in the implementation, but it is possible. However, the naming of the images and their tags will be a bigger challenge.

## Concept of separated image repositories

### Concept of a builder repository

There is a repository, which is used only for building the images. It is referenced as a **builder repository**. This repository is bound to the **GitHub** repository, which contains the necessary resources.

The **builder repository** is not intended for public use and it can be kept private. The related **GitHub** repository can also be kept private.

The Dockerfile and the README files in the builder repository, that will be automatically published by the auto-builder on **Docker Hub**, are irrelevant and not used.

*Strictly speaking, you could go also without the builder repository, if you would prefer to build the images only locally and push them into the deployment repositories from the local stage. However, this is not the primary scenario of this project and it will not be described here.*

*There are also some other real world challenges. For example, there is a limit of max. 25 autobuild rules on Docker Hub (free plan), even if it is not documented. However, you can easily circumvent this by using multiple builder repositories as it is described on the page [Building stages][this-wiki-building-stages].*

### Concept of deployment repositories

The final images are pushed into one or more **deployment repositories** on **Docker Hub**.

The names of these repositories and the names of the image tags are independent from the ones in the **builder repository**.

The **deployment repositories** are generally not bound to the **GitHub** repository used by the **builder repository**.

The final README files are explicitly published to the **deployment repositories** after the pushing of the images.

They are no Dockerfiles in the **deployment repositories**. The links to the Dockerfiles should be contained in the README files.

## Concept of metadata stores

Achieving some of the [project goals][this-wiki-project-goals] and supporting the [concept of single image building](#concept-of-building-a-single-image) requires independent stores for persisting the required metadata.

There should be two independent metadata stores - one for the **builder repository** and one for the **deployment repositories**. There are conceptually the same and generally contain the same kinds of metadata. However, there could be also be additional metadata in both of them.

Both metadata stores could be private or public.

Any persistent store could be used, but the current implementation uses the **GitHub Gists**.

Currently there the following kinds of metadata stored in the **GitHub Gists**:

- JSON endpoint for the `created` badge, which displays the time and date when the final image has been built
- JSON endpoint for the `version-sticker` badge, which displays the **short version sticker** value
- content of the **verbose version sticker**, which is used by the building pipeline and which is also linked with the `version-sticker` badge in the README file

It should be understood, that the **GitHub Gist** belonging to the **deployment repositories** merely stores the metadata (e.g. badge endpoints) of the published images. It is maintained by the [building pipeline][this-wiki-how-building-works], but it does not participate in the decision making if an image needs to be refreshed. Only the `verbose version sticker` values from the **GitHub Gist** belonging to the **builder repository** are taken into consideration.

## Other building concepts

The following concepts allow better separation of concerns by implementing the building pipeline.

### Concept of building branches

The `building branch` is roughly the same concept as the `source branch` of the auto-builder on the **Docker Hub**.

However, the `source branch` on the **Docker Hub** means always **the used git branch** on the **GitHub**.

By building locally there is no need for such tight binding.
The `building branch` is just a concept of a **set of building scenarios**.

### Concept of building blends

This concept is related to the [concept of features][this-wiki-concepts-of-dockerfiles], because it means a **mix of features** of the particular image build.

***

[this-wiki-project-goals]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/Project-goals
[this-wiki-building-stages]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/Building-stages
[this-wiki-concepts-of-dockerfiles]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/Concepts-of-dockerfiles
[this-wiki-how-building-works]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/How-building-works
