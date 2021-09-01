When using the toolchain file, `arm-gba-toolchain.cmake`, the CMake variable `GBA_TOOLCHAIN` will be defined, useful for separating GBA CMake compiles from other target platforms and architectures.
```cmake
if(GBA_TOOLCHAIN)
    # GBA specific CMake settings
elseif(OTHER_PLATFORM_OR_ARCHITECUTRE)
    # Some other platform
endif()
```
***
Several CMake functions useful for GBA development are also included with `arm-gba-toolchain.cmake`
## gba_target_sources_instruction_set( target default )
Adds compile flags to `target` sources with the `.iwram` and `.ewram` suffixes to default their target architecture to _ARM_ and _thumb_ respectively.

Applies the given `default` instruction set (either `arm` or `thumb`) to all other sources.
### Example
```cmake
gba_target_sources_instruction_set( my_thumb_executable thumb )
gba_target_sources_instruction_set( my_arm_executable arm )
```
## gba_target_object_copy( target input output {padding} )
Adds a post-build stage to `target` that performs `objcopy -O binary` to the given `input` and writes it to the given `output`
### Example
```cmake
gba_target_object_copy( my_executable "my_executable.elf" "my_executable.gba" )
```
The optional {padding} is an integer that describes the byte multiple to pad the output ROM to. This is useful for GBF, which by default searches for the GBFS signature across 256 byte increments.
## gba_target_fix( target inputOutput title gameCode makerCode version )
If `gbafix` is present: adds a post-build stage to `target` that executes `gbafix` on the given `inputOutput` file.
* `title` is a 12 character C string of the game's title
* `gameCode` is a 4 character C string of the game's code in the format `UTTD` (see [GBATEK](https://mgba-emu.github.io/gbatek/#0ach---game-code-uppercase-ascii-4-characters))
* `makerCode` is a 2 character C string identifying the commercial developer/publisher (see [GBATEK](https://mgba-emu.github.io/gbatek/#0ach---game-code-uppercase-ascii-4-characters))
* `version` is an 8 bit, unsigned integer - usually zero for first revision
### Example
```cmake
gba_target_fix( my_executable "my_executable.elf" "My Game" "ABCD" "EF" 100 )
```
## gba_target_link_runtime( target library SAVE_TYPE {savetype} BUILD_TYPE {buildtype} )
Adds the runtime library dependency (either `rom`, `multiboot`, `ereader` or `flashcart`) to the given `target`.
### Example
```cmake
gba_target_link_runtime( my_executable_rom rom )
gba_target_link_runtime( my_executable_multiboot multiboot BUILD_TYPE MinSizeRel )
gba_target_link_runtime( my_executable_ereader ereader )
gba_target_link_runtime( my_executable_rom flashcart SAVE_TYPE FLASH1M_Vnnn )
```
The optional `savetype` parameter will insert the save type string into the ROM header and modify the U code of the game ID to match the Everdrive save type format. In addition to this, the macros `__gba_save_string` and `__gba_save_id` will be defined.

The table below shows valid save types and their corresponding macros.
```
savetype        __gba_save_string   __gba_save_id
EEPROM_Vnnn     "EEPROM_Vnnn"       1
SRAM_Vnnn       "SRAM_Vnnn"         2
FLASH_Vnnn      "FLASH_Vnnn"        3
FLASH512_Vnnn   "FLASH512_Vnnn"     3
FLASH1M_Vnnn    "FLASH1M_Vnnn"      4
```
The characters `nnn` can be substituted for any other ASCII character. Official tools utilise these characters for version info, but for modern homebrew it is best to leave these as `nnn`.

When using mGBA; the `flashcart` flag with `FLASH1M_Vnnn` will allocate a FAT file system in the save file. This can be used for testing file system code with the mGBA emulator. The resulting save file in this mode can be mounted on a desktop operating system with a program such as OSFMount.

The optional `buildtype` parameter will override `CMAKE_BUILD_TYPE` for this library.
## gba_target_link_agb_abi( target BUILD_TYPE ${buildtype} )
Links gba-toolchain's `libagbabi` to the given target.

`libagbabi` comes with some GBA optimized functions, such as fast IWRAM division and IRQ handlers.

Also defines the macro `__agb_abi` for detecting the presence of `libagbabi` symbols.
### Example
```cmake
gba_target_link_agb_abi( my_executable )
```
The optional `buildtype` parameter will override `CMAKE_BUILD_TYPE` for this library.
## gba_target_link_tonc( target BUILD_TYPE ${buildtype} )
Links `tonclib` to the given target. See [coranac.com/man/tonclib](https://www.coranac.com/man/tonclib/).
### Example
```cmake
gba_target_link_tonc( my_executable )
```
### Example implementation
```c
#include <tonc.h>
```
The optional `buildtype` parameter will override `CMAKE_BUILD_TYPE` for this library.
## gba_target_link_gba_plusplus( target )
Includes `gba-plusplus` header library to the given target. See [gba-plusplus](https://github.com/felixjones/gba-plusplus).
### Example
```cmake
gba_target_link_gba_plusplus( my_executable )
```
### Example implementation
```c
#include <gba/gba.hpp>
```
## gba_target_link_maxmod( target )
Links `maxmod` to the given target. See [maxmod.devkitpro.org](https://maxmod.devkitpro.org/).
### Example
```cmake
gba_target_link_maxmod( my_executable )
```
### Example implementation
```c
#include <maxmod.h>
```
## gba_target_link_gbfs( target BUILD_TYPE ${buildtype} )
Links `gbfs` to the given target. See [pineight.com/gba/#gbfs](https://pineight.com/gba/#gbfs).
### Example
```cmake
gba_target_link_gbfs( my_executable )
```
### Example implementation
```c
typedef unsigned int u32;
typedef unsigned short u16;
#include <gbfs.h>
```
The optional `buildtype` parameter will override `CMAKE_BUILD_TYPE` for this library.
## gba_add_gbfs_target( target ... )
Adds new GBFS target named `target` with a list of files to be compiled into the GBFS archive.
### Example
```cmake
# Creates resources.gbfs txt/test.txt and gfx/image.bin
gba_target_link_gbfs( resources.gbfs "txt/test.txt" "gfx/image.bin" )
```
## gba_target_add_gbfs_dependency( target gbfsTarget )
Adds given `gbfsTarget` as a dependency to `target`. This sets up the `bin2s` to convert the `gbfsTarget` to assembly which is subsequently added as a source to `target`.
If compiling and linking `gbfsTarget` as an object is not desired then a regular `add_dependencies` can be used.
### Example
```cmake
gba_target_add_gbfs_dependency( my_executable resources.gbfs )
```
## gba_target_link_posprintf( target )
Links `posprintf` to the given target. See [danposluns.com/danposluns/gbadev/posprintf](http://danposluns.com/danposluns/gbadev/posprintf/index.html).
### Example
```cmake
gba_target_link_posprintf( my_executable )
```
Also defines the macro `__posprintf` for detecting the presence of `posprintf` symbols.
## gba_target_append_gbfs( target gbfs input )
For the given target, appends the given gbfs file to the input binary file.
### Example
```cmake
gba_target_append_gbfs( my_executable my_gbfs_file.gbfs my_rom_file.gba )
```
The input binary file is modified. It is recommended to first pad the binary to a 256 byte boundary with `gba_target_object_copy` (see above) to accommodate the default GBFS signature search stride.
## gba_target_archive_dotcode( target input output region {title} )
For the given target, archive `input` into a dotcode bitmap image file named `output` with the desired `region`. An optional `title` can be provided for the e-reader loader to display.

Valid regions are:
* `original` (currently not supported, requires some Z80 code)
* `non-japan` for international e-readers
* `japan-plus` for Japanese e-reader+
* `raw` for pure data e-reader cards: intended for sending e-reader data to a second GBA
### Example
```cmake
gba_target_archive_dotcode( my_executable my_executable.gba my_executable non-japan "My Exectuable" )
```
## gba_external_project_add( name {options} )
Similar to `ExternalProject_Add`, but the CMake toolchain file is set to gba-toolchain's. Ideal for GBA subprojects, such as an embedded multiboot ROM.

Options are:
|Option|Type|Required|Description|
|------|----|--------|-----------|
|SOURCE_DIR|One|Yes|Path to the external project's directory that contains its `CMakeLists.txt` file|
|BINARY_DIR|One|Yes|Path to where the external project will be built|
|INSTALL_COMMAND|Variadic|No|Command to be ran after project is built. For example: copying the output binary to another directory|
|CMAKE_COMMAND|Variadic|No|The CMake command tool used to build this external project. By default the parent project's `{CMAKE_COMMAND}` is used|
|CMAKE_ARGS|Variadic|No|Additional CMake arguments for external project. This can be used to forward arguments such as `${CMAKE_BUILD_TYPE}`|
|CMAKE_CACHE_ARGS|Variadic|No|Similar to above, but for toolchain arguments. The parent project's `${CMAKE_TOOLCHAIN_FILE}` is implicitly inserted into this argument. These arguments cannot be overridden.|
|CMAKE_CACHE_DEFAULT_ARGS|Variadic|No|Similar to above, however these arguments may be overridden.|

### Example
```cmake
gba_external_project_add( my_multiboot_rom
    SOURCE_DIR "${CMAKE_SOURCE_DIR}/my_multiboot_rom"
    BINARY_DIR "${CMAKE_BINARY_DIR}/my_multiboot_rom"
    INSTALL_COMMAND ${CMAKE_COMMAND} -E copy "${CMAKE_BINARY_DIR}/my_multiboot_rom/my_multiboot_rom.mb" "${CMAKE_BINARY_DIR}"
    CMAKE_CACHE_ARGS
        -DUSE_CLANG:BOOL=${USE_CLANG}
    CMAKE_ARGS
        -DCMAKE_BUILD_TYPE=${CMAKE_BUILD_TYPE}
)
add_dependencies( my_gba_rom my_multiboot_rom )
```