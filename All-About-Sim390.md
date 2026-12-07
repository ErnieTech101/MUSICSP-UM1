# All About Sim390

A readable guide to **Sim390 version 1.7**, Dave Edwards' ESA/390 mainframe emulator for Windows, and the machine that runs **MUSIC/SP 6.2 UM1**.

**Source:** this guide is a reworked edition of the *Sim390 - Help* file that ships with the emulator (`sim390_help.htm`, Sim390 version 1.7, Feb. 25, 2008). The content is Dave Edwards'; the layout, tables and a few clarifying notes are new. Notes added by this project are marked with a ⚠️ or set off as *Project note*. The help file's old References section is left out, because its links (GeoCities, Yahoo Groups and McGill staff pages) are long gone.

<p align="center">
  <img src="images/sim390-inside.png" alt="Line drawing of a Windows PC running Sim390: the Control, Operator console and local 3270 windows on the left, the ESA/390 machine with CPU, main storage, subchannel table and MUSIC/SP in the middle, Windows files for disk, printer and reader on the right, and a tn3270 client on another PC connecting over TCP" width="820">
</p>

**Companion guides in this folder:**

- [Sim390.cfg Explained](Sim390.cfg_Explained.md): a line-by-line walk through this project's own config file.
- [Host PC Setup](Host_PC_Setup.md): preparing a Windows PC to run Sim390 full time.
- [Terminal Emulator Explainer](Terminal_Emulator_Explainer.md): connecting to MUSIC/SP with wc3270.

---

## Contents

1. [Overview](#1-overview)
2. [Conditions of use](#2-conditions-of-use)
3. [Installation and setup](#3-installation-and-setup)
4. [How to start Sim390](#4-how-to-start-sim390)
5. [The configuration file](#5-the-configuration-file)
6. [Configuration statements](#6-configuration-statements)
7. [Sharing disk volumes](#7-sharing-disk-volumes)
8. [The Control window menus](#8-the-control-window-menus)
9. [Local 3270 sessions](#9-local-3270-sessions)
10. [Local 3270 keys](#10-local-3270-keys)
11. [Remote 3270 sessions (tn3270)](#11-remote-3270-sessions-tn3270)
12. [Remote 5250 sessions (tn5250)](#12-remote-5250-sessions-tn5250)
13. [What's new in Sim390 1.7](#13-whats-new-in-sim390-17)

---

## 1. Overview

Sim390 is an application that runs under Windows and emulates a subset of the IBM **ESA/390** mainframe architecture. In other words, it takes the place of a real mainframe computer.

- **Disks are Windows files.** Each mainframe disk volume is a Windows file. Sim390 supports the **FBA** (Fixed-Block Architecture) type of mainframe disk volume: IBM device types 3310, 3370, 9332, 9335, 9336 and 0671.
- **You IPL just like a real mainframe.** You can IPL (Initial Program Load) from an emulated disk volume to load and run the operating system on it.
- **The machine is defined by a config file.** Main storage size, input/output devices and so on are set by statements in a Sim390 configuration file.

### What it's for

The primary use for Sim390 is to run the **MUSIC/SP** operating system (Multi-User System for Interactive Computing / System Product). A small, one-volume Demo version of MUSIC/SP was made freely available for personal, non-commercial use. Sim390 is also useful for learning about and experimenting with the ESA/390 architecture.

### Sim390 compared with Hercules

Sim390 is similar in function to the Hercules mainframe emulator, which is a more general, full-featured emulator. Sim390 is generally considered simpler and easier to set up and run, and it is the recommended platform for MUSIC/SP. With MUSIC/SP, Sim390 has two key advantages:

- **Built-in TCP/IP support** for applications such as FTP, which makes it easy to move files to and from MUSIC/SP and to use MUSIC/SP as a web server.
- **Built-in local 3270 sessions**, so you can sign on to MUSIC/SP without a tn3270 client.

Sim390 does **not** support the older S/370 architecture (used by MVS 3.8, for example) or the newer z/Architecture used by current IBM operating systems.

### Who made it

Sim390 was written and maintained by Dave Edwards (Montreal). MUSIC/SP was originally developed by McGill University (Montreal) from 1970 to 1999. McGill no longer supports or distributes MUSIC/SP. From 2000 on, MUSIC/SP was maintained and actively improved by Dave Edwards.

> ⚠️ *Project note:* the help file speaks of Dave Edwards in the present tense. He has since passed away, and Sim390 1.7 is the final release.

---

## 2. Conditions of use

These are the original conditions, quoted in full from the help file:

> The Sim390 software is provided on an "as-is" basis, and is intended only for demonstration and evaluation purposes. Use it at your own risk. The author is not responsible for any damages or losses that may occur from your use of this software, and no support or warranty is provided. This software must not be used, sold, or distributed for profit, without the written permission of the author. It is provided only for personal use by individuals. Use in a production or commercial or institutional environment is prohibited, unless specific written permission is obtained from the author.
>
> Sim390 is © Copyright by Dave Edwards 2001 - 2008. All rights reserved.

---

## 3. Installation and setup

Sim390 was distributed as a `.zip` file containing the latest Sim390 executable, this help file, and sometimes other files such as a sample configuration file. The executable carries its version in its name: for example, `sim390_17.exe` is version 1.7 of `sim390.exe`. The MUSIC/SP Demo system was distributed separately.

**To install:**

1. Check the `.zip` file's MD5 or SHA1 digest against the one published for it, to confirm you have an authentic, uncorrupted copy.
2. Unzip the files to a temporary folder.
3. Create a folder for Sim390, for example `c:\sim390` or `c:\sim390dm`.
4. Copy the `.exe` and `.htm` files into it, renaming them `sim390.exe` and `sim390_help.htm`.

That's all there is to it. To **update** an older Sim390, just replace your existing `sim390.exe` and `sim390_help.htm`.

Most people keep the Sim390 files in the same folder as the MUSIC/SP volume file, the Sim390 config file for MUSIC/SP, and the MUSIC/SP printer output file. The help file's examples use `c:\sim390dm`.

> *Project note:* this project keeps everything in `C:\MUSIC_SP`. See [Host PC Setup](Host_PC_Setup.md#5-installing-sim390-and-musicsp) for the full layout.

### Windows 95

The standard Sim390 uses Winsock 2.2 or later, which comes with Windows 98, 2000, XP and later. The original Windows 95 has only Winsock 1.1, so it needed a special build of Sim390 (available for version 1.6). This hardly matters today, but it is kept here for completeness.

---

## 4. How to start Sim390

Open a Command Prompt (`cmd.exe`), change to the Sim390 folder, and enter:

```
sim390 xxx
```

where `xxx` is the name of the config file to use. For example:

```
cd \sim390dm
sim390 myconfig.txt
```

If you'd rather not change folders, use full path names:

```
c:\sim390dm\sim390.exe c:\sim390dm\myconfig.txt
```

| If... | Then... |
|---|---|
| You don't name a config file | Sim390 uses `sim390.cfg` |
| The config file doesn't exist | Sim390 still starts, but you can't IPL, because no operating system devices are defined |
| You add `NOIPL` or `NOAUTOIPL` to the command | Any `AUTOIPL` statement in the config file is ignored (case doesn't matter) |

### Desktop shortcut

Right-click a blank area of the desktop and pick **New / Shortcut**. In the shortcut's **Properties**, on the **Shortcut** tab, put the full Sim390 command (with full path names, as above) in the **Target** box. Double-click the icon to start Sim390.

### The two windows

Starting Sim390 opens two windows:

| Window | What it does |
|---|---|
| **Control window** | A small window with a beige background. Shows the overall status of the mainframe and has the menus that control it (see [section 8](#8-the-control-window-menus)). |
| **Operator console window** | Shows output messages from the mainframe operating system and from Sim390 itself. It represents the operating system's console device, defined by a statement such as `iodevice console 00f`. |

> **Note:** you don't type on the Operator console window. To send a line of console input, use the **Console** or **Input** menu of the Control window. That is how you give MUSIC/SP an operator command, for example `stop` to shut it down.

---

## 5. The configuration file

The config file defines the I/O devices and other settings of the ESA/390 machine that Sim390 emulates, and in some cases of Sim390 itself. It is a plain text file: edit it with Notepad or any text editor. Sim390 doesn't care about the extension (`.txt`, `.cfg` or anything else). Its name, normally a full path, is the argument on the command or shortcut that starts Sim390:

```
c:\sim390\sim390.exe c:\sim390\myconfig.cfg
```

- With no file named, the default is `sim390.cfg`. If the file doesn't exist or can't be opened, default settings are used, but no ESA/390 devices are defined.
- **Options / Display/update config file** opens the file in Notepad while Sim390 runs. Changes don't take effect until you exit Sim390 and start it again, because the file is read only at start-up.
- An invalid statement or option is ignored. Sometimes an error or warning appears on the Operator console in red, but Sim390 carries on. Serious errors may make an IPL impossible.
- Sample config files came with the Sim390 and MUSIC/SP distributions.

For a worked example, see [Sim390.cfg Explained](Sim390.cfg_Explained.md), which goes through this project's own file line by line.

### General rules

| Rule | Details |
|---|---|
| Case | Not significant, except in the `TITLE` text and font face names. |
| Statement order | Usually not significant, except for `REMOTE3270FILTER` statements. |
| Separators | Items are separated by one or more blanks. |
| Abbreviations | Some keywords can be abbreviated or have aliases. |
| `[ ]` | Marks an optional item below. Don't type the brackets. |
| `devnum` | A 1- to 4-digit device number in hex. For most systems, MUSIC/SP included, it's 3 hex digits, and the first digit is sometimes called the channel number. Older documents call it the "device address". |
| Memory sizes | Written as `n`, `nK` or `nM`. `10m` and `10240k` both mean 10,485,760 bytes. |
| File names | A device's file name must contain a period (`.`) and must not contain blanks. If the file doesn't exist or can't be opened, the device's subchannel is marked "invalid". |
| Option order | After a statement's required first keywords, order doesn't matter. For `IODEVICE` those are the device type and number; for `FONT` it's the window type. |
| Comments | A record starting with `*`, `#` or `;` **in column 1** is a comment. It is ignored (though it may be listed). |
| Changes | You must exit and restart Sim390 for changes to take effect. |

So these two lines are the same:

```
autoipl 200 mem 8M blankcmd
autoipl 200 blankcmd mem 8M
```

### Size limits

> ⚠️ **Typo fixed.** The original help file says "2 MB" and "1 MB" below. Those are typos: the numbers it gives work out to **2 GB** and **1 GB**, and this guide uses the corrected units. ([Sim390.cfg Explained](Sim390.cfg_Explained.md#29-the-system-disk) notes the same thing.)

- The largest Windows file Sim390 supports is **2 GB** (2\*\*31-1 = 2,147,483,647 bytes).
- In MUSIC/SP, the largest FBA volume file (for a disk device) is **1 GB** (2,097,152 blocks of 512 bytes = 1,073,741,824 bytes). This is because some MUSIC/SP control blocks use a 16-bit logical track number, and one logical track is 32 blocks.

---

## 6. Configuration statements

### At a glance

| Statement | Purpose | Since |
|---|---|---|
| `TITLE text` | Title text for Sim390's windows | |
| `LIST ON` / `LIST OFF` | Echo config records to the console | 1.5 |
| `DEBUG n` | Turn on debug messages during start-up | |
| `MEMORY n` | Main storage size | |
| `WINTIMEADJ n` | Correct time-of-day drift | |
| `AUTOIPL devnum ...` | IPL automatically at start-up | |
| `CONSOLE ...` | Size of the Operator console buffer | |
| `COPYBLANKS ON` / `OFF` | Copy trailing blanks from local 3270 screens | 1.7 |
| `BROWSER filespec` | Web browser used to show the help file | 1.7 |
| `FONT where ...` | Font for local 3270 windows | 1.7 |
| `REMOTE3270PORT n` | TCP port for the tn3270 server | |
| `REMOTE3270FILTER ...` | Allow or deny tn3270 clients by IP address | |
| `IODEVICE type devnum ...` | Define an I/O device | |

### `TITLE text`

- The text, which may contain blanks, becomes part of the title of Sim390's windows. It is recommended to start it with "Sim390". Don't put it in quotes.
- With no `TITLE` statement, the title is "Sim390".

### `LIST ON` and `LIST OFF`

Supported in Sim390 1.5 and later.

- `LIST ON` displays the config records that follow it on the console, each preceded by `Config:`. Comment records are listed too.
- A `LIST` statement itself is never listed, if `LIST` or `list` starts in column 1.
- `LIST` with no parameter, or with a first parameter other than `ON` or `OFF`, is treated as `LIST ON`.
- `LIST OFF` turns listing off. It is the default at the start of the file.

### `DEBUG n`

- Sets `ui.debug` to `n`. Some parts of Sim390 put out debugging messages when `n` is non-zero. Default is 0.
- Normally `ui.debug` is set from a menu item in the Control window, but debugging during start-up needs this statement. You can set it back to 0 from the menu later, or with `debug 0` further down the file.
- Example: to confirm that `REMOTE3270FILTER` statements are being processed, put `debug 1` before them and `debug 0` after them.

### `MEMORY n`

- Total main storage for the ESA/390 machine, allocated when Sim390 starts. This is the largest size an IPL can ask for.
- Default is `8M`. The maximum is about `2000M`.

### `WINTIMEADJ n`

- An adjustment value (positive integer) for Windows time differences, or 0 for none. Default is 0.
- It may be needed to stop Sim390's time of day drifting behind the PC's by a few seconds a day. Tests showed it wasn't needed on Windows 2000 SP3 and SP4, but may be needed (`n=6629`) on Windows 98 and NT. It may also depend on the PC hardware.

### `AUTOIPL devnum [MEMORY n] [BLANKCOMMAND]`

- After reading the config file and initializing, Sim390 automatically IPLs from the given device, using the given memory size.
- `BLANKCOMMAND` supplies a blank line as the answer to the operating system's first operator console read. For MUSIC/SP this lets start-up finish with nobody at the console.
- The default memory size is 0, which means the maximum: the value on the `MEMORY` statement.
- `NOIPL` or `NOAUTOIPL` on the command that starts Sim390 makes it ignore `AUTOIPL`.

### `CONSOLE [COLUMNS n] [ROWS m]`

- Size of the virtual screen buffer behind the Operator console window. `n` should be at least 80 and `m` at least 25. Defaults are 80 and 25.
- A larger `m`, such as 200, is normal; the window then scrolls vertically.

### `COPYBLANKS ON` and `COPYBLANKS OFF`

Supported in Sim390 1.7 and later.

- Controls how a marked area of a local 3270 screen is copied to the Clipboard. **ON** copies the trailing blanks on each line; **OFF** doesn't.
- Either way, nulls (binary 0), 3270 attribute characters and other non-printable characters count as blanks and are copied as blanks (when copied).
- Default is `OFF`. `COPYBLANKS` with no parameter means `COPYBLANKS ON`.
- You can also change it with **Options / Settings**. That change lasts only until Sim390 ends.

### `BROWSER filespec` or `BROWSER "filespec"`

Supported in Sim390 1.7 and later.

- The full file name (drive letter and path) of the web browser's `.exe` file. The name must end in `.exe`. It may be in quotes (`"xxx"` or `'xxx'`) and must be if it contains blanks.
- Sim390 uses it to show its HTML help file, and possibly at other times. With no valid `BROWSER` statement, a built-in default (probably Internet Explorer) is used. If the help doesn't display, you may need this statement.
- The help file should be named `sim390_help.htm` and be in the same folder as `sim390.exe`, the current folder, a system folder, or a folder on the `PATH`.

```
browser "c:\program files\mozilla firefox\firefox.exe"
```

### `FONT where FACENAME name CHARWID w CHARHT h WEIGHT x`

Supported in Sim390 1.7 and later. Sets the font for windows of type `where`, which must be the first parameter:

| `where` | Applies to |
|---|---|
| `loc3270` | All local 3270 session windows, except the two below |
| `loc3270model5` | 3270 model 5 windows (27 x 132) |
| `loc3270custom` | Custom-size 3270 screens (not supported yet) |

| Attribute | Meaning |
|---|---|
| `FACENAME name` | Font name, such as `"Courier New"` or `Terminal`. Must be fixed-pitch (every character the same width). Put it in quotes if it contains blanks. **Case matters.** |
| `CHARWID w` | Approximate character width in pixels |
| `CHARHT h` | Approximate character height in pixels |
| `WEIGHT x` | 1 to 1000. 400 is regular (the default); 700 is bold. |

- The attributes can be in any order, and any can be left out to get a default.
- A value left out for `loc3270model5` or `loc3270custom` but given for `loc3270` is taken from `loc3270`.
- Windows picks the closest font it has, which may not be exactly what you asked for. Expect to experiment.

```
font loc3270 facename "Lucida Console" charwid 12 charht 18
font loc3270model5 facename Terminal charwid 8 charht 12
```

### `REMOTE3270PORT n`

- The TCP port on which Sim390's tn3270 server listens for remote 3270 terminals. If 0, the tn3270 server isn't started. **Default: 23.**

### `REMOTE3270FILTER ALLOW|DENY address [comment]`

```
REMOTE3270FILTER ALLOW n1[.n2[.n3[.n4]]] [comment]
REMOTE3270FILTER DENY  n1[.n2[.n3[.n4]]] [comment]
```

These statements filter incoming tn3270 connections by the client's IP address.

- **Order matters. The first statement that matches the client's address decides** whether it is allowed or denied.
- With no filter statements, every address is allowed (the same as a single `REMOTE3270FILTER ALLOW ALL`).
- If no statement matches, the connection is **allowed**. To block everything you haven't listed, end with a `DENY ALL`.
- The address is `ALL` (or `ANY`) or a full or partial IP address:

| Value | Matches |
|---|---|
| `129` | Any address `129.*.*.*` |
| `129.100` | Any address `129.100.*.*` |
| `ALL` or `ANY` | Any address |

- Aliases: `ACCEPT` = `ALLOW`; `REFUSE` and `REJECT` = `DENY`. Abbreviation: `REM3270FILT`.
- Up to 500 filter statements.
- Invalid statements are ignored. To check that yours are stored, put `DEBUG 1` before them, then remove it once you've checked.

> *Project note:* to let other PCs on a home LAN connect, you need the right `ALLOW` lines above `DENY ALL` **and** a Windows Firewall rule. See [Terminal Emulator Explainer](Terminal_Emulator_Explainer.md) and [Host PC Setup](Host_PC_Setup.md#6-windows-firewall).

### `IODEVICE`

```
IODEVICE NONE       devnum [INVALID]
IODEVICE CONSOLE    devnum [INVALID]
IODEVICE READER     devnum [INVALID]
IODEVICE PRINTER    devnum filename [APPEND] [NOAPPEND] [INVALID]
IODEVICE PUNCH      devnum [INVALID]
IODEVICE DISKF512   devnum filename [READONLY] [INVALID] [WRITETHRU] [NOSHARE] [WRITESHARE]
IODEVICE LOCAL3270  devnum [INVALID]
IODEVICE REMOTE3270 devnum [INVALID]
```

Each statement creates a **subchannel** in the subchannel table. A subchannel represents an I/O device of the ESA/390 machine. If there is an error, or `INVALID` is given, the subchannel is marked invalid (its valid bit is 0) and the machine can't use the device. Files must already exist, or the subchannel is marked invalid.

| Device type | What it is |
|---|---|
| `NONE` | A dummy device (device type DEVTYPNONE). Several `iodevice none xxx invalid` lines can reserve subchannels with the valid bit off. |
| `CONSOLE` | The operator console |
| `READER` | Card reader. Pick its file with **File / Reader file...** |
| `PRINTER` | Line printer writing to a Windows file. Default is `APPEND`. |
| `PUNCH` | Card punch. **Not supported yet.** |
| `DISKF512` | FBA disk with 512-byte blocks (like an IBM 3370). See below. |
| `LOCAL3270` | A 3270 terminal for a local 3270 window ([section 9](#9-local-3270-sessions)) |
| `REMOTE3270` | A 3270 terminal for a tn3270 or tn5250 client ([section 11](#11-remote-3270-sessions-tn3270)) |

**`DISKF512` disks.** The Windows file is a sequence of 512-byte blocks holding one ESA/390 disk volume. It can be any reasonable size; the largest MUSIC/SP FBA volume is **1 GB** (2,097,152 blocks; see the ⚠️ typo note in [section 5](#size-limits)). Sim390 supports no other disk types. In MUSIC/SP, the **INITFBA** utility initializes a new FBA volume file, writing a volume name record and an empty VTOC (Volume Table of Contents).

**Disk options:**

| Option | Effect |
|---|---|
| *(none)* | Other programs may open the volume file for reading only (Win32 `CreateFile()` share mode `FILE_SHARE_READ`). Another Sim390 opening it must use `READONLY`; if this one isn't `READONLY`, the other must use both `READONLY` and `WRITESHARE`. |
| `READONLY` | Opens the file for reading only. A write by the operating system gets an ESA/390 I/O error and isn't done. To let another program (such as another Sim390) have the same file open read/write, add `WRITESHARE` too. |
| `WRITESHARE` | Lets other programs read **and write** the file (`FILE_SHARE_READ \| FILE_SHARE_WRITE`). Since 1.5. ⚠️ Use with caution: see the warning below. |
| `NOSHARE` | No other program can open the file at all, even to read. A security option. Since 1.5. If both `NOSHARE` and `WRITESHARE` are given, `NOSHARE` wins. |
| `WRITETHRU` | Opens the file write-through. Needed by tools like file wipers that write the same spot several times; without it, only the last write may reach the disk. It slows disk I/O, so use it only when security is critical. Ignored with `READONLY`. |

> ***WARNING*** `WRITESHARE` must be used with caution. A volume holding MUSIC/SP Save Library data sets or the index can be corrupted if two systems update the Save Library at the same time. The same goes for other MUSIC/SP system data sets. `WRITESHARE` together with `READONLY` is fine.

**Abbreviations:**

| Short form | Means |
|---|---|
| `IODEV` | `IODEVICE` |
| `CONS` | `CONSOLE` |
| `INV` | `INVALID` |
| `RDR` | `READER` |
| `PRINT`, `PRT`, `PRN` | `PRINTER` |
| `PUN` | `PUNCH` |
| `APP` | `APPEND` |
| `LOC3270` | `LOCAL3270` |
| `REM3270` | `REMOTE3270` |

---

## 7. Sharing disk volumes

Take care when two or more Windows programs (including Sim390 and Hercules) share a disk volume file. An operating system such as MUSIC/SP expects exclusive read/write use of its volumes, and data is easily corrupted if two programs write to the same volume at once. This is especially true of the MUSIC/SP Save Library data sets (`SYS1.MUSIC.ULnn`) and the index (`SYS1.MUSIC.UIDX`).

`WRITESHARE` and `NOSHARE` need Sim390 1.5 or later; earlier versions ignore them without a message. The device number doesn't matter for sharing: systems can use the same or different numbers.

### Scenario 1: one writer, many readers (best)

Give one system read/write access and the others read-only:

```
* System 1 (read/write)
iodev diskf512 201 c:\abc\musicx.vol

* System 2, etc. (read only)
iodev diskf512 201 c:\abc\musicx.vol readonly writeshare
```

`WRITESHARE` is needed on system 2 so its file open tells Windows that another program (system 1) may have the file open for writing. Without it, system 2's open fails with "File sharing violation" (if system 1 started first), or system 1's open fails (if system 2 started first).

### Scenario 2: two writers

If you really want two systems writing to the same volume at once (perhaps a non-system UDS, User Data Set, volume where a person keeps access in step):

```
* System 1 (read/write)
iodev diskf512 301 c:\abc\music5.vol writeshare

* System 2 (read/write)
iodev diskf512 301 c:\abc\music5.vol writeshare
```

Sim390 warns that data corruption may occur.

### Scenario 3: exclusive access

To keep every other program out, even readers:

```
* System 1 (read/write)
iodev diskf512 201 c:\abc\musicx.vol noshare
```

---

## 8. The Control window menus

Use the Control window's menus to run Sim390.

### File menu

| Item | What it does |
|---|---|
| **Reader file...** | Picks the file for a reader device to read. You can also close the previous reader file and say whether the file is **Text** (an ordinary Windows text file, converted from ASCII to EBCDIC) or **Binary** (already 80-byte EBCDIC records, with no line-end characters). |
| **Printer: display output file** | Opens the printer output file in Notepad. After a MUSIC/SP batch job that printed (you used `route(system)` on the `submit` command), the output is at the bottom, since output is appended. With several printers, the first with a valid file is shown. Set Notepad to a fixed-pitch font such as Courier New 10. |
| **Punch file...** | Not supported yet. |
| **Add local 3270 session** | Opens a local 3270 terminal window and lets you pick its screen size. See [section 9](#9-local-3270-sessions). |
| **Exit** | Ends Sim390. |

### CPU menu

| Item | What it does |
|---|---|
| **Start CPU** | Starts the ESA/390 machine if it is stopped. |
| **Stop CPU** | Temporarily stops the machine. No instructions run while stopped. |
| **System Reset** | Resets the machine, immediately ending any operating system running in it. You choose whether to clear main storage and registers. Most systems have a gentler shutdown that saves accounting data and tidies up first; for MUSIC/SP, enter `stop` as console input instead. |
| **IPL...** | Starts an operating system by reading and running an initial program from a device, usually a disk or card reader. You set the memory size in 1K units (0 means the `MEMORY` value, the maximum), whether to clear memory and registers first, and whether to answer the first console read with a blank line (for MUSIC/SP, this lets start-up finish with no operator input). IPL messages appear on the Operator console. IPL implies a System Reset, so it ends any running system. `AUTOIPL` in the config file does this automatically at start-up. |
| **External Interrupt Key** | Generates an external interrupt. |
| **Start remote 3270 listen** | Tells the tn3270 server to start accepting remote 3270 connections. |
| **Stop remote 3270 listen** | Tells the tn3270 server to stop listening on the remote 3270 port. |
| **Display** | Shows information on the Operator console: registers, part of real memory, internal counters, internal tables, and so on. |
| **Debug and tracing...** | Sets internal debug and trace variables. Non-zero values make Sim390 write trace and debug messages on the console. `ui.debug` is a small integer: the larger it is, the more detail. `ui.traceio` picks which device types are traced. |

### Console menu

| Item | What it does |
|---|---|
| **Enter console input...** | Enter a command for the operator console, up to 80 characters. The drop-down arrow recalls earlier commands. |
| **Console logging...** | Not supported yet. |

### Input menu

A shortcut to **Console / Enter console input...**

### Options menu

| Item | What it does |
|---|---|
| **Settings...** | Changes some options for this run of Sim390. Takes effect at once, but doesn't change the config file and is lost when Sim390 ends. |
| **Display/update config file** | Opens the current config file (the one named on the start-up command) in Notepad. Changes take effect only the next time `sim390.exe` starts. |

### Help menu

| Item | What it does |
|---|---|
| **Help** | Opens `sim390_help.htm` in the web browser. The file should be in the same folder as `sim390.exe`, the current folder, a Windows system folder, or a folder on the `PATH`. If it exists but won't display, add a `BROWSER` statement to the config file, which also lets you choose the browser. |
| **About** | Shows the Sim390 version and other key information. |

### Miscellaneous notes

- **Frozen console?** If you accidentally drag the mouse in the Operator console window, text gets highlighted and the operating system may seem to freeze when it next writes to the console. This is normal Windows copy-and-paste behaviour. Press **Esc** or **Enter** in the console window to recover.
- **More than one Sim390.** You can run several copies of Sim390 at once. Each should have its own printer file and its own copy of any writable disk volume files. See [section 7](#7-sharing-disk-volumes).

---

## 9. Local 3270 sessions

You can sign on to the system running under Sim390 with a **local 3270 session**. It emulates an IBM 3270 terminal, but uses a direct connection inside Sim390, with no tn3270 or TCP/IP. The 3270 devices it uses are defined by `IODEVICE LOCAL3270` statements.

To open one, choose **File / Add local 3270 session** in the Control window and pick a screen size:

| Model | Rows x columns |
|---|---|
| 3270 model 2 | 24 x 80 |
| 3270 model 3 | 32 x 80 |
| 3270 model 4 | 43 x 80 |
| 3270 model 5 | 27 x 132 |

**Model 4 is usually best for general use.** Most features of an extended-mode, 16-colour 3270 are provided.

If you don't like the default font, use a `FONT` statement ([section 6](#font-where-facename-name-charwid-w-charht-h-weight-x)); it takes effect the next time Sim390 starts. The font **must** be fixed-pitch for the screen to display properly. Common ones are Terminal, Courier New, Lucida Console and Andale Mono (Andale Mono doesn't come with Windows but can be downloaded).

### Copy and paste

You can use the mouse and the Ctrl key to copy text to and from a local 3270 window through the Windows Clipboard. This is handy for moving small amounts of text between applications, or between systems running under Sim390 or another emulator such as Hercules.

- **Copy:** drag the mouse to mark a rectangular block (press and hold the left button at one corner, move to the opposite corner, release). Press **Ctrl+C**. The Clipboard's old contents are replaced. Left-click anywhere in the window to unmark.
- **Cut:** **Ctrl+X** copies the marked text and blanks it out on screen. Only text in modifiable 3270 fields is erased.
- **Erase without copying:** **Ctrl+E**.
- **Paste:** put the 3270 cursor (the blinking underscore) at the top-left corner of where the text should go, which should be a modifiable field, and press **Ctrl+V**. The text overwrites existing text (Insert mode off) or is inserted (Insert mode on). Each line end in the Clipboard moves the cursor to the next line, in the same column the cursor started in.

To get a large modifiable area to paste into, run MUSIC/SP's `PASTE` command (type `/help paste` for details) or use Input mode in the Editor.

**Trailing blanks.** `COPYBLANKS` controls whether the blanks at the end of each marked line are copied. Off (the default) drops them; on keeps them. `COPYBLANKS ON` is often useful when you'll paste with Insert mode on, or into a tn3270 client screen where you want blank or null lines at the end kept. tn3270 clients vary widely in how they handle copy and paste. Set the default in the config file, or change it while running with **Options / Settings**.

---

## 10. Local 3270 keys

Keyboard assignments for a local 3270 session:

### 3270 functions

| 3270 function | Key |
|---|---|
| Clear | Ctrl+Z |
| PA1 | `-` on the numeric keypad |
| PA2 | `+` on the numeric keypad |
| PA3 | `/` on the numeric keypad |
| Reset | Esc |
| Toggle Insert mode | Insert |
| Enter | Enter |
| NewLine | `*` on the numeric keypad, or Ctrl+Enter |
| PF1 to PF12 | F1 to F12 |
| PF13 to PF24 | Shift+F1 to Shift+F12 |
| PF7 | PageUp |
| PF8 | PageDown |
| PF23 | Ctrl+PageUp |
| PF11 | Ctrl+PageDown |
| Erase EOF | Ctrl+End |
| Erase Input | Ctrl+Home |
| Sys-Request | Ctrl+K |

### Clipboard operations

See [Copy and paste](#copy-and-paste) above.

| Operation | Key or mouse |
|---|---|
| Select text | Drag the mouse |
| Unselect text | Left-click |
| Copy to Clipboard | Ctrl+C |
| Cut (copy and erase) | Ctrl+X |
| Erase (no copy) | Ctrl+E |
| Paste from Clipboard | Ctrl+V |
| Undo screen changes | Ctrl+Z (3270 Clear) |

---

## 11. Remote 3270 sessions (tn3270)

You can use **tn3270** (telnet 3270) client software to connect to the system running under Sim390 as a remote 3270 session. Sim390 acts as a tn3270 server, so you can sign on to MUSIC/SP from another machine.

- The port is set by `REMOTE3270PORT`. If it is 0, remote connections aren't accepted.
- If the client runs on the same PC as Sim390, connect to `localhost` (or `127.0.0.1`).
- As a security measure, `REMOTE3270FILTER` statements can allow or refuse connections by the client's IP address.
- Each remote session uses one of the `IODEVICE REMOTE3270` devices.

Many tn3270 clients exist for Windows and Linux, some free, including qws3270, wc3270, c3270 and x3270. Their capabilities vary.

> *Project note:* this project uses **wc3270**. Its setup is covered in the [Terminal Emulator Explainer](Terminal_Emulator_Explainer.md).

---

## 12. Remote 5250 sessions (tn5250)

You can also connect with **tn5250** (telnet 5250) client software, which emulates an IBM 5250 terminal, the kind normally used with an IBM AS/400 or iSeries midrange computer. Sim390 doesn't emulate a midrange computer, but it can act as a tn5250 server: it converts the incoming 5250 data stream into an equivalent 3270 data stream, and converts the 3270 data stream from the ESA/390 operating system back into 5250.

That way a tn5250 terminal can sign on to MUSIC/SP. It's useful for testing tn5250 client software without a real midrange computer. **tn5250 uses the same port as tn3270.**

The help file points to `info5250.txt`, on the Techinfo page of the old Sim390 home page, for more detail on 5250 support.

---

## 13. What's new in Sim390 1.7

**New config statements:** `COPYBLANKS`, `FONT` and `BROWSER`. `FONT` lets you choose the font for local 3270 windows.

**Floating-point emulation:**

- Added the instructions AXR, SXR, MXDR, MXD and DXR.
- Multiply and divide now give exact results as defined in IBM's *Principles of Operation*. They used to use native x86 IEEE floating point, which is faster but slightly less precise, so the low-order 1 to 3 bits of results could differ from a real mainframe.

**Bug fix:** IPM (Insert Program Mask) didn't set the high-order 2 bits of the target register to 0. Now it does.

**New help file:** `sim390_help.htm`, the HTML help and documentation this guide is based on.

**Control window menu changes:**

| Change | Details |
|---|---|
| File / Printer | Now shows the printer file in Notepad |
| Config menu | Renamed to **Options** |
| Options / Settings... | New |
| Options / Display/update config file | Now works |
| Help / Help | Now works, opening `sim390_help.htm` in a web browser |
| Help / About | Updated information |
| Unsupported items | Now show a message box |

---

*Sim390 and its help file are © Copyright Dave Edwards, 2001 - 2008. All rights reserved. This guide is adapted from that help file for personal, non-commercial use, under the conditions of use in [section 2](#2-conditions-of-use).*

*MUSIC/SP is the work of McGill University. Sim390 and the MUSIC/SP demonstration release were made available by the late Dave Edwards. MUSIC/SP 6.2 UM1 is an independent, personal, non-commercial project, not affiliated with or endorsed by McGill University.*
