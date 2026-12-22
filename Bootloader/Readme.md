Replacement for the existing bootloader if needed (I was using DFU to flash my board and removed the bootloader at one point).  This allows you to place a firmware.bin file on a FAT32 formatted SD Card to flash a new grblHAL version.  
If using the online web tools https://svn.io-engineering.com:8443/?driver=STM32H7xx&board=BTT%20Scylla%20H723  make sure you select the STM32H7 Bootloader version.
This offsets the firmware below the bootloader location in flash otherwise you will overwrite the bootloader. 

The original version of the bootloader used for this was found here.  https://github.com/gloomyandy/RRFBuild/tree/50e4927a8629842046c65d51ffe8ae79550da598/releases/3.6.3/bootloader
I had ChatGPT modify it so that it worked with grblHAL firmware.
