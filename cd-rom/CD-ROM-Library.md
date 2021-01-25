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

***Structure***
```C
typedef struct CdlFILE
{
    CdlLOC    loc;    CD-ROM position coordinates of file
    u_int    size;    Size of file in bytes
    char    name[16];    File name
} CdlFILE;
```

***Explanation***
Used to store basic information of a file such as logical block location and size. Currently, CdSearchFile() is the only function that uses this struct but it will be used in directory listing functions that may be implemented in the future.

***See also***
[CdSearchFile](#cdsearchfile)

### CdlFILTER

Structure used to set CD-ROM XA filter

| Library | Header File | Original | Introduced | Documentation Date |
| --- | --- | --- | --- | --- |
| libpsxcd.a | psxcd.h | No | R45 | 12/19/2019 |

***Structure***
```C
typedef struct CdlFILTER
{
    u_char    file;    File number to fetch (usually 1)
    u_char    chan;    Channel number (0 through 7)
    u_short    pad;    Padding
} CdlFILTER;
```

***Explanation***

This structure is used to specify stream filter parameters for CD-ROM XA audio streaming using the CdlSetfilter command. This only affects CD-ROM XA audio streaming.

CD-ROM XA audio is normally comprised of up to 8 or more ADPCM compressed audio streams interleaved into one continuous stream of data. The data stream is normally read at 2x speed but only one of eight XA audio streams can be played at a time. The XA stream to play is specified by the CdlSetfilter command and this struct.

The CD-ROM XA filter can be changed during CD-ROM XA audio playback with zero audio interruption. This can be used to achieve dynamic music effects by switching to alternate versions of a theme to fit specific scenes seamlessly.

***See also***
[CdControl](#cdcontrol)

### CdlLOC

CD-ROM positional coordinates

| Library    | Header File | Original | Introduced | Documentation Date |
| ---------- | ----------- | -------- | ---------- | ------------------ |
| libpsxcd.a | psxcd.h     | No       | R45        | 12/19/2019         |

***Structure***

```c
typedef struct CdlLOC
{
    u_char    minute;    Minutes (BCD)
    u_char    second;    Seconds (BCD)
    u_char    sector;    Sector or frame (BCD)
    u_char    track;    Track number (not used)
} CdlLOC;
```

***Explanation***

This structure is used to specify CD-ROM positional coordinates for **CdlSetloc**, **CdlReadN** and **CdlReadS** CD-ROM commands. Use **CdIntToPos()** to set parameters from a logical sector number.

***See also***

[CdIntToPos](#cdinttopos) [CdControl](#cdcontrol) 


## Functions

### CdAutoPauseCallback

Sets a callback function for auto pause

| Library    | Header File | Original | Introduced | Documentation Date |
| ---------- | ----------- | -------- | ---------- | ------------------ |
| libpsxcd.a | psxcd.h     | No       | R45        | 12/19/2019         |

***Syntax***

```c
long *CdAutoPauseCallback(
    void(*func)())    Callback function
```

***Explanation***

The callback function specified in *func* * is executed when an auto pause interrupt occurs when the current CD-ROM mode is set with **CdlModeAP**. Auto pause interrupt occurs when CD Audio playback reaches the end of the audio track. Specifying 0 disables the callback.

This can be used to easily loop CD audio automatically without requiring any intervention in your software loop.

***Returns***

Pointer to the last callback function set.  Zero if no callback was set previously.

**See Also**

[**CdControl**](#cdcontrol)

### CdCloseDir

Closes a directory context created by **CdOpenDir()**.

| Library    | Header File | Original | Introduced | Documentation Date |
| ---------- | ----------- | -------- | ---------- | ------------------ |
| libpsxcd.a | psxcd.h     | No       | R56        | 02/28/2020         |

*libpsxcd*  *psxcd.h*  *Yes*  *R56*  *02/28/2020*

**Syntax**

```c
void CdCloseDir(

  CdlDIR *dir)  Directory context
```

**Explanation**

Closes a directory query context created by **CdOpenDir()**.

Behavior is undefined when closing a previously closed directory context.

**See also**

[**CdOpenDir**](#cdopendir)

### CdControl

Issues a control command to the CD-ROM controller

| Library    | Header File | Original | Introduced | Documentation Date |
| ---------- | ----------- | -------- | ---------- | ------------------ |
| libpsxcd.a | psxcd.h     | No       | R45        | 12/19/2019         |

**Syntax**

```c
int CdControl(
    u_char    com,    Command value
    u_char    *param,    Command parameters
    u_char    *result)    Pointer of buffer to store result
```

**Description**

Sends a CD-ROM command specified by *com* to the CD-ROM controller, waits for an acknowledge interrupt (very fast) then returns. It will also issue parameters from *param* to the CD-ROM controller if the command accepts parameters. Response data from the CD-ROM controller is stored to *result* on commands that produce response data.

Because this function waits for an acknowledge interrupt from the CD-ROM controller, this function should not be used in a callback. Instead, use **CdControlF()**.

Commands that are blocking require the use of **CdSync()** to wait for the command to fully complete.

**CD-ROM Control Commands:**

| Command              | Value | Parameter | Blocking | Description                                                  |
| -------------------- | ----- | --------- | -------- | ------------------------------------------------------------ |
| CdlNop               | 0x01  | -         | No       | Also known as Getstat. Normally used to query the CD-ROM status, which is retrieved using CdStatus(). |
| CdlSetloc            | 0x02  | CdlLOC    | No       | Sets the seek target location, but does not perform a seek. Actual seeking begins upon issuing CdlSeekL, CdlSeekP, CdlPlay, CdlReadN and CdlReadS commands. |
| CdlPlay              | 0x03  | u_char    | No       | Begins CD Audio playback. CD-ROM mode must be set with CdlModeDA and CdlSetMode flags to work properly. CdlModeAP flag enables automatic pause at end of track. Parameter specifies an optional track number to play (Note: some emulators do not support the track parameter). |
| CdlForward           | 0x04  | -         | No       | Fast forward (CD Audio only), issue CdlPlay to stop fast forward. |
| CdlBackward          | 0x05  | -         | No       | Begin reading data sectors. Used in conjunction with CdReadCallback(). |
| CdlStandby           | 0x07  | -         | Yes      | Also known as MotorOn, starts CD motor and remains idle.     |
| CdlStop              | 0x08  | -         | Yes      | Stops playback and the disc itself.                          |
| CdlPause             | 0x09  | -         | Yes      | Stops playback or data reading, but leaves the disc on standby. |
| CdlInit              | 0x0A  | -         | Yes      | Initialize the CD-ROM controller.                            |
| CdlMute              | 0x0B  | -         | No       | Mutes CD audio (both DA and XA).                             |
| CdlDemute            | 0x0C  | -         | No       | Unmutes CD audio (both DA and XA).                           |
| CdlSetfilter         | 0x0D  | CdlFILTER | No       | Set XA audio filter.                                         |
| CdlSetmode           | 0x0E  | u_char    | No       | Set CD-ROM mode.                                             |
| CdlGetparam          | 0x0F  | -         | No       | Returns current CD-ROM mode and file/channel filter settings. |
| CdlGetlocL           | 0x10  | -         | No       | Returns current logical CD position, mode and XA filter parameters. |
| CdlGetlocP           | 0x11  | -         | No       | Returns current physical CD position (using SubQ location data). |
| CdlSetsession (orig) | 0x12  | u_char    | Yes      | Seek to specified session on a multi-session disc.           |
| CdlGetTN             | 0x13  | -         | No       | Get CD-ROM track count.                                      |
| CdlGetTD             | 0x14  | u_char    | No       | Get specified track position.                                |
| CdlSeekL             | 0x15  | -         | Yes      | Logical seek to target position, set by last CdlSetloc command. |
| CdlSeekP             | 0x16  | -         | Yes      | Physical seek to target position, set by last CdlSetloc command. |
| CdlTest (orig)       | 0x19  | varies    | Yes      | Special test command not disclosed to official developers (see nocash documents for more info). |
| CdlReadS             | 0x1B  | CdlLOC    | No       | Begin reading data sectors without pausing for error correction. |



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