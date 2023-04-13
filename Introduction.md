# Introduction

## Crash course on how the Horizon OS loads executables 
There's two primary filesystems in Nintendo Switch games, `romfs` and `exefs`. `romfs` contains all of the game's resources, while `exefs` contains all the static executables. Nintendo created their own container for static executables, [NSO](https://switchbrew.org/wiki/NSO). The `exefs` is a very simple filesystem, and contains the following files:
| Name      | Description                                                                       | Present in applications   | Present in sysmodules | Present in applets|
|-----------|-----------------------------------------------------------------------------------|---------------------------|-----------------------|-------------------|
| `rtld`    | Handles initialization of all the other modules and handling the dynamic linking. | Yes                       | No                    | No                |
| `main`    |  The main executable, what is doing all primary goal of the program.              | Yes                       | Yes                   | Yes               |
| `subsdkX` | Additional libraries that the developers added. These are provided by Nintendo to add additional features, such as multimedia decoding or an OpenGL wrapper.  | Yes | No | No |
| `sdk`     | Where the core SDK functions live. This is the interface everything else uses to interface with the OS. | Yes | No | No |

In further documentation and in the library, these will be referred to as "modules". As noted in the table for in applets/sysmodules, it's expected everything is statically linked into a single exectuable, `main`.

exlaunch gets execution in a process by being added as an additional executable, which both [Atmosphère](https://github.com/Atmosphere-NX/Atmosphere) and emulators support. In applications, the compiled NSO is named `subsdk9`, so it has the least likelyhood of overlapping an existing `subsdk`. One could rename this to have multiple exlaunch instances working together if desired (although, this could result in undefined behavior). In sysmodules/applets, the compiled NSO is named `rtld`.

Skimming over many details, the `Loader` service will take all the executables in the `exefs` of the launching program and maps them __back to back__ and __sequentially__ at some randomized address in virtual memory. Then, the process is started and `rtld` handles everything else. `rtld` then finds all the other modules, and drives all the initialization. exlaunch uses `rtld` initializing it's module as it's opportunity to run it's own code. This ends up executing the `exl_main` function in `main.cpp`. This is where the user is able to begin manipulating the process as they see fit.

## Project organization
Going over the general structure of the project:
* `build/` just contains build artifacts.
* `deploy/` contains the final produced build ready to copy to the exefs mods folder on your SD card/emulator. Copying can be automated by the build system, as you can read later. 
* `misc/` contains various build scripts and toolchain files needed to build the process.
* `source/lib/` contains the provided exlaunch library. This does not need modified unless you want to deliberately change/extend exlaunch.
* `source/nn/` contains `nnSdk` headers for use when that executable is available to dynamically link to, in applications.
* `source/program/` is where general user code is.
* `source/` can contain other folders, for example for other submodules and libaries, and they will be included/linked as well. Although at the moment, translation unit names must globally unique.
* Rest of the notable files are configuration and will be covered in a further section.

# Setup
## devkitPro
First, this project depends on [devkitPro](https://devkitpro.org/wiki/Getting_Started). In specific, you'd want to install this and then install the `switch-dev` package via `(dkp-)pacman`. On Windows, I personally recommend installing this in [WSL](https://learn.microsoft.com/en-us/windows/wsl/install), although the provided Windows MSYS installer should work as well.

## Configuration
After cloning the repo, you're ready to configure it to what you need. There's a few files that are important to note:
* `config.mk`, used to define various options relating to the build system.
* `config.json`, which defines the outputed NPDM. This often hardly ever needs configuration beyond the title ID, but there is one exception:
    * Some games (in particular, ones that use newer nnSdks) rely on the `SystemResourceSize` in the NPDM to be a particular value. You can recognize this being an issue if the call stack of the game aborting refers to `VammManager`. In this scenario, you must add `system_resource_size` to the .json and have the value match what's in the original game's NPDM. You can peek into it in a hex editor and [get the value](https://switchbrew.org/wiki/NPDM).
* `setting.hpp`, which defines settings related to the exlaunch library. The defaults should work initially but you may want to adjust them later. (TODO: probably better explain these.)

Primary thing to adjust in these files is the title ID to match the game you're targetting.

## First run
After configuration, the code is mostly ready to go. Although, the example hook tries to hook `nn::oe::SetCopyrightVisibility`, which is not in older games. If you experience crashes, you may want to remove this hook or just start writing your own to ensure things are working.

## Deploying
The build system provides two deployment methods, for either: 
* Consoles running [Atmosphère](https://github.com/Atmosphere-NX/Atmosphere) and some sort of FTP server, such as [sys-ftpd](https://github.com/cathery/sys-ftpd).
* [Ryujinx](https://github.com/Ryujinx/Ryujinx/).

The settings related to these (such as the console IP or Ryujinx path) are in `config.mk`.
The build targets `deploy-ftp` or `deploy-ryu` can be used to automatically copy the compiled executable to where it needs to be to apply.