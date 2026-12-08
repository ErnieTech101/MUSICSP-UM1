# Explainer: The MUSIC/SP File System and I/O

How **MUSIC/SP 6.2 UM1** stores your files, how they are named, who is allowed to touch them, and how programs read and write them. It covers the everyday file commands, the difference between ordinary **Save Library files** and **User Data Sets (UDS)**, what userids like `$000` and `$TCP` mean in a file name, and how access control and the **`/VIP ON`** switch work.

It is deliberately selective. The manuals spend about 130 pages on this; what follows is the part you will actually use on a one-person system under Sim390. VSAM is left out on purpose.

**Sources:** McGill University, *MUSIC/SP User's Reference Guide* (April 1996), Chapter 4, *File System and I/O Interface*, plus the file commands of Chapter 5 and the `/FILE` statements of Chapter 6; and the *MUSIC/SP Administrator's Reference* (April 1998) for privileges, `/VIP` and the system userids. A few practical notes come from this project's own change log. A statement marked ***Inferred*** is this project's own reading or comparison, not something the manuals say outright.

<p align="center">
  <img src="images/file-systems.png" alt="Line drawing of two large boxes. Left: the Save Library, where almost everything lives, with owner:name naming, up to 17 characters, compressed storage in 2 KB units from one shared pool, and access attributes PRIV, SHR, PUBL, XO, APPO and WRITE; a small stack of file cards. Right: User Data Sets, OS-style data sets kept for compatibility, named by data set name and volume, found through the VTOC, uncompressed 512-byte blocks, and guarded by one character in the name; a small disk pack. Arrows lead from both to one box: both live on the same emulated disk, musicxd.vol, an IBM 3370 FBA DASD at address 201" width="900">
</p>

**Companion guides in this folder:**

- [MUSIC/SP Explained](MUSIC_SP_Explained.md): what MUSIC/SP is, and how the Save Library sits on `musicxd.vol`. This guide picks up where its section 6 stops.
- [How To: The MUSIC/SP Editor](HowTo_Editor.md): creating and changing files.
- [Terminal Emulator Explainer](Terminal_Emulator_Explainer.md): connecting with wc3270.

---

## Contents

1. [The file system in one minute](#1-the-file-system-in-one-minute)
2. [Save Library files and UDS files](#2-save-library-files-and-uds-files)
3. [Userids, subcodes and ownership ids](#3-userids-subcodes-and-ownership-ids)
4. [File names and qualifiers](#4-file-names-and-qualifiers)
5. [Directories](#5-directories)
6. [Everyday file commands](#6-everyday-file-commands)
7. [Access control: who may touch a file](#7-access-control-who-may-touch-a-file)
8. [Privileges and /VIP ON](#8-privileges-and-vip-on)
9. [Record formats, sizes and space](#9-record-formats-sizes-and-space)
10. [How programs do I/O](#10-how-programs-do-io)
11. [Working with UDS files](#11-working-with-uds-files)
12. [MVS side by side](#12-mvs-side-by-side)
13. [Quick reference card](#13-quick-reference-card)
14. [Sources and gaps](#14-sources-and-gaps)

---

## 1. The file system in one minute

- MUSIC/SP has **two** file systems. The **Save Library** holds nearly everything, and when the manuals say "file" they mean a Save Library file. **UDS** files are old-style IBM data sets that hardly anyone needs.
- A Save Library file is just **an owner and a name**: `DAVE:NOTES`. There is no allocation, no catalog, no DCB to fill in. You make a file by saving it from the Editor, and it is gone the moment you `PURGE` it.
- The **owner** is your userid without its subcode. System files belong to special owners whose names start with `$`, such as `$TCP` (TCP/IP) or `$GEN` (system generation). `$000` is the system administrator.
- Leave the owner off and you mean **your own** file. Put it on (`$TCP:NETMAIL`) and you mean someone else's, if you are allowed.
- Every file carries its own **access attributes**: private (the default), shared, public, execute-only, append-only. You change them with `CHMOD` or the `MAKxxxx` commands.
- Powerful **privileges** let an administrator reach any file. The strongest, **VIP**, stays switched off until you type **`/VIP ON`**.
- Programs reach files and devices through **unit numbers** (5 reads, 6 prints, 9 talks to your terminal) and **`/FILE`** statements.

---

## 2. Save Library files and UDS files

| | Save Library file | User Data Set (UDS) |
|---|---|---|
| What it is | MUSIC's own file system | a standard IBM data set with its own VTOC entry, "just like ... the OS and MVS operating systems" |
| Who uses it | everyone, for everything | rarely: scratch space, very large files, sharing with other systems |
| Name | `owner:name`, up to 17 characters (50 with directories) | a data set name of up to 22 characters, **plus a volume name** |
| Created by | the Editor, `COPY`, a `/FILE ... NEW` statement, or a program | a `/FILE` statement only |
| Record length | up to 32,760 bytes | 20 to 512 bytes (default 128) |
| Storage | compressed, in 2 KB units from one shared pool | uncompressed, 512-byte blocks, one to five extents, at least one track |
| Access control | attributes stored with the file | one "indicator" character inside the name |
| When deleted | space goes back to the pool; nobody can read what was there | the old data is **not** erased and may be readable by the next owner of that space |
| Size limit | about 56 million bytes per file | a whole disk volume |

The manual is blunt about UDS: it "does not offer the same performance, data compression and usability benefits" and "most MUSIC users will never have to know anything about UDS files". The Administrator's Reference adds that UDS files "are only kept around for compatibility with past releases". Section 11 covers the little you need if you ever meet one.

> ***Inferred:*** On this single-user Sim390 system there is no other operating system sharing the disk and no tape drive, so the two classic reasons for UDS files do not apply. Treat UDS as something to recognize, not something to use.

---

## 3. Userids, subcodes and ownership ids

<p align="center">
  <img src="images/file-names.png" alt="Line drawing in three parts. Top: the name DAVE:C100\NOTES in large letters, bracketed into ownership id (userid minus any subcode), the colon that separates owner from name, an optional directory set with CD, and the file name of 1 to 17 characters; below it, system examples $TCP:NETMAIL, $GEN:NUCGEN.JOB and $000:LOGO.S. Middle: the sign-on userid CCGW000 bracketed into ownership id CCGW and subcode 000, with notes that files belong to the userid without the subcode. Bottom: five boxes of prefixes that steer the search: OWNER:NAME, backslash NAME, *COM:NAME, *USR:NAME and @NAME" width="900">
</p>

### Userid and subcode

You sign on with a **userid** of 1 to 16 characters. It may end in an optional **subcode** of up to 8 characters, which lets several people share one userid while keeping separate settings. The manual's example: userid `CCGW000` is code `CCGW` with subcode `000`.

Older MUSIC systems fixed the layout at a 4-character code plus a 3-character subcode, which is why so many examples in the manuals look like `CCFP000`.

### Ownership id

Files do not belong to the full userid. They belong to the **ownership id**, which is the userid **without the subcode**. So `CCGW000` and `CCGW001` share one set of files, and one could overwrite the other's work. With no subcode, the userid and the ownership id are the same thing.

`WHOAMI` shows all three:

```
*Go
whoami
You are userid CCGW000 on virtual machine MUSIC
Session id (TCB number) is 17
File ownership id is CCGW
Subcode is 000
```

### The `$` userids

**Every system file is owned by an ownership id that starts with `$`.** Each part of the system has its own, which keeps the files sorted by function. The Administrator's Reference lists about 80 of them; these are the ones you are most likely to meet on this system:

| Owner | Holds |
|---|---|
| `$000` | the **system administrator's userid**. It has every privilege. Its own files (such as `$000:LOGO.S`) are just the administrator's working files. |
| `$GEN` | system generation: `NUCGEN.JOB`, `SYSID`, `MUS.VER` |
| `$ADM` | the ADMIN facility and administration execs |
| `$PGM` | miscellaneous main programs |
| `$TCP` | TCP/IP: `TCPIP.CONFIG`, `INETD.PORTS`, FTP, WEB, and this project's mail programs |
| `$EML`, `$EMD` | the MAIL facility (`$EMD` for its operation) |
| `$MBx` | mailbox files (`$MBA`, `$MBB` and so on) |
| `$INT` | the Full Screen Interface (FSI) menus |
| `$HLP` | HELP files |
| `$EDT` | the Editor |
| `$REX` | REXX |
| `$TDO` | TODO, the office organizer |
| `$PAN` | the PANEL subsystem |
| `$PRT` | print queue and print files |
| `$RDR` | batch jobs sent to the internal reader |
| `$PUB` | the anonymous FTP userid |
| `$SYS` | MUSIC system source |
| `$XXX` | miscellaneous dummy files (here, the Unix-style command aliases) |

The manual says the latest list is in the file `CATALOG`. It also warns administrators not to create ordinary userids starting with `$`, because they "may conflict with the userids used to store system files".

> ***Inferred:*** For an MVS person, a `$` ownership id plays the part of a high-level qualifier such as `SYS1` or `TCPIP`: it says which component a file belongs to. But it is a whole "owner", not just a naming prefix, and you cannot sign on as most of them.

---

## 4. File names and qualifiers

### The rules

- **1 to 17 characters**, no blanks. Lower case is made upper case.
- Letters, digits, and the special characters `~ ! @ # $ % & _ + .`
- The first character may **not** be `~ ! % & _ + .`, and **should not** be `@`, which is reserved for files the system makes (`@HOLD`, `@LIB`, `@ELOG.000` and so on).
- With directories, the directory path plus the name can be up to **50** characters; the whole fully qualified name, owner included, has 64 characters reserved.
- 18 characters fails with "Invalid file name". (This project's experience: keep backup names short, such as `FSIMENU.ORIG`.)

### Dots are "qualifiers" by convention only

A dot is just another character. The system attaches no meaning to it, but the manuals encourage you to use dots like qualifiers: `PROG.S` for source, `PROG.OBJ` for the object deck, `PROG.LMOD` for a load module. The Administrator's Reference even suggests names such as `SCRIPT.MAIN`, `SCRIPT.FORMAT` and `SCRIPT.SAMPLE` "to give the appearance of a PDS". Wildcards then let you treat the group as a unit: `LIB SCRIPT.*`, `PURGE PROG.*`.

### The owner prefix: `OWNER:NAME`

Put an ownership id and a colon in front of a file name to mean **another owner's file**:

```
EDIT $GEN:NUCGEN.JOB
BROWSE GEORGEW:PROG
COPY $TCP:TCPIP.CONFIG TCPIP.SAVE
```

Whether it works depends on the file's access attributes (section 7) and your privileges (section 8). The prefix is accepted by `EDIT`, `RENAME`, `SAVE`, `PURGE` and similar commands.

### How a name is found

When you give a bare name, MUSIC looks in this order:

1. your **current directory**, if you have one;
2. your **root** (your files outside any directory);
3. the **common index**, which lists every public file on the system.

That third step is why typing `MAIL` or `FSI` works: those commands are public files in the common index. It is also why a private file of yours called `MAIL` would hide the real one from you. Each step is a hashed index lookup, not a scan, so it is fast.

### Special prefixes

| Form | Meaning |
|---|---|
| `OWNER:NAME` | that owner's file; skips your current directory |
| `\NAME` | start at your root, ignoring your current directory |
| `*COM:NAME` | look in the common index only |
| `*USR:NAME` | look in your own library only, never the common index |
| `@NAME` | a system work file; never gets your directory prefix |
| `&&TEMP` | a temporary file that disappears when the job ends |

`*USR:` is handy in REXX programs, which can otherwise trip over a public file of the same name. This project's mail programs use it for their work files (`*USR:@NETDRAFT`).

### Special names for your own work files

A few files have short aliases: `/INPUT` (your `/INPUT` file), `/REC` (the session recording file) and `/HOLD` (the unit 10 holding file). Behind the scenes they are `@INPUT.sub`, `@REC.sub` and `@HOLD.sub`, with your subcode on the end. That naming is why the manual urges different subcodes for different people sharing a userid.

---

## 5. Directories

Directories are optional. Without them you have one flat list of files, which is fine for a few hundred. With them, you get DOS-style folders:

| Command | Does |
|---|---|
| `MD C100` | make directory `C100` |
| `CD C100` | change to it; the prompt becomes `*Go \C100>` |
| `CD ..\C200` | go to a sibling, through the parent |
| `CD \` | back to the root |
| `CD` | show the current directory |
| `DIR` | list the current directory (`DIR /W` lists several per line) |
| `DIR *abc SUB` | search this directory and everything below it |
| `TREE` | a full-screen picture of your directories; put the cursor on one and press Enter to go there |
| `RD C100` | remove a directory |

Once you are in `\C100`, `EDIT NOTES` means `\C100\NOTES`. A leading `\` always means "start from the root", so `CD C100` and `CD \C100` only behave the same when you are already at the root.

An administrator can wander into another user's tree with `CD \ownerid:\dir`.

> ***Inferred:*** Directories arrived in 1990 on top of the older flat file system, and they behave like a prefix glued onto the file name rather than a separate object on disk. That is why the 50-character limit counts directory and name together, and why `LIBRARY` lists `MISC\FILE1` as if it were one long name.

---

## 6. Everyday file commands

All of these are typed at `*Go`, or on the command line of the Editor and most full-screen programs. Many accept the wildcards `*` (any run of characters) and `?` (any single character).

| Command | Short | Does |
|---|---|---|
| `LIBRARY` | `LIB` | list all your files (all directories). `LIB * FULL` adds size, format, dates and access; `LIB * X` adds the last writer; `LIB PROG.*` filters |
| `DIR` | | list the current directory only |
| `FLIB` | | full-screen file list: put a command such as `E`, `B`, `PURGE` or `MAKSHR` beside a name |
| `ATTRIB name` | `AT` | everything about one file: owner, access, format, size, dates, creator and last writer |
| `EDIT name` | `E` | edit (see the [Editor guide](HowTo_Editor.md)) |
| `BROWSE name` | `B` | look without changing |
| `LIST name` | | type the file at the terminal |
| `COPY old new` | | copy, keeping the attributes; `-REPL` replaces without asking; `-SUB` includes subdirectories |
| `RENAME old new` | `REN` | rename; same `-REPL` and `-SUB` options |
| `PURGE name` | `PUR` | delete. `ERASE` and `DELETE name` are the same |
| `TAG name` | | show or set the file's 64-character description |
| `FINDTEXT` | | search files for a string (`grep`) |
| `COMPARE a b` | | compare two files line by line |
| `PRINT name` | | send it to the printer (here, Sim390's `printout.txt`) |

### Handy patterns

```
lib * full                     every file with its attributes
lib * sort(-wdate)             newest first
lib * s(mylist)                save the list of names in file MYLIST
lib $tcp:*                     list another owner's files (needs a privilege)
lib *:* com                    every file in the common index
copy work* try*                WORK23 -> TRY23, WORK.ABC -> TRY.ABC ...
copy ab\* xyz\* -sub           copy a whole directory tree
purge prog1.* prog1            PROG1 and everything starting PROG1.
purge <mylist                  purge every name listed in file MYLIST
```

`PURGE` with a wildcard shows the matching names and waits for you to type `PURGE` again before deleting anything. In a batch job it does not ask.

### Unix habits

MUSIC/SP answers many Unix commands, and this system has extra aliases in `$XXX`. The manual's own table:

| Unix | MUSIC/SP |
|---|---|
| `ls` | `lib * p` |
| `cd`, `mkdir`, `rmdir` | `cd`, `md`, `rd` |
| `cp`, `mv`, `rm` | `copy`, `rename`, `purge` |
| `cat` | `list` |
| `grep`, `cmp` | `findtext`, `compare` |
| `vi` | `edit` |
| `lp` | `print` |
| `passwd` | `newpw` |
| `pwd` | just press Enter |
| `logout` | `off` |

---

## 7. Access control: who may touch a file

Every Save Library file carries its own access attributes. MUSIC sees only two kinds of people: **the owner**, and **everyone else**. (Privileged administrators can override both, as section 8 explains.)

### The attributes

| Attribute | Owner | Everyone else | In the common index? |
|---|---|---|---|
| `PRIV` (the default) | everything | nothing | no |
| `SHR` (share) | everything | **read**, but only by the full name `OWNER:NAME` | no |
| `PUBL` (public) | everything | **read**, by name alone | yes |
| `COM` | everything | nothing (still private) | yes: reserves the name |
| `XO` (execute-only) | (as set) | may **run** it, but not read, list or copy it | (as set) |
| `APPO` or `LOG` (append-only) | (as set) | may only **add records to the end** | (as set) |
| `WRITE` | everything | may also **write** it | (as set) |
| `CNT` | the system keeps a usage count; see `COUNT` and `ZEROCNT` | | |

`XO` usually goes with `PUBL` or `SHR` (`PUBL,XO`): everyone can run your program, nobody can see inside it. If you make an execute-only file, put a `/SYS NOPRINT` line in it, so that any `/FILE` statements after it are not printed for the world to read.

`SHR` is the quiet way to share: nothing appears in the common index, so only people you tell can find it. `PUBL` is how a file becomes a **command**: once a file is public, anyone can type its name at `*Go`.

### Changing attributes

```
chmod myfile shr               one file
chmod prog.* publ,xo           a group of files
chmod <mylist priv             every file named in MYLIST
makpubl myfile                 shorthand forms: MAKPRIV, MAKSHR, MAKPUBL,
makshr  myfile                   MAKCOM, MAKAPPO
```

`CHMOD` takes `PRIV`, `SHR`, `COM` or `PUBL`, each optionally with `,XO`, plus `LOG` or `COM,LOG`. You can also give attributes when you create a file: on the Editor's `FILE` and `SAVE` commands, or on a `/FILE` statement (`PUBL`, `SHR`, `COM`, `XO`). The manual notes that "some users may be restricted from saving files with public and share attributes"; that is set in the user's profile.

### Reading the result

`LIB * FULL` shows two columns, **Own** and **Other**, and a **T** column:

| Letter | Means |
|---|---|
| `R` | may read |
| `W` | may write |
| `X` | may only execute |
| `A` | may only append |
| `C` in the T column | the name is in the common index (public) |

So a public file shows `C` and `RW` / `R`; a private one shows `RW` with **Other** blank. `ATTRIB` gives the same thing as hex `ACCESS CONTROL=` bytes; `SHR` shows there as `RD NOWR` (read, no write).

### Worked example: making a new public command

This is the procedure this project has proven for installing its own commands (see the change log):

```
*Go
$000:x.rex args                test it first under its full name
/vip on
purge $tcp:x                   only if replacing an older copy
copy x.rex $tcp:x              put it under the system owner
makpubl $tcp:x                 make it public, so the name works as a command
/vip off
```

The `makpubl` step matters. A private copy gives **`ERR04 File not accessible`** when someone types the command, because the lookup through the common index needs a public file.

### Two things to remember

- **You cannot store a file under an owner that does not exist.** Each ownership id needs a *User Control Record* (UCR), which holds its space limits. `CODUPD` creates one when it adds a userid. Even privileged users get an error otherwise.
- **To change who owns a file, rename it.** `RENAME myfile $tcp:myfile` moves it to another owner (with the privilege to do so). `REN fred:* susan:* -SUB` moves a whole userid's files.

---

## 8. Privileges and /VIP ON

<p align="center">
  <img src="images/vip-switch.png" alt="Line drawing. Left: a staircase of six boxes rising to the right, labelled ordinary user (own files plus shared and public files of others), SUPV (files of userids starting with the same two letters), LSCAN (may read anyone's private files and run most utilities), FILES (may create, read, change and delete any file or UDS), CODES (may run CODUPD to manage userids), and at the top VIP (anything: any disk block, any storage, any utility). Right: a round key switch with OFF and ON positions, captioned /VIP ON and /VIP OFF, with notes that having VIP only lets you ask for it, every terminal session starts with VIP off, and $000 holds every privilege" width="900">
</p>

Attributes protect files from ordinary users. **Privileges** are set on a userid by the administrator (with `CODUPD`, or the ADMIN menus) and let that userid step over the attributes. The ones that matter for files, from the Administrator's Reference, in rough order of power:

| Privilege | Lets the userid... |
|---|---|
| `SUPV` | create, read, change and delete any file or UDS **whose owner starts with the same two characters** as its own (userid `XY00` supervises every `XY...` userid; meant for courses and project groups) |
| `LSCAN` | read other users' private files, and run most system utilities (their files are private, so this is needed) |
| `FILES` | create, read, change and delete **any** file or UDS |
| `CODES` | run `CODUPD` and manage userids |
| `DREAD` | read any location on disk |
| `VIP` | "modify any location on disk, modify any part of MUSIC's main storage, and run any utility program not provided for by the above privileges" |

There are others (`SYSCOM` for sending to VM devices and for REXX sockets, `CREAD`, `INFO`, `SYSMNT`, `MAINT`, `JOBLIM`) that have little to do with files. The manual is firm that privileges should go only to people "directly responsible for the maintenance of MUSIC", because "the security of the entire system disappears if privileges are granted without discretion".

### The VIP switch

VIP is so powerful that **having it is not enough**. In the manual's words, "the VIP privilege gives the user only the ability to request the VIP privilege". Every terminal session starts with VIP off. You turn it on and off at `*Go`:

```
/vip on
   ... the work that needs it ...
/vip off
```

The manual explains why: "to ensure that the VIP privilege is not used accidentally (and destructively)". It is a key switch, not a permanent state.

Points worth knowing:

- **`$000` has every privilege.** The manual insists there should always be one userid, `$000`, holding all of them, so that future privileges can still be granted. That is also why the `$000` password matters so much: change it from the demo default.
- **Batch is different.** A batch job run under a VIP userid has the privilege without asking. The manual therefore recommends the `RESTR` option on such userids, so they can only run with the operator's explicit permission.
- **Some programs insist on it.** `PROFILE` run by a VIP userid, `CODUPD` when it touches VIP userids, the nucleus build, `EDTCAT`, disk formatting and many other system utilities say "VIP must be on". Without it you get **ACCESS DENIED**.
- **In this project's experience, changing files under the `$` owners (`$GEN`, `$TCP`, `$INT`, `$EML` and so on) needs `/VIP ON` first**, even when signed on as `$000`. ***(Inferred:** the manual says `FILES` alone should be enough to change any file, so system-owned files evidently get extra protection that the manuals don't spell out. Whatever the reason, the habit is the same: switch it on for the job, then off again.)*

> ***Inferred:*** For an MVS person, VIP is roughly RACF `SPECIAL` plus `OPERATIONS` with APF authority thrown in, except that it sleeps until you wake it. The nearest everyday feel is `su` on Unix: it turns a normal session into an all-powerful one, so keep the window short.

---

## 9. Record formats, sizes and space

### Record formats

| Format | Meaning | When |
|---|---|---|
| `FC` | Fixed Compressed: every record looks the same length to a program; on disk, runs of 4 or more repeated characters shrink to 2 bytes and trailing blanks are dropped | **the default and by far the most used**; ordinary text, source, REXX |
| `F` | Fixed, uncompressed: each record sits at a predictable spot | files read by record number (direct access) |
| `VC` | Variable Compressed | text with lines of different lengths |
| `V` | Variable, uncompressed | binary data of varying length |
| `U` | Undefined: the program does its own blocking | some system utilities |

Compression is automatic and invisible: "this compression is done automatically by the system and need not concern you". On padded 80-column records it saves a great deal.

### Sizes

- Records: up to **32,760** bytes (minimum 1 for F and FC, 0 for V and VC). New files from the Editor default to 80.
- A file's smallest size is **2 KB** (four 512-byte blocks, the first of which is the file's header).
- Its largest initial size is about **56 million bytes**, because the first allocation has to fit in one library space. The administrator can set a lower per-file limit.
- If a file fills up while being written, the system adds **secondary extents** automatically, up to the file's maximum.

### Space and quotas

Each ownership id's UCR holds two limits: the most space one file may take, and the total for all its files. `LIB * FULL` ends with "Total size of the listed files", and its **Size** and **Used** columns show each file's allocation and how full it is. Space is counted in K (1,024 bytes) and handed out in 2 KB units.

A `/FILE` statement that creates a file can set its space with `SPACE(k)` (primary, default 32K), `SECSP(k or n%)` (secondary, default 50%), and `MAXSP(k)`. `RLSE` (the default) gives back unused space at the end of the job.

---

## 10. How programs do I/O

You only need this section when you write or run programs (REXX, assembler, PL/I, FORTRAN and so on), or when a job's output behaves oddly.

### Unit numbers

MUSIC uses FORTRAN-style **unit numbers** as its default connections. You can redirect any of them with a `/FILE` statement.

| Unit | Is | Notes |
|---|---|---|
| **5** | input from files | read what `/INCLUDE` points to; 80-byte records |
| **6** | the printer, which at a terminal means **your screen** | up to 250 bytes; **column 1 is a carriage control**; from batch it goes to the printer |
| **7** | the card punch | rarely used; 80 bytes |
| **9** | a conversational read from your terminal | the program waits for you; a 3270 sends at most 80 characters |
| **10** | the holding file `@HOLD` | old-fashioned; use a `/FILE` instead |

COBOL, PL/I and assembler use **ddnames** instead of numbers, and `/FILE` accepts either.

### Carriage control: the column 1 gotcha

Anything written to unit 6 uses its **first character as a carriage control**, which is not printed:

| Column 1 | Effect |
|---|---|
| blank | normal single spacing |
| `0` | double space |
| `-` | triple space |
| `1` | new page (on a 3270: start at the top of the output area, after a MORE if needed) |
| `+` | overprint (batch only) |
| X'70' | **clear the 3270 screen** |
| X'71' | write to the **message line** (the last line), up to 60 characters |
| X'72' | squeeze multiple blanks into one |
| X'79' | write into the 3270 input line |
| X'62' | sound the alarm (beep) |
| X'41' | send raw data to the terminal, untranslated (use with care) |

An unrecognized character is shifted right and treated as a blank, but the manual warns not to rely on that.

This is behind a gotcha this project hit with REXX: a `say` line whose first character happens to be `0`, `-`, `1` or `+` loses that character and changes the spacing. **Start `say` text with a blank.** It also gives you two useful tricks: `say '7000'x` clears the screen, and a line starting X'71' writes to the message line.

### The `/FILE` statement for Save Library files

`/FILE` connects a unit number or ddname to a file for the length of one job:

```
/FILE u|ddname  NAME(file)  [disp]  [LRECL(n)] [RECFM(fm)]
                [SPACE(k)] [SECSP(k)] [MAXSP(k)]  [PRIV|SHR|PUBL|COM] [XO]
```

The **disposition** decides what happens:

| disp | Means |
|---|---|
| `NEW` | create it; error if it exists. `NEW(REPLACE)` purges and recreates |
| `OLD` | it must exist; you may write. `OLD(CREATE)` makes it if missing |
| `SHR` | (the default for an existing file) read it, and let other jobs read it at the same time |
| `WSHR` | several jobs may **write** at once (be careful) |
| `APPEND` | write after the existing data |
| `APPONLY` | append only, no reads |
| `DELETE` | purge it when the job ends |
| `DEFAULT` | ignore this line if an earlier `/FILE` already defined the unit (handy in shared programs) |

`LRECL`, `RECFM`, `SPACE` and the attributes only matter when the file is **created**; they cannot be changed afterwards. Defaults are `RECFM(FC)`, `LRECL(80)`, `SPACE(32)` and `PRIV`.

Examples from the manual:

```
/FILE 3 N(MYFILE)
/FILE GO.OUTFIL NAME(PGM1.OUT) APPEND
/FILE FT01F001 N(DATA.ONE) NEW SP(10)
/ETC     SEC(5) RLSE PUBL LRECL(80)
/FILE 10 NAME(XXX) OLD
```

`/ETC` continues a long `/FILE` on the next line. `NAME(&&TEMP)` gives a scratch file that vanishes at the end of the job.

MUSIC **enqueues** files automatically so that two jobs cannot clash. If they would, you see `SAVE FILE IS IN USE...TRY AGAIN LATER`. (One person signed on twice can trigger it too.)

### `/INCLUDE`

`/INCLUDE name` (or `/INC name`) makes the job read the named file in place of that line. Includes can nest five deep. It is how most programs and utilities are started (`/INC SYSASM`, `/INC *COM:LIB`), and how a file of commands or data is fed in. Only the first 80 bytes of each record are used; for longer records, use a `/FILE` instead.

Typing a file's name at `*Go` is the same as `EXECUTE name`, which builds a one-line job of `/INCLUDE name` (with a `/PARM` line if you gave arguments).

### Other I/O tools, briefly

- **Holding file.** Unit 10 output goes to `@HOLD.sub`, which you can save afterwards with `/SAVE name,SV`, or rename as `/HOLD`. The manual calls this "of limited use" now.
- **Spooled conversational reads.** A program can collect many terminal lines in one go (up to about 300, ended by a blank line) by calling the subroutine `SYSINR` with `'/TRMIN'`, instead of stopping for each line on unit 9. The Editor uses it for line-mode input. It is not available in batch.
- **Direct access.** Any Save Library file can be positioned by relative byte address, and fixed-format files by record number. A *write rule* stops a program from reading old data beyond what it has written.

---

## 11. Working with UDS files

If you do meet a UDS file, here is what you need.

### Names and protection

A UDS name is a data set name of up to 22 characters, plus the **volume** it lives on. There are two forms:

| Type | Form | Example |
|---|---|---|
| 1 | `OWNER.name`, with a dot after the ownership id | `GEORGEW.TEMP1` |
| 2 | no dot; the first 4 characters must be your userid; 8 characters at most (old style) | `CCGWTMP1` |

**Protection is a single character in the name**, in the first position after the dot (type 1) or the fifth position (type 2):

| Character | Means |
|---|---|
| `$` | **private**: only the owner may read or write (`GEORGEW.$TEMP`, `CCGW$TMP`) |
| `#` | **public, writable**: anyone may write |
| any letter or digit | **public, read-only**: anyone may read; only the owner may change or delete |

> ***Inferred:*** Note the clash of meanings: in a UDS **name**, `$` means "private"; in a Save Library **owner**, `$` means "belongs to the system". They are unrelated conventions.

### Defining one

Every program that uses a UDS needs a `/FILE` statement:

```
/FILE 4 UDS(DAVE.$WORK) VOL(MUSIC1) NREC(1000) LRECL(128) NEW
/FILE 4 UDS(DAVE.$WORK) VOL(MUSIC1) OLD
/FILE 2 UDS(&&TEMP) NREC(500) LRECL(80)
```

`NREC` and `LRECL` (20 to 512, default 128) are given only when creating. A job may use at most four UDS files. Temporary UDS space is limited per job, so for a big scratch file the manual suggests a permanent UDS with `NEW DELETE`.

> ***Inferred:*** The manual's example volume is `MUSIC1`. On this system the only disk is volume `MUSICX` (`musicxd.vol`), so check with the `LISTV` command of the `DSKDMP` utility for the volumes and free space actually available before creating one.

### Tips from the manuals

- The **Editor** can edit a UDS: define it as unit 4 (with `OLD` if you want to save changes).
- `LISTV` (in the `DSKDMP` utility) lists a volume's VTOC: every UDS on it, and its free space.
- `UTIL` copies Save Library files into a UDS.
- **Deleting a UDS does not erase its data.** Use the `ZERO.FILE` utility first if it held anything sensitive.
- A UDS written with direct access has no end-of-file mark, so do not read it sequentially from another job.

---

## 12. MVS side by side

*(The pairings are **Inferred**: this project's comparisons, meant as a rough guide.)*

| MVS / TSO | MUSIC/SP |
|---|---|
| data set name with qualifiers | `owner:name`; dots by convention |
| high-level qualifier (`SYS1`, `TCPIP`) | ownership id (`$GEN`, `$TCP`) |
| PDS and members | directories, or a family of names (`SCRIPT.*`) |
| `ALLOCATE` / IEFBR14 | nothing: save it, or `/FILE ... NEW` |
| catalog | the Save Library index (per user, plus the common index) |
| LINKLIST / STEPLIB search | current directory, your root, then the common index |
| `LISTCAT` / ISPF 3.4 | `LIB`, `DIR`, `FLIB` |
| `DELETE` | `PURGE` |
| `RENAME` | `RENAME` (which can also change the owner) |
| RACF data set profiles | the attributes on each file |
| UACC(READ) | `PUBL` or `SHR` |
| RACF `OPERATIONS` | the `FILES` privilege; `/VIP ON` for the rest |
| DD statement | `/FILE` |
| `SYSIN DD *` / `SYSPRINT` | unit 5 / unit 6 |
| ASA carriage control | the same characters in column 1, plus MUSIC's 3270 extras |
| traditional VTOC data sets | UDS |

---

## 13. Quick reference card

```
 LIST     LIB   LIB * FULL   LIB * X   LIB PROG.*   LIB owner:*   DIR   FLIB
 LOOK     ATTRIB f   BROWSE f   LIST f   TAG f   WHOAMI
 COPY     COPY a b   COPY a* b*   COPY dir\* new\* -SUB   (-REPL: no prompt)
 RENAME   REN a b    REN a* b*    REN f owner:f  (changes owner)
 DELETE   PURGE f    PURGE a*  (asks first)   PURGE <listfile   -NOPROMPT
 DIRS     MD d   CD d   CD ..   CD \   RD d   TREE   DIR * SUB
 NAMES    owner:name   \name (root)   *COM:name   *USR:name   @name (system)
          1-17 chars, 50 with dirs; no first ~ ! % & _ + . ; avoid @
 ACCESS   CHMOD f PRIV|SHR|PUBL|COM[,XO]   CHMOD f LOG
          MAKPRIV  MAKSHR  MAKPUBL  MAKCOM  MAKAPPO
          SHR: others read as owner:f      PUBL: anyone, by name alone
 VIP      /VIP ON   ...work...   /VIP OFF     ($000 has every privilege)
 JOBS     /FILE u NAME(f) NEW|OLD|SHR|APPEND [LRECL(n)] [RECFM(FC)] [PUBL]<img width="1660" height="1060" alt="file-systems" src="https://github.com/user-attachments/assets/df19eaa1-1c17-49c7-b461-bc536642f50f" />
<img width="1660" height="1060" alt="file-systems" src="https://github.com/user-attachments/assets/4503d437-cb5d-4a93-adbe-1d109bb6a5ad" />

          /FILE u UDS(owner.$name) VOL(v) [NREC(n)] [LRECL(n)] [NEW|OLD]
          /INCLUDE f     NAME(&&TEMP) = scratch     /ETC continues
 UNITS    5 in   6 screen/printer   7 punch   9 terminal read   10 hold
 COL 1    ' ' single  0 double  - triple  1 new page  '70'x clear  '71'x msg line
```

---

## 14. Sources and gaps

- McGill University, *MUSIC/SP User's Reference Guide* (April 1996): Chapter 4, *File System and I/O Interface*, pages 59 to 74 (VSAM, pages 75 onward, left out on request); Chapter 1 for userids and subcodes; Chapter 5 for `ATTRIB`, `CD`, `CHMOD`, `COPY`, `DIR`, `EXECUTE`, `FLIB`, `LIBRARY`, `MAKxxxx`, `PURGE`, `RENAME`, `WHOAMI` and the Unix table; Chapter 6 for `/FILE` and `/INCLUDE`. From the project's reference folder: `User's Reference_Guide_pt1.pdf` and `pt2.pdf`.
- McGill Systems, *MUSIC/SP Administrator's Reference* (April 1998): Chapter 17 (`CODUPD`: privileges, VIP Privilege Notes, subcodes, userid types), Chapter 20 (*File System*: internals, naming, *Working with Files* and *Working with UDS Files*) and Chapter 22 (*Usage of $ Userids on MUSIC*). From `Admin_Reference_pt4.pdf` and `pt5.pdf`.
- This project's change log for the command-installation recipe, the `/VIP ON` habit for `$` owners, the 17-character limit, `ERR04` and the REXX carriage-control gotcha.
- **Gaps.** Chapter 4 itself is complete in part 1 apart from the VSAM sample program, which is cut off at the end of the part (not needed here). The chapter overview promises that "tape ... usage is explained", but the chapter has no tape section; tape appears only as the `/FILE (Tape UDS)` statement in Chapter 6, which this guide skips because the Sim390 setup has no tape drive. The utilities mentioned (`FILECH`, `UTIL`, `ZERO.FILE`, `DSKDMP`, `ATTRIB`) are described in Chapter 10 and the Administrator's Reference and are only named here. The `/SAVE` command is described in Appendix A (*/Input Mode*), which was not consulted. Neither manual explains why `$`-owned files need `/VIP ON` rather than just the `FILES` privilege.

---

*MUSIC/SP is the work of McGill University. Sim390 and the MUSIC/SP demonstration release were made available by the late Dave Edwards. MUSIC/SP 6.2 UM1 is an independent, personal, non-commercial project, not affiliated with or endorsed by McGill University.*
