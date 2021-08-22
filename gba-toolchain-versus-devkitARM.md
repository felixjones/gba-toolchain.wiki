gba-toolchain is an alternative to the devkitARM toolchain.

The table below compares some features between gba-toolchain and devkitARM.

||[gba-toolchain](https://github.com/felixjones/gba-toolchain)|[devkitARM](https://devkitpro.org/wiki/Getting_Started)|
|-|-|-|
|Build system|[CMake](https://cmake.org/)|makefiles|
|Package manager|None (all dependencies downloaded through CMake)|[pacman](https://github.com/devkitPro/pacman)|
|Toolchain|[GNU ARM Embedded Toolchain](https://developer.arm.com/tools-and-software/open-source-software/developer-tools/gnu-toolchain/gnu-rm) using Binutils & Newlib|[Binutils](https://github.com/devkitPro/binutils-gdb) & [Newlib](https://github.com/devkitPro/newlib)|
|Compiler support|GCC & Clang|GCC|
|AArch64|✔️|✔️|
|32-bit Windows|✔️|❌ (msys2 is 64-bit only)|
|License|[zlib](https://github.com/felixjones/gba-toolchain/blob/master/LICENSE.md)|Unclear in many cases|
|IDE support|Any CMake compatible IDE (such as VSCode, CLion) or [Generator](https://cmake.org/cmake/help/latest/manual/cmake-generators.7.html)|Any makefile compatible IDE|
|gbafix|Compiled from devkitPro's [gba-tools](https://raw.githubusercontent.com/devkitPro/gba-tools/master/src/gbafix.c)|[gba-tools](https://raw.githubusercontent.com/devkitPro/gba-tools)|
|[tonclib](https://github.com/devkitPro/libtonc)|✔️|✔️|
|[Butano](https://github.com/GValiente/butano)|❌ Requires compiling separately|✔️|
|[libgba](https://github.com/devkitPro/libgba)|Compatible, not provided|✔️|
|[gba-plusplus](https://github.com/felixjones/gba-plusplus)|✔️|Compatible, not provided|
|[maxmod](https://github.com/devkitPro/maxmod)|✔️|✔️|
|[gbfs](http://www.pineight.com/gba/#gbfs)|✔️ (with [GBFS CMake functions](https://github.com/felixjones/gba-toolchain/wiki/Data-Assets-&-Resources-via-GBFS))|✔️ ([gba-tools](https://raw.githubusercontent.com/devkitPro/gba-tools))|
|[agbabi](https://github.com/felixjones/agbabi)|✔️|Compatible, not provided|
|[posprintf](http://danposluns.com/danposluns/gbadev/posprintf/index.html)|✔️|Compatible, not provided|
|[libfat](https://github.com/devkitPro/libfat)|Compatible, not provided|✔️|
|Everdrive & EZ Flash Omega SD card support|✔️|Not provided|
|e-reader support|✔️ (dot-code generator, data codes, US & JP regions)|❌ (linker-script possibly broken & no dot-code generator)|
|multiboot support|✔️|✔️|

gba-toolchain's strength is that it uses CMake throughout, providing all the benefits of CMake but with the addition of [CMake functions](https://github.com/felixjones/gba-toolchain/wiki/CMake-Functions) that makes GBA project development much more powerful.

CMake is incredibly powerful and is supported directly in modern IDEs such as VSCode, Visual Studio and CLion. It can also be used to generate makefile projects (which could then be used with devkitARM) as well as project files for many IDEs.