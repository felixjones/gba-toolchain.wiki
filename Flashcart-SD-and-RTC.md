Linking the `libflashcart` runtime with `gba_target_link_runtime( ${MY_TARGET} flashcart )` will enable flashcart detect (as well as mGBA detection). As of this writing, only the Everdrive and EZ Flash Omega (DE included) flashcarts work, along with mGBA.

Setting the save-type to `FLASH1M_Vnnn` and using mGBA will allocate a FAT file system in the flash 1M save file. This is useful for testing file system code.

Example: `gba_target_link_runtime( ${MY_TARGET} flashcart FLASH1M_Vnnn )`

The RTC chip is an `S-3511A REAL-TIME CLOCK`.

# Available APIs

The C `FILE` stream library is available: https://en.cppreference.com/w/c/io

The C `<time.h>` is available: https://en.cppreference.com/w/c/chrono/time

`<dirent.h>` is used for directory querying: https://pubs.opengroup.org/onlinepubs/7908799/xsh/dirent.h.html

`_gettimeofday` is used for real-time clock (RTC): https://pubs.opengroup.org/onlinepubs/009604599/functions/gettimeofday.html

`mkdir` for creating directories on the SD: https://pubs.opengroup.org/onlinepubs/009695399/functions/mkdir.html

`utimes` for setting the last modification date of a file or directory: https://pubs.opengroup.org/onlinepubs/009695399/functions/utimes.html Note: only the second structure in `struct timeval times[2]` is used (`times[1]`) as last access time is not available.

The non-standard `settimeofday` is available for setting the real-time clock (RTC): https://linux.die.net/man/2/settimeofday

# Accessing file system

The SD card is mounted at location "sd:/", however "0/" also works, as does omitting the device name entirely.

## Directory attributes

The following directory bit-field attributes are defined in the libflashcart `<dirent.h>` implementation:

|Attribute|Bit|Hex|Meaning|
|---|---|---|---|
|AM_RD0|0|0x00|Read only|
|AM_HID|1|0x02|Hidden|
|AM_SYS|2|0x04|System|
|AM_DIR|4|0x10|Directory|
|AM_DIR|5|0x20|Archive|

These bits are accessed in the `struct dirent` field `fattrib`.

# Examples

## Incrementing a number in a file

```c
#include <stdio.h>

int main( int argc, char * argv[] ) {
    int number = 0;

    FILE * file = fopen( "file.txt", "r" );
    if ( file ) {
        fscanf( file, "%d", &number );
        fclose( file );

        number += 1; // Increase the number        
    }

    file = fopen( "file.txt", "w" );
    if ( file ) {
        fprintf( file, "%d", number );
        fclose( file );
    }

    while ( 1 ); // Loop forever
}
```

## Iterating directories

```c
#include <dirent.h>

int main( int argc, char * argv[] ) {
    DIR * const dirp = opendir( "sd:/" );

    struct dirent * dp;
    do {
        if ( ( dp = readdir( dirp ) ) != NULL ) {
            if ( dp->fattrib & AM_DIR ) {
                // Found a directory
            }
        }
    } while ( dp != NULL );

    closedir( dirp );

    while ( 1 ); // Loop forever
}
```

## Reading the current date & time

```c
#include <time.h>

int main( int argc, char * argv[] ) {
    time_t theTime = time( NULL );
    const char * timeCString = ctime( &theTime );

    // Write the date & time to a file
    FILE * file = fopen( "last access time.txt", "w" );
    if ( file ) {
        fputs( timeCString, file );
        fclose( file );
    }

    while ( 1 ); // Loop forever
}
```

## Setting the current date & time

```c
#include <sys/time.h>

int main( int argc, char * argv[] ) {
    struct tm date;

    // 10:30:00
    date.tm_sec = 0;
    date.tm_min = 30;
    date.tm_hour = 10;

    // 21st March 2001
    date.tm_mday = 21; 
    date.tm_mon = 2;
    date.tm_year = 2001 - 1900;

    date.tm_isdst = 0;

    // Convert date to UNIX time
    struct timeval tv;
    tv.tv_usec = 0;
    tv.tv_sec = mktime( &date );

    // Set RTC to UNIX time
    settimeofday( &tv, NULL );

    while ( 1 ); // Loop forever
}
```

# Disable file double buffering

Unfortunately, the C file streams API buffers file writing by default. This is usually desirable to batch multiple file read/writes and prevent excessive SD card access that could reduce the lifetime of an SD card, however the underlying FatFs library also buffers SD card accesses for exactly the same reason. This results in two 512 byte buffer pages.

The C file stream buffer can be disabled for each individual `FILE` stream as such:
```c
#include <stdio.h>

FILE * file = ...
setvbuf( file, NULL, _IONBF, 0 ); // Disable C FILE stream buffering
fprintf( file, "Hello, world!" ); // This is still a buffered write via FatFs

fclose( file ); // FatFs commits writes on stream close
```

# Limits

4 open file streams, 4 open directory entries. This limitation is arbitrary within `libflashcart` and may change.

`IME` is disabled during file and RTC operations to prevent interrupts from corrupting the SD card or invalidating the RTC state.

# Memory consumption

Varying amounts of EWRAM is allocated depending on the flashcart type in use. The mGBA Flash1M FAT requires functions to be in WRAM, so a section of EWRAM is allocated for those functions. Everdrive has some global variables to track state, as well as its SD response code buffer, so a small amount of EWRAM is also allocated for that. Finally, the Everdrive CRC16 functions require 512 bytes of storage, which is temporarily allocated in EWRAM during the lifetime of that function. EWRAM allocations are handled by `_sbrk`. EZ Flash Omega routines are all in IWRAM.