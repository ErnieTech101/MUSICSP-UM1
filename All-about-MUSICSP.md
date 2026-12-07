# MUSIC/SP Explained

A guide to **MUSIC/SP 6.2**, the IBM mainframe operating system at the heart of **MUSIC/SP 6.2 UM1**: what kind of operating system it is, why it feels so different from MVS, how its disk, printer and other devices are emulated, and how its own file system, the **Save Library**, is organized.

It is written for people who know IBM mainframes, particularly MVS, but have never used MUSIC/SP. Where an MVS comparison helps, there is one.

**Sources:** the McGill manuals in the project's reference folder (*User's Reference Guide*, *Guide for New Users* and *Administrator's Reference*, April 1996 editions), the Sim390 help file, this project's own read-only analysis of `musicxd.vol`, its nucleus build listing and `sim390.cfg`, and a few public references listed at the end. A statement marked ***Inferred*** is this project's own reading or comparison, not something a manual or file says outright.

<p align="center">
  <img src="images/music-sp-peripherals.png" alt="Line drawing of the virtual peripherals: an ESA/390 CPU and MUSIC/SP nucleus on a channel, with an IBM 2540 card reader at 00C, IBM 1403 line printer at 00E, IBM 1052 console at 00F, IBM 3370 FBA DASD at 201 and IBM 3270 displays at 0F0 to 0F7, each mapped by a dashed line to what really backs it on the Windows PC: a reader file, printout.txt, the console window, musicxd.vol, and Sim390 windows plus TN3270" width="820">
</p>

**Companion guides in this folder:**

- [All About Sim390](All%20About%20Sim390.md): the emulator that MUSIC/SP runs on.
- [Sim390.cfg Explained](Sim390.cfg_Explained.md): a line-by-line walk through this project's config file.
- [Host PC Setup](Host_PC_Setup.md): preparing a Windows PC to run Sim390 full time.
- [Terminal Emulator Explainer](Terminal_Emulator_Explainer.md): connecting to MUSIC/SP with wc3270.

---

## Contents

1. [MUSIC/SP in brief](#1-musicsp-in-brief)
2. [A real IBM mainframe operating system](#2-a-real-ibm-mainframe-operating-system)
3. [A personal, interactive system, not MVS](#3-a-personal-interactive-system-not-mvs)
4. [The virtual peripherals](#4-the-virtual-peripherals)
5. [musicxd.vol: a disk pack in a file](#5-musicxdvol-a-disk-pack-in-a-file)
6. [The Save Library](#6-the-save-library)
7. [Coming next](#7-coming-next)
8. [Sources](#8-sources)

---

## 1. MUSIC/SP in brief

**MUSIC/SP** stands for *Multi-User System for Interactive Computing / System Product*. It grew out of IBM's RAX time-sharing system at McGill University in the late 1960s, and IBM distributed it as a System Product from 1985.

| | |
|---|---|
| **Architecture** | IBM ESA/390 (release 6.x). Earlier releases ran on S/360, S/370 and 4300-series machines. |
| **Written in** | IBM System/370 assembler for the nucleus |
| **Used through** | IBM 3270 display terminals (and ASCII terminals and browsers on a full system) |
| **Command language** | MUSIC commands at the `*Go` prompt, plus REXX |
| **File systems** | The **Save Library** (MUSIC's own) and **User Data Sets** (standard IBM VTOC data sets) |
| **Our system** | MUSIC/SP 6.2 Demo B with UPD1 and UPD2, running under Sim390 on a Windows PC, as MUSIC/SP 6.2 UM1 |

The manuals compare it to Unix in spirit: one person at a terminal edits, compiles, runs programs and reads mail, all interactively. Underneath, it is pure IBM mainframe.

---

## 2. A real IBM mainframe operating system

MUSIC/SP is not a mainframe-flavoured program running on Windows. It is a genuine S/390 operating system that runs on the bare (emulated) machine, exactly as it ran on a real IBM ES/9000, or as a guest under VM. Sim390 provides the hardware; MUSIC/SP drives it directly, with no Windows calls at all except the TCP/IP path described in [All About Sim390](All%20About%20Sim390.md).

### What makes it a mainframe OS

- **It runs in supervisor state on ESA/390.** The nucleus owns the PSW, the interrupt handlers, the control registers and the page tables. User programs run in problem state and ask the nucleus for services through **SVC** instructions, just as on MVS.
- **It does I/O with channel programs.** To read a disk block or print a line, the nucleus builds a chain of **CCWs** and starts the device by its device number (`201`, `00E` and so on). Sim390's channel subsystem carries them out.
- **It IPLs.** Sim390 performs an IPL from device `201`: block 0 of the disk holds the IPL PSW and CCWs that load the nucleus into storage, just like an IPL from a real 3370.
- **It is generated, like MVS is SYSGENed.** The nucleus is built from object decks and device statements by the `NUCGEN` utility (`$GEN:NUCGEN.JOB`). That build defines which device addresses exist and what IBM device type each one is. This project has rebuilt the nucleus that way to install its own sign-on logo.
- **It uses virtual storage.** Page and segment tables map real storage to a virtual layout, with paging and swapping to page and swap data sets on disk.
- **It speaks EBCDIC.** Every file, every terminal screen and every print line inside MUSIC/SP is EBCDIC. Conversion to ASCII happens only at the edges: in Sim390, in FTP, and in TN3270.

### How storage is laid out

The *Administrator's Reference* (1996) describes a virtual storage layout that is very unlike MVS:

| Virtual address | Area | MVS nearest equivalent |
|---|---|---|
| 8 MB and up | Nucleus, terminal control blocks (TCBs), region control blocks (RCBs), buffer pool, fixed link pack area (FLPA) | Nucleus, SQA, fixed LPA |
| 7 to 8 MB | User Region service area (I/O buffers, save areas, stacks) | |
| 3 to 7 MB | Pageable link pack area (PLPA): re-entrant compilers and utilities, preloaded at start-up | PLPA |
| 0 to 3 MB | User program area | Private area of an address space |

The striking part is the **User Region**: there is only one. Every signed-on user's job is mapped into that same 8 MB virtual region in turn, a timeslice at a time. A scheduler decides whose turn it is, the paging process keeps each job's active pages in storage, and the swapping process moves idle jobs out to disk.

MVS gives every TSO user and every batch job its own address space. MUSIC/SP gives each user a *turn* in one shared region. It is a lighter design that is tuned for many short interactive requests rather than long batch steps.

> **Note on 31-bit storage:** these figures come from the 1996 manual. Update UPD4 for release 6.2 added 31-bit "XRegion" storage above the line. This system does not have UPD4, so the classic layout still applies here.

### Running MVS programs

MUSIC/SP includes an **MVS emulator** that intercepts MVS SVCs, so many programs compiled for OS/MVS run unchanged. It covers only a subset of MVS, but it is why compilers such as PL/I F and the assembler fit so naturally.

### A quick MVS-to-MUSIC/SP phrasebook

| On MVS you'd say… | On MUSIC/SP it's… |
|---|---|
| SYSGEN / IODEVICE in the IOCDS | `NUCGEN` and the device statements in `$GEN:NUCGEN.JOB` |
| TSO `READY` prompt | the `*Go` prompt |
| ISPF primary menu | **FSI**, the Full Screen Interface (or TODO, or your own TMENU menu) |
| ISPF EDIT | the MUSIC Editor (`EDIT filename`) |
| CLIST | REXX (REXX is used throughout the system) |
| JCL `//EXEC` and `//DD` | `/LOAD`, `/FILE` and `/INCLUDE` control lines inside the file itself |
| JES2 spool and SDSF | MUSIC batch, the Print Queue, and the `OUTPUT` facility |
| PDS members and cataloged data sets | Save Library files |
| VTOC data sets on a volume | User Data Sets (UDS) |
| High-level qualifier / RACF owner | your **ownership id** |
| LINKLIST / SYS1 libraries | the **common index** of public files |

*(The left-to-right pairings are **Inferred**: they are this project's comparisons, meant as a rough guide, not exact equivalents.)*

---

## 3. A personal, interactive system, not MVS

<p align="center">
  <img src="images/music-sp-vs-mvs.png" alt="Two flowcharts side by side. MVS with TSO: user at a 3270, write the JCL, submit to JES2, initiator runs the job in its own address space, SYSOUT held on the spool. MUSIC/SP: user at a 3270 at the *Go prompt, type the file name, a /LOAD line picks the processor, a timeslice in the user region compiles links and runs, and the answer comes back to the screen" width="820">
</p>

MVS is, at heart, a batch operating system: work is described in JCL, queued on a spool, run by initiators and printed. TSO lets you use it from a terminal, but the machine underneath is organized around jobs.

MUSIC/SP turns that the other way round. The manuals open with "an interactive computing system is a facility through which a number of users can concurrently interact with the resources of one computer", and every design choice follows from it:

- **You land somewhere useful.** Sign-on puts you either at `*Go` or straight into a program named in your profile (`AUTOPROG`), usually the FSI menu. There is no logon procedure to allocate data sets.
- **A file is a command.** To run a program stored in a file, you type the file's name. A `/LOAD` line at the top of the file names the compiler or interpreter (REXX, FORTRAN, PL/I, assembler, BASIC…), and MUSIC compiles, links and runs it in one step. There is no JCL to write.
- **Output comes to you.** Unit 6, which is "the printer" in FORTRAN terms, is your own screen when you run at a terminal. Unit 9 reads from your keyboard. The same program run in batch prints instead.
- **Response time comes first.** Short timeslices, a single shared user region, and a file index that finds any file in one disk read are all aimed at answering a keystroke quickly.
- **Batch is the side door.** `SUBMIT` sends a file to MUSIC batch, with "its high speed reader and printer", when you don't need to watch it run. The command language is the same either way.
- **Everything one person needs is built in.** The Editor, REXX, compilers, mail, conferencing, the TODO office suite, FTP, a web server and a web browser are all part of the system rather than separately installed products.
- **No operator required.** Day to day, nobody needs to answer console messages, mount tapes or release spool output.

### Personal, in our setup

On a real campus, hundreds of students shared one MUSIC/SP. Under Sim390 the same system runs on one PC for one person, and it fits that role surprisingly well ***(Inferred)***:

- The whole machine is one folder on Windows: an emulator, a config file, a disk image and a print file.
- It starts itself at power-on (auto-IPL), and you use it from an ordinary TN3270 window.
- Your userid's private files, menus and REXX execs are yours alone. With the McGill campus features removed, nothing about it assumes a computer centre.

That is what makes MUSIC/SP feel like a *personal* mainframe in a way MVS never quite does: it was designed from the start for a person at a terminal, not for a job in a queue.

---

## 4. The virtual peripherals

MUSIC/SP believes it is attached to a small 1980s machine room. In fact each device is a Windows file, a window or a TCP port. The device types below are the ones **MUSIC/SP's nucleus** is generated with (from this project's December 2026 nucleus build listing); the backing is from our `sim390.cfg`.

| Address | IBM device MUSIC/SP drives | Kind | What Sim390 really provides |
|---|---|---|---|
| `00C` | **2540** card reader | unit record | A Windows file you pick from Sim390's **File > Reader file...** menu, as text (converted to EBCDIC) or binary 80-byte records |
| `00E` | **1403** line printer | unit record | Lines appended to `printout.txt` |
| `00F` | **1052** console | operator console | Sim390's Operator console window (you type through the **Input** menu) |
| `201` | **3370** FBA disk | DASD | The file `musicxd.vol` |
| `0F0`–`0F7` | **3270** display stations | terminals | Four local Sim390 windows and four TN3270 sessions on TCP port 623 |

There is **no tape drive and no card punch**. A punch at `00D` is defined but marked invalid. Backups, software updates and data transfer are done instead by copying `musicxd.vol` on the PC, and by FTP.

### Unit record devices, briefly

"Unit record" is IBM's old name for devices that handle one record at a time: an 80-column card, or one printed line. Card readers, card punches and line printers are the classic unit record devices. MUSIC/SP still thinks in those terms: a batch job arrives through the reader, input read on unit 5 is limited to 80-character records (one card), and print lines go to the printer with a carriage control character in column 1.

### The printer: an IBM 1403

The printer at `00E` is an **IBM 1403**, the famous chain printer that went with the **IBM 1401** computer in 1959 and then served the System/360 and its successors for decades. (The two numbers are easy to mix up: the 1401 was the computer; the 1403 was its printer.) A 1403 Model N1 printed up to 1,100 lines a minute, 132 characters wide, on fan-fold continuous paper.

Sim390's own printer emulation is generic: it simply writes each line that the channel program sends. It is MUSIC/SP that treats `00E` as a 1403, because that is how the nucleus was generated. ***(Inferred:** the 1403 was presumably kept because it is the simplest, most widely supported printer type in IBM software; a 3211 would have worked too.)*

**Carriage control.** The first character of every print line tells the printer how far to move the paper before printing. MUSIC/SP uses the standard ASA codes:

| Column 1 | Meaning |
|---|---|
| blank | single space |
| `0` | double space |
| `-` | triple space |
| `1` | skip to a new page |
| `+` | overprint the previous line (batch only) |

In `printout.txt` these characters appear literally in column 1, so the file looks exactly like a print dataset with ASA control. Open it in Notepad with a fixed-pitch font, or from Sim390's **File > Printer: display output file** menu.

**How output gets there.** Programs and the `PRINT` command put output into MUSIC/SP's **Print Queue**. The route decides where it goes: `ROUTE(MUSIC)` or `HOLD` keeps it in the queue for you to look at with the `OUTPUT` facility (much like held output in SDSF). Under Sim390, a batch job submitted with `route(system)` prints on `00E`, according to the Sim390 help.

### The card reader: an IBM 2540

The 2540 was the System/360's standard card read-punch. Under Sim390 you "load the hopper" by picking a Windows file from the **File** menu. MUSIC/SP then reads it as a deck of 80-column card images, which is how a batch job can be fed in from Windows.

### The terminals: IBM 3270

The 3270 is a block-mode terminal: the host sends a whole formatted screen, you type into input fields locally, and nothing goes to the host until you press Enter, a PF key, a PA key or Clear. MUSIC/SP's full-screen programs (FSI, the Editor, PANEL forms) are all built for it. This project uses the 3279 Model 4 screen size, 43 rows by 80 columns. The [Terminal Emulator Explainer](Terminal_Emulator_Explainer.md) covers the details.

### The disk: an IBM 3370

The disk is the most interesting device of all, and has the next section to itself.

---

## 5. musicxd.vol: a disk pack in a file

### DASD in one paragraph

**DASD** (*direct access storage device*, pronounced "daz-dee") is IBM's term for disk: storage where any record can be read directly, without reading everything before it, as you would on tape. On a mainframe a DASD **volume** is one disk pack, identified by a six-character **volume serial** (volser) and described by a **VTOC** (volume table of contents) that lists the data sets on it.

### CKD and FBA

<p align="center">
  <img src="images/musicxd-vol-dasd.png" alt="Top: a stack of CKD disk platters addressed by cylinder, head and record, beside a row of numbered FBA blocks 0, 1, 2 addressed by block number. Bottom: a strip map of musicxd.vol, volume MUSICX, 307,200 blocks, showing IPL, VOL1 and VTOC, nucleus and catalog, free space, code tables and UIDX, UL01, work page and swap areas, UL02, UL03, load library, UL04 and free space" width="820">
</p>

MVS people know **CKD** (count-key-data) disks: the 3380 and 3390. On CKD, the operating system addresses a record by cylinder, head and record number, and must know the track size and geometry of each device model.

The IBM **3370** (1979) uses **FBA**, *fixed-block architecture*. There are no cylinders or tracks for the software to see, just a numbered row of 512-byte blocks: block 0, block 1, block 2, and so on. The device works out where each block physically lives. MUSIC/SP has supported FBA disks since 1981, and Sim390 supports *only* FBA (its device type is `DISKF512`).

FBA is what makes the emulation so simple. A disk image does not need to record any geometry: **block *n* of the disk is just bytes *n* × 512 onward in the Windows file.** `musicxd.vol` is a plain, flat file of blocks, and Sim390 reads and writes it at those offsets whenever MUSIC/SP's channel programs ask for a block.

### What's on our volume

| | |
|---|---|
| Volume serial | `MUSICX` (owner `ESAMUSIC`) |
| Size | 307,200 blocks × 512 bytes = 150 MB |
| Device address | `201`, the IPL volume |
| Most this disk type could be under Sim390 | 2,097,152 blocks, 1 GB |

Read from the front of the file, the volume is laid out like this (from this project's read-only scan in December 2026):

| Blocks | Contents |
|---|---|
| 0 | **IPL record**: the IPL PSW and CCWs that load the nucleus |
| 1 | **Volume label**: `VOL1MUSICX` |
| 32–95 | **VTOC**, in FBA format (1,024-byte control intervals holding standard 140-byte DSCBs) |
| 96–1631 | `NUCLEUS`: the generated MUSIC/SP nucleus |
| 1632–1983 | `DSLIST` and `CATALOG`: MUSIC/SP's own list of its system data sets |
| 17984–25503 | Code tables and **`UIDX`**, the Save Library's file index |
| 25504–41727 | **`UL01`**, first User Library |
| 41728–108767 | Work areas: `SUBMIT`, `ACCT`, `BATCHIN`, `BATCHOT`, `SCRATCH`, `PAGE1`, `SWAP1` |
| 109024–206399 | **`UL02`**, **`UL03`** and the `LOADLIB` load library |
| 206400–286399 | **`UL04`**, empty so far |
| the rest | about 18 MB in total belongs to no data set |

The VTOC is a standard IBM VTOC: an MVS person would recognize its DSCBs. But it lists only about 18 large `SYS1.MUSIC.*` data sets. MUSIC/SP builds its **own** file system *inside* the User Library data sets (UL01 to UL04), with UIDX as the index. That file system is the Save Library, below. ***(Inferred:** it is a little like a CMS minidisk or a VSAM data space: one big data set that the system then manages on its own terms.)*

Two curiosities turned up in the scan: some data sets were created on a volume called `MUSICW` and others on `MUSICX`, so the demo image was evidently made by merging two former packs; and the file dates count days from **19 November 1969**.

### Practical consequences

- **Backing up the mainframe is copying one file.** Stop MUSIC/SP and Sim390, then copy `musicxd.vol` (and record a checksum).
- **Never copy it while Sim390 is running.** MUSIC/SP may be in the middle of writing blocks, so a copy taken then can be inconsistent.
- **The disk can grow.** Sim390 allows FBA volumes up to 1 GB, but a bigger volume also needs matching changes inside MUSIC/SP, so treat that as a project of its own.

---

## 6. The Save Library

<p align="center">
  <img src="images/save-library.png" alt="Flow diagram: the command EDIT NOTES is looked up first in the current directory, then the user's root, then the common index of public files such as FSI, EDIT, MAIL and TODO. Below, shared files are reached as OWNER:NAME, and special prefixes backslash, *COM: and @ change the search. At the bottom, a common pool of 2 KB units in user libraries UL01 to UL04 on musicxd.vol, some used and some free" width="820">
</p>

MUSIC/SP has two file systems:

- **Save Library files**, simply called "files". This is MUSIC's own file system, and almost everything lives here: programs, text, REXX execs, menus, mail, the system's own commands.
- **User Data Sets (UDS)**, which are ordinary IBM VTOC data sets, "stored on disk just like direct access data sets are stored by the OS and MVS operating systems". The manual says most users "will never have to know anything about" them; they are kept for scratch space, very large files and sharing data with other operating systems.

The Save Library is what makes MUSIC/SP feel modern. An MVS user is used to allocating data sets, choosing space and DCB attributes, cataloguing them and compressing PDSs. None of that exists here.

### Ownership

Every file belongs to an **ownership id**, which is your userid without any subcode. Userids are 1 to 16 characters long; a subcode of up to 8 characters lets several people share one userid, and therefore one set of files.

System files are owned by special ownership ids. On this system, for example:

| Owner | Holds |
|---|---|
| `$000` | the administrator's userid |
| `$PGM` | programs and system data |
| `$GEN` | system generation files (`NUCGEN.JOB`, `SYSID`, `MUS.VER`) |
| `$TCP` | TCP/IP configuration and the network programs |
| `$ADM` | administration execs |
| `$HLP` | help files |

### File names

- Up to **17 characters**, no blanks. Lower case is turned into upper case.
- Letters, digits, and `~ ! @ # $ % & _ + .` are allowed, but a name may not start with `~ ! % & _ + .` and shouldn't start with `@`, which is reserved for files that programs create (such as `@HOLD`).
- Dots are just characters, with no special meaning. Conventions such as `PROG.S` for source and `PROG.OBJ` for the object deck are up to you. *(MVS people will find it natural to use dots like qualifiers, but MUSIC/SP does not treat them as such.)*

### Directories

You can keep all your files in one flat list, or use **tree-structured directories** with DOS-style commands: `MD`, `CD`, `RD`, `DIR` and `TREE`. After `CD C100` the prompt becomes `*Go \C100>`, and `EDIT NOTES` means the file `\C100\NOTES`. The name plus its directory prefix can be up to 50 characters.

Directories were added in 1990, on top of the original flat file system. ***(Inferred:** that is why a directory behaves like a prefix on the file name rather than a separate object on disk.)*

### How a name is found

The system keeps an index for each user plus one **common index**. When you ask for a file:

1. your **current directory** is searched (if you have one),
2. then **your root**,
3. then the **common index** of public files.

Each step is a hashed lookup, so finding any file takes one disk read rather than a scan through a list. That search order is why typing `FSI` or `MAIL` just works: they are public files in the common index. It also means a private file of yours called `FSI` would hide the system's FSI from you.

A few prefixes change the search:

| Form | Meaning |
|---|---|
| `OWNER:NAME` | another user's file that has the share attribute (for example `GEORGEW:PROG`) |
| `\NAME` | start at your root, ignoring the current directory |
| `*COM:NAME` | look in the common index only |
| `@NAME` | a system work file, never put under a directory |

### Access control

Each file carries its own access attributes, set when it is saved:

| Attribute | Who can use it |
|---|---|
| **Private** (default) | only the owner |
| **Share** (`SHR`) | others may read it if they give `OWNER:NAME`; only the owner may change it; not listed in the common index |
| **Public** | everyone may read it by name alone; only the owner may change it; listed in the common index |
| **Execute-only** | may be run but not read or copied, usually combined with public |

The owner can also control read, write, append and execute access in finer detail. ***(Inferred:** in MVS terms, this is like having a small RACF profile on every individual file, with the common index doing the job of LINKLIST.)*

### Record formats and sizes

| Format | Meaning |
|---|---|
| `FC` | Fixed Compressed: the usual default |
| `F` | Fixed |
| `VC` | Variable Compressed |
| `V` | Variable |
| `U` | Undefined (used by some system utilities) |

"Compressed" means any run of four or more repeated characters is stored as two bytes, which saves a great deal of space on padded 80-column records. MUSIC/SP compresses and expands records automatically.

Records can be up to 32,760 bytes; a file can hold up to 56 million bytes; the installation can set space quotas per userid.

### How it sits on disk

All users draw their space from **one common pool**, the User Libraries UL01 to UL04. From this project's scan of `musicxd.vol`:

- Space is handed out in **2 KB units** (four 512-byte blocks). Each User Library begins with a header and a **bitmap**, one bit per unit.
- Each file has a header block (holding its name, creator, record count, and created, last-read and changed dates), followed by its extents and then its compressed records.
- When a file is purged, its units go straight back to the pool. The manual points out that the next user of that space cannot see what was there before.
- Our volume holds about **2,920 files**: 1,249 in UL01, 1,192 in UL02 (which is nearly full), 479 in UL03, and none yet in UL04.

The decoding details are in this project's `musicxd_vol_Format_Notes.md`.

### Save Library and MVS side by side

| | MVS | MUSIC/SP Save Library |
|---|---|---|
| Name | data set name of up to 44 characters, in qualifiers | owner plus a name of up to 17 characters (50 with directories) |
| Creating a file | allocate: space, DCB, volume or SMS class | just save it from the Editor or a program |
| Finding it | the catalog, then the VTOC | a hashed index lookup |
| Grouping | PDS members, or qualifiers | directories, or name prefixes |
| Space | per data set, in tracks or cylinders; extents | from a shared pool in 2 KB units; automatic |
| Reclaiming space | delete; compress a PDS | automatic when the file is purged |
| Data compression | optional, by SMS | built in, by default |
| Security | RACF profiles | attributes on each file |

---

## 7. Coming next

This guide stops at *how* MUSIC/SP stores files. A companion guide on **using** the system is planned: the MUSIC Editor in detail, and the commands for managing files (`LIBRARY`, `FLIB`, `RENAME`, `PURGE`, `COPY`, directories and attributes), along with the `*Go` command language.

---

## 8. Sources

- McGill University, *MUSIC/SP User's Reference Guide* (April 1996), Chapter 1 (Introduction) and Chapter 4 (File System and I/O Interface), and Chapter 3 (Using Batch) on SUBMIT, ROUTE and the OUTPUT facility.
- McGill University, *MUSIC/SP Guide for New Users* (April 1996), Chapters 1 and 5.
- McGill University, *MUSIC/SP Administrator's Reference*, Part V, Chapter 18 (System Internals).
- Dave Edwards, *Sim390 help* (`sim390_help.htm`, version 1.7), as reworked in [All About Sim390](All%20About%20Sim390.md).
- This project's read-only analysis of `musicxd.vol` (December 2026), its nucleus build listing (December 2026), and its `sim390.cfg`.
- [MUSIC/SP](https://en.wikipedia.org/wiki/MUSIC/SP) and [IBM 1403](https://en.wikipedia.org/wiki/IBM_1403) on Wikipedia; [The IBM 1401](https://www.ibm.com/history/1401), IBM History.

---

*MUSIC/SP is the work of McGill University. Sim390 and the MUSIC/SP demonstration release were made available by the late Dave Edwards. MUSIC/SP 6.2 UM1 is an independent, personal, non-commercial project, not affiliated with or endorsed by McGill University.*

