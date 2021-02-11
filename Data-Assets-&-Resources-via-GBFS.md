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
The GBFS binary target needs to be added as a dependency to a CMake target to automatically compile and link the assets:
```cmake
gba_target_add_gbfs_dependency( ${MY_TARGET} "my_assets_data.gbfs" )
```
This will automatically use `bin2s` to compile and link the gbfs binary to the target.

# Using GBFS
## Via symbol
Bin2s creates symbols based on the filename of each asset, so with the above example two symbols are created:
```c
const char * const path_to_my_file_bin;
const int path_to_my_file_bin_len;

const char * const path_to_other_thing_txt;
const int path_to_other_thing_txt_len;
```
## Via ROM appending
As of this writing, automatic appending of GBFS dependencies is not yet implemented, however it can still be done manually as detailed in the GBFS readme.txt

The GBFS header is available and it can be used with the `__rom_end` symbol:
```c
#include <gbfs.h>

extern void * const __rom_end; // End of ROM

const GBFS_FILE * gbfsFile = find_first_gbfs_file( __rom_end );
```