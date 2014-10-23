This is a installation guide for using/testing Stateline locally. For a guide on setting up Stateline in a cluster, see the [Cluster Deployment Guide](). This guide assumes that you are using Linux (other operating systems are currently not supported).

# Prerequisites
This guide assumes you have [GCC](https://gcc.gnu.org/) (>= 4.8.2), [CMake](http://www.cmake.org/) (>= 2.8) and [git](http://git-scm.com/).

# In-source build
If you are not contributing to Stateline, then you can install Stateline by running the following:

```sh
$ git clone https://github.com/NICTA/stateline.git
$ cd stateline/prereqs
$ ./buildPrereqs
$ cd ..
$ mkdir build && cd build
$ ./build.sh
$ make
$ make test
```

To see if you've installed it correctly, you can run all the tests with `make run-test-all`.

Note that this will add a lot of untracked files to your git repository. If you are contributing code to Stateline, we recommend using out-of-source build.

# Out-of-source build
We recommend using out-of-source build so build files and dependencies don't clutter up your git repository.

## Downloading Stateline
Currently, the only way to obtain Stateline is to clone the GitHub repository. Run this in the directory that you want to download the Stateline source code:

```sh
$ git clone https://github.com/NICTA/stateline.git
```

## Dependencies
There is a simple [shell script](https://github.com/NICTA/stateline/prereqs/buildPrereqs.sh) that automatically downloads and builds the necessary dependencies. If you already have all the [dependencies](https://github.com/NICTA/stateline/prereqs/README.md), you may skip this step. If you want to use the script to install all the dependencies, create a new directory to install the dependencies and copy over the shell script to that directory. Then, just run `./buildPrereqs.sh` and it should automatically download and install the dependencies.

If you want to install the dependencies manually, see the prereqs [README](https://github.com/NICTA/stateline/prereqs/README.md).

## Building from source
Once the prerequisites are built, make a new folder where you want to build Stateline and copy over the [build script](https://github.com/NICTA/stateline/build.sh).

Then, edit the `build.sh` file and modify `STATELINE_SOURCE_DIR` and `PREREQ_DIR` to point to your Stateline git repository folder and to where you've installed the dependencies, respectively. Finally, run `./build.sh && make` which should start building Stateline.