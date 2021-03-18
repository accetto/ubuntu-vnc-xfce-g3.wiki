# Utility `util-readme.sh`

Updated: 2021-03-18

## TL;DR

Publish templated **short README** files to Docker Hub:

```shell
### PWD = <project root>/utils
### for preview replace 'publish' by 'preview'
./util-readme.sh --repo accetto/ubuntu-vnc-xfce-g3 --context=../docker/xfce -- publish
./util-readme.sh --repo accetto/ubuntu-vnc-xfce-chromium-g3 --context=../docker/xfce-chromium -- publish
./util-readme.sh --repo accetto/ubuntu-vnc-xfce-firefox-g3 --context=../docker/xfce-firefox -- publish
```

For more see the detailed description below.

## Table of contents

- [Utility `util-readme.sh`](#utility-util-readmesh)
  - [TL;DR](#tldr)
  - [Table of contents](#table-of-contents)
  - [Introduction](#introduction)
  - [Version and help](#version-and-help)
  - [Positional argument `command`](#positional-argument-command)
    - [Command `cleanup`](#command-cleanup)
    - [Command `preview`](#command-preview)
    - [Command `publish`](#command-publish)
  - [Optional arguments](#optional-arguments)
    - [Option `repo`](#option-repo)
    - [Option `context`](#option-context)
    - [Option `readme`](#option-readme)
    - [Option `template`](#option-template)
    - [Option `limit`](#option-limit)
    - [Option `secrets`](#option-secrets)
    - [Option `gist`](#option-gist)
    - [Option `username`](#option-username)
    - [Option `password`](#option-password)
  - [Usage examples](#usage-examples)
    - [Composed image README with templating](#composed-image-readme-with-templating)
    - [Default image README without composing](#default-image-readme-without-composing)
    - [Default project README without composing](#default-project-readme-without-composing)

## Introduction

This utility is intended to be used by developers on their local computers. It is written in the Linux shell script language (*bash*) and it does not require any additional utilities except the standard ones (e.g. `curl`).

It allows:

- previewing composed and templated README files before publishing
- checking the length of the final README files
- publishing the final README files to Docker Hub

The utility assumes that it is stored in the current directory. In other words, it's recommended to switch to its directory before using it. The default values of some arguments count on this assumption.

## Version and help

The utility has been developed with the help of [argbash][argbash-doc] tool and the image [accetto/argbash-docker][accetto-docker-argbash-docker], so the built-in help and version information are available through the options `-h` and `-v` (or `--help` and -`-version`).

```shell
utils> ./util-readme.sh -v
./util-readme.sh v20.12.25
```

```shell
utils> ./util-readme.sh -h
Utility for previewing README files and publishing them on Docker Hub. Assumes to be stored in the current directory.
Usage: ./util-readme.sh [-v|--version] [-h|--help] [--repo <arg>] [--context <arg>] [--readme <arg>] [--template <arg>] [--limit <arg>] [--secrets <arg>] [--gist <arg>] [--username <arg>] [--password <arg>] [--] [<command>]
        <command>: Command to execute. Available commands:
                 # cleanup - Deletes the previously generated README preview and other helper files.
                 #           This is the default command if both <command> and <repo> are empty.
                 # preview - Generates the README preview file and checks its length.
                 #           This is the default command if <command> is empty, but <repo> is not.
                 # publish - Generates the README file and publishes it to Docker Hub.
                 #           This command must be requested explicitely.
                 # (default: '')
        -v, --version: Prints version
        -h, --help: Prints help
        --repo: Docker Hub repository to publish to (owner/repo) (default: '')
        --context: Path to the readme files (relative to PWD, e.g. '../docker/xfce') (default: '')
        --readme: Readme file main part name (default: 'README-dockerhub.md')
        --template: Readme appendix template file name (default: 'readme-append.template')
        --limit: Max. length of the final README file in bytes (max. 25000) (default: '25000')
        --secrets: File containing secrets (including path relative to PWD) (default: '../.secrets/secrets-utils.rc')
        --gist: Gist ID containing metadata (e.g. badge endpoints) (overrides secrets file) (no default)
        --username: Docker Hub user name (overrides secrets file). Only needed for publishing. (no default)
        --password: Docker Hub user password (overrides secrets file). Only needed for publishing. (no default)
```

## Positional argument `command`

This is the only positional argument used by the utility. There are three supported commands.

### Command `cleanup`

This command removes the previously generated helper files:

- `scrap-readme.md` is the README file preview
- `scrap-append.tmp` is the updated README appendix template file

This is the default command if no `command` and `--repo` values are provided.

This command is also part of the other commands, so it's not necessary to execute it explicitly.

### Command `preview`

This command generates the final README preview and stores it into the preview file `scrap-readme.md`.

The updated appendix template file `scrap-append.tmp` may also be generated, but it is automatically removed after using it for composing the final README.

The final README file is a concatenation of the main README part and the optional templated appendix.

The actual length of the final README is compared against the current limit and if it is greater, then an internal variable is set, prohibiting the publishing.

This is the default command if no `command` value is provided, but the `repo` option is.

This command is also part of the `publish` command.

The command uses the following options:

- `repo` is the target repository on Docker Hub
- `context` is the path to the README file and the appendix template
- `readme` is the name of the file containing the main README part
- `template` is the name of the templated appendix file
- `limit` is the max. length of the final README file in bytes
- `gist` is the GitHub Gist ID containing the metadata, e.g. the badge JSON endpoints
- `secrets` is an optional file containing the required environment variables and secrets

The detailed description of the options is below.

### Command `publish`

This command executes the `preview` command first and then it publishes the generated final README file to the target Docker Hub repository.

The command requires the following additional options:

- `username` is the account name of the owner of the target Docker Hub repository
- `password` is the password of the owner of the target Docker Hub repository

As with the `gist`, also the `username` and `password` values can be provided through the `secrets` file. In the case, that both ways are used, the values provided through the options take precedence.

Using the `username` and `password` is necessary, because the current Docker Hub API, which is still unofficial, does not support personal access tokens (PAT).

## Optional arguments

### Option `repo`

This is the target repository on Docker Hub to which to publish the final README file.

The format of this value is `owner/repository`. 
The `owner` and `repository` values are also used by updating the README appendix template.

This option has no default value.

### Option `context`

This is the path of the directory containing the main README part and the README appendix template. The path is relative to the current directory.

This option has no default value.

### Option `readme`

This is the name of the file containing the main (not templated) part of the final README file.

The default value of this option is `README-dockerhub.md`.

### Option `template`

This is the name of the file containing the template of the appendix of the final README file.

The appendix template contains badge hyperlinks that contain environment variables `${OWNER}`, `${REPO}` and `${GIST}`. These are replaced by the values provided through the related options `repo` and `gist` or alternatively by the `secrets` file. The result file is then appended to the main README part to make the final README file.

If an empty string is provided as the `template` option value, then the whole composing and templating is skipped. The final README file is then identical to the main part defined by the option `readme`.

The default value of this option is `readme-append.template`.

### Option `limit`

This option defines the max. length of the final README file in bytes (characters).

It is necessary to watch the README file length, because it is currently limited to 25000 bytes by Docker Hub.

If the final README file is too long, then its publishing will be prohibited.

The default value of this option is `25000`.

### Option `secrets`

This is the name and path of the file containing the environment variables and secrets. The path is relative to the current directory.

This is the first of two possible ways to define the environment variables and secrets. The other one is using the related optional arguments. If both ways are used, then the values defined through the options takes precedence.

For your convenience there is a file `example-secrets-utils.rc`, containing commented examples of variables and secrets.

Currently there are the following ones:

- `DEPLOY_GIST_ID` is used by `preview` and `publish` commands
- `DOCKERHUB_USERNAME` and `DOCKERHUB_PASSWORD` are used by `publish` command

The default value of this option is `../.secrets/secrets-utils.rc`.

Please note that the folder `.secrets` is not committed into the GitHub repository. You have to create it yourself in your local repository clone. Then adjust the example file and store it into the folder. If you'll also rename it as `secrets-utils.rc`, you'll not need to provide the `secrets` value every time you use the utility.

### Option `gist`

This is the ID value of the GitHub Gist belonging to the target Docker Hub repository.

The GitHub Gist contains the metadata used by the templated appendix of the README file, e.g. the badge JSON endpoints.

This value overrides the value alternatively provided by the `secrets` file.

This option has no default value.

### Option `username`

This is the Docker Hub account name of the owner of the target repository on Docker Hub.

This value overrides the value alternatively provided by the `secrets` file.

This option has no default value.

### Option `password`

This is the Docker Hub account password of the owner of the target repository on Docker Hub.

This value overrides the value alternatively provided by the `secrets` file.

This option has no default value.

## Usage examples

### Composed image README with templating

This is the default use case of composing the final README file for Docker Hub from the main (not templated) part and the templated appendix. The appendix contains the badge links that contain some environment variables, that should be replaced by their current values.

We want to publish the README file of the repository `accetto/ubuntu-vnc-xfce-g3`, so we set the `repo` option accordingly.

The README parts are stored in the folder `../docker/xfce` (relative to the current directory), so the `context` option is set to this value.

  The names of the main README part and the appendix template files are the default ones. The environment variables values are provided by the default `secrets` file. The file size limit is the default one.

First we want to generate the preview file:

```shell
utils> ./util-readme.sh --repo accetto/ubuntu-vnc-xfce-g3 --context=../docker/xfce -- preview
Cleanup finished.
Readme preview: ./scrap-readme.md 
Readme length is 8877 bytes, leaving 16123 bytes available (max. 25000). 
```

After checking that everything is correct we publish the final README file to Docker Hub:

```shell
utils> ./util-readme.sh --repo accetto/ubuntu-vnc-xfce-g3 --context=../docker/xfce -- publish
Cleanup finished.
Readme preview: ./scrap-readme.md 
Readme length is 8877 bytes, leaving 16123 bytes available (max. 25000).
GET token
UPDATE Docker Hub description using './scrap-readme.md'
200. UPDATE success.
```

### Default image README without composing

We want to publish only the main README file, which belongs to the image `accetto/ubuntu-vnc-xfce-g3`. This file does not contain any variables that require replacing.

We want to publish it to the builder repository `accetto/dev-ubuntu-vnc-xfce-g3` on Docker Hub.

We have to set the context and the target repository accordingly. We have also to set the correct name of the README file to use. By setting the option `template` to an empty string we disable composing. The environment variables values are provided by the default `secrets` file. The file size limit is the default one.

First we want to generate the preview file:

```shell
utils> ./util-readme.sh --repo accetto/dev-ubuntu-vnc-xfce-g3 --context=../docker/xfce --readme=README.md --template="" -- preview
Cleanup finished.
Readme preview: ./scrap-readme.md 
Readme length is 18090 bytes, leaving 6910 bytes available (max. 25000).
```

After checking that everything is correct we publish the final README file to Docker Hub:

```shell
utils> ./util-readme.sh --repo accetto/dev-ubuntu-vnc-xfce-g3 --context=../docker/xfce --readme=README.md --template="" -- publish
Cleanup finished.
Readme preview: ./scrap-readme.md 
Readme length is 18090 bytes, leaving 6910 bytes available (max. 25000). 
GET token
UPDATE Docker Hub description using './scrap-readme.md'
200. UPDATE success.
```

### Default project README without composing

We want to publish the default project README file to the repository `accetto/dev-ubuntu-vnc-xfce-g3`. This file is actually a README placeholder, which is published to the builder repository on Docker Hub by default.

We have to provide the correct name of the target repository. By setting the `context` and the `readme` options we choose the correct README file. By setting the option `template` to an empty string we disable composing. The environment variables values are provided by the default `secrets` file. The file size limit is the default one.

First we want to generate the preview file:

```shell
utils> ./util-readme.sh --repo accetto/dev-ubuntu-vnc-xfce-g3 --context=../docker --readme=README.md --template="" -- preview
Cleanup finished.
Readme preview: ./scrap-readme.md 
Readme length is 90 bytes, leaving 24910 bytes available (max. 25000).
```

After checking that everything is correct we publish the final README file to Docker Hub:

```shell
utils> ./util-readme.sh --repo accetto/dev-ubuntu-vnc-xfce-g3 --context=../docker --readme=README.md --template="" -- publish
Cleanup finished.
Readme preview: ./scrap-readme.md 
Readme length is 90 bytes, leaving 24910 bytes available (max. 25000). 
GET token
UPDATE Docker Hub description using './scrap-readme.md'
200. UPDATE success.
```

***

[accetto-docker-argbash-docker]: https://hub.docker.com/r/accetto/argbash-docker

[argbash-doc]: https://argbash.readthedocs.io/en/stable/index.html
