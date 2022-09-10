# How building works

Updated: 2022-09-10

- [How building works](#how-building-works)
  - [Introduction](#introduction)
  - [Building pipeline](#building-pipeline)
    - [Hook script arguments](#hook-script-arguments)
  - [Source files](#source-files)
    - [Source file `env.rc`](#source-file-envrc)
    - [Source file `util.rc`](#source-file-utilrc)
  - [Helper scripts](#helper-scripts)
    - [Helper script `release_of.sh`](#helper-script-release_ofsh)
  - [Hook scripts](#hook-scripts)
    - [Hook script `pre_build`](#hook-script-pre_build)
    - [Hook script `build`](#hook-script-build)
    - [Hook script `push`](#hook-script-push)
    - [Hook script `post_push`](#hook-script-post_push)

## Introduction

This page describes the actual implementation of the **building pipeline**.

Before reading this page it can be helpful to read the pages [Concepts of Dockerfiles][this-wiki-concepts-of-dockerfiles], [Concepts of building][this-wiki-concepts-of-building], [Concepts of README files][this-wiki-concepts-of-readme-files] and [Building stages][this-wiki-building-stages] first.

The **building pipeline** actually follows the standard **Docker Hub** pipeline as it is described on the page [Advanced automated builds][docker-doc-autobuild-advanced]. The advantage of this is, that the same scripts can be used for building on the **Docker Hub** and also locally.

By building locally you can choose to follow the complete pipeline as on Docker Hub or to execute only part of it to build faster.

You can also choose to push the locally built images into the **deployment repositories** on the **Docker Hub** or you can skip it.

The same is true for publishing the README files to the **Docker Hub**. You can do it from your local computer or you can leave it out.

There is also the utility [util-readme.sh][this-wiki-utility-util-readme], which allows to review and to publish the README files to the **Docker Hub** from the local computer.

## Building pipeline

The complete building pipeline consists of

- hook scripts
- source files
- helper scripts

They are all stored in the folder `docker/hooks`.

Also the **Dockerfiles** stored in the `docker` folder are part of the pipeline.

The `docker` folder itself is also the correct **building context**.

The **hook scripts** override the default handlers of the [standard Docker Hub pipeline][docker-doc-autobuild-advanced].

The **source files** are helper files that contain additional source code, that is sourced by all hook scripts.

The **helper scripts** are used as external utilities.

The pipeline file structure looks like this:

- `docker/`
  - `hooks/`
    - `build`
    - `env.rc`
    - `post_push`
    - `pre_build`
    - `push`
    - `release_of.sh`
    - `util.rc`
  - `Dockerfile`
  - `Dockerfile.xfce`

It should be noted that some of the hook scripts use, or even require, some specific environment variables to be set.

### Hook script arguments

The building pipeline can be executed by the **auto-builder** on the **Docker Hub** or **manually** by the developer on the **local computer**.

All hook scripts require the following two inputs arguments

- `branch`
- `blend`

These are explained on the page [Concepts of building][this-wiki-concepts-of-building] (section **Other building concepts**).

The hook scripts `pre_build` and `build` can take also additional optional arguments of the standard `docker build` command (e.g `--no-cache`):

```text
<hook-script> <branch> <blend> [[--no-cache] [<other-options>]]
```

Additionally to the input arguments, also some environment variables play a role in the building process. Those are described on the page [Building stages][this-wiki-building-stages].

## Source files

The source files contain additional source code, that is sourced by all hook scripts.

### Source file `env.rc`

This file prepares the building environment and is conceptually close to a *configuration file*.

This is the only file you have to adjust after forking or cloning the repository. It is described on the page [How to fork this repository][this-wiki-how-to-fork].

The pipeline code processes the input arguments `branch` and `blend` and sets all variables, that are necessary for building an image.

The best description is probably an example of a possible source code:

```bash
case "${_branch}" in

    # default (master), developer (dev, dev-*) and release (v*) builds
    master | dev | dev-* | v* )

        # feature blends in this building branch
        case "${_blend}" in
            vnc )
                DOCKERFILE_PATH="${_build_context}/Dockerfile.xfce"
                _deploy_repo="${_owner}/ubuntu-vnc-xfce-g3"
                _deploy_tags=( "vnc" )
                _readme_context="docker/xfce"
                ;;
            latest | vnc-novnc )
                FEATURES_NOVNC=1
                DOCKERFILE_PATH="${_build_context}/Dockerfile.xfce"
                _deploy_repo="${_owner}/ubuntu-vnc-xfce-g3"
                _deploy_tags=( "latest" "vnc-novnc" )
                _readme_context="docker/xfce"
                ;;
            vnc-fugo )
                FEATURES_USER_GROUP_OVERRIDE=1
                DOCKERFILE_PATH="${_build_context}/Dockerfile.xfce"
                _deploy_repo="${_owner}/ubuntu-vnc-xfce-g3"
                _deploy_tags=( "vnc-fugo" )
                _readme_context="docker/xfce"
                ;;
            vnc-chromium )
                DOCKERFILE_PATH="${_build_context}/Dockerfile.xfce.chromium"
                _deploy_repo="${_owner}/ubuntu-vnc-xfce-chromium-g3"
                _deploy_tags=( "vnc" )
                _readme_context="docker/xfce-chromium"
                CHROMIUM_VERSION=$( "${_mydir}"/release_of.sh 'chromium-browser' )
                ;;
            *)
                echo "Unsupported blend '${_blend}'"
                exit 1
                ;;
        esac
        ;;

    # experimental builds
    experimental | exp-* )

        # feature blends in the experimental branch
        case "${_blend}" in
            rdp )
                # set some variables here
                ;;
            nomachine )
                # set some variables here
                ;;
            *)
                echo "Unsupported blend '${_blend}'"
                exit 1
                ;;
        esac
        ;;

    *)
        echo "Unsupported branch '${_branch}'"
        exit 1
        ;;
esac

```

If building locally, the arguments are provided on command line:

```bash
./docker/hooks/build dev vnc
```

If building on the **Docker Hub**, the arguments are provided by the **builder rules** (see [Building stages][this-wiki-building-stages]).

The values are taken from the following rule fields:

| Script argument | Docker Hub rule field |
| --------------- | ---------- |
| branch          | Source     |
| blend           | Docker Tag |

### Source file `util.rc`

This file contains some utility procedures and is also sourced by all `hook scripts`.

Some of the important procedures are:

- `get_gist_file()`
- `update_gist()`
- `trigger_post_push_workflow()`

## Helper scripts

The helper scripts are used as external utilities.

### Helper script `release_of.sh`

This helper script returns the current release versions of the products, that are installed explicitly by their versions (e.g. `Chromium Browser`).

## Hook scripts

Hook scripts override the default handlers of the standard **Docker Hub** building pipeline, as it is described on the page [Advanced automated builds][docker-doc-autobuild-advanced].

Reading the page [Concepts of building][this-wiki-concepts-of-building] will help by understanding the following part of description.

### Hook script `pre_build`

This script overrides the default `pre_build` handler on the **Docker Hub**.

It builds the first **helper image**, gets the current **verbose version sticker** value and stores it into the helper file `scrap-version_sticker-verbose_current.tmp`.

Then it gets the **verbose version sticker** value of the previous image release from the **GitHub Gist** belonging to the **builder repository** and stores it into the helper file `scrap-version_sticker-verbose_previous.tmp`.

The contents of the both helper files are then compared and if they are the same, then an another helper file named `scrap-demand-stop-building` is created. The file is empty, but its sheer presence has the meaning of **demand building stop**.

The comparison itself can be overridden and the image re-building can be forced by setting the environment variable `FORCE_BUILDING=1`.

The environment variable `PROHIBIT_BUILDING=1` has the opposite effect.

If the building process should continue, then the **short version sticker** value is generated using the **helper image**. It is stored into the helper file `scrap-version_sticker_current.tmp`.

After that the **helper image** is not needed any more and it is removed.

It is clear, that executing the `pre_build` hook script is not strictly necessary if building locally.

It is required only if the up-to-date **version sticker** values are needed. This is usually the case only if the complete **Docker Hub** pipeline needs to be executed locally.

As it can be seen from the actual source code, the `pre_build` hook script can process also additional arguments (notice the part `docker build $@`). Probably the most usual case is for refreshing the Docker builder cache:

```bash
./docker/hooks/pre_build dev vnc --no-cache
```

The `pre_build` hook script is actually the only script you have to execute if you only want to check, if the image refresh is necessary.

It should be noticed, that the **helper image** name has the name and the tag of the **builder repository**. Only its name got an additional suffix (`_helper` by default).

### Hook script `build`

This script overrides the default `build` handler on the **Docker Hub**.

It builds the **final image** and it also sets its `created` and `version-sticker` labels to the up-to-date values.

The `docker build` command gets a number of arguments that are partially dependent on the feature variables set by the `env.rc` source file.

Before building the image, the `build` hook script checks if the **helper file** `scrap-demand-stop-building` with the meaning of **demand building stop** is present. If the file is found, then the script does not continue and it exits gracefully.

The `build` hook script is actually the only script you have to execute, if you want to build an image locally and you are not interested in the up-to-date values in its labels.

Similar to the previously described `pre_build` hook script, the `build` hook script can also get additional input arguments (e.g. `--no-cache`).

It should be noticed, that the final image has the name and the tag of the **builder repository**.

### Hook script `push`

This script overrides the default `push` handler on Docker Hub.

It pushes the **final image** into its target **deployment repository** on the **Docker Hub**.

The image gets the name and the tag of the **deployment repository**.

The same final image can be pushed several times into the same **deployment repository**, each time with a different **deployment tag**.

Before building the image, the script checks, if the **helper file** `scrap-demand-stop-building` with the meaning of **demand building stop** is present. If it is found, the script does not continue and it exits gracefully.

If building locally, then you don't necessarily need to execute this script. Only if you really want to push the image to its **deployment repository** on the **Docker Hub**.

### Hook script `post_push`

This script overrides the default `post_push` handler on the **Docker Hub**.

Before doing anything, the script checks, if the **helper file** `scrap-demand-stop-building` with the meaning of **demand building stop** is present. If it is found, then the script does generally nothing and it exits gracefully.

However, this can be overridden by setting the related environment variable `FORCE_README_PUBLISHING=1`. It will force the publishing of the readme file.

In its normal course the `post_push` hook script begins with getting the values of the labels `created` and `version-sticker` (the short version sticker) from the **final image**. The current value of the `verbose version sticker` is got from the helper file created by the `pre_build` hook script.

All three values are then published to the **GitHub Gist** belonging to the **builder repository**.

The same three values are then published also to the **GitHub Gist** belonging to the **deployment repository**. This is done for each **deployment tag**.

The published data include also the JSON endpoints of the badges used in the README file.

After updating the **GitHub Gists**, the script triggers the **GitHub Actions** workflow, which generates the up-to-date README file and publishes it to the **deployment repository** on the **Docker Hub**.

If building locally, you don't necessarily need to execute this script. Only if you really want to update the **GitHub Gists** and to publish the up-to-date README file to the **Docker Hub**.

However, if you only want to publish the up-to-date README file without updating the **GitHub Gists**, then you can also use the utility [util-readme.sh][this-wiki-utility-util-readme]. It allows to preview and to publish the README files to the **Docker Hub** from the local computer.

***

[this-wiki-concepts-of-dockerfiles]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/Concepts-of-dockerfiles
[this-wiki-concepts-of-building]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/Concepts-of-building
[this-wiki-concepts-of-readme-files]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/Concepts-of-readme-files
[this-wiki-building-stages]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/Building-stages
[this-wiki-how-to-fork]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/How-to-fork
[this-wiki-utility-util-readme]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/Utility-util-readme

[docker-doc-autobuild-advanced]: https://docs.docker.com/docker-hub/builds/advanced/
[docker-doc-build-with-buildkit]: https://docs.docker.com/develop/develop-images/build_enhancements/

[this-wiki]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki
[this-wiki-how-to-build-images]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/Howto-build-images
[this-wiki-version-sticker]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/Version-sticker
