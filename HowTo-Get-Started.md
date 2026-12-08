# Sim390 MUSIC/SP UM1 — User Mod 1

![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11-blue)
![Architecture](https://img.shields.io/badge/architecture-ESA%2F390-orange)
![MUSIC/SP](https://img.shields.io/badge/MUSIC%2FSP-6.2%20UM1-green)
![UM1 License](https://img.shields.io/badge/UM1-MIT-lightgrey)

| | |
|---|---|
| **System** | 1-volume MUSIC/SP system, Ver. "B" |
| **MUSIC/SP version** | 6.2 (ESA/390) |
| **Modification** | User Mod 1 (UM1) |
| **Original release** | Jun 23, 2006 — D. Edwards |
| **Updated** | Feb 26, 2008 — D. Edwards |
| **Updated** | Dec 05, 2026 — ErnieTech |

> © Copyright Dave Edwards, 2001–2008. All rights reserved.
> User Mod 1 (UM1) by ErnieTech, 2026 — MIT License.

---

## Table of Contents

1. [Conditions of Use](#1-conditions-of-use)
2. [What is Sim390 & MUSIC/SP UM1?](#2-what-is-sim390--musicsp-um1)
3. [Why You May Want to Run MUSIC/SP UM1 Under Sim390](#3-why-you-may-want-to-run-musicsp-um1-under-sim390)
4. [Installing Sim390 on Windows 10/11](#4-installing-sim390-on-windows-1011)
5. [Starting Sim390](#5-starting-sim390)
6. [Signing On to MUSIC/SP UM1](#6-signing-on-to-musicsp-um1)
7. [Keyboard Assignments](#7-keyboard-assignments)
8. [Deeper Dive](#8-deeper-dive)
9. [Where to Get More Information](#9-where-to-get-more-information)
10. [Credits, Copyrights and Conditions of Use](#10-credits-copyrights-and-conditions-of-use)

---

## 1. Conditions of Use

This software, including the Sim390 mainframe emulator, the MUSIC/SP Demo system, and third-party software provided with the MUSIC/SP Demo system, is provided on an **"as-is"** basis, and is intended only for demonstration and evaluation purposes. Use it at your own risk.

The author is not responsible for any damages or losses that may occur from your use of this software, and no support or warranty is provided.

> [!IMPORTANT]
> This software must not be used, sold, or distributed for profit without the written permission of the author. It is provided only for personal use by individuals. Use in a production, commercial, or institutional environment is prohibited unless specific written permission is obtained from the author.

---

## 2. What is Sim390 & MUSIC/SP UM1?

**Sim390** is a Windows application that emulates an ESA/390 mainframe computer. This distribution contains a one-volume MUSIC/SP UM1 system that you can run under the emulator.

**MUSIC/SP** stands for *Multi-User System for Interactive Computing / System Product*. It is a mainframe operating system, similar in flavor to Unix but more oriented towards 3270-type terminals, and used in the IBM System ESA/390 mainframe environment. The original version was developed at **McGill University** in Montreal.

MUSIC/SP has not been used in any academic or production environment since the mid-2000s. Dave Edwards, a long-time McGill computing services staff member, salvaged the system, created a virtual ESA/390 machine for Microsoft Windows, and — with McGill's authorization — gave it to the public for non-commercial use.

### What UM1 adds

The **UM1** versions contain ongoing user modifications by **ErnieTech** that:

- Remove unsupported menus and features specific to the McGill University environment
- Add new features, such as **internet email**

### Terminal access

Sim390 contains a **tn3270** server (telnet for IBM 3270-type terminals) that lets you connect to MUSIC/SP via TCP/IP as an emulated 3270, using any of several available tn3270 clients. It also provides **local 3270 sessions** in various screen sizes (24×80, 32×80, 43×80, 27×132), in which the 3270 emulation is done by Sim390 itself.

---

## 3. Why You May Want to Run MUSIC/SP UM1 Under Sim390

- **Preservation** — Your real mainframe MUSIC/SP system no longer exists, but you still want to run your personal MUSIC/SP programs.
- **Learning** — You want to learn more about how a mainframe operates. The Sim390 control window has tracing and debugging features, as does MUSIC itself. Perhaps you want to write your own mainframe operating system and run it under Sim390.
- **Debugging TCP/IP** — Your MUSIC TCP/IP program isn't working correctly and you want to trace all its socket calls.
  > **Hint:** In the **CPU / Debug and tracing** menu, set `ui.traceio` to hex `1000`. You may also try setting `ui.debug` to `1` or `2`.
- **Easy servers** — You want an easy FTP or Web server for your PC. Setting up a Web page is as simple as creating an HTML file in MUSIC. You can use MUSIC/SP UM1's Rexx language processor to write HTML forms processors and CGI programs.
- **Isolation** — MUSIC/SP UM1's server programs (FTPD and HTTPD), because of their relative simplicity and their isolation from Windows, are not subject to the usual viruses and security holes that plague mainstream Windows and Unix server programs.
- **Languages** — You can write applications in **Assembler, Rexx, PL/1 F, MUSIC Basic, WATFIV Fortran,** and **Waterloo C**. Applications can use TCP/IP sockets and VSAM.
- **It's easy and fun.**

---

## 4. Installing Sim390 on Windows 10/11

`Sim390.zip` contains:

- The latest Sim390 executable (`sim390.exe`)
- The MUSIC/SP UM1 operating system volume (`musicxd.vol`)
- Virtual peripheral files
- HTML help file
- Related files, such as a sample configuration file

**Steps:**

1. Unzip the archive (WinZip, 7-Zip, or Windows' built-in extractor) into a new directory:
   ```
   C:\sim390
   ```
2. The config file `sim390.cfg` should not require any changes.

---

## 5. Starting Sim390

Run the following command, or double-click the executable:

```
C:\sim390\sim390.exe
```

This opens **two windows**:

| Window | Description |
|---|---|
| **Sim390 control window** | A small window with a beige background. |
| **Operator messages (console) window** | Output-only window for messages from the emulator and MUSIC/SP UM1. |

To enter an operator command to MUSIC/SP UM1 (for example, `stop` to shut it down), use the **Input** menu item on the Sim390 control window.

In the messages window you should see Sim390's startup messages, indicating that the configuration file has been read and an ESA/390 Initial Program Load (IPL) has been done. IPL progress messages appear in the operator messages window. When the IPL is finished, the control window will show **"CPU running"** and **"Wait state"**. At this point the ESA/390 CPU is in a run state.

> [!NOTE]
> Some error messages relating to terminal devices are normal during MUSIC/SP UM1 IPL. In UM1, IPL happens automatically when Sim390 starts (see [Common configuration changes](#common-configuration-changes)).

---

## 6. Signing On to MUSIC/SP UM1

### Local session

1. From the **File** menu, choose **Add local 3270 session** to open a 3270 window.
2. Choose a screen size: 24×80, 32×80, 43×80, or 27×132.
3. Press **Enter** to get the MUSIC sign-on screen.
4. Sign on with:

   | Field | Value |
   |---|---|
   | Userid | `$000` |
   | Password | `music` |

5. You can now enter MUSIC/SP UM1 commands such as `edit`, `view`, `library`, `sysdate`, etc.
6. When finished, use the `off` command to sign off.

You can add more local 3270 sessions, up to the number defined in the configuration file.

### Remote session (TN3270)

You can also sign on remotely using a TN3270 client (Hummingbird HostExplorer 4.0 is known to work; several free TN3270 clients are also available). Connect to **port 623**, or whatever port is set by the `remote3270port` statement in the Sim390 config file.

> *"3270" is a type of IBM mainframe terminal. A TN3270 client running on a PC emulates a real 3270 terminal and allows remote connection to a mainframe system.*

> [!WARNING]
> **Change the password of userid `$000`** if your PC is connected to the Internet. After signing on, run:
> ```
> /vip on
> newpw
> ```

### Screen modes

- The `$000` userid starts in **full-screen mode** with the **Admin Facility** main menu; the command input area is near the top of the screen.
- Press **F3** to exit Admin and enter **\*Go mode** — a line-by-line mode with the command input area near the bottom and a larger output area above.
- To re-enter Admin, type `admin` in the \*Go command area.

### Operator console

With MUSIC/SP UM1 running, you can enter operator console commands via the **Input** menu of the Sim390 control window, or by running the `CONSOLE` program while signed on (type `console` in the command area).

> [!CAUTION]
> If you use the mouse to highlight text in the **console messages window**, MUSIC/SP UM1 may appear to freeze — it can't write messages to the console and waits for the writes to complete. Press **Esc** while the console is the active window to clear the freeze.
>
> **Do not close the console window** — doing so shuts down Sim390.

### Shutting down

Enter the operator command `stop` from the **Input** menu. This closes all 3270 terminal sessions and stops MUSIC/SP UM1 (disabled wait state in Sim390). You can then re-IPL MUSIC/SP UM1 or exit Sim390.

---

## 7. Keyboard Assignments

### Local 3270 keys

| 3270 Key | PC Key |
|---|---|
| Clear | `Ctrl`+`Z` |
| PA1 | `-` on numeric keypad |
| PA2 | `+` on numeric keypad |
| PA3 | `/` on numeric keypad |
| Newline | `*` on numeric keypad, or `Ctrl`+`Enter` |
| Reset | `Esc` |
| PF1 – PF12 | `F1` – `F12` |
| PF13 – PF24 | `Shift`+`F1` – `Shift`+`F12` |
| PF7 | `PageUp` |
| PF8 | `PageDown` |
| PF23 | `Ctrl`+`PageUp` |
| PF11 | `Ctrl`+`PageDown` |
| Erase EOF | `Ctrl`+`End` |
| Erase Input | `Ctrl`+`Home` |
| Sys-Request | `Ctrl`+`K` |

### Clipboard operations (local 3270 window)

Use the left mouse button to select a block of text, then:

| Action | Keys | Description |
|---|---|---|
| Copy | `Ctrl`+`C` | Copy selected text to the Clipboard. |
| Cut | `Ctrl`+`X` | Copy to the Clipboard and erase the block. |
| Erase | `Ctrl`+`E` | Erase without copying to the Clipboard. |
| Paste | `Ctrl`+`V` | Paste at the 3270 cursor location (cursor must be in a modifiable field). |
| Unselect | Left-click | Clear the selection. |

> **Tip:** To get a large area to paste into, run the `PASTE` program or use Input Mode of the MUSIC Editor.

---

## 8. Deeper Dive

### What's in version 6.2

The MUSIC/SP UM1 system in this distribution is **version 6 release 2 (6.2)**. It is equivalent to the previous 6.1 *Demo* system, with these changes:

- All 6.1 update files have been applied:
  `help.arc`, `man.arc`, `admin.arc`, `misc1.arc`, `fix_http1.arc`, `misc2.arc`, `misc3.arc`, `conf.arc`, `misc4.arc`, `misc5.arc`, `pl1fbas.arc`, `musbasic.arc`, `misc6.arc`, `misc7.arc`, `watc.arc`, `misc8.arc`, `misc9.arc`, `misc10.arc`, `misc11.arc`
- The MUSICX volume (`musicxd.vol`) is now **150 MB** (was 92 MB).
- The system Load Library has been expanded.
- The system Save Library has been enlarged and now has about **50 MB** of free space.
- The version number in the MUSIC/SP UM1 nucleus has been changed from 6.1 to 6.2.
- More explanatory comments have been added to the default Sim390 configuration file `musicxdm.cfg`.

### Feature support

MUSIC running under Sim390 supports most features of mainframe MUSIC/SP, **except** those related to VM (e.g. spool files) and mainframe tapes. (Tapes can be used with MUSIC/SP under Hercules.)

It is a true multi-tasking operating system with preemptive task scheduling, good security, and high reliability. It supports TCP/IP, including:

- FTP client
- FTP server (FTPD)
- Web server (HTTPD)
- Telnet 3270 (TN3270) server for remote logins

A tn5250 server is being developed, which will let Sim390 accept connections from a tn5250 client emulating an IBM 5250-type terminal.

### About this system

The MUSIC/SP UM1 system included with this package is a **functional system intended for personal use only**. Many of the normal MUSIC/SP Save Library files that were available in the McGill University environment are not present. However, the system is at level MUSIC/SP 6.2 (MUSIC/ESA), most basic MUSIC/SP utilities (including an FTP client) are available, and files can be added from MUSIC archive (`.arc`) files. The MUSICX volume can be enlarged, and other disk volumes can be added.

📚 **Manuals are in the `/docs` folder.**

> [!WARNING]
> Be careful when copying nucleus or system utility files from an earlier MUSIC/SP version (e.g. 5.1 or 5.3) to MUSIC/ESA (6.x). MUSIC/ESA uses **ESA/390 mode**, as required by Sim390, while earlier MUSIC/SP releases use **S/370 mode** — the I/O model and some CPU instructions differ. This applies especially to nucleus modules and system utilities.

### Email — new in UM1

VM is not present, so MUSIC/SP operations that depend on VM (such as spool file I/O) do not work. As a result, MUSIC/SP's original `MAIL` and `RDMAILER` programs cannot send or receive external email.

> [!TIP]
> **UM1 adds a new `EMAIL` command** that sends mail over SMTP via a **Proton Mail Bridge**, using Sim390's TCP/IP support to deliver mail from MUSIC/SP UM1 to an external SMTP server. This feature is only in UM1 — it is not part of the original MUSIC/SP distribution.

### No tapes — use FTP

Sim390 has no mainframe tape support. The best way to move data in or out of MUSIC is **FTP**. MUSIC/SP UM1 has both an FTP client and server, and FTP can rapidly transfer files between MUSIC/SP UM1 and Windows on the same machine — use Windows' `ftp.exe` client with MUSIC's FTPD server. See `ftphelp.txt` for details.

### Batch jobs

- **Sample job:** see MUSIC file `ccde:batch.job`.
- **Read a PC file as a batch job** from the card reader (device `00C`): use the **Reader file** dialog from the **File** menu of the Sim390 control window.

### Printed output — new `PRTOUTPUT` command

> [!NOTE]
> **Known issue:** MUSIC/SP UM1 has an unresolved bug that keeps print jobs from reaching the virtual printer (device `00E`). Instead of routing output with `ROUTE(MUSIC)` to the MUSIC Output Queue or the printer, use the new UM1 **`PRTOUTPUT`** command to view the output.

### Common configuration changes

| Setting | Default in UM1 | Where to change it |
|---|---|---|
| Memory size available to MUSIC/SP UM1 | — | `memory` statement in the Sim390 config file |
| Auto-IPL when Sim390 starts | **On** | `autoipl` statement in the Sim390 config file (comment it out to disable) |
| TN3270 server port | **623** | `remote3270port` statement in the Sim390 config file |
| FTPD and HTTPD ports | — | MUSIC/SP UM1 file `$tcp:inetd.ports` |
| Time zone, DNS servers, HTTPD settings | — | MUSIC/SP UM1 file `$tcp:tcpip.config` |

**Memory sizing:** to avoid excessive swapping and paging at the Windows level, keep MUSIC/SP UM1's memory considerably below your PC's real memory. Typical sizes:

| Size | Memory |
|---|---|
| Small | 6M or 8M |
| Medium | 16M |
| Large | 32M |

### "McGill mode" nucleus

The nucleus modules of MUSIC/SP UM1 under Sim390 were assembled in **"McGill mode"** rather than the normal **"MUSIC mode"**: `&OPSYS` in macro `SYSTEM.M` was set to `'MCGILL'` rather than `'MUSIC'`. As a result, `CALL SYSENV(1,N)` returns `N=1`, not `0`. This means MUSIC BTRMs (background tasks such as SYSLG, AUTOSUB, and INETD) are set up using userid `CFMN` instead of `$MON`.

### FBA disk devices

Sim390 uses emulated **FBA (Fixed Block Architecture)** disk devices with a **512-byte** block size. Each FBA device is a binary PC file, logically a sequence of 512-byte blocks numbered 0, 1, 2, … — block 0 at file offset 0, block 1 at offset 512, and so on. Each volume is represented by an `iodevice` statement in the Sim390 config file.

The MUSIC nucleus (see `$gen:nucgen.job`) allows ESA/390 FBA device numbers **201–206** and **301–306**. Using the provided 1-volume MUSICX as a base, you can build a larger MUSIC/SP UM1 system by:

- Increasing the size of `musicxd.vol`
- Adding more FBA volumes
- Enlarging MUSIC/SP UM1 system data sets (scratch, swap, page, acct)
- Adding more Save Library data sets

### Background tasks (BTRMs)

| Task | Userid | Configuration |
|---|---|---|
| SYSLG (system log server) | `CFMN001` | `$pgm:syslg.define` — by default most log records are discarded |
| AUTOSUB (job scheduler) | `CFMN002` | `cfmn:auto.data1` — e.g. schedule jobs to run at set times |
| INETD | `CFMN003` | — |

> [!NOTE]
> Since VM is not present under Sim390, the BTRMs **VMREADX**, **RDMAILER**, and **AUTOPR** should not be set up.

---

## 9. Where to Get More Information

*(Note: these references are quite old.)*

- **Dave Edwards** — creator of Sim390 (passed away in 2009)
- **Additional web page:** <http://canpub.com/teammpg/de/mcgweb>

These sites and others have general MUSIC/SP documentation and downloads, including most manuals (slightly out of date). Several former MUSIC/SP customer sites, including McGill University, have had staff familiar with the usage, configuration, and internals of MUSIC/SP.

**ESA/390 architecture:** see IBM's online manuals at [www.ibm.com](https://www.ibm.com), for example the *ESA/390 Principles of Operation*.

---

## 10. Credits, Copyrights and Conditions of Use

- **Sim390** is © Copyright Dave Edwards, 2001–2008. All rights reserved.
- **MUSIC/SP operating system** is © Copyright McGill University, 1989–2000. Additions and modifications to MUSIC/SP and its components made in 2001 and later, as distributed with the MUSIC/SP Demo system, are © Copyright Dave Edwards, 2001–2008.
- **Waterloo C compiler and library** is © Copyright University of Waterloo, 1989. It is distributed with the MUSIC/SP Demo system without support, warranty, or source code. It is to be run only on the MUSIC/SP Demo system under Sim390, Hercules, or a similar mainframe emulator, and must not be repackaged or redistributed for use under any other system.
- **User Mod 1 (UM1)** by ErnieTech — MIT License.

---

<p align="center"><i>In memory of Dave Edwards, who kept MUSIC/SP alive.</i></p>

