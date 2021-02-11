# Install MSYS2
MSYS2 installation guide: https://www.msys2.org/wiki/MSYS2-installation/

Both 32-bit and 64-bit versions are available for Windows:    
[Download latest MSYS2 for Windows 64-bit](http://repo.msys2.org/distrib/msys2-x86_64-latest.exe)    
[Download latest MSYS2 for Windows 32-bit](http://repo.msys2.org/distrib/msys2-i686-latest.exe)

# Setup MSYS2
Open the MSYS2 terminal.

## Install dependencies
Run the following command to download and install all dependencies:
```sh
pacman -S cmake unzip gcc make
```
* cmake - gba-toolchain is built around this
* unzip - tool for extracting .zip files via MSYS2 terminal
* gcc - GNU compiler collection, for host compiling [gbafix](https://raw.githubusercontent.com/devkitPro/gba-tools/master/src/gbafix.c)
* make - in this tutorial, cmake will output UNIX makefiles

## Download gba-toolchain
Run the following command to download the latest version of gba-toolchain:
```sh
wget -O gba-toolchain-master.zip https://github.com/felixjones/gba-toolchain/archive/master.zip
```
### Extract gba-toolchain
Run the following command to extract, remove and rename the latest version of gba-toolchain:
```sh
unzip gba-toolchain-master.zip && rm gba-toolchain-master.zip && mv gba-toolchain-master gba-toolchain
```

# Build tonclib sample
Move into the tonclib sample directory:
```sh
cd gba-toolchain/samples/tonclib
```
Create and enter a `build` directory:
```sh
mkdir build && cd build
```
CMake generated files will be stored here.
## Generate makefile with CMake
```sh
cmake -DCMAKE_TOOLCHAIN_FILE=../../../arm-gba-toolchain.cmake ..
```
The `../../../arm-gba-toolchain.cmake` can be changed to an absolute path, allowing you to have your project files stored separately from the gba-toolchain.    
From the `build` directory, the `..` at the end tells CMake to target the parent directory (`samples/tonclib/`)

The CMake command will take a while the first time it is ran as it downloads all the tools and dependencies.

## Compile tonclib sample
Move out of the `build` folder, back into the tonclib folder:
```sh
cd ..
```
make can now be used to compile the sample:
```sh
make all
```
Once everything is built, you should have `tonclib.gba` ready.

Inspect the `main.c` file and `CMakeLists.txt` file of the tonclib sample to get started, remember to regenerate the makefile with CMake when you add sources.

# Use Clang (optional)
Download and install clang:
```sh
pacman -S clang
```
Now the flag `-DUSE_CLANG=ON` can be used with CMake to generate a makefile that will build with clang:
```sh
cmake -DCMAKE_TOOLCHAIN_FILE=../../../arm-gba-toolchain.cmake -DUSE_CLANG=ON ..
```
And run `make all` back in the `samples/tonclib/` directory to build with clang.