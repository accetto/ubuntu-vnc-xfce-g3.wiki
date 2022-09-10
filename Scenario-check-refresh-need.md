# Check if image refresh is needed

Updated: 2022-09-10

- [Check if image refresh is needed](#check-if-image-refresh-is-needed)
  - [Introduction](#introduction)
  - [Decision by human](#decision-by-human)
  - [Decision by machine](#decision-by-machine)

## Introduction

This is a **local stage** scenario. It's assumed that you have already prepared the local stage as it is described on the page [How to build images][this-wiki-how-to-build-images].

In this scenario we are interested only if a particular image needs to be refreshed.

They are two approaches to this question.

We can generate the up-to-date **verbose version sticker** value and compare it *per human* with the value currently published on the **Docker Hub**. We will call this way [Decision by human](#decision-by-human).

The other approach is to do the comparison *per machine*. The only difference is, that *the machine* will need to use the values from the **GitHub Gist** belonging to the **builder repository**. We will call this scenario [Decision by machine](#decision-by-machine).

You will notice that in these scenarios no permanent images are created. Indeed, only a temporary helper image is needed to answer the question.

So let's check, if the image with Firefox needs to be refreshed. It would be the image [accetto/ubuntu-vnc-xfce-g3-firefox][accetto-dockerhub-ubuntu-vnc-xfce-firefox-g3].

*It is obvious, that if you will perform these scenario sometimes later, your actual results will be probably different.*

By building images locally, we are not always interested if anything has changed since the previous release. We often want to build the image in any case and then we can simply skip building the **helper image**.

However, there is also another reason for executing the `pre_build` hook script, which builds the **helper image**. It is then, when we want to build our target image with the updated `version-sticker` labels. That scenario is described on the page [Build new image releases][this-wiki-scenario-build-new-releases].

## Decision by human

In this case we don't need to do any additional configuration.

We can go straight ahead and execute the hook script `pre_build`. It will build a helper image, store the version sticker values into the helper files and remove the helper image.

The first time we often also want to refresh the Docker builder's cache, so we provide the additional argument `--no-cache`:

```shell
wiki-g3-examples> ./docker/hooks/pre_build dev latest-firefox --no-cache
```

After the building finishes, we look at the end of the output log. There should be a text similar to the following one:

```shell
Current verbose version sticker:
FEATURES_BUILD_SLIM_FIREFOX=1
FEATURES_BUILD_SLIM_NOVNC=1  
FEATURES_BUILD_SLIM_TOOLS=1  
FEATURES_BUILD_SLIM_XFCE=1   
FEATURES_BUILD_SLIM_XSERVER=1
FEATURES_FIREFOX=1
FEATURES_FIREFOX_PLUS=1      
FEATURES_NOVNC=1
FEATURES_SCREENSHOOTING=     
FEATURES_THUMBNAILING=
FEATURES_USER_GROUP_OVERRIDE=
FEATURES_VERSION_STICKER=1
FEATURES_VNC=1
Ubuntu 20.04.1
nano 4.8
jq 1.6
TigerVNC 1.11.80
noVNC 1.2.0
websockify 0.9.0
Firefox 84.0

Building of new image has not been forced.
Getting the previous verbose version sticker value from the builder repository gist...

Gist file 'wiki-g3-examples-builder@latest-firefox@version-sticker-verbose.txt' not found.
Comparing verbose version stickers...
Verbose version sticker has changed, a new image will be built.

Current version sticker: ubuntu20.04.1-firefox84.0

Removing helper image...
Untagged: accetto/wiki-g3-examples-builder:latest-firefox_helper
Deleted: sha256:76e565338bd9cc0910ab4330e6e1a799b837d367a39e3a18c8874be5476e1840
```

We are interested only in the first part of the output, because that is the actual up-to-date value of the **verbose version sticker**.

Next we will go to the image [accetto/ubuntu-vnc-xfce-g3-firefox][accetto-dockerhub-ubuntu-vnc-xfce-firefox-g3] published on the **Docker Hub** and we will click the **version sticker badge** by the tag [latest][accetto-dockerhub-ubuntu-vnc-xfce-firefox-g3-sticker-latest]. The page containing its **verbose version sticker** will be displayed and we can compare both contents.

*At the time of writing, the values are the same. However, if you will perform this scenario later, there will be probably some differences.*

You can spot the sentence `Verbose version sticker has changed, a new image will be built.`, which has no real meaning in this case. We haven't prepared the environment, so the hook script could not access the **GitHub Gist** belonging to the builder repository even if it would exist.

Therefore the helper file `scrap-version_sticker-verbose_previous.tmp`, which has been created in the folder `./docker/`, is empty.

The other two helper files, `scrap-version_sticker_current.tmp` and `scrap-version_sticker-verbose_current.tmp`, contain the correct up-to-date values. They would be used by other hook scripts.

You can also see from the output log, that the helper image has been named `accetto/wiki-g3-examples-builder:latest-firefox_helper`.

Why this name? These are the reasons:

- I have not changed the owner's account name in the hook source file `env.rc`, so the original value `accetto` is used.
  
- I've renamed the builder repository in the hook source file `env.rc` to `wiki-g3-examples-builder`

- I've provided the input arguments `dev` and `latest-firefox` to the hook script `pre_build` and according to the code in the file `env.rc`, the resulted image tag name is `latest-firefox`.

- According to the code in the file `env.rc`, the helper image name gets the suffix `_helper`.

The same naming rules are followed in all cases. However, the **helper image** name suffix is specific to the `pre_build` hook script.

## Decision by machine

This is actually the case of simulating the building, that would normally take place on the **Docker Hub**, on the **local stage**.

The decision making is very similar to the previous case, only the **previous verbose version sticker value** is got from the **GitHub Gist** belonging to the **builder repository**.

Because of that, it is required that the **GitHub Gist** exists and that the **previous verbose version sticker** value has already been published on it.

We also need to prepare the environment, so the *local machine* can access the **GitHub Gist**. That part is not hard. We only need to set the environment variable [GIST_ID][this-wiki-building-stages]. We can do it directly in the terminal window or we can source the file `secrets.rc`, which we had prepared previously.

Here are the examples of both ways:

```shell
# setting it directly
wiki-g3-examples> export GIST_ID=<your-value-comes-here>

# sourcing the file
wiki-g3-examples> source ./docker/hooks/secrets.rc
```

However, at this moment I want to spare some time and I will not create the **GitHub Gist** for the sample **builder repository** `wiki-g3-examples-builder` yet.

I'll use the **GitHub Gist** [accetto/@@ubuntu-vnc-xfce-g3-builder][accetto-github-gist-ubuntu-vnc-xfce-g3-builder], which belongs to my current builder repository [accetto/dev-ubuntu-vnc-xfce-g3][accetto-docker-dev-ubuntu-vnc-xfce-g3]. The output will be very similar to the one for the sample repository `wiki-g3-examples-builder`.

The course of action is almost the same as it has been described above.

  We will execute the hook script `pre_build` with the same two arguments as previously. This time we will assume, that the builder's cache has been already refreshed, so we will not use the additional `--no-cache` argument.
  
  Please note the different `workspace` directory:

```shell
ubuntu-vnc-xfce-g3> ./docker/hooks/pre_build dev latest-firefox
```

Here is the interesting part of the output log:

```shell
Current verbose version sticker:
FEATURES_BUILD_SLIM_FIREFOX=1
FEATURES_BUILD_SLIM_NOVNC=1
FEATURES_BUILD_SLIM_TOOLS=1
FEATURES_BUILD_SLIM_XFCE=1
FEATURES_BUILD_SLIM_XSERVER=1
FEATURES_FIREFOX=1
FEATURES_FIREFOX_PLUS=1
FEATURES_NOVNC=1
FEATURES_SCREENSHOOTING=
FEATURES_THUMBNAILING=
FEATURES_USER_GROUP_OVERRIDE=
FEATURES_VERSION_STICKER=1
FEATURES_VNC=1
Ubuntu 20.04.1
nano 4.8
jq 1.6
TigerVNC 1.11.80
noVNC 1.2.0
websockify 0.9.0
Firefox 84.0

Building of new image has not been forced.
Getting the previous verbose version sticker value from the builder repository gist...
Gist file 'dev-ubuntu-vnc-xfce-g3@latest-firefox@version-sticker-verbose.txt' saved as './docker/scrap-version_sticker-verbose_previous.tmp'.
Comparing verbose version stickers...
Verbose version sticker has not changed since the last build, no need for building a new image.

Demanding building stop...

Removing helper image...
Untagged: accetto/dev-ubuntu-vnc-xfce-g3:latest-firefox_helper
Deleted: sha256:d9c9adf8954818730224e2eb534430c13e563db480e1909ffe5fab7e0eaf001f
```

We can see, that the decision is correct: `Verbose version sticker has not changed since the last build, no need for building a new image.`.

Indeed, the helper file `scrap-version_sticker-verbose_previous.tmp` is not empty this time and its content is identical to the file `scrap-version_sticker-verbose_current.tmp`.

There is also a new helper file named `scrap-demand-stop-building`.

The file is empty, but its sheer presence would cause, that the rest of the [building pipeline][this-wiki-how-building-works] would be skipped.

This behavior can be overridden by deleting the file or by setting the environment variable [FORCE_BUILDING][this-wiki-building-stages].

Similarly, setting the environment variable [PROHIBIT_BUILDING][this-wiki-building-stages] will prevent the building and pushing of the image.

***

[this-wiki-how-building-works]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/How-building-works
[this-wiki-building-stages]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/Building-stages
[this-wiki-how-to-build-images]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/How-to-build-images
[this-wiki-scenario-build-new-releases]: https://github.com/accetto/ubuntu-vnc-xfce-g3/wiki/Scenario-build-new-releases

[accetto-dockerhub-ubuntu-vnc-xfce-firefox-g3]: https://hub.docker.com/r/accetto/ubuntu-vnc-xfce-firefox-g3
[accetto-dockerhub-ubuntu-vnc-xfce-firefox-g3-sticker-latest]: https://gist.githubusercontent.com/accetto/0a15ef0eb6add3a671bb2916b0d2b9d3/raw/ubuntu-vnc-xfce-firefox-g3@latest@version-sticker-verbose.txt

[accetto-docker-dev-ubuntu-vnc-xfce-g3]: https://hub.docker.com/r/accetto/dev-ubuntu-vnc-xfce-g3

[accetto-github-gist-ubuntu-vnc-xfce-g3-builder]: https://gist.github.com/accetto/85dc7b7203d3153b53716f77f6f3d550
