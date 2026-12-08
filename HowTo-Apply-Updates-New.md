# How To: Apply Updates and Add New Packages

A step-by-step guide to installing software on **MUSIC/SP 6.2 UM1**. It covers both the numbered maintenance updates for the 6.2 Demo system (**UPD1** to **UPD4**) and add-on packages such as the **FORTG** Fortran compiler, the **WATBOL** COBOL compiler and the **ASSIST** assembler.

Every one of these comes as a **`.mfarc` archive**, and they all install the same way: check it, send it to MUSIC/SP, check it again, restore it, then tidy up. The one real difference is whether the archive **restores itself** or needs a small job to do it, so this guide covers both cases.

Everything here assumes the setup in the companion guides: MUSIC/SP under Sim390 on a Windows PC, reached through **wc3270** as a 3270 Model 4. All the steps were tested on this system in December 2026, when FORTG, UPD3, UPD4, WATBOL and ASSIST were installed on top of UPD1 and UPD2.

**Source:** the `.txt` notes that Dave Edwards shipped with each package (`upd1.txt` to `upd4.txt`, `fortg.txt`, `watbol.txt`, `assist.txt`), plus this project's own change log. A statement marked ***Inferred*** is this project's own reading or comparison, not something the notes say outright.

<p align="center">
  <img src="images/apply-mfarc.png" alt="Line drawing of the update flow: 1 on the PC, unzip, read the .txt, check the MD5 and back up; 2 FTP to MUSIC/SP on port 621 in binary with RECFM FC and LRECL 80; 3 on MUSIC/SP, CHECKSUM must match the .txt; then a question, self-restoring? Yes leads to 4A, type the archive name at *Go and answer yes; No leads to 4B, write and run an MFREST job; both lead to 5, re-IPL, SYSDATE, check the sign-on logo, purge the archive and back up" width="900">
</p>

**Companion guides in this folder:**

- [MUSIC/SP Explained](MUSIC_SP_Explained.md): what MUSIC/SP is, and how its Save Library stores files.
- [The MUSIC/SP Editor](HowTo_Editor.md): you need it for step 4B and for any fix-ups.
- [The File System and I/O](Explainer-File-IO-System.md): userids such as `$000` and `$GEN`, `/VIP ON`, and `/FILE` statements.
- [Sim390.cfg Explained](Sim390.cfg_Explained.md): the `memory` setting that UPD4 needs.
- [Host PC Setup](Host_PC_Setup.md): the Windows side, including the firewall.

---

## Contents

1. [Updates in one minute](#1-updates-in-one-minute)
2. [What you need](#2-what-you-need)
3. [Read the package notes first](#3-read-the-package-notes-first)
4. [Step 1: Prepare on the PC](#4-step-1-prepare-on-the-pc)
5. [Step 2: Send the archive by FTP](#5-step-2-send-the-archive-by-ftp)
6. [Step 3: Check it on MUSIC/SP](#6-step-3-check-it-on-musicsp)
7. [Step 4A: Self-restoring archives](#7-step-4a-self-restoring-archives)
8. [Step 4B: Archives that need an MFREST job](#8-step-4b-archives-that-need-an-mfrest-job)
9. [Step 5: Finish up](#9-step-5-finish-up)
10. [When an update rebuilds the nucleus](#10-when-an-update-rebuilds-the-nucleus)
11. [The 6.2 Demo packages at a glance](#11-the-62-demo-packages-at-a-glance)
12. [Troubleshooting](#12-troubleshooting)
13. [Quick reference card](#13-quick-reference-card)
14. [Sources](#14-sources)

---

## 1. Updates in one minute

- A **`.mfarc` file** is a MUSIC/SP file archive: many Save Library files packed into one file of 80-byte records. The **MFREST** utility unpacks it again.
- A **self-restoring** `.mfarc` carries its own small program at the front. When you type its name at `*Go`, it checks itself, asks permission, then runs MFREST for you. All four UPD updates, FORTG and WATBOL work this way.
- A **plain** `.mfarc` (ASSIST, for example) has no such front end, so you write a three-line job that runs MFREST yourself.
- Restoring **replaces existing files of the same name without asking**. That is the whole point for an update, but it is also the main risk: it can overwrite your own changes, or a newer copy of a file with an older one.
- There is **no SMP/E**. Nothing checks prerequisites for you. You read each package's notes, apply packages in date order, and keep your own record.

> ***Inferred:*** For MVS people, the closest match is this.
>
> | MUSIC/SP | MVS |
> |---|---|
> | `.mfarc` archive | An IEBCOPY unload or a TSO XMIT file |
> | MFREST | IEBCOPY restore, or TSO RECEIVE |
> | Self-restoring `.mfarc` | An unload with its own JCL in front, which submits the restore job when you run it |
> | UPD1, UPD2, ... | A cumulative PTF package |
> | `$GEN:UPD.LOG` | A very small SMP/E history: a log only, with no requisite checking |
> | Re-IPL after a nucleus or Load Library change | Re-IPL after an LPA or nucleus change |

---

## 2. What you need

- **The package**, normally a `.zip` holding three or four files. For UPD3, for example, that's `upd3.mfarc` (the archive), `upd3.txt` (the notes) and `upd3_nams.txt` (the list of files inside).
- **The `$000` userid** and its password. `$000` is the system administrator. The packages expect to be restored from it.
- **FTP access** to MUSIC/SP. On this system the FTP server listens on **port 621** (set in `$TCP:INETD.PORTS`), not the usual 21.
- **Free space** in the Save Library: roughly the archive size plus its "total space of unpacked files" from the `.txt`. For a big update, that's 5 to 6 MB.
- **About 15 minutes per package.** The restore itself takes about a minute.

---

## 3. Read the package notes first

Open the package's `.txt` on the PC before you do anything else. Near the end there's a block called **"Specifications of the .mfarc file"**. You need four things from the notes:

| Look for | Why it matters |
|---|---|
| **Prerequisites** | The order to apply things in. UPD3 needs UPD1, UPD2 **and FORTG**; UPD4 needs all of those plus UPD3. |
| **"Is .mfarc file executable (self-restoring)?"** | **Yes** means step 4A; **No** means step 4B. |
| **MD5 digest** | Checks the file on the PC (step 1). |
| **Check sum (by CHECKSUM)** | Checks the file again once it's on MUSIC/SP (step 3). |

Then skim **`*_nams.txt`**, the list of files the archive will write. Look for two things:

1. **Files you have customized.** If the list includes something you changed yourself, such as `$GEN:NUCGEN.JOB`, `$TCP:TCPIP.CONFIG` or a menu, copy it to a safe name first (see step 3). Restoring the package will replace it.
2. **Files older than what you already have.** Packages are not always newer than your system. **WATBOL** (October 2006) ships its own `$GEN:APPLYUPD`, which is *older* than the one UPD1 (November 2006) installed. Installing WATBOL after UPD1 quietly downgrades it, unless you save the newer copy first and put it back afterwards. Step 4A shows how.

Also watch for **notes that ask for something outside MUSIC/SP**. UPD4, for example, needs Sim390's `memory` raised to at least **90M**.

---

## 4. Step 1: Prepare on the PC

1. **Unzip** the package into a folder of its own, for example `C:\MUSIC_SP\updates\`.
2. **Check the MD5.** In a Windows command prompt:
   ```
   cd C:\MUSIC_SP\updates
   certutil -hashfile upd3.mfarc MD5
   ```
   Compare the result with the MD5 digest in the `.txt`. The `.txt` prints it in groups of eight, in capitals (`5660C73F D896073D ...`), and `certutil` prints one lowercase run, but the digits must be the same. If they differ, the file is damaged: get a fresh copy and don't go further.
3. **Back up the disk.** Sign off all terminals, enter `stop` from Sim390's **Input** menu, wait for the disabled wait state, then exit Sim390. Then copy the volume:
   ```
   copy C:\MUSIC_SP\musicxd.vol C:\MUSIC_SP\backups\musicxd_YYYY-MM-DD_pre-upd.vol
   ```
   Never copy the `.vol` while Sim390 is running, or the copy may be inconsistent. This backup is your undo button. If anything goes wrong, even an IPL that no longer works, copying it back puts you exactly where you started.
4. **Start Sim390 again** and let MUSIC/SP finish its IPL.

---

## 5. Step 2: Send the archive by FTP

Use the FTP client built into Windows, from a command prompt in the folder that holds the archive:

```
cd C:\MUSIC_SP\updates
ftp
open 127.0.0.1 621
     (sign on as $000 with its password)
type binary
quote allo 4000000
quote recfm fc
quote lrecl 80
put upd3.mfarc
bye
```

What each line is for:

| Line | Purpose |
|---|---|
| `open 127.0.0.1 621` | Connects to MUSIC/SP's FTP server. **Give the port.** With just `open 127.0.0.1`, Windows tries port 21 and times out. From another PC on the LAN, use the server's address instead, for example `open 192.168.1.181 621`. |
| `type binary` | Sends the bytes untouched. An ASCII transfer ruins the archive. |
| `quote allo 4000000` | Reserves space for the new file, in bytes. It must be larger than the archive; 4000000 covers every package listed here. |
| `quote recfm fc` and `quote lrecl 80` | Makes the file on MUSIC/SP fixed-length 80-byte records, which is what MFREST expects. **Without these two lines the archive arrives corrupted.** |

You can `put` several archives in one session. The `quote` settings stay in force until you `bye`.

**Two messages that look alarming but aren't:**
- `NO authorization file found $TCP:IP.AUTHORIZE` in the Sim390 console. INETD looks for an optional file that can restrict which addresses may connect. There isn't one, so every connection is allowed. You can ignore it.
- A timeout from another PC. That's almost always the Windows firewall on the server, or a missing port number. See section 12.

---

## 6. Step 3: Check it on MUSIC/SP

1. Sign on as **`$000`**. You land in the Admin menu; press **F3** to get to `*Go`.
2. Turn on administrator privileges for this session:
   ```
   /vip on
   ```
3. Check the archive:
   ```
   checksum upd3.mfarc
   ```
   The answer must match the "Check sum (by CHECKSUM)" line in the `.txt`, for UPD3 `143901429`. It reads every record, so give it up to a minute. If it doesn't match, the transfer went wrong (usually binary, RECFM or LRECL): purge the file and send it again.
4. **Protect anything the package will overwrite** (from section 3). Copy it to a new name. Names can be up to 17 characters.
   ```
   copy $gen:nucgen.job $000:nucgen.job.um1
   ```

---

## 7. Step 4A: Self-restoring archives

This is for archives whose `.txt` says **self-restoring: Yes**: UPD1 to UPD4, FORTG and WATBOL.

1. At `*Go`, type the archive's name and press Enter:
   ```
   upd3.mfarc
   ```
2. The screen shows `*In progress`. That only means a job is running, **including a job waiting for you**. If nothing seems to happen, press **Enter** once. The permission question is often hiding behind it.
3. When asked whether to run the restore job, answer **yes**.
4. Read the output. A good restore lists each file with "existing file replaced" or "new file", gives a total that matches the "# of files" in the `.txt`, and ends with `*End` and `*Go`. Any error message is a reason to stop and look before going on.
5. Self-restoring updates add a line to the update log, which you'll check in step 5.

**Updates with a "postapply" script.** UPD3 and UPD4 go one step further: after restoring, they run a script (`$000:upd3.postapply`, `$000:upd4.postapply`) that rebuilds the **nucleus** and updates the Load Library. That happens automatically, but it means you **must re-IPL** before the next update. Read section 10 if you've customized the nucleus.

**Example: protecting a newer file (WATBOL).** Save the newer copy, restore the package, then put the newer copy back:

```
copy $gen:applyupd $gen:applyupd.new
watbol.mfarc
     (answer yes, let it finish)
purge $gen:applyupd
rename $gen:applyupd.new $gen:applyupd
```

---

## 8. Step 4B: Archives that need an MFREST job

This is for archives whose `.txt` says **self-restoring: No**, such as ASSIST. You write a three-line job that runs MFREST, then run it.

**1. Check that nothing will clash.** The ASSIST notes ask for this, and it's a good habit for any new package. Each of these should *fail* with "file not found":

```
attrib assist
attrib assist.lmod
```

If one exists, rename it first.

**2. Write the job.** At `*Go`:

```
edit assist.job new
```

You start in input mode. Type these three lines exactly, then press Enter:

```
/file 1 n(assist.mfarc)
/inc *com:mfrest
input=1,list=t,all=t,repl=t,setui=t
```

| Line | Meaning |
|---|---|
| `/file 1 n(assist.mfarc)` | Connects unit 1 to the archive. **`n(...)` holds the file name**: miss the `n`, or put the job's own name in the brackets, and MUSIC/SP answers `**Incorrect keyword or option`. |
| `/inc *com:mfrest` | Runs the MFREST utility. |
| `input=1` | Reads the archive from unit 1. |
| `list=t` | Lists each file as it's restored. |
| `all=t` | Restores every file in the archive. |
| `repl=t` | Replaces files that already exist. |
| `setui=t` | ***Inferred:*** keeps the owner information recorded in the archive, so the files belong to the right userids. |

**3. Save it, then run it.** On the Editor's **command line**, type `file` and press Enter. That saves the file and returns you to `*Go`. Then run it:

```
assist.job
```

For ASSIST you should see 49 files restored.

**Shortcut:** instead of `file`, typing **`run`** on the Editor's command line submits the lines on screen as a job straight away, without saving them first.

**Three Editor traps we fell into:**
- **`file` is an Editor command.** Typed at `*Go`, `file assist.job` does something else and fails with `ERR04 File not accessible`.
- **Check the title line.** If the top of the Editor screen says `$000:@INPUT.000`, you're in your scratch workspace, not in `assist.job`. Typing the lines there doesn't change the job file. Either `run` it from there, or save it under the right name with `file assist.job`.
- **Fix the file, not the screen.** If a job fails, `edit assist.job` (without `new`), correct the line, `file`, and run it again.

**Packages restored this way don't appear in the update log**, because only the self-restoring front end writes to it. Make your own note of them, for example in your change log.

---

## 9. Step 5: Finish up

1. **Re-IPL if the package needs it.** Any update that changes the nucleus, the Load Library or a running server such as FTPD or HTTPD needs one; all four UPD updates do. Enter `stop` from Sim390's **Input** menu, wait for the disabled wait state, then IPL from 201 again. If in doubt, re-IPL: it does no harm. When applying several updates, re-IPL between those that rebuild the nucleus (UPD3, then UPD4).
2. **Check the level and the log.** Sign on as `$000` and type:
   ```
   sysdate
   ```
   It shows the **MUSIC level** (after UPD4: *Version 6 Release 2 Service 2*, which is 6.2.2), the text of `$GEN:MUS.VER`, the **update log** with one line per self-restoring package, and `$GEN:MUS.HOSTINFO`.
3. **Check the sign-on screen.** Sign off with `off`, or open a new terminal session, and make sure the logo and the system name are still yours. See section 10 if they aren't.
4. **Test the new feature.** For example: `mapmem` after UPD4, `/help watbol` after WATBOL, or one of the demo jobs in `$000:assist\demos\` after ASSIST.
5. **Purge the archive** to free its space (you still have the copy on the PC):
   ```
   purge upd3.mfarc
   ```
6. **Back up again.** Shut down cleanly and copy `musicxd.vol` to a new dated name such as `musicxd_YYYY-MM-DD_post-upd.vol`. That gives you a known-good restore point *with* the update.
7. **Write it down.** Record what you installed, the date and the backups in your change log.

---

## 10. When an update rebuilds the nucleus

UPD3 and UPD4 rebuild the nucleus by themselves from `$GEN:NUCGEN.JOB`. If you've customized the nucleus, for example with your own sign-on logo or a different `SIGNON=` name, your changes survive **only if they're still in `NUCGEN.JOB` when the update rebuilds**.

On this system they did survive. UPD4 adds its new `XREGN=` and `MAXRRS=` settings to the job, and our `SIGNON='MUSIC/SP UM1 ESA/390,'` line and `/INC $000:LOGO.OBJ` were still there. If a future update brings back McGill's logo:

1. Back up the disk.
2. `edit $gen:nucgen.job`. Compare it with the copy you saved in step 3 (`$000:nucgen.job.um1`). Put your `SIGNON=` line back and re-add `/INC $000:LOGO.OBJ` after `DEVEND`. **Keep any new lines the update added.**
3. Rebuild and write the nucleus:
   ```
   $adm:anucleus.rex noedit
   ```
4. Re-IPL and check the sign-on screen.

If the system ever fails to IPL after a nucleus change, exit Sim390, copy your pre-update backup back over `musicxd.vol`, and start again. On a real mainframe that would mean a restore from tape; here it takes about 30 seconds.

**UPD4 and memory.** UPD4's 31-bit "XRegion" high-memory areas only appear if Sim390 gives MUSIC/SP enough memory. With MUSIC/SP shut down and Sim390 closed, change `memory 16M` to `memory 90M` in `sim390.cfg`, then start Sim390 again. `mapmem` should then list two 8M areas and two 24M areas. 154M adds a 64M area as well.

---

## 11. The 6.2 Demo packages at a glance

The order that works, with the values to check against. All of them are restored as `$000`.

| # | Package | Date | Needs | Self-restoring | Files | CHECKSUM on MUSIC/SP | Re-IPL |
|---|---|---|---|---|---|---|---|
| 1 | **UPD1**: SENDMAIL, FTP/FTPD fixes, MOVEPDS, APPLYUPD | Nov 2006 | none | Yes | 16 | 734786089 | Yes |
| 2 | **UPD2**: HTTPD redirects, WEB fixes, FTPD filter and IF | Jan 2007 | UPD1 | Yes | 12 | 861838293 | Yes |
| 3 | **FORTG**: Fortran G compiler, LOADPDS, DLINK, newer FTPD | Jul 2007 | 6.2 Demo | Yes | 94 | 231934862 | Recommended |
| 4 | **UPD3**: nucleus 6.2.1, file creation times, ACC, ACRYPT, FILARC | Aug 2007 | UPD1, UPD2, FORTG | Yes, with postapply | 154 | 143901429 | **Yes** |
| 5 | **UPD4**: 31-bit XRegion memory, larger regions, MAPMEM, PRINTBAT | Jan 2008 | UPD1–3, FORTG; `memory 90M` | Yes, with postapply | 92 | 949667605 | **Yes** |
| 6 | **WATBOL**: Waterloo COBOL (`/inc watbol`) | Oct 2006 | 6.2 Demo | Yes | 59 | 101822769 | No |
| 7 | **ASSIST**: Penn State S/360 assembler (`/inc assist`) | Dec 2006 | none | **No**: MFREST job | 49 | 160535808 | No |

**MD5 digests** of the `.mfarc` files, for `certutil`:

| Package | MD5 |
|---|---|
| FORTG | `fb4306b31d5b112a8ce017b5fd55e266` |
| UPD3 | `5660c73fd896073d74a2e067e5c33bfa` |
| UPD4 | `f93fcc9f261d41c86922825563b7d0ba` |
| WATBOL | `2556d59daa194cae9d1b159a6937ca57` |
| ASSIST | `8f8e0f5632aa45654c705491d71f2ff5` |

UPD1's and UPD2's MD5s begin `9B900880` and `C35415F0`; the full values are in `upd1.txt` and `upd2.txt`.

WATBOL and ASSIST are placed after UPD4 here only because that's when we installed them. Neither depends on the updates, so they can go in at any time, provided you protect `$GEN:APPLYUPD` when installing WATBOL.

---

## 12. Troubleshooting

| What you see | What it means | What to do |
|---|---|---|
| `ftp: connect: Connection timed out` | Usually no port was given, so FTP tried port 21. | `open <address> 621`. |
| Still times out from another PC, with the port given | The server's Windows Firewall is blocking 621, or the network has switched to **Public**. | On the server: `Get-NetConnectionProfile` should say Private. `Test-NetConnection <address> -Port 621` from the other PC should say `TcpTestSucceeded : True`. If not, add an inbound allow rule for TCP 621 (see the [Host PC Setup](Host_PC_Setup.md) guide). Or run FTP on the server itself with `open 127.0.0.1 621`. |
| Login works but `put` hangs | Windows `ftp` uses active mode: the server connects back to your PC, and your PC's firewall blocks it. | Run FTP on the server itself, or allow the connection on your PC. |
| `CHECKSUM` value doesn't match | The archive was damaged in transfer. | Purge it and send it again with `type binary`, `quote recfm fc` and `quote lrecl 80`. |
| `*In progress` and nothing happens | A job is waiting for you. | Press Enter. If it's truly stuck, press PA1 (keypad minus), then `/cancel`. |
| `ERR04 File not accessible` after `file ...` at `*Go` | `file` is an Editor command. | Use it on the Editor's command line, not at `*Go`. |
| `**Incorrect keyword or option` on the `/FILE` line | The `n(...)` is missing, or the name in it is wrong. | `/file 1 n(name.mfarc)` |
| The Editor title says `@INPUT.000` | You're in the scratch workspace. | `run` it, or `file` it under the job's name. |
| A saved `$GEN` file won't save, or the restore is refused | Administrator privileges are off. | `/vip on`. |
| The sign-on logo reverted to McGill's | An update rebuilt the nucleus without your changes. | Section 10. |
| `mapmem` lists no areas after UPD4 | Sim390 memory is still 16M. | `memory 90M` in `sim390.cfg` and restart Sim390. |
| The system won't IPL | Bad nucleus. | Restore the pre-update backup `.vol`. |

---

## 13. Quick reference card

```
 PC       certutil -hashfile X.mfarc MD5        (match the .txt)
          stop / exit Sim390 / copy musicxd.vol to backups\  / restart

 FTP      ftp   open 127.0.0.1 621   ($000)
          type binary   quote allo 4000000   quote recfm fc   quote lrecl 80
          put X.mfarc   bye

 MUSIC    $000, F3, /vip on
          checksum X.mfarc                      (match the .txt)
          copy <file you changed> <safe name>   (if the package replaces it)

 SELF-    X.mfarc  at *Go,  Enter if *In progress,  answer yes
 RESTORE

 MFREST   edit X.job new
 JOB        /file 1 n(X.mfarc)
            /inc *com:mfrest
            input=1,list=t,all=t,repl=t,setui=t
          file  (Editor command line)   then  X.job  at *Go
          or just  run  from the Editor

 FINISH   re-IPL   sysdate   check logo   purge X.mfarc   back up   log it
```

---

## 14. Sources

- Dave Edwards' update notes for the MUSIC/SP 6.2 Demo system: `upd1.txt` (Nov 2006), `upd2.txt` (Jan 2007), `fortg.txt` (Jul 2007), `upd3.txt` (Aug 2007), `upd4.txt` (Jan 2008), `watbol.txt` (Oct 2006) and `assist.txt` (Dec 2006), with each package's `*_nams.txt` file list.
- The Sim390 1.7 help file (Dave Edwards, 2008), for the `memory` statement.
- This project's change log, for the procedure as actually carried out on 30 November and 8 December 2026, and the problems met along the way.

---

*MUSIC/SP is the work of McGill University. Sim390 and the MUSIC/SP demonstration release were made available by the late Dave Edwards. MUSIC/SP 6.2 UM1 is an independent, personal, non-commercial project, not affiliated with or endorsed by McGill University.*
