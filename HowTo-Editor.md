# How To: The MUSIC/SP Editor

A beginner's guide to the **MUSIC/SP Editor**, the full-screen program you use to create and change every file on **MUSIC/SP 6.2 UM1**: REXX programs, JCL-like job files, notes, mail text, all of it.

It covers only what you need day to day. The manual describes well over a hundred Editor commands; about twenty of them do almost all the work, and those are the ones here. Everything assumes the setup in the companion guides: MUSIC/SP under Sim390, reached through **wc3270** as a **3270 Model 4** (43 lines by 80 columns).

**Source:** McGill University, *MUSIC/SP User's Reference Guide* (April 1996), Chapter 7, *Using the Editor*. A statement marked ***Inferred*** is this project's own reading or comparison, not something the manual says outright.

<img width="1000" alt="editor-screen" src="https://github.com/user-attachments/assets/70374764-feba-4ff8-81fc-f57394cb157a" />

**Companion guides in this folder:**

- [MUSIC/SP Explained](MUSIC_SP_Explained.md): what MUSIC/SP is, and how its Save Library stores files.
- [Terminal Emulator Explainer](Terminal_Emulator_Explainer.md): connecting with wc3270, and where the 3270 keys are on a PC keyboard.

---

## Contents

1. [The Editor in one minute](#1-the-editor-in-one-minute)
2. [Starting the Editor](#2-starting-the-editor)
3. [The screen](#3-the-screen)
4. [Command mode and input mode](#4-command-mode-and-input-mode)
5. [The function keys](#5-the-function-keys)
6. [Typing on a 3270: the rules that trip everyone up](#6-typing-on-a-3270-the-rules-that-trip-everyone-up)
7. [Saving and leaving](#7-saving-and-leaving)
8. [Moving around the file](#8-moving-around-the-file)
9. [Finding and changing text](#9-finding-and-changing-text)
10. [Working with lines](#10-working-with-lines)
11. [Blocks of lines: MARK, MOVE., COPY.](#11-blocks-of-lines-mark-move-copy)
12. [The prefix area](#12-the-prefix-area)
13. [Working with other files](#13-working-with-other-files)
14. [Handy extras](#14-handy-extras)
15. [Quick reference card](#15-quick-reference-card)
16. [Sources](#16-sources)

---

## 1. The Editor in one minute

- When you edit a file, the Editor works on a **temporary copy**. Nothing you do touches the real file until you **FILE** or **SAVE** it. If you make a mess, **F3** (Quit) and answer **Y** throws the copy away.
- Most of the time you **type straight over the text on the screen**, then press **Enter**. For anything bigger, such as searching, changing every occurrence of a word or moving a block, you type a **command** in the command area near the bottom.
- The Editor always has a **current line**, shown with `-->`. Most commands work on, or start from, the current line.
- Lines can be up to 8,192 characters long. New files get 80-character lines unless you say otherwise.

> ***Inferred:*** If you know **ISPF EDIT** on MVS, you'll feel at home. The command area is ISPF's `Command ===>` line, F7/F8 scroll, and the optional prefix area (section 12) takes ISPF-style line commands such as `I`, `D`, `CC` and `MM`. The big difference is the current line: many MUSIC commands act on it, which ISPF has no direct equivalent for.

---

## 2. Starting the Editor

From the `*Go` prompt:

| You type | What happens |
|---|---|
| `EDIT myfile` or `E myfile` | Edits an existing file. You start in **command mode**. |
| `EDIT myfile NEW` | Creates a new, empty file. You start in **input mode**, ready to type. |
| `BROWSE myfile` or `B myfile` | Opens a file **read-only**. You can look but not change. |
| `EDIT myfile;L hello` | Edits the file and jumps straight to the first line containing `hello`. Anything after a `;` is run as Editor commands. |

File names are 1 to 17 characters: letters, digits and `$ # @ _ .`, not starting with a digit or a period. Case doesn't matter. See [MUSIC/SP Explained, section 6](MUSIC_SP_Explained.md#6-the-save-library) for directories and userid prefixes.

---

## 3. The screen

Figure 1 shows the six parts of every Editor screen.

1. **Title line.** File name, record length (`L 80`), the columns being shown (`W 1 72`), and where you are (`Rec 2/4` means current line 2 of 4). You can't type here.
2. **File text.** Up to 39 lines on a Model 4. Type over any of it. `*Top of file` and `*End of file` mark the ends; `-->` marks the current line.
3. **Tab line.** A column ruler. Its handy secret: put the cursor on it and press **Enter**, and your **last command comes back** in the command area to rerun or edit.
4. **Command area.** Where you type Editor commands. **F12** jumps the cursor here.
5. **Message area.** Replies from the Editor. The word at the far right is the status: **Reading** means it's waiting for you, **More...** means press **Enter** to see the rest of a long reply.
6. **Show area.** A reminder of what F1 to F12 do.

Only 72 columns of each line fit across the screen. For wider files, **F10/F11 in Browse**, or the commands `RIGHT` and `LEFT`, slide the view sideways.

---

## 4. Command mode and input mode

The Editor is always in one of two modes.

| Mode | What it's for | How you get there |
|---|---|---|
| **Command mode** | Changing existing text, running commands. The normal mode. | **F12**, or **F11** again. Existing files open here. |
| **Input mode** | Typing many new lines in a row. The command area is replaced by `* Input Mode *` and empty lines appear below the current line. | **F11**. New files open here. |

To add several lines in the middle of a file: put the cursor on the line they should follow, press **F11**, type them, then press **F12** to go back to command mode.

---

## 5. The function keys

These are the defaults. In wc3270, **F1 to F12** are the same keys, and **Shift+F1 to Shift+F12** (PF13 to PF24) do the same jobs again. To see what's in effect right now, type `SHOW PF`.

| Key | Name | What it does |
|---|---|---|
| **F1** | Help | Editor help, by topic. |
| **F2** | Split | Splits the line at the cursor into two lines. |
| **F3** | Quit | Leaves **without saving**. If you've made changes, it asks first; answer **Y** or **N**. |
| **F4** | Mark | Marks a line, or the first and last lines of a block (section 11). |
| **F5** | Center | Scrolls so the line with the cursor is in the middle of the screen. |
| **F6** | Del Line | Deletes the line the cursor is on. |
| **F7** | Uppage | Back one screen. |
| **F8** | Downpage | Forward one screen. |
| **F9** | Locate | Finds the **next** occurrence of whatever you last searched for. |
| **F10** | Ins line | Inserts one blank line after the line the cursor is on. |
| **F11** | Input | Switches input mode on and off. |
| **F12** | Command | Puts the cursor in the command area, and ends input mode. |

**The cursor matters.** Before a function key does its job, the line the cursor is on becomes the current line. So "put the cursor on it and press the key" is how nearly everything works: F6 deletes *that* line, F10 inserts after *that* line, F5 centres *that* line.

**In Browse,** a few keys change: **F2** prints, **F4** goes to the top, **F6** to the bottom, and **F10/F11** shift the view left and right.

---

## 6. Typing on a 3270: the rules that trip everyone up

A 3270 isn't a PC text editor. The terminal holds your typing locally and sends it all at once when you press **Enter** or a function key. A few habits follow from that.

| Rule | Why | wc3270 key |
|---|---|---|
| **In input mode, end each line with Tab or New Line, not Enter.** Press Enter only when the screen is (nearly) full. | Tab and New Line just move the cursor. Enter sends the screen to MUSIC/SP, and pressing it after one line drops you back into command mode. | **Tab**, or New Line on **Ctrl+J** (Ctrl+Enter or keypad `*` with the keymap in the Terminal guide) |
| **Use the space bar for spaces, never the arrow keys.** | Arrows only *move* the cursor. Gaps you "make" with them vanish when you press Enter: `10 FORMAT(' THE ROOT IS')` becomes `10FORMAT('THEROOTIS')`. | Space bar |
| **If the keyboard locks, press Reset.** | You typed somewhere protected, such as the title line, or overflowed a line in insert mode. | **Ctrl+R** |
| **To undo screen typing you haven't sent yet, press Clear.** | Clear throws away every change since the last Enter or function key and redraws the screen. | **Alt+C** |
| **Insert mode pushes text right; Delete pulls it left.** If a line is full, insert locks the keyboard; press Reset, then **F2** to split the line. | Fields on a 3270 have a fixed length. | **Insert**, **Delete** |
| **Don't press Erase Input or PA2 in the middle of an edit.** | Erase Input wipes every field on the screen. PA2 switches MUSIC/SP sessions, and loses typing you haven't sent. If you hit either, press Clear or Enter. | (Erase Input has no wc3270 key; PA2 is **Alt+2**) |

**Upper or lower case?** When an edit starts, the message area says `TEXT LC` or `TEXT UC`. With **TEXT LC** (new files, and files that already contain lower case) your typing is kept as is. With **TEXT UC** (files that are all capitals) everything you type is turned into capitals. Type `TEXT LC` or `TEXT UC` to switch.

---

## 7. Saving and leaving

| Command | Saves? | Leaves? | Notes |
|---|---|---|---|
| `FILE` | Yes | Yes | The usual way out. Replaces the original. |
| `FILE newname` | Yes, as *newname* | Yes | The original is left alone. Asks first if *newname* already exists. |
| `SAVE` (`SA`) | Yes | No | Save and keep working. A good habit every so often. `SAVE newname` works too. |
| `EXEC` (`EX`) | Yes | Yes | Saves, then **runs** the file. Handy for REXX programs and jobs. |
| `QUIT` (`Q`) or **F3** | No | Yes | Asks first if there are unsaved changes. |

Saving an edited file without naming it keeps its original attributes (private, public and so on). A brand-new file is saved **private**.

> **If the Editor or the system dies mid-edit:** the Editor keeps a restart log of your changes (a file called `@ELOG`) so the edit can be recovered. How recovery works is in a part of the manual this project doesn't have yet (see [Sources](#16-sources)).

---

## 8. Moving around the file

| To go | Do this |
|---|---|
| Up or down a screen | **F7** / **F8** |
| To a line you can see | Move the cursor onto it. It becomes the current line when you next press Enter or a function key. |
| To the first line | `TOP`, or put the cursor on `*Top of file` |
| To the end | `BOTTOM` (`B`), or put the cursor on `*End of file` |
| To line number *n* | `=n`, for example `=120` |
| Down or up *n* lines | `NEXT n` (`N`) / `UP n` |
| Find out which line you're on | `=` on its own |
| Centre the view on a line | Cursor on it, **F5** |
| Show line numbers in the margin | `NUMBER` (`NUM`); `NUM OFF` to hide them |

---

## 9. Finding and changing text

### Finding

| Command | Finds |
|---|---|
| `LOCATE text` (`L text`) | The next line containing *text*, searching **down** from the current line. |
| `SEARCH text` (`S text`) | Same, but starts from the **top** of the file. |
| `FIND text` (`F text`) | The next line that **starts** with *text*. |
| `ULOCATE text` | Same as LOCATE, but searches **up**. |
| **F9** | The next occurrence of whatever you searched for last. |

Everything after the command name and one space is the search text, spaces included, so `L say hello` looks for `say hello`. Searches **ignore case** by default: `L abc` finds `ABC` and `aBc` too. If nothing is found you'll see `*EOF`, and the pointer sits past the end of the file; the next search starts again from the top.

### Changing

The form is `CHANGE /old/new/ [how many lines] [G]`, shortened to `C`.

| Example | What it does |
|---|---|
| `C/teh/the/` | Changes the first `teh` in the **current line**. |
| `C/teh/the/*` | Changes the first `teh` in **every line** from here to the end. |
| `C/teh/the/*G` | Changes **every** `teh` in every line from here to the end. Add `TOP;` in front to do the whole file: `TOP;C/teh/the/*G` |
| `C/teh/the/*GP` | As above, but **asks** before each change: answer **Y**, **N**, **G** (do the rest without asking) or **S** (stop). |
| `C/old//` | Deletes `old` from the current line. |
| `C/ab/AB/.G` | Changes every `ab` inside the **marked block** only (section 11). |

The `/` can be any special character that isn't in your text, so `C$a/b$c/d$` changes `a/b` to `c/d`. Typing `CHANGE` on its own opens a fill-in-the-blanks Change panel.

> **Careful:** there is no general undo. Before a big `*G` change, `SAVE` first, or use `P` to approve each one.

---

## 10. Working with lines

| To | Do this |
|---|---|
| Insert one blank line | Cursor on the line above, **F10**, then type into the new line |
| Insert many lines | Cursor on the line above, **F11**, type, **F12** |
| Delete one line | Cursor on it, **F6** |
| Delete *n* lines from the current line | `DEL n`, for example `DEL 5`. `DEL *` deletes to the end of the file. |
| Bring back a deleted line | `UNDELETE` |
| Split a line in two | Cursor where the second line should start, **F2** |
| Join the next line onto this one | `JOIN` (`JO`) |
| Duplicate the current line | `DUP`, or `DUP n` for *n* copies |
| Make lines upper or lower case | `TOUC.` / `TOLC.` for a marked block, or `U` / `L` in the prefix area |

---

## 11. Blocks of lines: MARK, MOVE., COPY.

To work on a group of lines, mark the first and last ones, then use a command with a **dot** (`.`) meaning "the marked block".

1. Put the cursor on the **first** line of the block and press **F4**.
2. Put the cursor on the **last** line and press **F4** again. A `|` appears in the margin of every marked line. (For a one-line block, mark it once.)
3. Put the cursor on the line the block should go **after**, and type one of these:

| Command | What it does |
|---|---|
| `MOVE.` (`MO.`) | Moves the block to after the current line. |
| `COPY.` (`CO.`) | Copies the block to after the current line. |
| `DEL.` | Deletes the block. |
| `STORE name` | Writes the block to a new file *name*. `STORE name A` appends it to an existing file. |
| `=.` | Jumps back to the first line of the block. |
| `UNMARK` | Removes the marks. |

To put a block at the very top of the file, type `TOP;MOVE.`.

Only one block can be marked at a time. Marking two new lines starts a new block.

---

## 12. The prefix area

If you'd rather work ISPF-style, type `PREFIX ON` (`PRE`). A column of `====` appears to the left of every line, and you can type short **line commands** over it, then press **Enter**. `PREFIX OFF` hides it again.

| Type in the prefix | Effect |
|---|---|
| `I` or `I5` | Insert 1 (or 5) blank lines after this line |
| `D` or `D3` | Delete this line (or 3 lines) |
| `DD` ... `DD` | Delete from the first `DD` line to the second |
| `C` ... then `F` or `P` | Copy this line to **F**ollowing or **P**receding the target line |
| `CC` ... `CC`, then `F` or `P` | Copy a block |
| `M` ... then `F` or `P` | Move this line |
| `MM` ... `MM`, then `F` or `P` | Move a block |
| `"` or `"4` | Duplicate this line (4 times) |
| `>4` / `<4` | Shift this line's text right or left 4 columns |
| `INP` | Start input mode after this line |

Don't mix prefix commands and **F6** on the same screen; use one or the other, then press Enter.

---

## 13. Working with other files

You don't need to leave the Editor to use other files.

| Command | What it does |
|---|---|
| `MERGE name` (`ME`) | Copies all of file *name* in after the current line. `MERGE name,10,20` copies only its lines 10 to 20. |
| `STORE name` | Writes the marked block out to file *name* (section 11). |
| `BR name` | Shows file *name* read-only in the bottom part of the screen, so you can see two files at once. **Shift+F3** (F15) closes it. |
| `EDIT name` | Starts a second edit on top of this one. FILE or QUIT it to come back. |

Any **MUSIC command** works in the command area too. If a name could be mistaken for an Editor command, put a `/` in front: `/LIBRARY` lists your files, `/HELP COPY` gives MUSIC's own help on the MUSIC COPY command rather than the Editor's COPY.

---

## 14. Handy extras

- **Several commands at once.** Separate them with `;`, as in `TOP;L PROC;C/OLD/NEW/`. An error in one doesn't stop the rest, so use this with some care.
- **Rerun a command.** Cursor on the tab line, **Enter**: the last command comes back. Change it or just press Enter again.
- **Help on a command.** `HELP CHANGE`, `HELP MOVE`, or `HELP` on its own. `HELP COMMANDS` lists them all.
- **Typing paragraphs.** `POWERINP` (`POW`) is input mode with word wrap: just keep typing, and the Editor wraps your words to fit when you press Enter. Press **F12** to stop.
- **A quick sum.** `CALC 1024*3` shows the answer in the message area.
- **Size of the file.** `SIZE` gives the number of lines.

---

## 15. Quick reference card

```
 START   EDIT name      EDIT name NEW      BROWSE name      EDIT name;L text
 SAVE    FILE  (save+exit)   SAVE  (save, stay)   FILE newname   EXEC (save+run)
 QUIT    F3, or QUIT          (asks first if anything changed)

 KEYS    F1 Help     F2 Split     F3 Quit      F4 Mark
         F5 Center   F6 Del line  F7 Up page   F8 Down page
         F9 Again    F10 Ins line F11 Input on/off   F12 Command area
 wc3270  Ctrl+R Reset   Alt+C Clear   Ctrl+J New Line   Tab next line

 MOVE    TOP   BOTTOM   =n   NEXT n   UP n   =  (where am I?)
 FIND    L text  (down)   S text  (from top)   ULOCATE text (up)   F9 again
 CHANGE  C/old/new/      C/old/new/*G  (rest of file, every one)
         TOP;C/old/new/*G  (whole file)      add P to approve each change
 LINES   DEL n   UNDELETE   DUP n   JOIN   F2 split   F10 insert   F6 delete
 BLOCK   F4 first, F4 last, cursor on target:  MOVE.  COPY.  DEL.  STORE name
 FILES   MERGE name   BR name   /LIBRARY   /any-MUSIC-command
 OTHER   HELP cmd   NUM / NUM OFF   PREFIX ON / OFF   TEXT LC / UC   POWERINP
```

---

## 16. Sources

- McGill University, *MUSIC/SP User's Reference Guide* (April 1996), Chapter 7, *Using the Editor*, pages 191 to 268, from the project's reference folder (`User's Reference_Guide_pt3.pdf`).
- Pages 269 to 312 of Chapter 7 (the commands from SHOW to ZONE in detail, plus Advanced Features, Editor macros and the restart facility) are not in the reference folder's PDF parts, which jump from part 3 to Chapter 8 in part 4. Commands from that range used here (`TOP`, `UP`, `UNDELETE`, `STORE`, `SIZE`, `TOUC`, `TOLC`, `UNMARK`, `ULOCATE`) are taken from the chapter's own command summary on pages 214 to 218.
- wc3270 key assignments from the [Terminal Emulator Explainer](Terminal_Emulator_Explainer.md).

---

*MUSIC/SP is the work of McGill University. Sim390 and the MUSIC/SP demonstration release were made available by the late Dave Edwards. MUSIC/SP 6.2 UM1 is an independent, personal, non-commercial project, not affiliated with or endorsed by McGill University.*

