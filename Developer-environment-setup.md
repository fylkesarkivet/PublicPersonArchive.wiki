# Development environment setup

This document will describe how to setup the development environment and make the person archive run on it.

This guide will describe the setup on a PC running the [Microsoft Windows 10 Pro](https://en.wikipedia.org/wiki/Windows_10) operating system, but it is also possible to set it up in other environments as the integrated development environment (IDE) program, [Visual Studio 2017](https://visualstudio.microsoft.com/vs/), supports other platforms as well.

## Install Visual Studio 2017

Fist thing, install the IDE [Visual Studio 2017](https://visualstudio.microsoft.com/vs/). Microsoft offer different editions. The person archive was developed on the Professional edition and this guide will use it. The Community edition is a free alternative that should work just as fine.

## Download source code

Clone the project to your local computer from our public GitHub repository:

```HTTP
https://github.com/fylkesarkivet/PublicPersonArchive
```

## Open and build

* Right click on your Visual Studio shortcut and click on `Run as administrator`.
* Open the solution file `PersonArchive.sln` from within Visual Studio.

Visual Studio will load the solution and automatically start downloading its dependencies.

* After Visual Studio is done loading dependencies, make sure the solution build. This is done by right clicking the solution `PersonArchive` and click `Build Solution`.

The solution should build without errors.

## Create local database

TODO describe

## Add Azure Search credentials

TODO describe

## Set file path for RDF Turtle files

TODO describe