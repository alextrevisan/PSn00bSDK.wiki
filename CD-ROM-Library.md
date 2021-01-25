# CD-ROM Library
## Overview
The LibPSn00b CD-ROM library provides facilities for using the CD-ROM hardware of the PS1. Unlike the CD-ROM library of the official SDK, the LibPSn00b CD-ROM library is immune to the 30 file and directory limit and is capable of parsing directories containing as many files as the ISO9660 file system can support, unless the records are too large to be loaded into the PS1’s memory. However, to maintain compatibility with the PS1 BIOS, the root directory must not exceed the 30 file limit and the entire disc should contain no more than 45 directories total, otherwise the disc will be unbootable to the console.

Whilst the CD-ROM library is not constrained by the 30 file per directory limit, it does not support Joliet CD-ROM extensions to support long file names. However, a library extension is considered for future development.

## Library Status
As of July 25, 2020, the state of the LibPSn00b CD-ROM library is as follows:

|Feature|Status|
|---|---|
|CD-ROM Control|Fully Working|
|CD-ROM Track Query|Fully Working|
|CD-Audio Playback|Fully Working|
|CD-XA Audio Playback|Fully Working|
|Data Reading|Mostly working (see CdGetSector)|
|ISO9660 File System Support|Fully Working|
|STR Data Streaming|Not yet implemented, but possible with own implementation).|
|Multi-session Support|Fully Working (not automatic, see CdLoadSession)|

