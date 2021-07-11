This is a brief guide on the directory layout of `aruw-mcb`.

## .`gitlab`

Contains the
[CI](https://gitlab.com/aruw/controls/aruwlib/-/wikis/Definitions#continuous-integration-ci) Docker
image and build tools.

## `.vscode`

Contains VSCode project settings and tasks for building code through the VSCode interface.

## `aruw-mcb-project`

The project folder contains all C++ source code, as well as some periphery build files and
[HAL](https://gitlab.com/aruw/controls/aruwlib/-/wikis/Definitions#hardware-abstraction-layer-hal)
generation tools.

- **`aruw-mcb-project/modm`:** Contains generated modm build tools and HALs that are used when
  building code to be deployed to the
  [MCB](https://gitlab.com/aruw/controls/aruwlib/-/wikis/Definitions#main-control-board-mcb).
- **`aruw-mcb-project/robot-type`:** Auto-generated file specifying the current robot we are
  targeting.
- **`aruw-mcb-project/sim-modm`:** Contains generated modm build tools and HALs that are used when
  building code to be ran on the [hosted
  target](https://gitlab.com/aruw/controls/aruwlib/-/wikis/Definitions#hosted-target).
- **`aruw-mcb-project/src`:** Contains all source code (not including any hosted [unit
  tests](https://gitlab.com/aruw/controls/aruwlib/-/wikis/Definitions#unit-tests)).
  - **`aruw-mcb-project/src/aruwlib`:** See the [definition
    here](https://gitlab.com/aruw/controls/aruwlib/-/wikis/Definitions#aruwlib)
  - **`aruw-mcb-project/src/aruwsrc`:** Contains robot specific code that may change from year to
    year.
- **`aruw-mcb-project/test`:** Contains all hosted unit tests. The structure of this directory
  should mirror `src`, with the exception of additional mock and fake code that may be needed for
  unit tests.

## `docs`

Contains all the relevant information necessary for building the generated documentation using
[Exhale](https://exhale.readthedocs.io/en/latest/).

## `isolated-deploy`

Contains information on how to standalone deploy to the MCB via [Openocd](http://openocd.org/). This
is useful for when someone does not have a build environment on their machine.

## `modm`

A submodule (embedded git repository) of [`modm`](https://github.com/modm-io/modm), used during code
generation.

## `scripts`

Contains python and shell scripts that are either useful for developers or are used during CI
builds.
