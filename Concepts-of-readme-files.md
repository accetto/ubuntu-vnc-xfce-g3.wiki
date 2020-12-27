# Concepts of README files

Updated: 2020-12-27

- [Concepts of README files](#concepts-of-readme-files)
  - [Introduction](#introduction)
    - [Concept of separated README files](#concept-of-separated-readme-files)
    - [Concept of dynamic README files](#concept-of-dynamic-readme-files)
    - [Concept of templated README files](#concept-of-templated-readme-files)
    - [Concept of README file composition](#concept-of-readme-file-composition)

## Introduction

Publishing of README files is probably the most problematic part of building images for Docker Hub.

Some of the disadvantages are:

- Automatic re-publishing of README files is possible only as part of re-building the images
- The auto-builder is looking only for files that follow some pretty rigid naming rules
- There is by default one common README file for GitHub and Docker Hub
- The length of README file on Docker Hub (actually the length of the `long repository description`) is limited to 25000 bytes

This pages describes the concepts that should mitigate the disadvantages.

It can help to read about the [Concepts of Dockerfiles][this-wiki-concepts-of-dockerfiles] and [Concepts of building][this-wiki-concepts-of-building] first.

### Concept of separated README files

By separating the README file intended for Docker Hub from the file intended for GitHub it is possible to solve the problem of the length limit and also mitigate some other problems described above.

For each Docker image there are two README files:

- `README-dockerhub.md` is intended for Docker Hub
- `README.md` is intended for GitHub

Only the final length (see also below) of the `README-dockerhub.md` is limited to 25000 bytes.

The README file for Docker Hub is published automatically after the related image is pushed into its deployment repository on Docker Hub. However, it can published also independently any time later.

The README file for GitHub is published during usual GitHub commits.

### Concept of dynamic README files

This concept is about updating the README file just before publishing it on Docker Hub. This allows including up-to-date dynamic data, for example [version stickers][this-wiki-concepts-of-dockerfiles].

On the other hand, the README file for GitHub is intended to be static. Its updates are expected to be published manually.

### Concept of templated README files

This concept is about including a variables into a README file template and replacing them by the up-to-date data just before publishing.

### Concept of README file composition

This concept is about composing a README file from several separated parts. Some of them could be also templated.

In the current implementation there is a composition of the main `README-dockerhub.md` file and the `readme-append.template` appendix file. The latter one contains the hyperlinks of version sticker badges that contain some replacement variables.

***

[this-wiki-concepts-of-dockerfiles]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/Concepts-of-dockerfiles
[this-wiki-concepts-of-building]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/Concepts-of-building
