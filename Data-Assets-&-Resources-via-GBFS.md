GBFS is a file system library created by Damian Yerrick for GBA projects. [GBFS homepage](http://www.pineight.com/gba/#gbfs)

It can be added to a gba-toolchain CMake target with:
```cmake
gba_target_link_gbfs( ${MY_TARGET} )
```

# Adding files
GBFS compiles provided files into a binary, which can then be linked to your target.

A GBFS binary target can be created as such:
```cmake
gba_add_gbfs_target( "my_assets_data.gbfs"
    "path/to/my/file.bin"
    "path/to/other/thing.txt"
    # Path to additional files
    # etc, etc
)
```
# Using GBFS
## Via symbol
The GBFS binary target needs to be added as a dependency to a CMake target to automatically compile and link the assets:
```cmake
gba_target_add_gbfs_dependency( ${MY_TARGET} "my_assets_data.gbfs" )
```
This will automatically use `bin2s` to compile and link the gbfs binary to the target.

Bin2s creates symbols based on the filename of the binary target, so with the above example the symbols created are:
```c
extern const GBFS_FILE my_assets_data_gbfs;
extern const int my_assets_data_gbfs_len;
```
And used as such:
```c
typedef unsigned short u16;
typedef unsigned int u32;
#include <gbfs.h>

extern const GBFS_FILE my_assets_data_gbfs;

int main() {
  const void * myFile = gbfs_get_obj( &my_assets_data_gbfs, "path/to/my/file.bin", NULL );
}
```
## Via ROM appending
The GBFS binary target needs to be appended to end of the ROM. By default GBFS' `find_first_gbfs_file` searches in increments of 256 bytes, so the ROM must be padding to the next 256 byte boundary, achievable with an optional argument for `gba_target_object_copy`:
```cmake
gba_target_object_copy( ${MY_TARGET} "${MY_TARGET}.elf" "my_output_rom.gba" 256 )
gba_target_append_gbfs( ${MY_TARGET} "my_assets_data.gbfs" "my_output_rom.gba" )
```
The contents of "my_assets_data.gbfs" are now appended to "my_output_rom.gba".

The GBFS header is available and it can be used with the `__rom_end` symbol:
```c
extern void * const __rom_end; // End of ROM

typedef unsigned short u16;
typedef unsigned int u32;
#include <gbfs.h>

int main() {
  const GBFS_FILE * gbfsFile = find_first_gbfs_file( &__rom_end );
  const void * myFile = gbfs_get_obj( gbfsFile, "path/to/my/file.bin", NULL );
}
```
# Recommended setup
Ideally the GBFS archive would be linked as a symbol: this produces the smallest sized ROM and avoids the `find_first_gbfs_file` (which may take some time to locate the GBFS files).

However, this isn't an ideal solution for artists who may prefer a to rapidly iterate their content without the need to recompile and link source files. During project development, it is probably beneficial to use the ROM appending technique, however the appending technique does not work for ELF builds, which are typically used for debugging.

One way to achieve this flexibility is with a CMake switch:
```cmake
option( GBFS_APPEND "Append GBFS asset file" OFF )
# ...
gba_target_object_copy( ${MY_TARGET} "${MY_TARGET}.elf" "my_output_rom.gba" 256 )
if( ${GBFS_APPEND} )
    gba_target_append_gbfs( ${MY_TARGET} my_assets_data.gbfs "my_output_rom.gba" )
    target_compile_definitions( ${MY_TARGET} PRIVATE GBFS_APPEND=1 )
else()
    gba_target_add_gbfs_dependency( ${MY_TARGET} my_assets_data.gbfs)
endif()
```
By defining `-DGBFS_APPEND=YES` the macro `GBFS_APPEND` is defined and can be used as such:
```c
#if defined( GBFS_APPEND )
extern void * const __rom_end;
#else
extern const GBFS_FILE my_assets_data_gbfs;
#endif

/* ... */

#if defined( GBFS_APPEND )
const GBFS_FILE * gbfsFile = find_first_gbfs_file( &__rom_end );
#else
const GBFS_FILE * gbfsFile = &my_assets_data_gbfs;
#endif

/* Use gbfsFile as normal */
```
This allows `GBFS_APPEND` to be used as a switch for artist asset creation builds and debug/release builds.

Additional tools are required for artists to extract, modify and re-append the GBFS binary.