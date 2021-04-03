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
As of this writing, automatic appending of GBFS dependencies is not yet implemented, however it can still be done manually as detailed in the GBFS readme.txt

The GBFS header is available and it can be used with the `__rom_end` symbol:
```c
extern void * const __rom_end; // End of ROM

typedef unsigned short u16;
typedef unsigned int u32;
#include <gbfs.h>

int main() {
  const GBFS_FILE * gbfsFile = find_first_gbfs_file( __rom_end );
  const void * myFile = gbfs_get_obj( gbfsFile, "path/to/my/file.bin", NULL );
}
```