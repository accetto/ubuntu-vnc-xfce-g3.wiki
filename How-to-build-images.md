# How to build images

Updated: 2022-09-10

## TL;DR

The fastest way to build the images locally:

```shell
### PWD = project root
./docker/hooks/build dev latest
./docker/hooks/build dev latest-chromium
./docker/hooks/build dev latest-firefox
```

For more see the detailed description below.

## Table of contents

- [How to build images](#how-to-build-images)
  - [TL;DR](#tldr)
  - [Table of contents](#table-of-contents)
  - [Introduction](#introduction)
  - [Preparing stages](#preparing-stages)
    - [Preparing local stage](#preparing-local-stage)
  - [Local stage scenarios](#local-stage-scenarios)

## Introduction

This page describes some typical scenarios for building the images.

Before reading this page it can be helpful to read the pages [Concepts of building][this-wiki-concepts-of-building], [Building stages][this-wiki-building-stages], [How building works][this-wiki-how-building-works], [How CI works][this-wiki-how-ci-works] and [How to fork this repository][this-wiki-how-to-fork] first.

You can build the images on Linux or Windows computers. On Windows I would recommend to use the second edition of the *Windows System for Linux* (WSL2), but it is not a requirement. I was not able to test it on Mac, but I suppose it should work too.

I would recommend using the [Visual Studio Code][visual-studio-code], but it is not a requirement.

You don't need anything special, only the usual Linux utilities like, for example, `git` or `curl`.

## Preparing stages

What do you need to prepare or configure depends on the task, you have to do. You can start small and make changes as you need them.

The complete environment configuration is described on the page [How to fork this repository][this-wiki-how-to-fork].

However, the typical scenarios described here require only very few adjustments after the repository has been cloned from the **GitHub**.

If you are only interested  in **building locally**, then you even don't need any **Docker Hub** repositories or **GitHub Gists** that are described on the page [How to fork this repository][this-wiki-how-to-fork].

You can just build the images and push them where you want to. You don't need to push them at all, of course.

### Preparing local stage

First, we have to clone the main **GitHub** repository [accetto/ubuntu-vnc-xfce-g3][this-github] to our computer:

```shell
git clone https://github.com/accetto/ubuntu-vnc-xfce-g3.git
```

Let's also rename the clone to something else, for example `wiki-g3-examples`. It is not really necessary, but it will allow us to distinguish between our local clone and the original repository on GitHub.

Then we open a new terminal window and we switch to the root directory of the repository clone:

```text
wiki-g3-examples> _
```

We will reference this directory as the `workspace` folder. All further examples will assume, that it is our current directory.

By the way, the terms `directory` and `folder` will be used here as synonyms.

Renaming the local repository clone has no consequences, until we would decide to use the **GitHub**'s CI workflows. In that case we would need to publish our clone to the **GitHub** and to change the following line in the `env.rc` file:

```bash
# original code
POST_PUSH_WORKFLOW_REPO=${POST_PUSH_WORKFLOW_REPO:-"ubuntu-vnc-xfce-g3"}

# new code
POST_PUSH_WORKFLOW_REPO=${POST_PUSH_WORKFLOW_REPO:-"wiki-g3-examples"}
```

What we really want to change, is the name of the **builder repository** in the `env.rc` file. Let's use, for example, `wiki-g3-examples-builder`:

```bash
# original code
DOCKER_REPO=${DOCKER_REPO:-${_owner}/dev-ubuntu-vnc-xfce-g3}

# new code
DOCKER_REPO=${DOCKER_REPO:-${_owner}/wiki-g3-examples-builder}

```

We actually don't need any builder repository on the **Docker Hub**, if we want to build only locally. However, the images built on the local stage get the names of the **builder repository**, so it's helpful to rename it.

*If you really want to build also on the **Docker Hub**, then you have to create and to configure the **builder repository** on the **Docker Hub** as it is described on the page [How to fork this repository][this-wiki-how-to-fork].*

I will not change the owner's account name in the `env.rc` file, but you should probably do that:

```bash
# old code
declare _owner="accetto"

# new code
declare _owner="<your-owner-comes-here"
```

*Changing the owner's name is not really necessary, if you want to build only locally. However, the
built images will appear as belonging to `accetto`.*

Some of the scenarios could require also some environment variables or secrets, so it's helpful to prepare a file containing the required values.

You can use the provided template `example-secrets.rc`. Let's assume, that you've renamed it to `secrets.rc` and stored it into the folder `./docker/hooks/`.

In the local stage examples I will use the [building branch][this-wiki-concepts-of-building] `dev` as the hook script argument. There is no particular reason for that, I'm simply used to it. You can use the [building branch][this-wiki-concepts-of-building] `master` as well, it will make no difference.

## Local stage scenarios

There are currently the following scenarios described:

- [Check if image refresh is needed][this-wiki-scenario-check-refresh-need]
- [Build new image releases][this-wiki-scenario-build-new-releases]

***

[this-wiki-concepts-of-building]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/Concepts-of-building
[this-wiki-concepts-of-readme-files]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/Concepts-of-readme-files
[this-wiki-building-stages]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/Building-stages
[this-wiki-how-building-works]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/How-building-works
[this-wiki-how-ci-works]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/How-CI-works
[this-wiki-how-to-fork]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/How-to-fork
[this-wiki-scenario-check-refresh-need]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/Scenario-check-refresh-need
[this-wiki-scenario-build-new-releases]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/Scenario-build-new-releases

[this-github]: https://github.com/accetto/ubuntu-vnc-xfce-g3

[visual-studio-code]: https://code.visualstudio.com/
