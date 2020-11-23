**Not available as of 2.0.0**
***

The sample project's `CMakeLists.txt` contains scripts for compiling and linking binary data within the `data/` directory.

The structure for the data directory is:
```
data/
    rom/
    ewram/
    iwram/
```
Any files within these folders will be compiled and linked to the sections corresponding with the folder names: rom to ROM, ewram to EWRAM, iwram to IWRAM.

The script exposes the data as C symbols in the following format:
`_*section*_binary_*path*_*extension*_(start/end/size)`

So `image.bin` in the rom folder will produce the C symbols:
```c
extern char _rom_binary_image_bin_start[];
extern char _rom_binary_image_bin_end[];
extern size_t _rom_binary_image_bin_size;
```
And `palette.pal` in the iwram folder will result in:
```c
extern char _iwram_binary_palette_pal_start[];
extern char _iwram_binary_palette_pal_end[];
extern size_t _iwram_binary_palette_pal_size;
```