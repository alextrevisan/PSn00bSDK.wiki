# CD-ROM Library

## Overview

The LibPSn00b CD-ROM library provides facilities for using the CD-ROM hardware of the PS1. Unlike the CD-ROM library of the official SDK, the LibPSn00b CD-ROM library is immune to the 30 file and directory limit and is capable of parsing directories containing as many files as the ISO9660 file system can support, unless the records are too large to be loaded into the PS1’s memory. However, to maintain compatibility with the PS1 BIOS, the root directory must not exceed the 30 file limit and the entire disc should contain no more than 45 directories total, otherwise the disc will be unbootable to the console.

Whilst the CD-ROM library is not constrained by the 30 file per directory limit, it does not support Joliet CD-ROM extensions to support long file names. However, a library extension is considered for future development.

## Library Status

As of July 25, 2020, the state of the LibPSn00b CD-ROM library is as follows:

| Feature | Status |
| --- | --- |
| CD-ROM Control | Fully Working |
| CD-ROM Track Query | Fully Working |
| CD-Audio Playback | Fully Working |
| CD-XA Audio Playback | Fully Working |
| Data Reading | Mostly working (see CdGetSector) |
| ISO9660 File System Support | Fully Working |
| STR Data Streaming | Not yet implemented, but possible with own implementation). |
| Multi-session Support | Fully Working (not automatic, see CdLoadSession) |

## Structures

### CdlATV

CD-ROM attenuation parameters

| Library | Header File | Original | Introduced | Documentation Date |
| --- | --- | --- | --- | --- |
| libpsxcd.a | psxcd.h | No | R45 | 12/18/2019 |

**Structure**

```c
typedef struct CdlATV
{
    u_char    val0;    CD to SPU L-to-L volume
    u_char    val1;    CD to SPU L-to-R volume
    u_char    val2;    CD to SPU R-to-R volume
    u_char    val3;    CD to SPU R-to-L volume
} CdlATV;
```

_**Explanation**_  
This structure specifies parameters for the CD-ROM attenuation. Values must be of range 0 to 127.

The CD-ROM attenuation can be used to set the CD-ROM audio output to mono (0x40, 0x40, 0x40, 0x40) or reversed stereo (0x00, 0x80, 0x00, 0x80). It can also be used to play one of two stereo channels to both speakers.

The CD-ROM attenuation affects CD-DA and CD-XA audio.

_**See also**_  
[CdMix](#cdmix)

### CdlDIR

CD-ROM directory query context handle  
|Library|Header File|Original|Introduced|Documentation Date|  
|---|---|---|---|---|  
|libpsxcd.a|psxcd.h|Yes|R56|02/28/2020|

_**Structure**_

```c
typedef void* CdlDIR;
```

_**Explanation**_  
Used to store a directory context created by CdOpenDir(). An open context can then be used with CdReadDir() and closed with CdCloseDir().

_**See Also**_  
[CdOpenDir](#cdopendir)

### CdlFILE
File entry structure
| Library | Header File | Original | Introduced | Documentation Date |
| --- | --- | --- | --- | --- |
| libpsxcd.a | psxcd.h | No | R45 | 12/18/2019 |
### CdlFILTER

### CdlLOC

## Functions

### CdAutoPauseCallback

### CdCloseDir

### CdControl

### CdControlB

### CdControlF

### CdGetToc

### CdGetSector

### CdMode

### CdMix

### **CdPosToInt**

### **CdIntToPos**

### **CdInit**

### **CdIsoError**

### **CdLoadSession**

### **CdOpenDir**