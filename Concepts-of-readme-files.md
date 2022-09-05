# Concepts of README files

Updated: 2022-09-05

- [Concepts of README files](#concepts-of-readme-files)
  - [Introduction](#introduction)
    - [Concept of separated README files](#concept-of-separated-readme-files)
    - [Concept of dynamic README files](#concept-of-dynamic-readme-files)
    - [Concept of templated README files](#concept-of-templated-readme-files)
    - [Concept of README file composition](#concept-of-readme-file-composition)

## Introduction

Publishing of README files is probably the most problematic part of building images for the **Docker Hub**.

Some of the **Docker Hub** disadvantages are:

- Automatic re-publishing of README files is possible only as part of re-building the images
- The auto-builder is looking only for the files that follow some pretty rigid naming rules
- There is by default only one common README file for the **GitHub** and the **Docker Hub**
- The length of the README file on the **Docker Hub** (actually the length of the `long repository description`) is limited to 25000 bytes

This pages describes the concepts that should mitigate the **Docker Hub** disadvantages.

It can help to read about the [Concepts of Dockerfiles][this-wiki-concepts-of-dockerfiles] and [Concepts of building][this-wiki-concepts-of-building] first.

### Concept of separated README files

By separating the README file intended for the **Docker Hub** from the file intended for the **GitHub** it's possible to solve the problem of the length limit and also to mitigate some other problems described above.

For each Docker image there will be two README files:

- `README-dockerhub.md` is intended for the **Docker Hub**
- `README.md` is intended for the **GitHub**

Only the final length (see also below) of the `README-dockerhub.md` is limited to 25000 bytes.

The README file for the **Docker Hub** is published automatically after the related image is pushed into its deployment repository on the **Docker Hub**. However, it can published also independently any time later.

The README file for the **GitHub** is published during the usual **GitHub** commits.

### Concept of dynamic README files

This concept is about updating the README file just before publishing it to the **Docker Hub**. This allows including some up-to-date dynamic data, for example the [version stickers][this-wiki-concepts-of-dockerfiles].

On the other hand, the README file for the **GitHub** is intended to be more static. Its updates are expected to be published manually.

### Concept of templated README files

This concept is about including variables into the README file templates and replacing them by the up-to-date data just before publishing.

### Concept of README file composition

This concept is about composing README files from several separated parts. Some of them can be also templated.

In the current implementation there is a composition of the main `README-dockerhub.md` file and the `readme-append.template` appendix file. The latter one contains the hyperlinks of the version sticker badges that contain some replacement variables.

***

[this-wiki-concepts-of-dockerfiles]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/Concepts-of-dockerfiles
[this-wiki-concepts-of-building]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/Concepts-of-building
