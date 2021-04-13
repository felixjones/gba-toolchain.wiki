
This tutorial is written against CLion version 2021.1

# Preparing environment

On Windows, the MingGW Toolchain makes a good enough base for gba-toolchain, so for this tutorial on Windows we will begin by installing MinGW http://mingw-w64.org/

If you're not on Windows, then whatever Make based toolchain CLion hands you will do perfectly fine.

## Download gba-toolchain

Download and extract gba-toolchain to a directory accessible by your CLion installation.

# Compile a Sample

Copy one of the sample projects from inside gba-toolchain (either `cplusplus` or `tonclib`) into a directory accessible by CLion. The samples make a good starting point for a first gba-toolchain project, however they are not necessary for creating a project, we're only really interested in the CMakeLists.txt file.

Open the sample with CLion.

## Setting up the Toolchain

CLion will display the Open Project Wizard:

![CLion Open Project Wizard](https://user-images.githubusercontent.com/1824671/114630606-45468900-9cbb-11eb-9b57-c69c36a077e8.png)

Click the `Manage Toolchains...` button in blue.

![CLion Toolchains](https://user-images.githubusercontent.com/1824671/114630842-b4bc7880-9cbb-11eb-88e0-d89a0764fc54.png)

Add a new MinGW toolchain and point it to your MinGW directory. The make, compiler and GDB will fill itself out.

Back on the Open Project Wizard, select the toolchain we just created

![CLion Open Project Wizard](https://user-images.githubusercontent.com/1824671/114631064-32808400-9cbc-11eb-8d6a-4ef6965d732e.png)

Now the important part: Set the CMake options to point to the gba-toolchain's `arm-gba-toolchain.cmake` file
```
-DCMAKE_TOOLCHAIN_FILE=/my/path/to/extracted/gba/toolchain/gba-toolchain/arm-gba-toolchain.cmake
```
This is the crucial part that ties everything together, so double check it.

Once you click `OK` the CMake project will load in CLion, which will trigger the scripts for gba-toolchain to download the compiler dependencies. Make yourself a coffee, click the CMake messages tab at the bottom and watch the progress.

## Compile!

Once everything has settled, select Build then Build Project from the menu to compile the example.

I recommend you browse the sample's sources in the project tree and inspect the CMakeLists.txt file to get a feel for everything

# Setting up GDB & mGBA debugging

## Set correct gdb

Open up `Settings` and expand `Build, Execution, Deployment`, click the `Toolchains` section to get back to where you created the toolchain.

Change the debugger from whatever the build in debugger is to `arm-none-eabi-gdb` found in `gba-toolchain/arm-gnu-toolchain/bin/arm-none-eabi-gdb`

## Create debug configuration

Expand the configurations in the top right of CLion and click `Edit Configurations...`

Add a new `Embedded GDB Server` configuration from the `+` button.

![Run/Debug Configurations](https://user-images.githubusercontent.com/1824671/114631714-6f00af80-9cbd-11eb-9c11-8d21ce8f0d06.png)

Fill out the new configuration as such:

![Run/Debug Configurations](https://user-images.githubusercontent.com/1824671/114632023-0bc34d00-9cbe-11eb-9f64-8652c257615d.png)

Important parts:
* 'target remote' args is the mGBA GDB-server address and port, which by default is 2345
* GDB Server must point to your mGBA executable
* GDB Server args should have `-g` to tell mGBA to wait for GDB to connect, and it should have the name of the elf file being compiled (find this in the cmake build directory)
* Working directory is where the elf can be found

(You can also set the GDB executable here if you don't want to set it in your toolchain settings).

## Set a breakpoint

Expand the project tree in CLion, then open up the main source file of the sample you chose (main.cpp in my case). Drop a break point on the first line inside `main`, then click debug and away you go.

If something went wrong, double check all your directories are correct. Make sure you have the latest mGBA. Make sure gba-toolchain downloaded the dependencies (try reloading the CMake project).

mGBA doesn't always like ELF files when the BIOS boot isn't skipped. If you have issues loading the elf, then check the skip BIOS animation option in mGBA.

# GBAFix

GBAFix requires a host compiler to build (GCC, Clang).

# What next?

Open your project's CMakeLists.txt and then check out the available CMake functions: https://github.com/felixjones/gba-toolchain/wiki/CMake-Functions-(2.0.0)