# How building works

Updated: 2021-03-26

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

This page describes the actual implementation of the building pipeline.

Before reading this page it can be helpful to read the pages [Concepts of Dockerfiles][this-wiki-concepts-of-dockerfiles], [Concepts of building][this-wiki-concepts-of-building], [Concepts of README files][this-wiki-concepts-of-readme-files] and [Building stages][this-wiki-building-stages] first.

The **building pipeline** used is actually the standard Docker Hub pipeline as it is described on the page [Advanced automated builds][docker-doc-autobuild-advanced]. The advantage of this is, that the same scripts can be used for building on Docker Hub and also locally.

By building locally you can choose to follow the complete pipeline as on Docker Hub or to execute only part of it to build faster.

You can also choose to push the images, you have built locally, into the repositories on Docker Hub or you can skip it.

The same is true for publishing readme files to Docker Hub. You can do it from your local computer or you leave it out.

There is also the utility [util-readme.sh][this-wiki-utility-util-readme], which allows reviewing and publishing of README files to Docker Hub from the local computer.

## Building pipeline

The complete building pipeline consists of several **hook scripts**, **source files** and **helper scripts**, that are all stored in the folder `docker/hooks`. Also the **Dockerfiles**, that are stored in the folder `docker`, are part of the pipeline. The `docker` folder itself is then the **building context**.

The **hook scripts** override the default handlers of the [standard Docker Hub pipeline][docker-doc-autobuild-advanced].

The **source files** are helper files, that contain additional source code, which is sourced by all hook scripts.

The **helper scripts** are used as external utilities.

The pipeline file structure looks like this:

- `docker/`
  - `hooks/`
    - `pre_build`
    - `build`
    - `push`
    - `post_push`
    - `env.rc`
    - `util.rc`
    - `release_of.sh`
  - `Dockerfile`
  - `Dockerfile.xfce`
  - `Dockerfile.xfce.chromium`
  - `Dockerfile.xfce.firefox`

It should be noted, that some of the hook scripts use or even require some specific environment variables to be set.

### Hook script arguments

The building pipeline can be executed by the auto-builder on Docker Hub or manually by the developer on local computer.

All hook scripts require two inputs arguments `branch` and `blend`, that are explained on the page [Concepts of building][this-wiki-concepts-of-building] (section **Other building concepts**).

The hook scripts `pre_build` and `build` can take also additional optional arguments of the standard `docker build` command (e.g `--no-cache`):

```text
<hook-script> <branch> <blend> [[--no-cache] [<other-options>]]
```

Additionally to the input arguments, also some environment variables play a role in the building process. These are described on the page [Building stages][this-wiki-building-stages].

## Source files

The source files contain additional source code, that is sourced by all hook scripts.

### Source file `env.rc`

This file prepares the building environment and is conceptually close to a *configuration file*.

This is the only file you have to adjust after forking or cloning the repository as it is described on the page [How to fork this repository][this-wiki-how-to-fork].

The code processes the input arguments `branch` and `blend` and sets all variables, that are necessary for building an image.

The best description is probably an example of possible source code:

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

If building on Docker Hub, the arguments are provided by the builder rules (see [Building stages][this-wiki-building-stages]).

The values are taken from the following rule fields:

| Script argument | Rule field |
| --------------- | ---------- |
| branch          | Source     |
| blend           | Docker Tag |

### Source file `util.rc`

This file contains some utility procedures and is also sourced by all `hook scripts`.

Some of the procedures are:

- `get_gist_file()`
- `update_gist()`
- `trigger_post_push_workflow()`

## Helper scripts

The helper scripts are used as external utilities.

### Helper script `release_of.sh`

This helper script returns the current release versions of the products, that are installed explicitly by their versions (e.g. `Chromium Browser`).

## Hook scripts

Hook scripts override the default handlers of the standard Docker Hub building pipeline, as it is described on the page [Advanced automated builds][docker-doc-autobuild-advanced].

Reading the page [Concepts of building][this-wiki-concepts-of-building] will help by understanding the following part of description.

### Hook script `pre_build`

This script overrides the default `pre_build` handler on Docker Hub.

It builds the first **helper image**, gets the current `verbose version sticker` value and stores it into a helper file.

Then it gets the `verbose version sticker` value of the previous image release from the GitHub Gist belonging to the `builder repository` and also stores it into a helper file.

The contents of the both helper files are then compared and if they are the same, then an another helper file with the meaning of `demand building stop` is created.

The comparison can be overridden and the image re-building can be forced by setting the environment variable `FORCE_BUILDING=1`. The opposite effect has the environment variable `PROHIBIT_BUILDING`.

If building process should continue, then the `short version sticker` value is generated using the helper image and it is also stored into a helper file.

After that the helper image is not needed any more and it is removed.

From this description is clear, that executing the hook script `pre_build` by building locally is not strictly necessary.

It is required only if the up-to-date **version sticker** values are needed. This is usually the case only if the complete Docker Hub pipeline needs to be executed locally.

As it can be seen from the actual source code, this script can process also additional arguments (notice the part `docker build $@`). Probably the most usual case is to refresh the builder cache:

```bash
./docker/hooks/pre_build dev vnc --no-cache
```

This script is actually the only one you have to execute, if you only need to check, if refreshing the image is necessary.

It should be noticed, that the helper image name has the name and the tag of the `builder repository`. Only its name has an additional suffix (`_helper` by default).

### Hook script `build`

This script overrides the default `build` handler on Docker Hub.

It builds the **final image** and it also sets its `created` and `version-sticker` labels to the up-to-date values.

The `docker build` command gets a number of arguments, that are partially dependent on feature variables set by the `env.rc` source file.

Before building the image, the script checks, if the helper file with the meaning of `demand building stop` is present. If it is found, the script does not continue and exits gracefully.

This script is actually the only one you have to execute, if you want to build an image locally and you are not interested in the up-to-date values in its labels.

Similar to the previously described `pre_build` script, this one can also get additional input arguments (e.g. `--no-cache`).

It should be noticed, that the final image has the name and the tag of the `builder repository`.

### Hook script `push`

This script overrides the default `push` handler on Docker Hub.

It pushes the **final image** into its target `deployment repository` on Docker Hub.

The image gets the name and the tag of the `deployment repository`.

The same final image can be pushed several times into the same `deployment repository`, each time with a different `deployment tag`.

Before building the image, the script checks, if the helper file with the meaning of `demand building stop` is present. If it is found, the script does not continue and exits gracefully.

By building locally, you do not need to execute this script. Only if you really want to push the image into its `deployment repository` on Docker Hub.

### Hook script `post_push`

This script overrides the default `post_push` handler on Docker Hub.

Before doing anything, the script checks, if the helper file with the meaning of `demand building stop` is present. If it is found, then the script does generally nothing and exits gracefully.

However, this can be partially overridden and the **publishing of readme file** can be forced by setting the related environment variable (`FORCE_README_PUBLISHING=1`).

In normal course the script begins with getting the values of the labels `created` and `version-sticker` (the short version sticker) from the **final image**. The current value of the `verbose version sticker` is got from the helper file created by the `pre_build` hook script.

All three values are then published to the GitHub Gist belonging to the `builder repository`.

The same three values are then published to the GitHub Gist belonging to the `deployment repository`. This is done for each `deployment tag`.

The published data include the JSON endpoints of the badges used in the README file.

After updating the GitHub Gists, the script triggers the GitHub Actions workflow, which generates the up-to-date README file and publishes it to the `deployment repository` on Docker Hub.

By building locally, you do not need to execute this script. Only if you really want to update the GitHub Gists and to publish the up-to-date README to Docker Hub.

However, if you only want to publish the up-to-date README file without updating the GitHub Gists, then you can use the utility [util-readme.sh][this-wiki-utility-util-readme]. It allows previewing and publishing of README files from the local computer.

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
