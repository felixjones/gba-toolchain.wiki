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
## gba_target_object_copy( target input output )
Adds a post-build stage to `target` that performs `objcopy -O binary` to the given `input` and writes it to the given `output`
### Example
```cmake
gba_target_object_copy( my_executable "my_executable.elf" "my_executable.gba" )
```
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
## gba_target_link_runtime( target library )
Adds the runtime library dependency (either `rom` or `multiboot`) to the given `target`.
### Example
```cmake
gba_target_link_runtime( my_executable_rom rom )
gba_target_link_runtime( my_executable_multiboot multiboot )
```
## gba_target_link_agb_abi( target )
Links gba-toolchain's `libagbabi` to the given target.

`libagbabi` comes with some GBA optimized functions, such as fast IWRAM division and IRQ handlers.
### Example
```cmake
gba_target_link_agb_abi( my_executable )
```
## gba_target_link_tonc( target )
Links `tonclib` to the given target. See [coranac.com/man/tonclib](https://www.coranac.com/man/tonclib/).
### Example
```cmake
gba_target_link_tonc( my_executable )
```
### Example implementation
```c
#include <tonc.h>
```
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