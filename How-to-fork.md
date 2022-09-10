# How to fork this repository

Updated: 2022-09-10

- [How to fork this repository](#how-to-fork-this-repository)
  - [Introduction](#introduction)
    - [Engine parts](#engine-parts)
  - [GitHub repository](#github-repository)
    - [Adjusting `env.rc`](#adjusting-envrc)
    - [GitHub repository secrets](#github-repository-secrets)
    - [GitHub repository personal access tokens](#github-repository-personal-access-tokens)
  - [Docker Hub builder repository](#docker-hub-builder-repository)
  - [Docker Hub deployment repositories](#docker-hub-deployment-repositories)
  - [GitHub Gists](#github-gists)

## Introduction

This page describes what you need to create and configure after forking or cloning this **GitHub** repository, if you want to use the same building process.

Before reading this page it can be helpful to read the pages [Concepts of building][this-wiki-concepts-of-building], [Building stages][this-wiki-building-stages], [How building works][this-wiki-how-building-works] and [How CI works][this-wiki-how-ci-works] first.

This **GitHub** repository is the main part of a small automated engine for building sets of configurable Docker images that are published on the **Docker Hub**.

### Engine parts

The complete engine consist of the following parts:

1. One main **GitHub** repository containing all the resources except the selected Docker image metadata
2. One main **Docker Hub** repository used as a **builder repository** fo building the images
3. One or more **Docker Hub** repositories used as **deployment repositories** for publishing the images
4. One **GitHub Gist** belonging to the **builder repository**
5. One **GitHub Gist** belonging to all the **deployment repositories**

## GitHub repository

The main **GitHub** repository (actually this repository [accetto/ubuntu-vnc-xfce-g3][this-github]) is created by forking or cloning it from the **GitHub** the usual way.

The repository contains all necessary resources for building the Docker images except the selected image metadata, that are stored externally in the **GitHub Gists**.

You can keep this repository private or public.

### Adjusting `env.rc`

The first thing you have to do after forking or cloning the repository is to adjust the hook source file `env.rc`. This is the only file you have to modify to your needs.

You have to replace the repository owner `accetto` by your account name:

```bash
declare _owner="accetto"
```

Then you have to replace the name of the builder repository `dev-ubuntu-vnc-xfce-g3` by the name of your builder repository:

```bash
DOCKER_REPO=${DOCKER_REPO:-${_owner}/dev-ubuntu-vnc-xfce-g3}
```

It should be noticed, that the images built on the local stage also get the name of the builder repository.

If you have renamed the main **GitHub** repository after cloning it, then you have to adjust the name and maybe also the branch of the **GitHub** repository which contains the CI workflows. In the original code it is the repository `ubuntu-vnc-xfce-g3` and the `master` branch:

```bash
POST_PUSH_WORKFLOW_REPO=${POST_PUSH_WORKFLOW_REPO:-"ubuntu-vnc-xfce-g3"}
POST_PUSH_WORKFLOW_BRANCH=${POST_PUSH_WORKFLOW_BRANCH:-"master"}
```

As the last thing you have to adjust the names of the **deployment repositories**. Modify the code lines that look like the following ones:

```bash
_deploy_repo="${_owner}/ubuntu-vnc-xfce-g3"

_deploy_repo="${_owner}/ubuntu-vnc-xfce-chromium-g3"

_deploy_repo="${_owner}/ubuntu-vnc-xfce-firefox-g3"
```

After these changes the building engine will use
- your **GitHub** repository
- your **Docker Hub** builder repository 
- your CI workflows. 

It will also publish the images to your **Docker Hub** deployment repositories.

*Strictly speaking, you could go also without the builder repository, if you would prefer to build the images only locally and push them into the deployment repositories from the **local stage**. However, this is not the primary scenario of this project and it will not be described here.*

*It is also possible to use the same **Docker Hub** repository as the **builder repository** and the **deployment repository**. This scenario will also not be described here.*

### GitHub repository secrets

After forking or cloning my repository you have to create the following **repository secrets** in your **GitHub** repository (section `Settings/Secrets`):

- DockerHubWebhookBuildRelease (webhook)
- DOCKERHUB_USERNAME
- DOCKERHUB_PASSWORD

The detailed description is on the page [Building stages][this-wiki-building-stages].

### GitHub repository personal access tokens

Additionally to the **repository secrets** described above you need to create also the following secret **personal access tokens** (PTA):

- one PTA with the scope `gist` (for the environment variable [GIST_TOKEN][this-wiki-building-stages])
- one PTA with the scopes `repo` and `workflow` (for the environment variable [POST_PUSH_WORKFLOW_TOKEN][this-wiki-building-stages])

The actual names of these tokens are not important. Only their values need to be stored into the related environment variables.

The detailed description is on the page [Building stages][this-wiki-building-stages].

It should be understood, that the **personal access tokens** (PTA) are created not *per repository*, but *per GitHub account*. These tokens could have access to all **GitHub Gists**, workflow and repositories of the same **GitHub** account (owner). Therefore they should be handled as secrets.

The personal access tokens should be created in the **GitHub** section `Settings/Developer settings/Personal access tokens`.

## Docker Hub builder repository

The main **Docker Hub** repository plays the role of the [builder repository][this-wiki-concepts-of-building] (currently [accetto/dev-ubuntu-vnc-xfce-g3][accetto-docker-dev-ubuntu-vnc-xfce-g3]).

It is used for building all the images that are then published to their own separate [deployment repositories][this-wiki-concepts-of-building].

You have to create the **builder repository** on the **Docker Hub** the usual way. Then you have to connect it to your main **GitHub** repository described above.

After entering the edit mode by clicking the button `Configure Automated Builds` on the `Builds` tab you have to create the following objects:

- build rules for each [blend][this-wiki-concepts-of-building] you want to build
- environment variables
- build trigger (webhook)

The detailed description is on the page [Building stages][this-wiki-building-stages].

You can keep the **builder repository** private or public. However, the repository is intended only for building and development, not for public use.

You don't need to create any secrets or personal access tokens (PTA) in the **builder repository**.

However, after creating the **GitHub Gists** (see bellow), you will need to come back and store the **GitHub Gist** `ID` values into the related environment variables [GIST_ID][this-wiki-building-stages] and [DEPLOY_GIST_ID][this-wiki-building-stages].

## Docker Hub deployment repositories

You have to create one or more **Docker Hub** [deployment repositories][this-wiki-concepts-of-building], where the images will be published.

*Strictly speaking, you could use the same repository for building and deployment, but you would need to do some adjustments in the hook source file `env.rc`. You would also need to care about avoiding conflicts by naming the images and tags.*

For example, the current project uses the following **deployment repositories**:

- for the base images ([accetto/ubuntu-vnc-xfce-g3][accetto-docker-ubuntu-vnc-xfce-g3])
- for the images with Chromium Browser ([accetto/ubuntu-vnc-xfce-chromium-g3][accetto-docker-ubuntu-vnc-xfce-chromium-g3])
- for the images with Firefox Browser ([accetto/ubuntu-vnc-xfce-firefox-g3][accetto-docker-ubuntu-vnc-xfce-firefox-g3])

After creating the **deployment repositories** the usual way you don't need to do anything else. No further configuration is needed.

The **deployment repositories** do not need to be connected to the main **GitHub** repository and they can be kept public or private.

You don't need to create any secrets or personal access tokens (PTA) in the **deployment repositories**.

## GitHub Gists

The last thing you have to do is to create two **GitHub Gists**.

One **GitHub Gist** will belong to the **builder repository** and the other one to the **deployment repositories**.

It makes no difference in which order they are creaed or how they are named. The actual assignment is done by storing their `ID` values into the related variables [GIST_ID][this-wiki-building-stages] and [DEPLOY_GIST_ID][this-wiki-building-stages] in the **builder repository** (see above). 

The same environment variable names are used also on the [local stage][this-wiki-building-stages] if building locally.

The **GitHub Gist** `ID` value can be extracted from its URL.

However, to make the **GitHub Gist** assignments more obvious, I recommend to create the first file in each **GitHub Gist** manually and use it as a **GitHub Gist**'s name. Choose a name, which will be kept always on top (sorted alphabetically).

For example, in my current project it looks like this:

![image-github-gists-all][this-wiki-image-github-gists-all]

The **GitHub Gists** do not really have names, but such a way I've created the following quasi-names for them:

- [@@ubuntu-vnc-xfce-g3-builder][accetto-github-gist-ubuntu-vnc-xfce-g3-builder] for the **builder repository**
- [@@ubuntu-vnc-xfce-g3-deployment][accetto-github-gist-ubuntu-vnc-xfce-g3-deployment] for the **deployment repositories**

The **GitHub Gists** require no further configuration and even creating the first file manually (naming them) is not really required. All content will be maintained automatically by the [building pipeline][this-wiki-how-building-works].

You can keep both **GitHub Gists** public or secret.

However, be aware that the secret **GitHub Gists** are not really secret, because you can always access them if you know their `ID` values. Those values are used, for example, in the badge links in the README files.

It should be understood, that the **GitHub Gist** belonging to the **deployment repositories** merely stores the metadata (e.g. badge endpoints) of the published images. It is maintained by the [building pipeline][this-wiki-how-building-works], but it does not participate in the decision making if a particular image needs to be refreshed or not. Only the `verbose version sticker` values from the **GitHub Gist** belonging to the **builder repository** are taken into consideration.

***

[this-github]: https://github.com/accetto/ubuntu-vnc-xfce-g3/

[this-wiki-concepts-of-building]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/Concepts-of-building
[this-wiki-concepts-of-readme-files]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/Concepts-of-readme-files
[this-wiki-building-stages]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/Building-stages
[this-wiki-how-building-works]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/How-building-works
[this-wiki-how-ci-works]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/How-CI-works

[this-wiki-image-github-gists-all]: images/github-gists-01.png

[accetto-docker-dev-ubuntu-vnc-xfce-g3]: https://hub.docker.com/r/accetto/dev-ubuntu-vnc-xfce-g3
[accetto-docker-ubuntu-vnc-xfce-g3]: https://hub.docker.com/r/accetto/ubuntu-vnc-xfce-g3
[accetto-docker-ubuntu-vnc-xfce-chromium-g3]: https://hub.docker.com/r/accetto/ubuntu-vnc-xfce-chromium-g3
[accetto-docker-ubuntu-vnc-xfce-firefox-g3]: https://hub.docker.com/r/accetto/ubuntu-vnc-xfce-firefox-g3

[accetto-github-gist-ubuntu-vnc-xfce-g3-builder]: https://gist.github.com/accetto/85dc7b7203d3153b53716f77f6f3d550
[accetto-github-gist-ubuntu-vnc-xfce-g3-deployment]: https://gist.github.com/accetto/0a15ef0eb6add3a671bb2916b0d2b9d3
