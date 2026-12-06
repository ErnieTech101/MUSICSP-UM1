# Terminal Emulator Explainer: wc3270

How to reach **MUSIC/SP 6.2 UM1** from a Windows workstation with **wc3270**, the Windows member of the x3270 family of 3270 terminal emulators. It covers installing wc3270, building a `MUSIC-SP-UM1` session with the Session Wizard, making MUSIC/SP's blue text a readable turquoise, and how the old 3270 keys (PF, PA, Clear, Enter, Reset) land on a PC keyboard.

This is the companion to [Host_PC_Setup.md](Host_PC_Setup.md) (the machine Sim390 runs on) and [Sim390.cfg_Explained.md](Sim390.cfg_Explained.md) (the configuration file). Those two get the host ready; this one is about the terminal on your desk.

**This project's values:**

| Item | Value |
|---|---|
| Sim390 host | `192.168.1.181` |
| TN3270 port | `623` |
| Terminal model | 3279 Model 4, 43 rows x 80 columns, colour |
| Remote terminal slots | `0F4` to `0F7` (four at once) |

**Source:** the wc3270 program source and built-in defaults (x3270 project, current 4.x code on GitHub), the x3270 web site and wiki (x3270.bgp.nu, x3270.miraheze.org), the older wc3270 manual page, the Sim390 1.7 help file, and this project's own notes. Where something wasn't checked on the real system, it's marked ⚠️.

---

## Contents

1. [What a 3270 terminal is, in two minutes](#1-what-a-3270-terminal-is-in-two-minutes)
2. [Before you start: the host side](#2-before-you-start-the-host-side)
3. [Installing wc3270](#3-installing-wc3270)
4. [Creating the MUSIC-SP-UM1 session with the Session Wizard](#4-creating-the-music-sp-um1-session-with-the-session-wizard)
5. [Making blue text a readable turquoise](#5-making-blue-text-a-readable-turquoise)
6. [Optional: a login macro](#6-optional-a-login-macro)
7. [The keyboard: PF keys, PA keys, Clear, Enter and Reset](#7-the-keyboard-pf-keys-pa-keys-clear-enter-and-reset)
8. [Optional: a keymap that matches Sim390's own windows](#8-optional-a-keymap-that-matches-sim390s-own-windows)
9. [Day-to-day use](#9-day-to-day-use)
10. [Troubleshooting](#10-troubleshooting)
11. [Quick reference card](#11-quick-reference-card)

---

## 1. What a 3270 terminal is, in two minutes

A PC terminal program (PuTTY, a command prompt) sends every keystroke to the host the moment you press it. A **3270 doesn't.** It's a *block-mode* terminal:

1. The host sends a whole formatted screen. Some areas are **protected** (labels, messages you can't type over); others are **input fields**.
2. You move around and type into the input fields. All of this happens **inside the terminal**; the host hears nothing yet.
3. When you press an **attention key** (Enter, a PF key, a PA key or Clear), the terminal sends the changed fields plus *which key you pressed* to the host in one go.
4. The keyboard locks until the host answers with the next screen.

If you know MVS and TSO/ISPF, this is exactly the same; MUSIC/SP was designed for the same terminals. The key you press is part of the message, which is why a 3270 has so many special keys: the host program decides what each one means.

**TN3270** is just the 3270 data stream carried over a TCP connection instead of the coaxial cable a real 3270 used. Sim390 has a built-in TN3270 server on port 623, and wc3270 is the client.

---

## 2. Before you start: the host side

wc3270 can only connect if three things on the host let it through. Think of them as three gates, each with its own way of failing:

<p align="center">
  <img src="images/wc3270-connection-path.png" alt="Line drawing: a workstation running wc3270 connects on TCP 623 to the Sim390 host, passing through gate 1 (Windows Firewall), gate 2 (the Sim390 listener on remote3270port 623) and gate 3 (the remote3270filter lines) before reaching a remote 3270 slot 0F4 to 0F7 and the MUSIC/SP sign-on" width="900">
</p>

### Gate 1: Windows Firewall on the host

The host must allow **inbound TCP 623** from the home network. [Host_PC_Setup.md, section 6.2](Host_PC_Setup.md#62-rules-scoped-to-the-local-subnet) has the rule; the short version, from an elevated PowerShell on the host:

```powershell
New-NetFirewallRule -DisplayName "Sim390 TN3270 (LAN)" -Direction Inbound -Protocol TCP `
    -LocalPort 623 -RemoteAddress LocalSubnet -Profile Private -Action Allow
```

The network must also be set to **Private**, or the rule doesn't apply. If this gate is shut, wc3270 just **times out**.

### Gate 2: Sim390 listening on 623

`sim390.cfg` sets the port:

```
remote3270port 623
```

Sim390 must be running, and this number must match the port in your wc3270 session. If nothing is listening, wc3270 reports the connection **refused** almost at once.

### Gate 3: the remote3270filter lines

This is the one that catches most people, and it's the fix to remember when wc3270 **won't connect from another PC**.

`remote3270port` only sets the port number; there's no "Allow" value for it. *Who* may connect is decided by the **`remote3270filter`** lines underneath it. Out of the box they allow only the host itself (`127.0.0.1`), so every other PC is turned away. The fix is an **`allow` line for the workstation's address (or the whole home subnet), placed before `deny all`**:

```
remote3270port 623
remote3270filter allow 127.0.0.1     // the host itself
remote3270filter allow 192.168.1     // any PC on the home LAN (192.168.1.*)
remote3270filter deny all            // everyone else
```

or, tighter, one line per workstation:

```
remote3270filter allow 127.0.0.1
remote3270filter allow 192.168.1.169   // workstation 1
remote3270filter allow 192.168.1.151   // workstation 2
remote3270filter deny all
```

Three rules to keep in mind:

- Lines are read **top to bottom and the first match wins**, so an `allow` placed after `deny all` never gets used.
- **Always end with `deny all`.** Sim390 *allows* an address that matches no line.
- Sim390 reads the file only at start-up. **Shut MUSIC/SP down properly and restart Sim390** after any change.

When the filter turns a workstation away, wc3270 **connects and then drops straight away**. Every filter option is explained in [Sim390.cfg_Explained.md, section 2.6](Sim390.cfg_Explained.md#26-the-tn3270-server-remote-terminals).

> 🔒 TN3270 is unencrypted, and passwords cross the network as plain text. Port 623 stays on the home LAN. Never forward it through the router.

---

## 3. Installing wc3270

1. Download the current Windows installer, `wc3270-<version>-setup.exe`, from the **Downloads** page of the x3270 wiki (linked from [x3270.bgp.nu](https://x3270.bgp.nu/)). Take the newest release whose name ends in **`ga`** plus a number (general availability), not an `alpha`, `beta` or `pre` build.
2. Run it. When it asks which components to install, keep:
   - **wc3270** itself (always installed),
   - the **Session Wizard** (`wc3270wiz.exe`), which you need for section 4,
   - the **IBM 3270 fonts**. These are free, open-source fonts drawn to look like a real 3270 screen. They're easy on the eyes and worth having.
3. The installer adds **wc3270 Session Wizard** to the Start menu.

Do this on each workstation. The host doesn't need wc3270, although it does no harm there (you'd connect to `127.0.0.1`).

> **Windows Terminal.** On Windows 11, the default console app is Windows Terminal, and wc3270 doesn't behave well inside it (odd colours, resizing problems, Ctrl+C/Ctrl+V clashes). The desktop shortcuts the Session Wizard makes start wc3270 in the classic Windows console instead, so **always start wc3270 from its shortcut**, not by typing `wc3270` in a terminal. After upgrading wc3270, run the wizard's **`reshort`** command once to rebuild the shortcuts with the newest fixes.

---

## 4. Creating the MUSIC-SP-UM1 session with the Session Wizard

A **session** is a small text file, `Documents\wc3270\<name>.wc3270`, that holds everything about one connection: host, port, model, font, colours, keymap. The **Session Wizard** is a menu program that writes that file for you and makes a desktop shortcut for it. You rarely need to edit the file by hand.

Start **wc3270 Session Wizard** from the Start menu. It opens in a console window with this main menu:

| # | Command | What it does |
|---|---|---|
| 1 | `new` | Create a new session |
| 2 | `edit` | Change an existing session |
| 3 | `delete` | Delete a session |
| 4 | `copy` | Copy a session under a new name |
| 5 | `rename` | Rename a session |
| 6 | `shortcut` | Create or replace a session's desktop shortcut |
| 7 | `migrate` | Move very old sessions out of AppData (rarely needed) |
| 8 | `reshort` | Re-create all shortcuts (run once after an upgrade) |
| 9 | `quit` | Leave the wizard |

You can type the number or the name. Items that don't apply yet (Edit before any session exists, for example) are hidden.

### Step 1: name the session

Type `1` (or `new`), then the session name: **`MUSIC-SP-UM1`**.

Session names may only contain letters, numbers, spaces, underscores and dashes. The name also becomes the file name and the shortcut name, so **`MUSIC/SP-UM1` is rejected** because of the slash; use the dash.

### Step 2: the host

```
Enter host name or IP address: 192.168.1.181
```

Use the host's fixed LAN address. (On the host PC itself, `127.0.0.1` works too.) Don't add the port here; it has its own item.

### Step 3: the options screen

The wizard now fills in defaults and shows the **Options** screen, which looks like this (abridged):

```
  1. Host ................... : 192.168.1.181
  2. Logical Unit Name ...... : <none>
  3. TCP Port ............... : 23
  4. Model Number ........... : 4 (43 rows x 80 columns)
  5.  Oversize .............. : <none>
  6. Code Page .............. : bracket (CP 37+)
  7. Crosshair Cursor ....... : No
  8. Cursor Type ............ : Block
  9. Cursor Blink ........... : No
 10. TLS (SSL) Tunnel ....... : No
  ...
 18. pr3287 Printer Session . : No
 23. Keymaps ................ : <none>
 25. Font ................... : <font> Normal 12
 26. Background Color ....... : black
 27. Menu Bar ............... : Yes
 28. Trace at start-up ...... : No
 29. Always use insert mode . : No
 30. Edit miscellaneous resources with Notepad

Enter item number to change: [none]
```

The numbers above are from the current wc3270 4.x wizard. Older or newer releases may number a few items differently, so go by the labels.

Type an item number, answer its question, and you come back to this screen. Change these:

| Item | Set it to | Why |
|---|---|---|
| **TCP Port** | `623` | Sim390's TN3270 port. The default, 23, is the standard Telnet port, and nothing is listening there. |
| **Model Number** | `4` | 43 x 80, this system's standard screen. Model 4 is already the wizard's default, so just check it. wc3270 always emulates the colour 3279 version. |
| **Font** | `IBM 3270` (or `Lucida Console`), size to taste | Opens the Windows font picker. The size here sets how big the window is, so this is how you make the screen bigger or smaller. |
| **Menu Bar** | `Yes` | Keeps the menu line at the top of the window (handy for File, Edit, Options). |

Leave the rest alone:

- **Logical Unit Name:** none. Sim390 gives each connection the next free slot from `0F4` to `0F7`.
- **Code Page:** `bracket` (code page 37 with the square brackets in the places PC users expect). Good for English text and REXX.
- **TLS Tunnel:** No. Sim390 has no encryption; that's why we stay on the LAN.
- **pr3287 Printer Session:** No. Sim390's printer writes to `printout.txt` on the host instead.
- **Keymaps:** none for now. Section 8 describes an optional one.
- **Background Color:** black, the classic look.

Item **30, Edit miscellaneous resources with Notepad**, is where extra settings go, such as the colour fix in section 5 and the login macro in section 6. The wizard keeps whatever you put there when it rewrites the file.

### Step 4: save, and make the shortcut

Press **Enter** on an empty line at `Enter item number to change`. The wizard asks:

```
Create session file 'MUSIC-SP-UM1'? (y/n) [y]
```

Answer `y`. If your Windows account is an administrator, it also asks whether the file goes in **My Documents** (just you) or **Public Documents** (every user on the PC); `my` is the usual answer. Then:

```
Create desktop shortcut? (y/n) [y]
```

Answer `y`. You now have **MUSIC-SP-UM1** on the desktop. Double-click it, and the MUSIC/SP sign-on screen should appear.

The resulting session file looks roughly like this. You can open it in Notepad to check it, but make changes through the wizard:

```
! wc3270 session 'MUSIC-SP-UM1'
wc3270.hostname: 192.168.1.181:623
wc3270.port: 623
wc3270.model: 4
wc3270.codePage: bracket
wc3270.verifyHostCert: true
```

To change anything later: run the wizard, choose **2 (edit)**, and pick `MUSIC-SP-UM1`.

> **The same session on several PCs.** Build it once, then copy `Documents\wc3270\MUSIC-SP-UM1.wc3270` to the same folder on the other PC and run the wizard's **`shortcut`** command there to make its desktop shortcut.

---

## 5. Making blue text a readable turquoise

### Why the screen is blue

A 3279 colour terminal has two ways of colouring the screen:

- **Base colour.** The host program sends no colour at all, just "protected or not, bright or not", and the terminal picks one of four colours:

  | Field type | Default colour |
  |---|---|
  | Input field, normal | Green |
  | Input field, bright | Red |
  | **Protected field, normal** (labels, prompts, most text) | **Blue** |
  | Protected field, bright (headings, messages) | White |

- **Extended colour.** The program names a colour for a field or character outright, one of seven: blue, red, pink, green, turquoise, yellow, white.

Much of MUSIC/SP is ordinary protected text, so much of it comes out **blue**. On a black background that's the hardest colour to read. (wc3270 already lightens its blue a little, but it's still dim on many monitors.)

### The fix

Add two lines to the session through the wizard:

1. Run **wc3270 Session Wizard**, choose **2 (edit)**, pick **`MUSIC-SP-UM1`**.
2. Choose item **30, Edit miscellaneous resources with Notepad**, and answer `y`.
3. Notepad opens. Add these lines at the end:

   ```
   ! Show protected text in turquoise instead of blue
   wc3270.hostColorForProtected: 5
   ! Draw anything else the host sends as blue in bright cyan (turquoise)
   wc3270.consoleColorForHostColorBlue: 11
   ```

4. Save, close Notepad, press Enter at the options screen, and answer `y` to update the session file.
5. Close any open MUSIC-SP-UM1 window and start it again from the shortcut.

What each line does:

- **`hostColorForProtected: 5`** changes the *base-colour* rule: protected normal fields become host colour 5, **turquoise**, instead of 1 (blue). This one line fixes most of the screen.
- **`consoleColorForHostColorBlue: 11`** catches anything the host colours blue *on purpose* (extended colour) and draws it in Windows console colour 11, **bright cyan**, which is the same colour wc3270 uses for turquoise.

Either line can be used alone; together they leave no blue on the screen. Because blue and turquoise now look the same, a panel that deliberately uses both will lose that difference. If that ever matters, use `3` (darker cyan, a teal) instead of `11` in the second line so the two stay distinguishable.

### The colour numbers, for further tinkering

**Host colours** (used by the `hostColorFor...` lines):

| # | Host colour | # | Host colour |
|---|---|---|---|
| 0 | Neutral black | 8 | Black |
| 1 | Blue | 9 | Deep blue |
| 2 | Red | 10 | Orange |
| 3 | Pink | 11 | Purple |
| 4 | Green | 12 | Pale green |
| 5 | Turquoise | 13 | Pale turquoise |
| 6 | Yellow | 14 | Grey |
| 7 | Neutral white | 15 | White |

The four base-colour rules are `hostColorForDefault` (input, normal; default 4), `hostColorForIntensified` (input, bright; default 2), `hostColorForProtected` (default 1) and `hostColorForProtectedIntensified` (default 7). They take a number from the table.

**Windows console colours** (used by the `consoleColorForHostColor...` lines, which take a host colour's name with no spaces, such as `Blue`, `Red` or `PaleTurquoise`):

| # | Console colour | # | Console colour |
|---|---|---|---|
| 0 | Black | 8 | Dark grey |
| 1 | Dark blue | 9 | Light blue |
| 2 | Dark green | 10 | Light green |
| 3 | Dark cyan (teal) | 11 | Light cyan (turquoise) |
| 4 | Dark red | 12 | Light red |
| 5 | Dark magenta | 13 | Light magenta |
| 6 | Dark yellow | 14 | Yellow |
| 7 | Light grey | 15 | White |

> Changing the blue in the console window's own **Properties → Colors** tab doesn't stick: wc3270 sets that palette entry itself every time it starts. Use the resource lines above instead.

> ⚠️ These settings were checked against the wc3270 source code, not yet on this system's screens. If a panel still shows blue after the change, tell the project log which panel it was.

---

## 6. Optional: a login macro

wc3270 can type your userid for you when the sign-on screen appears. In the same Notepad window as section 5 (wizard item 30), add:

```
wc3270.loginMacro: Wait(InputField) String("YOURID") Tab()
```

with your userid in capitals in place of `YOURID`. It waits for the sign-on screen to unlock, types the userid, and leaves the cursor in the **Password** field. You type the password and press Enter yourself. **Never put a password in a session file:** it's plain text that anyone with access to the PC can read.

---

## 7. The keyboard: PF keys, PA keys, Clear, Enter and Reset

### Two kinds of keys

On a 3270 every key is one of two kinds:

- **Local keys** act inside the terminal and send nothing: letters, Tab, the arrows, Insert, Delete, Erase EOF, Reset.
- **Attention keys** send the screen to the host: **Enter, PF1 to PF24, PA1 to PA3, Clear** (and SysReq and Attn on some systems). Each one sends a different code, called the **AID** (attention identifier), so the program knows which key you pressed.

### The attention keys

| Key | What it sends | What it's for |
|---|---|---|
| **Enter** | The changed input fields, plus "Enter" | Run the command, accept the panel. In MUSIC/SP it also continues output when the screen shows `More...`. |
| **PF1 to PF24** (Program Function) | The changed input fields, plus "PF*n*" | Whatever the program assigns: help, scroll, end, and so on. |
| **PA1 to PA3** (Program Attention) | **Only** "PA*n*", no field data | A quick signal to the host without sending what's on the screen. In MUSIC/SP, **PA1 interrupts** the running program, the closest thing to Ctrl+C. |
| **Clear** | Only "Clear", and it blanks the screen | Starting over with a clean screen; many programs redraw their panel after it. |

**Reset** isn't an attention key. It's the local key that unlocks the keyboard after a typing error (the status line shows an `X`). Pressing Reset sends nothing to the host.

### What PF keys are, and how they relate to F1-F12

PF keys are the 3270's version of the PC's function keys, and in fact they came first. IBM's terminals of the 1970s had 12 and later **24 PF keys**, in two rows above the typewriter keys. A PC keyboard has only 12, so every 3270 emulator plays the same trick: **F1-F12 are PF1-PF12, and Shift+F1-F12 are PF13-PF24.**

<p align="center">
  <img src="images/wc3270-keyboards.png" alt="Line drawing comparing a 3270-style keyboard, with PF1-PF24 in two rows and PA1, PA2, Clear and SysReq keys, to a PC keyboard where F1-F12 give PF1-PF12 and Shift gives PF13-PF24" width="900">
</p>

The difference from a PC is that **a PF key has no fixed meaning**. F1 on a PC is almost always Help because Windows says so; PF1 is whatever the host program decides. IBM's own programs settled on a convention that most mainframe software follows:

| PF key | Usual meaning (IBM convention) |
|---|---|
| PF1 | Help |
| PF3 | End / Exit (go back one level) |
| PF7 | Scroll backward (up) |
| PF8 | Scroll forward (down) |
| PF12 | Cancel, or retrieve the last command |
| PF13-PF24 | Usually repeat PF1-PF12 |

Treat that table as a guide, not a promise: ⚠️ it hasn't been checked panel by panel on MUSIC/SP. **Where a MUSIC/SP panel shows a PF key legend on its bottom lines, that legend is the truth.**

### wc3270's key assignments

These are wc3270's built-in defaults (no custom keymap):

**Attention keys**

| 3270 key | PC key in wc3270 |
|---|---|
| Enter | **Enter** (also Ctrl+M) |
| PF1-PF12 | **F1-F12** |
| PF13-PF24 | **Shift+F1** to **Shift+F12** |
| PA1 | **Alt+1** |
| PA2 | **Alt+2** |
| PA3 | **Alt+3** |
| Clear | **Alt+C** |
| Attn | Ctrl+A or Alt+A (MUSIC/SP doesn't use it; PA1 is its interrupt) |
| SysReq | no key; use the pop-up keypad (Alt+K) |

**Editing and moving (local keys)**

| 3270 function | PC key in wc3270 |
|---|---|
| Reset (unlock the keyboard) | **Ctrl+R** or **Alt+R** |
| Next / previous field | Tab / Shift+Tab |
| Home (first input field) | Home |
| End of the text in a field | End |
| New Line (first field on the next line) | Ctrl+J |
| Insert mode on/off | Insert |
| Delete character | Delete |
| Erase EOF (erase to end of field) | **Shift+End** or Alt+E |
| Delete the whole field | Ctrl+U |
| Erase Input (all input fields) | no key; use the pop-up keypad (Alt+K) |
| Dup / Field Mark | Ctrl+D / Ctrl+F |

**wc3270's own keys**

| Action | PC key |
|---|---|
| Open the menu bar | **Alt+N** (or click it) |
| Pop-up 3270 keypad, with every 3270 key on it | **Alt+K** |
| Go to the `wc3270>` command prompt | **Ctrl+]** or **Esc** |
| Copy / Cut / Paste | Ctrl+C / Ctrl+X / Ctrl+V (drag with the mouse, or Shift+arrows, to mark) |
| Scroll back through earlier screens | Page Up / Page Down |
| Print the screen text | Alt+P |
| Redraw the screen | Alt+L or Ctrl+L |
| Quit wc3270 at once | Alt+Q |

> **Watch out, three surprises if you're used to Sim390's own 3270 windows** (whose keys are in [Sim390.cfg_Explained.md, section 7](Sim390.cfg_Explained.md#7-quick-reference-card)):
>
> | Key | In Sim390's window | In wc3270 |
> |---|---|---|
> | **Esc** | Reset | Opens the `wc3270>` prompt (press Enter on an empty line to get back) |
> | **Page Up / Page Down** | PF7 / PF8 | Scroll wc3270's own history; MUSIC/SP never sees them |
> | **Keypad minus** | PA1 | Just types a `-` |
>
> In wc3270, use **Ctrl+R** for Reset, **F7/F8** to scroll MUSIC/SP, and **Alt+1** for PA1. Or install the keymap in section 8 to make wc3270 behave like Sim390's windows.

To see exactly which keys your copy of wc3270 is using, press **Ctrl+]** and type `Show(Keymap)` at the `wc3270>` prompt.

---

## 8. Optional: a keymap that matches Sim390's own windows

If you switch between Sim390's local windows on the host and wc3270 on a workstation, it helps when the keys match. A **keymap** is a small text file that adds or overrides key assignments. Save this in Notepad as `Documents\wc3270\musicsp.wc3270km`:

```
! musicsp.wc3270km
! Makes wc3270 keys match Sim390's own 3270 windows.
! More specific entries (with Ctrl) come first.
Ctrl<Key>NEXT: PF(11)
Ctrl<Key>PRIOR: PF(23)
Ctrl<Key>END: EraseEOF()
Ctrl<Key>HOME: EraseInput()
Ctrl<Key>RETURN: Newline()
Ctrl<Key>z: Clear()
Ctrl<Key>k: SysReq()
<Key>SUBTRACT: PA(1)
<Key>ADD: PA(2)
<Key>DIVIDE: PA(3)
<Key>MULTIPLY: Newline()
<Key>ESCAPE: Reset()
<Key>PRIOR: PF(7)
<Key>NEXT: PF(8)
```

Each line is `modifiers<Key>keyname: Action()`. The key names are Windows key names: `PRIOR` and `NEXT` are Page Up and Page Down, and `SUBTRACT`, `ADD`, `DIVIDE` and `MULTIPLY` are the keypad keys. Lines starting with `!` are comments.

To use it: run the Session Wizard, **edit** `MUSIC-SP-UM1`, choose item **23, Keymaps**, type `musicsp`, then save the session.

What changes once it's on:

- **Esc** becomes Reset. The `wc3270>` prompt is still on **Ctrl+]**.
- **Page Up / Page Down** become PF7 / PF8, so wc3270's scroll-back is lost (use the scroll bar or the mouse wheel instead).
- **The keypad `-`, `+`, `/` and `*`** become PA1, PA2, PA3 and New Line, so they no longer type those characters. The main keyboard's `-`, `+`, `/` and `*` keys still do.

> **Another option: `rctrl`.** wc3270 comes with a keymap called `rctrl` that copies a real 3270 more closely: the **Right Ctrl** key becomes Enter and the big **Enter** key becomes New Line. Some old hands love it. To use both, type `musicsp,rctrl` at the Keymaps item.

> ⚠️ This keymap was written from wc3270's documented key names and actions but hasn't been tried on this system yet. If a key doesn't do what the file says, check it with `Show(Keymap)`, and note the result in the change log.

---

## 9. Day-to-day use

**Signing on.** Double-click **MUSIC-SP-UM1**. Type your userid, press Tab, type your password, press Enter.

**The status line.** The bottom line of the wc3270 window is the 3270's "operator information area". The thing to watch is an **`X`** at the left. `X SYSTEM` (or a clock) means the host is busy; wait. Any other `X`, such as `X -f` (that key isn't valid here) or a protected-field warning, means you made a typing error; press **Ctrl+R** (Reset) and carry on.

**Typing into a field that's "full".** In insert mode, a 3270 won't push text off the end of a field. If the field ends in blanks rather than empty space, insert fails with an overflow `X`. Press **Shift+End** (Erase EOF) at the end of your text to clear the trailing blanks, then insert.

**One sign-on per userid.** MUSIC/SP lets each userid sign on only once. **Sign off (`off`) before closing wc3270** or shutting a laptop. Otherwise the old session holds the userid, and one of the four remote slots, until it times out.

**Don't resize the window.** Dragging the edges or maximizing distorts the 43 x 80 screen. Change the size with the **Font** item in the Session Wizard instead. If the screen gets scrambled, Alt+L redraws it.

**Settings made on the fly don't stick.** Anything you change from the menu bar, a key or the `wc3270>` prompt lasts until wc3270 closes. Anything permanent goes through the Session Wizard.

**Copy and paste.** Drag with the mouse (or hold Shift and use the arrows) to mark text, Ctrl+C to copy. Ctrl+V pastes at the cursor into input fields; text that would land in protected areas is skipped.

**File transfer.** wc3270 can do IND$FILE file transfers (File → File Transfer), but only if the host has an IND$FILE program. ⚠️ MUSIC/SP UM1 hasn't been checked for one. For now, move files with MUSIC/SP's FTP server (port 621), as described in [Host_PC_Setup.md, section 13](Host_PC_Setup.md#13-connecting-from-the-workstations).

---

## 10. Troubleshooting

**First, test the network on its own.** On the workstation, open PowerShell and run:

```powershell
Test-NetConnection 192.168.1.181 -Port 623
```

`TcpTestSucceeded : True` means gates 1 and 2 are open (the firewall lets you in and Sim390 is listening), so any remaining trouble is the filter or wc3270 itself. `False` means the problem is on the host: Sim390 not running, wrong port, or the firewall.

| Symptom | Likely cause | Fix |
|---|---|---|
| wc3270 sits "connecting", then times out | Gate 1: firewall rule missing, or the network is set to Public | Check the 623 rule and the network profile on the host ([Host_PC_Setup.md, 4.2 and 6.2](Host_PC_Setup.md#6-windows-firewall)). |
| "Connection refused" straight away | Gate 2: Sim390 isn't running, or the session uses the wrong port | Start Sim390; check `remote3270port 623` and the wizard's **TCP Port** item. |
| Connects, then drops at once | Gate 3: no `remote3270filter allow` line matches this PC | Add an `allow` line for the PC's address or `192.168.1`, **above** `deny all`; restart Sim390 (section 2). |
| Works from the host (`127.0.0.1`) but not from other PCs | Gate 3, the default localhost-only filter | Same fix as above. |
| Connects, but no sign-on screen, or a fifth PC is refused | All four remote slots (`0F4`-`0F7`) are in use | Sign off old sessions, or add more `iodevice remote3270` lines. |
| "Userid in use" | That userid is still signed on somewhere else | Sign it off there, or wait for the old session to time out. |
| Screen too big or too small | Font size | Session Wizard → edit → **Font**. |
| Screen scrambled after resizing | The window was resized | Put it back to its original size, or Alt+L to redraw. |
| Keyboard locked, `X` on the status line | Typing error, or the host is still busy | Ctrl+R (Reset). If it says `X SYSTEM`, wait. |
| Esc opened a `wc3270>` prompt | That's wc3270's Esc | Press Enter on an empty line to go back. Reset is Ctrl+R. |
| Page Down doesn't scroll MUSIC/SP output | wc3270 uses Page Up/Down for its own scroll-back | Use **F8** (PF8) and **F7**, or the keymap in section 8. |
| Text still blue after section 5 | Session not saved, or the window wasn't restarted | Re-check item 30 in the wizard; close and reopen the session. |
| wc3270 opens inside Windows Terminal | Started without its shortcut | Use the desktop shortcut; run the wizard's `reshort` command. |
| Ctrl+C / Ctrl+V act oddly | Old shortcut from an earlier wc3270 | Run `reshort` in the Session Wizard. |
| Strange behaviour right after connecting | ⚠️ Rarely, a TN3270 server mishandles the newer TN3270E protocol | Put `N:` in front of the host name in the wizard (`N:192.168.1.181`) to turn TN3270E off. Not needed so far on this system. |

---

## 11. Quick reference card

**Connection:** `192.168.1.181`, port `623`, model `4` (3279-4, 43 x 80), session `MUSIC-SP-UM1`.

**Host-side fix when a PC can't connect:** in `sim390.cfg`, `remote3270filter allow <PC address or 192.168.1>` **above** `remote3270filter deny all`; Windows Firewall allows TCP 623 from the local subnet; restart Sim390.

**Turquoise instead of blue** (wizard → edit → item 30):

```
wc3270.hostColorForProtected: 5
wc3270.consoleColorForHostColorBlue: 11
```

**Keys (wc3270 defaults):**

| 3270 | PC |
|---|---|
| Enter | Enter |
| PF1-PF12 | F1-F12 |
| PF13-PF24 | Shift+F1-F12 |
| PA1 (MUSIC/SP interrupt) / PA2 / PA3 | Alt+1 / Alt+2 / Alt+3 |
| Clear | Alt+C |
| Reset | Ctrl+R or Alt+R |
| Erase EOF | Shift+End |
| New Line | Ctrl+J |
| Insert mode | Insert |
| Field forward / back | Tab / Shift+Tab |
| Every 3270 key, on screen | Alt+K (keypad) |
| Menu bar | Alt+N |
| `wc3270>` prompt | Ctrl+] or Esc |
| Scroll back | Page Up / Page Down |
| Copy / Cut / Paste | Ctrl+C / Ctrl+X / Ctrl+V |

**Files:** session `Documents\wc3270\MUSIC-SP-UM1.wc3270`; keymaps `Documents\wc3270\*.wc3270km`.

---

### Sources

- x3270 project home and documentation: [x3270.bgp.nu](https://x3270.bgp.nu/), [wc3270 manual page](https://x3270.bgp.nu/wc3270-man.html)
- x3270 wiki (current documentation and downloads): [x3270.miraheze.org](https://x3270.miraheze.org/wiki/Main_Page), [colorScheme and colour resources](https://x3270.miraheze.org/wiki/ColorScheme_resource)
- wc3270 source code (Session Wizard menus, default keymaps, colour handling): [github.com/pmattes/x3270](https://github.com/pmattes/x3270)
- Older wc3270 manual page with the full key table: [wc3270 3.6 manual](https://www.mrynet.com/FTP/os/ibm-vm370/VM370CE.V1.R1.1/WC3270/html/wc3270-man.html)
- Sim390 1.7 help file (`sim390_help.htm`), and this project's change log and *wc3270 Field Guide* (Dec 2026)

---

*MUSIC/SP is the work of McGill University. Sim390 and the MUSIC/SP demonstration release were made available by the late Dave Edwards. wc3270 is part of the x3270 suite by Paul Mattes. MUSIC/SP 6.2 UM1 is an independent, personal, non-commercial project, not affiliated with or endorsed by McGill University.*

