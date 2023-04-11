# Welcome to the doslist wiki!

This is a small 386 assembler app I wrote back in the 90s to replace the MSDOS "dir" function which is really slow.  This implementation uses direct screen access to speed up the output and is only meant to work with MSDOS 3.0 - 6.22 .  It also adds a host of neat features that are useful for users & developers alike.  It may work on MSDOS 7.x+ but it doesn't support long filenames.

# Features
* Filetype coloring
* Smart sorting
* Separates directories from files
* Tree-like Directory structure listing
* View Master Boot Record
* View Memory Control Block chains
* View Installed device drivers

## File Modifications allowed:
* Date
* Time
* Attributes

## It can also view multiple filetypes
* Decimal
* Hexadecimal
* Ascii
* ACE
* ARJ
* LHA & LZH
* RAR
* ZIP
* EXE Header
* OVL Header
* OBJ Header
* SYS Devices
* TXT
* PAL

## Incomplete viewers:
* PCX

# Disclaimer
This code was written back in the 90s and has been modified since then to address bugs & make it slightly easier to maintain.  It was originally written for performance and not for maintainability.  As a consequence, the code is littered with minimal memory usage and instead relies on well defined register usage for each function.