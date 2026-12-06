# Sim390.cfg Explained

A line-by-line guide to the Sim390 configuration file used by **MUSIC/SP 6.2 UM1**, a highly modified version of McGill University's MUSIC/SP running on Dave Edwards' Sim390 ESA/390 emulator under Windows.

The file lives at `C:\MUSIC_SP\sim390.cfg`. Sim390 reads it once, at start-up, and builds the "mainframe" from it: how much memory the machine has, which devices are attached at which addresses, and how terminals connect.

**Source:** everything here comes from the *Sim390 - Help* file for Sim390 version 1.7 (Feb. 25, 2008, `sim390_help.htm`), the stock `config_sample.txt` shipped with the MUSIC/SP Demo system, and this project's own change log. Where the help file is unclear or wrong, that is flagged with a ⚠️.

---

## Contents

1. [Ground rules for the file](#1-ground-rules-for-the-file)
2. [Walk-through of our sim390.cfg](#2-walk-through-of-our-sim390cfg)
3. [How ours differs from the stock sample](#3-how-ours-differs-from-the-stock-sample)
4. [Other statements and options you can use](#4-other-statements-and-options-you-can-use)
5. [Starting Sim390 with a config file](#5-starting-sim390-with-a-config-file)
6. [Suggested updates to our file](#6-suggested-updates-to-our-file)
7. [Quick reference card](#7-quick-reference-card)

---

## 1. Ground rules for the file

These apply to every line:

- **It's a plain text file.** Edit it with Notepad. Sim390 doesn't care about the extension (`.cfg`, `.txt`, anything).
- **Changes need a restart.** Sim390 only reads the file when it starts. Shut down MUSIC/SP (`stop` from the console), exit Sim390, then start it again.
- **Comments** start with `*`, `#` or `;` **in column 1**. A comment character anywhere else is not a comment. (`REMOTE3270FILTER` is the exception: it allows a trailing comment after the address, which is why `// loopback addr` works on those lines.)
- **Case doesn't matter**, except in the `TITLE` text and font names.
- **Order usually doesn't matter**, except for `REMOTE3270FILTER` lines, which are checked top to bottom.
- **Items are separated by one or more blanks.**
- **File names must contain a period** and **must not contain blanks**. So `C:\MUSIC_SP\musicxd.vol` is fine; `C:\My Files\musicxd.vol` would not work.
- **Device files must already exist.** If a disk or printer file is missing, Sim390 marks that device "invalid" and carries on without it.
- **Bad lines are skipped, not fatal.** An invalid statement is ignored, sometimes with a red warning on the operator console. If the disk line is the bad one, you won't be able to IPL.
- **Device numbers** (`devnum`) are 1 to 4 hex digits. MUSIC/SP uses 3, such as `201` or `0F0`. Old manuals call these "device addresses"; the first digit is sometimes called the channel number. If you know MVS, think of these as the UCB addresses you'd see in a `D U` display.
- **Memory sizes** can be written as `n`, `nK` or `nM`. `10m` and `10240k` mean the same thing.

---

## 2. Walk-through of our sim390.cfg

### 2.1 Header comments

```
* ====================================================================
* Sim390 Configuration File - Custom MUSIC/SP Spin-Off System
* Directory Location: C:\MUSIC_SP
* ====================================================================
```

Comments only. Sim390 ignores them (unless `LIST ON` is active, see [2.7](#27-list-on--list-off)).

### 2.2 Window title

```
title Sim390 - K3DFD-OS
```

**`TITLE text`** sets the text shown in the title bar of every Sim390 window (Control, Operator console, local 3270 sessions). The text can contain blanks and is **not** put in quotes. The help file recommends starting it with "Sim390". With no `TITLE` line, the title is just "Sim390".

> ✏️ **Needs updating.** The project dropped the K3DFD-OS name. This should now read:
> ```
> title Sim390 - MUSIC/SP 6.2 UM1
> ```
> (This is already on the to-do list in the change log.)

### 2.3 Fonts for local 3270 windows

```
font loc3270 facename "Lucida Console" charwid 12 charht 18
font loc3270model5 facename "Lucida Console" charwid 10 charht 16
```

**`FONT where FACENAME name CHARWID w CHARHT h WEIGHT x`** (new in Sim390 1.7) picks the font for local 3270 windows.

| Part | Meaning |
|---|---|
| `where` | Which windows. Must come first. `loc3270` = all local 3270 windows; `loc3270model5` = only Model 5 (27 x 132) windows; `loc3270custom` = custom sizes (⚠️ not supported yet in 1.7). |
| `FACENAME` | The font name. **Must be fixed-pitch** (every character the same width). Put it in quotes if it has a blank. Case matters. Good choices: Lucida Console, Courier New, Terminal, Consolas. |
| `CHARWID` | Approximate character width in pixels. |
| `CHARHT` | Approximate character height in pixels. |
| `WEIGHT` | Boldness, 1 to 1000. 400 = regular (the default), 700 = bold. Not used in our file. |

How ours works out:

- Our daily screen is **Model 4 (43 x 80)**. There's no separate Model 4 setting, so it uses the `loc3270` line: Lucida Console, 12 x 18 pixels.
- A **Model 5 (27 x 132)** window is wider, so it gets the smaller 10 x 16 font from the `loc3270model5` line.
- Windows picks the closest real font to what you ask for, so expect to experiment. A rough guide to window size: 80 columns x 12 px ≈ 960 px wide, and 43 rows x 18 px ≈ 774 px tall, plus borders.

Example of a bold variant:

```
font loc3270 facename "Lucida Console" charwid 12 charht 18 weight 700
```

> These lines only affect Sim390's **own** 3270 windows. A TN3270 client like wc3270 has its own font settings.

### 2.4 Memory and the operator console

```
memory 16M
```

**`MEMORY n`** is the main storage size of the emulated machine, allocated when Sim390 starts. It's also the most an IPL can use. Default is `8M`; maximum is about `2000M`. 16M matches the stock sample and is plenty for a single-user MUSIC/SP system.

```
console columns 80 rows 200
```

**`CONSOLE [COLUMNS n] [ROWS m]`** sets the size of the operator console's *scroll-back buffer*, not the visible window. Columns should be at least 80, rows at least 25 (the defaults are 80 and 25). With 200 rows you can scroll back through the last 200 lines of console messages. You could raise it (for example `rows 1000`) to keep more history after a busy start-up.

### 2.5 Automatic IPL (boot)

```
autoipl 201 blankcmd
```

**`AUTOIPL devnum [MEMORY n] [BLANKCOMMAND]`** makes Sim390 IPL (boot) by itself as soon as it starts.

- `201` is the device to IPL from: our system disk, `musicxd.vol` (see [2.9](#29-the-system-disk)).
- `blankcmd` (short for `BLANKCOMMAND`) answers MUSIC/SP's first console prompt with a blank line, so start-up finishes without anyone typing at the console. This is what lets the server come back on its own after a reboot.
- `MEMORY n` is optional. Leave it out (or use 0) to use the full `memory` value.

For an MVS person: this is the equivalent of the operator doing the IPL from the HMC with the load address `201` and then pressing Enter at the first prompt.

To start Sim390 **without** auto-IPL for one session (handy for maintenance), add `NOAUTOIPL` to the command line. See [section 5](#5-starting-sim390-with-a-config-file).

### 2.6 The TN3270 server (remote terminals)

```
list on
remote3270port 623
remote3270filter allow 127.0.0.1     // loopback addr (localhost)
remote3270filter deny all            // deny all others
list off
```

**`REMOTE3270PORT n`** is the TCP port Sim390 listens on for TN3270 clients such as wc3270. `0` turns the TN3270 server off.

> ⚠️ **The comment in our file is wrong.** It says "Default: 623 or 2023". According to the help file, the real default (with no `remote3270port` line at all) is **port 23**, the standard Telnet port. **2023** is just what the stock sample uses, and **623** is our own choice. We picked 623 because it fits next to MUSIC/SP's own FTP (621) and HTTP (801) ports.

> ℹ️ **About ports below 1024.** On Linux and macOS, only an administrator can open a port below 1024. **Windows has no such rule**, so Sim390 can use 623 as a normal user. What Windows *does* care about is the firewall: port 623 has to be allowed inbound from the local subnet, which our server prep script already does. If Sim390 were ever run under Wine on Linux, 623 would need root, and 2023 would be the easier choice.

**`REMOTE3270FILTER ALLOW|DENY address [comment]`** decides which client IP addresses may connect. The rules:

1. Lines are checked **in order, top to bottom**. The **first match wins**.
2. The address can be full or partial:
   - `127.0.0.1` matches only that address.
   - `192.168.1` matches any `192.168.1.*` address.
   - `192.168` matches any `192.168.*.*` address.
   - `ALL` (or `ANY`) matches everything.
3. ⚠️ **If nothing matches, the connection is allowed.** That's why the final `deny all` line matters so much. Without it, anyone who can reach the port gets in.
4. With no filter lines at all, everyone is allowed.
5. Aliases: `ACCEPT` = `ALLOW`; `REFUSE` and `REJECT` = `DENY`. Short form of the keyword: `REM3270FILT`. Up to 500 filter lines.

Our file as uploaded allows **only the machine Sim390 runs on** (127.0.0.1). That was the original setting. On **2026-12-04** the server's live copy was widened so the main PC and the Nitro 5 could connect over the LAN. The home-LAN version looks like this:

```
remote3270filter allow 127.0.0.1     // this PC (localhost)
remote3270filter allow 192.168.1     // any PC on the home LAN
remote3270filter deny all            // everyone else
```

A tighter version that names each PC instead of the whole subnet:

```
remote3270filter allow 127.0.0.1     // the server itself
remote3270filter allow 192.168.1.50  // main development PC (example address)
remote3270filter allow 192.168.1.60  // Nitro 5 (example address)
remote3270filter deny all
```

(The `.50` and `.60` addresses are placeholders. Use the real ones from `ipconfig` on each PC, ideally fixed with a DHCP reservation in the router.)

> 🔒 TN3270 is **not encrypted**. Keep port 623 on the home LAN only. Never forward it through the router to the Internet.

**Checking your filters.** To confirm Sim390 actually stored the filter lines, put `debug 1` before them and `debug 0` after, start Sim390, read the console, then take the debug lines back out:

```
debug 1
remote3270filter allow 127.0.0.1
remote3270filter allow 192.168.1
remote3270filter deny all
debug 0
```

**Bonus: TN5250.** The same port also accepts **TN5250** clients (the AS/400 terminal type). Sim390 converts between 5250 and 3270 on the fly. Handy for testing, but we don't need it.

### 2.7 LIST ON / LIST OFF

You'll see `list on` and `list off` wrapped around several blocks.

**`LIST ON`** echoes every following config line (comments too) onto the operator console, each one prefixed with `Config:`. **`LIST OFF`** stops it, and is the default at the top of the file. `LIST` on its own counts as `LIST ON`.

The `list` lines themselves are never echoed, as long as `list` starts in column 1.

Why use it: when Sim390 starts, you get a record on the console of exactly which device lines it read. That's a quick way to check a change took effect. If you'd rather have a quiet console, delete the `list` lines; nothing else changes.

> ⚠️ In the disk section our file has `*list on` and `*list off`. The `*` in column 1 turns them into **comments**, so the disk line is **not** listed. That's harmless, just something to know. Remove the `*` if you want the disk line echoed too.

### 2.8 Core I/O devices

Every `IODEVICE` line plugs one device into the emulated mainframe at one address. The general form is:

```
IODEVICE type devnum [filename] [options]
```

Short forms Sim390 accepts: `IODEV`, `CONS`, `RDR`, `PRINT` / `PRT` / `PRN`, `PUN`, `LOC3270`, `REM3270`, `APP` (for APPEND), `INV` (for INVALID).

Any device can be given the `INVALID` option. That creates the device but switches it off, so MUSIC/SP sees it as unusable.

```
iodevice console 00F
```

**Operator console at 00F.** Messages from MUSIC/SP appear in the Sim390 *Operator console* window. Note that you **don't type into that window**. Operator commands (like `stop`) are entered with the **Console** or **Input** menu in the Sim390 *Control* window.

```
iodevice reader 00C
```

**Card reader at 00C.** A virtual card reader. You choose what it reads at run time with **File > Reader file...** in the Control window. A *Text* file is an ordinary Windows text file that Sim390 converts from ASCII to EBCDIC. A *Binary* file is already in mainframe form: 80-byte EBCDIC records with no line ends. This is how you'd feed a card deck (a job) to MUSIC/SP from Windows.

```
iodevice punch 00D invalid
```

**Card punch at 00D, switched off.** Sim390 1.7 doesn't support punch devices yet, so the line reserves the address but marks it `invalid`. It's kept so MUSIC/SP's device table matches the stock layout. Leave it as is.

```
iodevice printer 00E C:\MUSIC_SP\printout.txt append
```

**Line printer at 00E.** Instead of paper, print lines go into `C:\MUSIC_SP\printout.txt`.

- `APPEND` (the default) adds new output to the end of the file. `NOAPPEND` starts the file fresh each time Sim390 starts.
- ⚠️ The file **must exist before Sim390 starts**. If it's missing, the printer is marked invalid. To create an empty one: `type nul > C:\MUSIC_SP\printout.txt` at a Command Prompt.
- To view it, use **File > Printer: display output file** in the Control window. It opens in Notepad, and the newest output is at the bottom. Set Notepad's font to something fixed-pitch, like Courier New 10.
- With `append`, the file grows forever. Rename or trim it now and then while Sim390 is stopped.

### 2.9 The system disk

```
*list on
iodevice diskf512 201 C:\MUSIC_SP\musicxd.vol
*list off
```

**`IODEVICE DISKF512 devnum filename [options]`** attaches a Windows file as an FBA disk with 512-byte blocks, the same as an IBM **3370**. Sim390 supports only FBA disks (3310, 3370, 9332, 9335, 9336, 0671 types). There's no CKD (3380/3390) support, which is the big difference from an MVS system under Hercules.

Our one and only volume is `musicxd.vol` at address **201**, the same address `autoipl` boots from. The whole operating system, every user's files and the Save Library live in this one file. That's why backing up the mainframe means copying `musicxd.vol` while Sim390 is stopped.

Options you can add after the filename:

| Option | What it does | When to use it |
|---|---|---|
| *(none)* | Sim390 opens the file read/write. Other Windows programs may read it but not write. | Normal use. This is what we have. |
| `READONLY` | MUSIC/SP can read but not write. A write gives an I/O error. | A reference or test copy you must not change. |
| `NOSHARE` | No other Windows program can open the file at all, not even to read. | Extra safety: stops a backup tool or virus scanner touching it while it's live. |
| `WRITESHARE` | Other programs can open it for reading **and writing**. | ⚠️ Dangerous. Two systems writing to the same volume can corrupt the Save Library. Only with `READONLY`, or for a data volume where a human controls access. |
| `WRITETHRU` | Every write goes straight to the physical disk, bypassing Windows caching. | Slower. Only for security tools such as file wipers. |

> ⚠️ **About size limits.** The help file says the largest file Sim390 supports is "2 MB (2\*\*31-1 = 2,147,483,647 bytes)" and the largest MUSIC/SP volume is "1 MB (2,097,152 512-byte blocks)". Those are typos: the numbers work out to about **2 GB** and **1 GB**. (2,097,152 blocks x 512 bytes = 1,073,741,824 bytes, which is 1 GB.) Our `musicxd.vol` is far below either.

**Adding a second disk.** If you ever want a separate volume for your own data, create it with MUSIC/SP's `INITFBA` utility (it writes a volume label and an empty VTOC), then add a line with a new address:

```
iodevice diskf512 202 C:\MUSIC_SP\musicdat.vol
```

Check the MUSIC/SP admin manuals for how to make the new volume known to the system before relying on it. This guide doesn't cover that step.

### 2.10 3270 terminals

```
iodevice local3270 0F0
iodevice local3270 0F1
iodevice local3270 0F2
iodevice local3270 0F3
```

**Four local 3270 terminals, addresses 0F0 to 0F3.** These are Sim390's own terminal windows, wired straight into the emulator. They don't use TCP/IP at all. Open one with **File > Add local 3270 session** in the Control window, then pick a screen size:

| Model | Size (rows x columns) | Font line used |
|---|---|---|
| 2 | 24 x 80 | `loc3270` |
| 3 | 32 x 80 | `loc3270` |
| **4** | **43 x 80** (our daily choice, and the help file's recommendation) | `loc3270` |
| 5 | 27 x 132 | `loc3270model5` |

They support most features of an extended 16-colour 3270. See the key map in [section 7](#7-quick-reference-card).

```
iodevice remote3270 0F4
iodevice remote3270 0F5
iodevice remote3270 0F6
iodevice remote3270 0F7
```

**Four remote 3270 terminals, addresses 0F4 to 0F7.** These are the "slots" that TN3270 clients (wc3270 and friends) land on when they connect to port 623. Four lines means at most four remote users at once. Add more lines (`0F8`, `0F9`, ...) if you ever need more. Remove them all, or set `remote3270port 0`, if you never want remote access.

> ⚠️ Not verified: MUSIC/SP probably also needs to know about any new terminal address (in its nucleus device table) before it will use it. Check that before relying on extra terminals.

---

## 3. How ours differs from the stock sample

The stock `config_sample.txt` came with the MUSIC/SP Demo system and assumes everything lives in `c:\sim390dm`.

| Item | Stock `config_sample.txt` | Our `sim390.cfg` | Why |
|---|---|---|---|
| Title | `Sim390 MUSIC/SP Demo system` | `Sim390 - K3DFD-OS` | Our own name. Now out of date: should become `Sim390 - MUSIC/SP 6.2 UM1`. |
| Fonts | None (Sim390's default font) | Lucida Console 12 x 18; Model 5 at 10 x 16 | Larger, clearer text on the Model 4 screen. Added 2026-11-30. |
| TN3270 port | `2023` | `623` | Sits next to MUSIC/SP's FTP (621) and HTTP (801) ports. |
| Folder | `c:\sim390dm` | `C:\MUSIC_SP` | Our install folder. |
| Printer file | `c:\sim390dm\printout.txt` | `C:\MUSIC_SP\printout.txt` | Same, new folder. |
| Disk file | `c:\sim390dm\musicxd.vol` | `C:\MUSIC_SP\musicxd.vol` | Same, new folder. |
| `list on/off` | Around the filter and the printer/disk lines | Around the filter, the core devices and both terminal groups; disk ones commented out | More of the set-up echoed to the console. |
| Comments | Short notes | Section headers for each group | Easier to read. |
| Remote filter | Localhost only | Localhost only (as uploaded); the server's live copy allows the LAN since 2026-12-04 | So other PCs on the home network can connect. |

Everything else (memory, console size, auto-IPL, device addresses, the invalid punch, four local plus four remote terminals) is identical to the sample.

---

## 4. Other statements and options you can use

These are valid in Sim390 1.7 but not in our file. None are needed today; they're here so you know they exist.

### `COPYBLANKS ON | OFF`

Controls copy-to-clipboard from a local 3270 window. With `ON`, trailing blanks on each line are copied too; with `OFF` (the default) they're trimmed. `ON` helps when you'll paste the text back with Insert mode on, or into a TN3270 client and want to keep blank lines. You can also flip it for one session with **Options > Settings...**.

```
copyblanks on
```

### `BROWSER filespec`

Tells Sim390 which web browser to use for **Help > Help** (which opens `sim390_help.htm`). Without it, Sim390 falls back to a built-in default, probably Internet Explorer, which may not work on Windows 11. The path must end in `.exe` and must be in quotes if it has a blank. The help file should sit in the same folder as the Sim390 `.exe`.

```
browser "C:\Program Files\Mozilla Firefox\firefox.exe"
```

or for Edge:

```
browser "C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe"
```

(Check the path on your own PC; it varies by install.)

### `WINTIMEADJ n`

A correction factor if Sim390's clock drifts behind the PC's clock by a few seconds a day. Default `0` (no adjustment). The help file says it was needed (n=6629) on Windows 98/NT and not on Windows 2000. Untested on Windows 11. Only add it if you actually see drift.

### `DEBUG n`

Turns on Sim390's internal debug messages while the config file is being read. `0` = off (default). The main practical use is checking `REMOTE3270FILTER` lines, as shown in [2.6](#26-the-tn3270-server-remote-terminals). Always end with `debug 0`.

### `IODEVICE NONE devnum [INVALID]`

Creates a dummy device. Several `iodevice none xxx invalid` lines can be used to reserve addresses so nothing else takes them.

### Disk options

`READONLY`, `NOSHARE`, `WRITESHARE`, `WRITETHRU`: see the table in [2.9](#29-the-system-disk).

### Printer option

`NOAPPEND`: start a fresh `printout.txt` every time Sim390 starts, instead of adding to the end.

---

## 5. Starting Sim390 with a config file

The general command is:

```
sim390_17.exe [configfile] [NOAUTOIPL]
```

- With no config file named, Sim390 looks for `sim390.cfg` in the current folder. That's why our Startup shortcut sets **Start in** to `C:\MUSIC_SP`.
- If the config file is missing, Sim390 still starts, but with no devices, so it can't IPL.
- `NOIPL` or `NOAUTOIPL` on the command line skips the `autoipl` statement for that run.

Examples:

```
cd C:\MUSIC_SP
sim390_17.exe
```

```
C:\MUSIC_SP\sim390_17.exe C:\MUSIC_SP\sim390.cfg NOAUTOIPL
```

While Sim390 is running, **Options > Display/update config file** opens the current file in Notepad. Remember, edits only take effect after a restart.

**Running two copies.** You can run more than one Sim390 at once, but each needs its own config, its own printer file, its own TN3270 port, and its own writable copy of any disk. The help file's safe pattern for sharing one volume:

```
* System 1 (read/write):
iodevice diskf512 201 C:\MUSIC_SP\musicxd.vol

* System 2 (read only):
iodevice diskf512 201 C:\MUSIC_SP\musicxd.vol readonly writeshare
```

---

## 6. Suggested updates to our file

1. **Title:** change to `title Sim390 - MUSIC/SP 6.2 UM1`.
2. **Header comment:** "Custom MUSIC/SP Spin-Off System" could become "MUSIC/SP 6.2 UM1".
3. **Port comment:** change "(Default: 623 or 2023)" to something accurate, such as "Sim390 default is 23; the stock sample uses 2023; we use 623".
4. **Filter:** make sure the copy in GitHub matches the server's live LAN filter, or note that the GitHub copy is the localhost-only version.
5. **Optional:** add a `browser` line so **Help > Help** works on Windows 11.
6. **Optional:** remove the `*` from `*list on` / `*list off` if you want the disk line echoed at start-up.

Putting it together, a cleaned-up version:

```
* ====================================================================
* Sim390 Configuration File - MUSIC/SP 6.2 UM1
* Directory Location: C:\MUSIC_SP
* ====================================================================

* Window title for all Sim390 windows
title Sim390 - MUSIC/SP 6.2 UM1

* Fonts for local 3270 session windows (restart Sim390 to apply)
* Model 2/3/4 windows use loc3270; Model 5 (27x132) uses loc3270model5
font loc3270 facename "Lucida Console" charwid 12 charht 18
font loc3270model5 facename "Lucida Console" charwid 10 charht 16

* Browser for Help > Help (check this path on your PC)
browser "C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe"

* --------------------------------------------------------------------
* Memory & Console Display
* --------------------------------------------------------------------
memory 16M
console columns 80 rows 200

* --------------------------------------------------------------------
* Auto-IPL: boot from disk 201, answer the first console prompt
* --------------------------------------------------------------------
autoipl 201 blankcmd

* --------------------------------------------------------------------
* TN3270 server
* Sim390 default port is 23; stock sample uses 2023; we use 623.
* Set to 0 to disable. First matching filter line wins;
* no match = ALLOWED, so always end with "deny all".
* --------------------------------------------------------------------
list on
remote3270port 623
remote3270filter allow 127.0.0.1     // this PC (localhost)
remote3270filter allow 192.168.1     // home LAN
remote3270filter deny all            // everyone else
list off

* --------------------------------------------------------------------
* Core System I/O Devices
* --------------------------------------------------------------------
list on
iodevice console 00F
iodevice reader 00C
* Card punch is not supported by Sim390 1.7:
iodevice punch 00D invalid
* Printer file must exist before Sim390 starts:
iodevice printer 00E C:\MUSIC_SP\printout.txt append
list off

* --------------------------------------------------------------------
* DASD: system volume (FBA, 3370-type)
* --------------------------------------------------------------------
list on
iodevice diskf512 201 C:\MUSIC_SP\musicxd.vol
list off

* --------------------------------------------------------------------
* 3270 Terminals
* --------------------------------------------------------------------
list on
* Local sessions (File > Add local 3270 session):
iodevice local3270 0F0
iodevice local3270 0F1
iodevice local3270 0F2
iodevice local3270 0F3
* Remote sessions (TN3270 clients on port 623):
iodevice remote3270 0F4
iodevice remote3270 0F5
iodevice remote3270 0F6
iodevice remote3270 0F7
list off
```

Back up the current `sim390.cfg` before swapping it in, as the change log already does (for example `sim390_2026-12-06.cfg.bak`).

---

## 7. Quick reference card

### Statements

| Statement | Purpose | Default |
|---|---|---|
| `TITLE text` | Window title text | `Sim390` |
| `FONT where FACENAME .. CHARWID .. CHARHT .. WEIGHT ..` | Local 3270 window font | Sim390's built-in font |
| `MEMORY n` | Main storage size | `8M` (max about `2000M`) |
| `CONSOLE COLUMNS n ROWS m` | Console scroll-back buffer | 80 x 25 |
| `AUTOIPL devnum [MEMORY n] [BLANKCMD]` | Boot automatically at start-up | No auto-IPL |
| `REMOTE3270PORT n` | TN3270 listen port; 0 = off | `23` |
| `REMOTE3270FILTER ALLOW/DENY addr` | Who may connect (first match wins) | Allow all |
| `LIST ON` / `LIST OFF` | Echo config lines to console | Off |
| `COPYBLANKS ON/OFF` | Keep trailing blanks on copy | Off |
| `BROWSER "path.exe"` | Browser for Help | Built-in default |
| `WINTIMEADJ n` | Clock drift correction | `0` |
| `DEBUG n` | Debug messages while reading config | `0` |
| `IODEVICE type devnum ...` | Attach a device | — |

### Device types

| Type | Example | Notes |
|---|---|---|
| `CONSOLE` | `iodevice console 00F` | Operator console |
| `READER` | `iodevice reader 00C` | File chosen at run time from the File menu |
| `PUNCH` | `iodevice punch 00D invalid` | Not supported in 1.7 |
| `PRINTER` | `iodevice printer 00E file.txt append` | File must exist; `APPEND` default |
| `DISKF512` | `iodevice diskf512 201 file.vol` | FBA 512-byte blocks (3370) |
| `LOCAL3270` | `iodevice local3270 0F0` | Sim390 terminal window |
| `REMOTE3270` | `iodevice remote3270 0F4` | TN3270 client slot |
| `NONE` | `iodevice none 0FF invalid` | Reserve an address |

### Local 3270 keys

| 3270 function | Key |
|---|---|
| Enter | Enter |
| Clear | Ctrl+Z |
| PA1 / PA2 / PA3 | Keypad `-` / `+` / `/` |
| Reset | Esc |
| Insert mode | Insert |
| NewLine | Keypad `*` or Ctrl+Enter |
| PF1–PF12 | F1–F12 |
| PF13–PF24 | Shift+F1–Shift+F12 |
| PF7 / PF8 | PageUp / PageDown |
| PF11 / PF23 | Ctrl+PageDown / Ctrl+PageUp |
| Erase EOF | Ctrl+End |
| Erase Input | Ctrl+Home |
| SysReq | Ctrl+K |
| Copy / Cut / Paste | Ctrl+C / Ctrl+X / Ctrl+V (drag the mouse to mark text) |
| Erase marked text | Ctrl+E |

---

*MUSIC/SP is the work of McGill University. Sim390 and the MUSIC/SP demonstration release were made available by the late Dave Edwards. MUSIC/SP 6.2 UM1 is an independent, personal, non-commercial project, not affiliated with or endorsed by McGill University.*
