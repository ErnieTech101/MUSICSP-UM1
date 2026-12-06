<img width="1000" height="700" alt="system-configuration" src="https://github.com/user-attachments/assets/72c5a043-b37c-4140-83ba-ff4dc4430762" /># Theory of Operation

This document explains how the MUSIC/SP 6.2 UM1 system works: what the pieces are, how they fit together, and how each one maps to the hardware it stands in for. It is written for people who know PCs, Unix or MVS but have never seen MUSIC/SP running.

**In one sentence:** a Windows PC runs **Sim390**, a software model of an IBM ESA/390 mainframe; Sim390 boots the **MUSIC/SP** operating system from a disk-image file that it presents as an IBM 3370 disk; and people use the system through 3270 terminal sessions, either in Sim390's own windows or from other PCs on the local network.

---

## 1. The machine: Sim390, an ESA/390 emulator

Sim390 is a Windows program that behaves like an IBM mainframe processor. It fetches and executes ESA/390 machine instructions one at a time, keeps the processor state (the PSW, general registers and control registers), manages main storage, and runs channel programs to drive I/O devices. MUSIC/SP cannot tell that it is not running on real IBM hardware.

ESA/390 is the last 31-bit generation of a single, unbroken architecture that began with the System/360. Programs written for the 360 in the 1960s still run on it, which is why MUSIC/SP, whose roots go back to 1966, runs on it today.

| Year | Architecture | What it added |
|---|---|---|
| 1964 | **System/360** | One instruction set across a whole family of machines; 24-bit addressing; EBCDIC; channels and CCWs |
| 1970 | **System/370** | Virtual storage (dynamic address translation) on later models; more control registers |
| 1981 | **370-XA** | 31-bit addressing; new channel subsystem |
| 1988 | **ESA/370** | Access registers and multiple address spaces |
| 1990 | **ESA/390** | Enterprise Systems Architecture for the System/390 family |

Under Sim390, the configuration in `sim390.cfg` sets the machine up:

- **Central storage:** 16 MB.
- **IPL device:** address `201`, booted automatically when Sim390 starts.
- **Devices:** one disk, one printer, eight 3270 display sessions (four local, four remote).
- **TCP/IP:** no network adapter is emulated. Sim390 gives MUSIC/SP socket services through an emulation of IUCV (VM's Inter-User Communication Vehicle), passed through to the Windows Winsock stack. MUSIC/SP's FTP, HTTP and REXX socket programs all use this path.

![Up<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1000 700" width="1000" height="700">
<rect width="1000" height="700" fill="#f3efe3"/>
<rect x="14" y="14" width="972" height="672" fill="none" stroke="#1b1b1b" stroke-width="1.5"/>
<rect x="14" y="14" width="972" height="44" fill="#1f4e9c"/>
<text x="30" y="43" font-family="'IBM Plex Sans','Helvetica Neue',Helvetica,Arial,sans-serif" font-size="19" font-weight="bold" fill="#fff" letter-spacing="1.5">FIGURE 1.  SYSTEM CONFIGURATION — MUSIC/SP 6.2 UM1 UNDER SIM390</text>
<rect x="300" y="86" width="400" height="150" fill="#fff" stroke="#1b1b1b" stroke-width="2.5"/>
<rect x="300" y="86" width="400" height="30" fill="#1b1b1b"/>
<text x="500" y="107" text-anchor="middle" font-family="'IBM Plex Sans','Helvetica Neue',Helvetica,Arial,sans-serif" font-size="15" font-weight="bold" fill="#fff" letter-spacing="1">PROCESSOR COMPLEX  (Sim390)</text>
<rect x="316" y="126" width="176" height="96" fill="#ffffff" stroke="#1b1b1b" stroke-width="2"/>
<text x="404.0" y="150" text-anchor="middle" font-family="'IBM Plex Sans','Helvetica Neue',Helvetica,Arial,sans-serif" font-size="15" font-weight="bold" fill="#1b1b1b">ESA/390 CPU</text>
<text x="404.0" y="172" text-anchor="middle" font-family="'IBM Plex Mono','Courier New',Courier,'DejaVu Sans Mono',monospace" font-size="13" fill="#1b1b1b">instruction</text>
<text x="404.0" y="190" text-anchor="middle" font-family="'IBM Plex Mono','Courier New',Courier,'DejaVu Sans Mono',monospace" font-size="13" fill="#1b1b1b">interpreter</text>
<text x="404.0" y="208" text-anchor="middle" font-family="'IBM Plex Mono','Courier New',Courier,'DejaVu Sans Mono',monospace" font-size="13" fill="#1b1b1b">PSW · GPRs · CRs</text>
<rect x="508" y="126" width="176" height="96" fill="#ffffff" stroke="#1b1b1b" stroke-width="2"/>
<text x="596.0" y="150" text-anchor="middle" font-family="'IBM Plex Sans','Helvetica Neue',Helvetica,Arial,sans-serif" font-size="15" font-weight="bold" fill="#1b1b1b">CENTRAL STORAGE</text>
<text x="596.0" y="172" text-anchor="middle" font-family="'IBM Plex Mono','Courier New',Courier,'DejaVu Sans Mono',monospace" font-size="13" fill="#1b1b1b">16 MB</text>
<text x="596.0" y="190" text-anchor="middle" font-family="'IBM Plex Mono','Courier New',Courier,'DejaVu Sans Mono',monospace" font-size="13" fill="#1b1b1b">(sim390.cfg)</text>
<text x="596.0" y="208" text-anchor="middle" font-family="'IBM Plex Mono','Courier New',Courier,'DejaVu Sans Mono',monospace" font-size="13" fill="#1b1b1b">MUSIC/SP nucleus</text>
<rect x="770" y="116" width="190" height="90" fill="#eef3fb" stroke="#1b1b1b" stroke-width="2"/>
<text x="865.0" y="140" text-anchor="middle" font-family="'IBM Plex Sans','Helvetica Neue',Helvetica,Arial,sans-serif" font-size="15" font-weight="bold" fill="#1b1b1b">TCP/IP SERVICES</text>
<text x="865.0" y="162" text-anchor="middle" font-family="'IBM Plex Mono','Courier New',Courier,'DejaVu Sans Mono',monospace" font-size="13" fill="#1b1b1b">IUCV emulation</text>
<text x="865.0" y="180" text-anchor="middle" font-family="'IBM Plex Mono','Courier New',Courier,'DejaVu Sans Mono',monospace" font-size="13" fill="#1b1b1b">→ host Winsock</text>
<line x1="700" y1="161" x2="770" y2="161" stroke="#1b1b1b" stroke-width="2" stroke-dasharray="4 4"/>
<text x="735" y="152" text-anchor="middle" font-family="'IBM Plex Sans','Helvetica Neue',Helvetica,Arial,sans-serif" font-size="11" fill="#1b1b1b">IUCV</text>
<line x1="500" y1="236" x2="500" y2="290" stroke="#1b1b1b" stroke-width="4"/>
<rect x="90" y="282" width="820" height="16" fill="#1b1b1b"/>
<text x="500" y="295" text-anchor="middle" font-family="'IBM Plex Sans','Helvetica Neue',Helvetica,Arial,sans-serif" font-size="12" font-weight="bold" fill="#f3efe3" letter-spacing="2">CHANNEL SUBSYSTEM · CCW CHANNEL PROGRAMS</text>
<line x1="170" y1="298" x2="170" y2="340" stroke="#1b1b1b" stroke-width="3"/>
<line x1="390" y1="298" x2="390" y2="340" stroke="#1b1b1b" stroke-width="3"/>
<line x1="610" y1="298" x2="610" y2="340" stroke="#1b1b1b" stroke-width="3"/>
<line x1="830" y1="298" x2="830" y2="340" stroke="#1b1b1b" stroke-width="3" stroke-dasharray="6 5"/>
<rect x="85" y="340" width="170" height="62" fill="#ffffff" stroke="#1b1b1b" stroke-width="2"/>
<text x="170.0" y="364" text-anchor="middle" font-family="'IBM Plex Sans','Helvetica Neue',Helvetica,Arial,sans-serif" font-size="15" font-weight="bold" fill="#1b1b1b">3370 DASD</text>
<text x="170.0" y="386" text-anchor="middle" font-family="'IBM Plex Mono','Courier New',Courier,'DejaVu Sans Mono',monospace" font-size="13" fill="#1b1b1b">FBA · 512-byte blocks</text>
<rect x="120" y="416" width="100" height="120" rx="4" fill="#d9d4c4" stroke="#1b1b1b" stroke-width="2"/>
<ellipse cx="170" cy="436" rx="38" ry="7" fill="#9aa3ad" stroke="#1b1b1b" stroke-width="1.2"/>
<ellipse cx="170" cy="454" rx="38" ry="7" fill="#9aa3ad" stroke="#1b1b1b" stroke-width="1.2"/>
<ellipse cx="170" cy="472" rx="38" ry="7" fill="#9aa3ad" stroke="#1b1b1b" stroke-width="1.2"/>
<ellipse cx="170" cy="490" rx="38" ry="7" fill="#9aa3ad" stroke="#1b1b1b" stroke-width="1.2"/>
<ellipse cx="170" cy="508" rx="38" ry="7" fill="#9aa3ad" stroke="#1b1b1b" stroke-width="1.2"/>
<line x1="170" y1="430" x2="170" y2="514" stroke="#1b1b1b" stroke-width="2"/>
<text x="170" y="560" text-anchor="middle" font-family="'IBM Plex Mono','Courier New',Courier,'DejaVu Sans Mono',monospace" font-size="14" font-weight="bold" fill="#1f4e9c">ADDR 201 · IPL</text>
<text x="170" y="580" text-anchor="middle" font-family="'IBM Plex Mono','Courier New',Courier,'DejaVu Sans Mono',monospace" font-size="13" fill="#1b1b1b">musicxd.vol</text>
<text x="170" y="598" text-anchor="middle" font-family="'IBM Plex Mono','Courier New',Courier,'DejaVu Sans Mono',monospace" font-size="12" fill="#1b1b1b">307,200 blocks · 150 MB</text>
<rect x="305" y="340" width="170" height="62" fill="#ffffff" stroke="#1b1b1b" stroke-width="2"/>
<text x="390.0" y="364" text-anchor="middle" font-family="'IBM Plex Sans','Helvetica Neue',Helvetica,Arial,sans-serif" font-size="15" font-weight="bold" fill="#1b1b1b">1403 PRINTER</text>
<text x="390.0" y="386" text-anchor="middle" font-family="'IBM Plex Mono','Courier New',Courier,'DejaVu Sans Mono',monospace" font-size="13" fill="#1b1b1b">line printer</text>
<rect x="330" y="430" width="120" height="70" rx="4" fill="#d9d4c4" stroke="#1b1b1b" stroke-width="2"/>
<rect x="345" y="416" width="90" height="22" fill="#fff" stroke="#1b1b1b" stroke-width="1.2"/>
<rect x="345" y="503" width="90" height="6" fill="#bfe3c4"/>
<rect x="345" y="515" width="90" height="6" fill="#bfe3c4"/>
<rect x="345" y="527" width="90" height="6" fill="#bfe3c4"/>
<rect x="345" y="500" width="90" height="36" fill="none" stroke="#1b1b1b" stroke-width="1.2"/>
<text x="390" y="560" text-anchor="middle" font-family="'IBM Plex Mono','Courier New',Courier,'DejaVu Sans Mono',monospace" font-size="14" font-weight="bold" fill="#1f4e9c">SYSOUT</text>
<text x="390" y="580" text-anchor="middle" font-family="'IBM Plex Mono','Courier New',Courier,'DejaVu Sans Mono',monospace" font-size="13" fill="#1b1b1b">printout.txt</text>
<text x="390" y="598" text-anchor="middle" font-family="'IBM Plex Mono','Courier New',Courier,'DejaVu Sans Mono',monospace" font-size="12" fill="#1b1b1b">plain text on host</text>
<rect x="525" y="340" width="170" height="62" fill="#ffffff" stroke="#1b1b1b" stroke-width="2"/>
<text x="610.0" y="364" text-anchor="middle" font-family="'IBM Plex Sans','Helvetica Neue',Helvetica,Arial,sans-serif" font-size="15" font-weight="bold" fill="#1b1b1b">3270 DISPLAY CTL</text>
<text x="610.0" y="386" text-anchor="middle" font-family="'IBM Plex Mono','Courier New',Courier,'DejaVu Sans Mono',monospace" font-size="13" fill="#1b1b1b">emulated control unit</text>
<rect x="535" y="420" width="70" height="52" rx="4" fill="#3a3d40" stroke="#1b1b1b" stroke-width="1.5"/>
<rect x="541" y="426" width="58" height="38" rx="2" fill="#050a06"/>
<rect x="546" y="432" width="40" height="3" fill="#33ff66"/>
<rect x="546" y="441" width="32" height="3" fill="#33ff66"/>
<rect x="546" y="450" width="24" height="3" fill="#33ff66"/>
<rect x="531" y="474" width="78" height="10" rx="2" fill="#6c7075" stroke="#1b1b1b" stroke-width="1"/>
<text x="570" y="502" text-anchor="middle" font-family="'IBM Plex Sans','Helvetica Neue',Helvetica,Arial,sans-serif" font-size="12" font-weight="bold" fill="#1b1b1b">LOCAL ×4</text>
<rect x="617" y="420" width="70" height="52" rx="4" fill="#3a3d40" stroke="#1b1b1b" stroke-width="1.5"/>
<rect x="623" y="426" width="58" height="38" rx="2" fill="#050a06"/>
<rect x="628" y="432" width="40" height="3" fill="#33ff66"/>
<rect x="628" y="441" width="32" height="3" fill="#33ff66"/>
<rect x="628" y="450" width="24" height="3" fill="#33ff66"/>
<rect x="613" y="474" width="78" height="10" rx="2" fill="#6c7075" stroke="#1b1b1b" stroke-width="1"/>
<text x="652" y="502" text-anchor="middle" font-family="'IBM Plex Sans','Helvetica Neue',Helvetica,Arial,sans-serif" font-size="12" font-weight="bold" fill="#1b1b1b">TN3270 ×4</text>
<text x="610" y="560" text-anchor="middle" font-family="'IBM Plex Mono','Courier New',Courier,'DejaVu Sans Mono',monospace" font-size="14" font-weight="bold" fill="#1f4e9c">3278 / 3279</text>
<text x="610" y="580" text-anchor="middle" font-family="'IBM Plex Mono','Courier New',Courier,'DejaVu Sans Mono',monospace" font-size="13" fill="#1b1b1b">Sim390 windows +</text>
<text x="610" y="598" text-anchor="middle" font-family="'IBM Plex Mono','Courier New',Courier,'DejaVu Sans Mono',monospace" font-size="12" fill="#1b1b1b">tn3270 on TCP 623</text>
<rect x="745" y="340" width="170" height="62" fill="#ebe7da" stroke="#1b1b1b" stroke-width="2" stroke-dasharray="7 5"/>
<text x="830.0" y="364" text-anchor="middle" font-family="'IBM Plex Sans','Helvetica Neue',Helvetica,Arial,sans-serif" font-size="15" font-weight="bold" fill="#777">MAGNETIC TAPE</text>
<text x="830.0" y="386" text-anchor="middle" font-family="'IBM Plex Mono','Courier New',Courier,'DejaVu Sans Mono',monospace" font-size="13" fill="#1b1b1b">3420-class</text>
<rect x="780" y="416" width="100" height="120" rx="4" fill="#ebe7da" stroke="#888" stroke-width="2" stroke-dasharray="6 5"/>
<circle cx="830" cy="450" r="20" fill="none" stroke="#999" stroke-width="2"/>
<circle cx="830" cy="450" r="6" fill="#999"/>
<circle cx="830" cy="500" r="20" fill="none" stroke="#999" stroke-width="2"/>
<circle cx="830" cy="500" r="6" fill="#999"/>
<line x1="770" y1="410" x2="890" y2="542" stroke="#ff5555" stroke-width="4"/>
<line x1="890" y1="410" x2="770" y2="542" stroke="#ff5555" stroke-width="4"/>
<text x="830" y="560" text-anchor="middle" font-family="'IBM Plex Mono','Courier New',Courier,'DejaVu Sans Mono',monospace" font-size="14" font-weight="bold" fill="#b22">NOT CONFIGURED</text>
<text x="830" y="580" text-anchor="middle" font-family="'IBM Plex Mono','Courier New',Courier,'DejaVu Sans Mono',monospace" font-size="13" fill="#1b1b1b">backups = copy of</text>
<text x="830" y="598" text-anchor="middle" font-family="'IBM Plex Mono','Courier New',Courier,'DejaVu Sans Mono',monospace" font-size="12" fill="#1b1b1b">musicxd.vol + MD5</text>
<rect x="40" y="622" width="920" height="40" fill="#1f4e9c"/>
<text x="500" y="648" text-anchor="middle" font-family="'IBM Plex Sans','Helvetica Neue',Helvetica,Arial,sans-serif" font-size="15" font-weight="bold" fill="#fff" letter-spacing="1.5">HOST:  WINDOWS PC (x86-64)  ·  Sim390_17.exe  ·  C:\MUSIC_SP</text>
</svg>
loading system-configuration.svg…]()


---

## 2. The operating system: MUSIC/SP 6.2 UM1

MUSIC/SP (Multi-User System for Interactive Computing / System Product) is the interactive time-sharing system McGill University developed from IBM's RAX and maintained for about thirty years. Release 6.2 is the ESA/390 version, distributed free for personal, non-commercial use together with Sim390.

**UM1** ("User Modified", build 1) is this project's modified build. It keeps McGill's name, logo and copyright notices, marks itself as a modified build wherever it identifies itself, and adds new programs (such as a Gopher client and Internet mail tools). The full list of changes is in the change log.

From MUSIC/SP's point of view, everything below it is real hardware: it IPLs from a 3370, writes its print output to a line printer, and talks to 3270 terminals.

---

## 3. The peripherals

In a real 1990s machine room, every device below would be a separate cabinet on the raised floor, cabled to a channel. Under Sim390, each one is a file, a window or a TCP port on the host PC.

| Real device | Emulated as | Notes |
|---|---|---|
| IBM ESA/390 processor | `Sim390_17.exe` | Runs on the host's x86-64 CPU |
| 3370 DASD at address 201 | `musicxd.vol` | 150 MB disk image; the IPL volume |
| 1403-class line printer | `printout.txt` | Plain text file, appended to |
| 3274 control unit + 3278/3279 displays | Sim390 windows and TN3270 sessions | 4 local + 4 remote |
| 3420/3480 tape drives | *none* | Not configured |

### 3.1 Disk: `musicxd.vol` as an IBM 3370

The IBM 3370 (1979) is a **fixed-block architecture (FBA)** disk. Unlike the count-key-data (CKD) disks used by MVS, it has no tracks or cylinders for the operating system to manage, only a numbered sequence of 512-byte blocks. That makes it simple to emulate: block *n* of the disk is simply bytes *n* × 512 onward in `musicxd.vol`.

- **Size:** 307,200 blocks × 512 bytes = 150 MB (a physical 3370 spindle held about 571 MB).
- **Volume serial:** `MUSICX`.
- **Block 0** holds the IPL PSW and channel commands that start the boot; **block 1** holds the `VOL1` label; the **VTOC** (volume table of contents) follows.
- Everything MUSIC/SP has is on this one volume: the nucleus, the catalog, the file index, the User Libraries holding about 2,900 files, the load library, and the paging and swap areas.

<p align="center">
  <img src="docs/images/dasd-3370-map.svg" alt="Block map of musicxd.vol showing the label and VTOC, nucleus, file index, User Libraries UL01 to UL04, work, page and swap areas, load library and unallocated space" width="900">
</p>

Because the whole system lives in one file, **backing up the mainframe means copying `musicxd.vol`** while Sim390 is stopped, and recording an MD5 checksum.

### 3.2 Printer: `printout.txt`

The printer is emulated as a 1403-class line printer, the classic chain printer of the S/360 era. Instead of paper, Sim390 appends each print line to `printout.txt` in the MUSIC/SP folder on the host.

The first character of each record is the **carriage control** character, just as it was on the real printer: `1` skips to a new page, `0` double-spaces, `-` triple-spaces, `+` overprints, and a blank single-spaces. The Windows print spooler is not involved at all; to print on paper, open `printout.txt` and print it from Windows.

<p align="center">
  <img src="docs/images/printout-greenbar.svg" alt="Greenbar fan-fold paper showing sample printer output, with carriage control characters in column 1" width="900">
</p>

### 3.3 Tape: not used

A real S/370 or S/390 installation always had tape drives, usually several: they were used for backups, for distributing software, for moving data between sites, and for archiving. **This system has no tape drive.** Their jobs are done differently:

| Tape's job | How it is done here |
|---|---|
| Backup and restore | Copy `musicxd.vol` on the host, with an MD5 checksum |
| Installing software and updates | FTP files from the host into MUSIC/SP |
| Moving data on and off the system | FTP, or the mail tools |

### 3.4 Terminals: 3270 displays

MUSIC/SP is used through **IBM 3270** display terminals. A 3270 is a block-mode terminal: the host sends a whole formatted screen with protected and input fields, the user fills in fields locally, and nothing goes to the host until an attention key (Enter, PA or PF key, Clear) is pressed. This system uses the **3279 Model 4** screen size of 43 rows by 80 columns, in colour.

Sim390 provides 3270 sessions in two ways:

1. **Built-in terminals.** Sim390 opens its own 3270 windows on the host PC: four local sessions.
2. **TN3270 over TCP/IP.** Sim390 also listens for TN3270 clients on **TCP port 623**: four remote sessions. Any TN3270 emulator will do; this project uses **wc3270** (the Windows member of the x3270 family), set to model `3279-4`.

A real installation would have a 3274 control unit with coaxial cable to each terminal. Here, TN3270 carries the same 3270 data stream inside a TCP connection.

---

## 4. The host PC and the local network

The host PC is the "mainframe" in this setup. It runs Sim390 (which starts automatically at Windows logon) and holds `musicxd.vol` and `printout.txt`. Other PCs on the same local network connect to it with a TN3270 client:

<p align="center">
  <img src="docs/images/terminal-network.svg" alt="Network diagram: host PC running Sim390 with built-in console windows and a TN3270 listener on TCP 623, connected through a LAN switch to two remote PCs running wc3270" width="900">
</p>

To connect from another PC:

```
wc3270  →  host:  <host PC's LAN address>
           port:  623
           model: 3279-4   (43 x 80)
```

Access is controlled at two points:

- **Sim390's `remote3270filter`** in `sim390.cfg` decides which addresses may open a remote session. By default it allows only the host itself (localhost); it must be widened to the LAN subnet for other PCs to connect.
- **The Windows firewall** on the host allows port 623 from the local subnet only. MUSIC/SP's FTP (621) and HTTP (801) servers are reachable from the host only.

The system is meant for a home LAN. It should not be exposed to the Internet: TN3270 on port 623 is not encrypted.

Each MUSIC/SP userid can be signed on once at a time; a second sign-on with the same userid is refused.

---

## 5. Startup sequence

```
 ┌───────────────────────────────────────────────────────────────────────┐
 │  POWER ON  →  Windows logon  →  Sim390_17.exe starts (Startup folder) │
 └───────────────────────────────────┬───────────────────────────────────┘
                                     │
          ┌──────────────────────────▼──────────────────────────┐
          │  Sim390 reads sim390.cfg                            │
          │    storage 16M · DASD 201 = musicxd.vol             │
          │    printer = printout.txt · tn3270 on port 623      │
          └──────────────────────────┬──────────────────────────┘
                                     │  IPL 201
          ┌──────────────────────────▼──────────────────────────┐
          │  Block 0 of musicxd.vol: IPL PSW + CCWs             │
          │  → MUSIC/SP nucleus loaded into central storage     │
          └──────────────────────────┬──────────────────────────┘
                                     │
          ┌──────────────────────────▼──────────────────────────┐
          │  MUSIC/SP 6.2 UM1 running                           │
          │  sign-on screens on local and TN3270 sessions       │
          └─────────────────────────────────────────────────────┘
```

Shutdown runs in reverse: sign off all users, `stop` MUSIC/SP from the operator console, then exit Sim390. Only then is it safe to copy `musicxd.vol`.

---

## 6. Credits and notice

MUSIC/SP is the work of McGill University and the many members of its MUSIC/SP team. Sim390 and the MUSIC/SP demonstration release were made available by the late Dave Edwards, without whom there would be no practical way to run MUSIC/SP today.

**MUSIC/SP 6.2 UM1** is an independent, personal, non-commercial project. It is not affiliated with, endorsed by or supported by McGill University. This repository does not contain the MUSIC/SP disk image, nucleus or any McGill source; it contains only the project's own documentation and programs.

*IBM, System/360, System/370, ESA/390 and 3270 are names of IBM products, used here to describe the hardware that the emulator models. The diagrams in `docs/images/` are original illustrations made for this project.*
