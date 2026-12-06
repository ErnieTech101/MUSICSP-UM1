# Host PC Setup

How to set up a Windows 10 or 11 PC as a dedicated **Sim390 host** for **MUSIC/SP 6.2 UM1**: what hardware you need, how to install and tune Windows, how to keep the machine safe on a home network, and how to run it "headless" with TightVNC.

This is the setup the project itself runs on. It isn't the only way to do it, but every step here has been tried on a real machine.

<p align="center">
  <img src="images/host-pc-lan.png" alt="Line drawing of a home LAN: the Sim390 host PC and two workstations connected to a home router, with the router's Internet side marked 'no port forwarding'" width="820">
</p>
<p align="center"
  <img src="https://github.com/user-attachments/assets/5a87b923-43ac-454b-a628-9679c80baaab" alt="Line drawing of a home LAN: the Sim390 host PC and two workstations connected to a home router, with the router's Internet side marked 'no port forwarding'" width="820"/>
/p>
---

## Contents

1. [The big picture](#1-the-big-picture)
2. [Hardware](#2-hardware)
3. [Installing Windows](#3-installing-windows)
4. [Network and a fixed address](#4-network-and-a-fixed-address)
5. [Installing Sim390 and MUSIC/SP](#5-installing-sim390-and-musicsp)
6. [Windows Firewall](#6-windows-firewall)
7. [Remote management with TightVNC](#7-remote-management-with-tightvnc)
8. [Power and performance](#8-power-and-performance)
9. [Starting everything unattended](#9-starting-everything-unattended)
10. [Security checklist](#10-security-checklist)
11. [Windows Update, backups and routine maintenance](#11-windows-update-backups-and-routine-maintenance)
12. [Optional extra services](#12-optional-extra-services)
13. [Connecting from the workstations](#13-connecting-from-the-workstations)
14. [Troubleshooting](#14-troubleshooting)
15. [Setup checklist](#15-setup-checklist)

---

## 1. The big picture

Think of the host PC as the machine room. It runs Sim390, which *is* the mainframe, and it sits in a corner with no keyboard in use. Everyone else reaches it over the home network:

| Role | What it runs | Example address |
|---|---|---|
| Home router | DHCP, Wi-Fi, the Internet connection | `192.168.1.1` |
| **Sim390 host** | Sim390 + MUSIC/SP, TightVNC Server | `192.168.1.181` (fixed by DHCP reservation) |
| Workstation 1 | wc3270, FTP client, web browser, TightVNC Viewer | `192.168.1.169` |
| Workstation 2 | same | `192.168.1.151` |

The addresses are the ones used in this project. Yours will differ; substitute them throughout.

Three ideas run through the whole guide:

- **LAN only.** The host lives on the *inside* of the router. Nothing is port-forwarded from the Internet. TN3270, FTP, HTTP and VNC are all unencrypted protocols from another era, and the router is what keeps them private.
- **Unattended.** After a reboot or power cut the host comes back by itself: Windows logs on, Sim390 starts and IPLs MUSIC/SP, and terminals can reconnect without anyone touching the machine.
- **Quiet.** Windows is trimmed so that Sim390 gets the CPU and nothing else surprises you.

---

## 2. Hardware

Sim390 is a software emulator of an ESA/390 processor. It's a CPU-bound program that mostly runs on **one core**, so a fast single core matters more than many cores. A graphics card does nothing for it.

| Item | Minimum | Comfortable | Notes |
|---|---|---|---|
| CPU | Any 64-bit dual-core from the last ten years | A recent quad-core with good single-core speed | Windows 11 also needs a CPU on Microsoft's supported list. |
| Memory | 4 GB | 8 GB | MUSIC/SP itself uses only 16 MB of emulated storage. The rest is for Windows. |
| Disk | Any SSD, 128 GB | 256 GB SSD | `musicxd.vol` is well under 1 GB; leave room for dated backups. |
| Graphics | Built-in | Built-in | No GPU needed. |
| Network | Wi-Fi | **Wired Ethernet** | Wired is steadier. Wi-Fi works fine on a good signal. |
| Power | Mains | Laptop battery, or a small UPS | A laptop's battery is a built-in UPS. |

**A spare laptop makes a good host.** It's small, quiet, and rides out short power cuts on its battery. Two things to set up for laptop use, covered later: the lid must do nothing when closed (section 8), and the battery should be held at about 80% charge (section 8).

**Windows 10 or 11?** Both run Sim390 well. Windows 11 is the better choice for a new build. Windows 10 reached end of support in October 2025; home users enrolled in Microsoft's Extended Security Updates program [now get security fixes until October 12, 2027](https://tomshardware.com/software/windows/microsoft-extends-free-windows-10-security-updates-for-a-second-year), and an unenrolled Windows 10 PC gets none. Don't run an unpatched machine as a server, even on a LAN.

---

## 3. Installing Windows

A **fresh install** is worth the hour it takes. A used PC carries years of startup programs and vendor extras that compete with Sim390.

1. **Make install media** with Microsoft's Media Creation Tool on another PC.
2. **Choose Pro if you have a licence.** Home works, but a few server-friendly settings (notably the Windows Update restart policy in section 11) are only reliable on Pro.
3. **Use a local account** if you can. A server is simpler with a plain local login. Recent Windows 11 builds push hard for a Microsoft account; the workaround keeps changing. On builds from late 2025, pressing **Shift+F10** at the network screen and typing `start ms-cxh:localonly` has worked. If it doesn't on yours, sign in with a Microsoft account and add a local administrator account afterwards.
4. **Give the account a real password.** Autologon (section 9) will type it for you at boot, but VNC and the network still need it to be strong.
5. **Say no to everything on the privacy screens** (location, diagnostics, tailored experiences, advertising ID). It saves turning off the services later.
6. **Install the maker's drivers**, especially chipset and network, from the PC maker's support site.
7. **Run Windows Update until it says you're up to date.** Reboot as many times as it asks.

Only then copy in Sim390 and MUSIC/SP.

---

## 4. Network and a fixed address

### 4.1 Give the host a fixed address

Your workstations' wc3270 profiles point at the host's IP address, so that address must never change. The cleanest way is a **DHCP reservation** on the router: the host still uses DHCP, but the router always hands it the same address.

1. On the host, open a Command Prompt and run:
   ```
   ipconfig /all
   ```
   Note the adapter's **Physical Address** (the MAC address) and its **IPv4 Address**.
2. **If the host uses Wi-Fi**, turn off random MAC addresses first, or the router will see a different address now and then: **Settings → Network & internet → Wi-Fi → (your network) → Random hardware addresses: Off**. Run `ipconfig /all` again afterwards, as the MAC will have changed.
3. Sign in to the router's admin page (often `192.168.1.1`; the password is usually on a sticker on the router). Find the DHCP or address-reservation page and add a reservation for that MAC address.
   - On a **Verizon Fios G3100**, this is under **Advanced → Network Settings → IP Address Distribution**. Clicking the device in the **Devices** list may also offer a static-IP option.
   - On other routers, look for *DHCP Reservation*, *Static Lease*, *Address Reservation* or *LAN Setup*.
4. Reboot the host and check `ipconfig` shows the reserved address.

> Reserve addresses for the workstations too if you plan to name them individually in filters (section 5.3 and 7.3).

Avoid setting a static IP in Windows itself. If the router ever changes subnet or DNS, a hand-set address silently breaks, while a reservation just follows along.

### 4.2 Mark the network as Private

Windows applies stricter firewall rules on a **Public** network. The firewall rules in this guide are scoped to the **Private** profile, so the home network must be Private:

**Settings → Network & internet → Ethernet (or Wi-Fi) → Network profile type: Private network**

or, from an elevated PowerShell:

```powershell
Get-NetConnectionProfile | Set-NetConnectionProfile -NetworkCategory Private
```

### 4.3 The router: no port forwarding

Leave the router's **Port Forwarding** list empty for the host. While you're in the router's settings:

- **Turn off UPnP** (Universal Plug and Play) if the router offers the setting and nothing in your home depends on it. UPnP lets programs on the LAN open ports on the router by themselves.
- **Don't put the host in the DMZ.** A DMZ host has every port exposed to the Internet.

If you later want to reach MUSIC/SP from outside the house, use a VPN (WireGuard, Tailscale, or an SSH tunnel to a server you control), not port forwarding.

---

## 5. Installing Sim390 and MUSIC/SP

### 5.1 The folder

Put everything in one folder with **no blanks in the path**. Sim390 rejects file names with blanks. This project uses:

```
C:\MUSIC_SP\
    Sim390_17.exe       the emulator
    sim390.cfg          its configuration
    musicxd.vol         the MUSIC/SP system disk (OS, users, Save Library)
    printout.txt        the virtual line printer (must exist before Sim390 starts)
    sim390_help.htm     Sim390's own help file
    backups\            dated copies of musicxd.vol
```

If `printout.txt` doesn't exist yet, create it from a Command Prompt:

```
type nul > C:\MUSIC_SP\printout.txt
```

**Keep this folder out of any cloud-synced location** (OneDrive Desktop or Documents backup, Dropbox, and so on). A sync program that uploads or locks `musicxd.vol` while Sim390 is writing to it can corrupt the cloud copy or upset the emulator. `C:\MUSIC_SP` at the root of the drive is outside them all by default.

### 5.2 First start

Run `Sim390_17.exe` once by hand, from `C:\MUSIC_SP`, and check MUSIC/SP IPLs and you can sign on at a local 3270 window (**File → Add local 3270 session**, Model 4).

The first time Sim390 opens a network port, **Windows Firewall asks whether to allow it**. See section 6.3 for what to choose.

### 5.3 Open the TN3270 server to the LAN

Out of the box, Sim390's TN3270 server only accepts connections from the host itself. Edit `sim390.cfg` (Notepad is fine) so the filter allows the LAN:

```
remote3270port 623
remote3270filter allow 127.0.0.1     // this PC (localhost)
remote3270filter allow 192.168.1     // any PC on the home LAN
remote3270filter deny all            // everyone else
```

or, tighter, name each workstation:

```
remote3270filter allow 127.0.0.1
remote3270filter allow 192.168.1.169   // workstation 1
remote3270filter allow 192.168.1.151   // workstation 2
remote3270filter deny all
```

**Always end with `deny all`.** Sim390 *allows* a connection that matches no line. Restart Sim390 after any change to the file.

Every line of `sim390.cfg` is explained in [Sim390.cfg_Explained.md](Sim390.cfg_Explained.md).

---

## 6. Windows Firewall

### 6.1 The ports

| Port | Service | Who should reach it |
|---|---|---|
| **623** | Sim390 TN3270 server (3270 terminals) | The LAN |
| **621** | MUSIC/SP FTP server (FTPD) | The LAN, or the host only |
| **801** | MUSIC/SP web server (HTTPD) | The LAN, or the host only |
| **5900** | TightVNC Server | The LAN |

The MUSIC/SP ports are set inside MUSIC/SP (`$TCP:INETD.PORTS`), not in `sim390.cfg`. The values above are this system's; check your own if you've changed them.

Whether FTP and HTTP should be open to the LAN is your call. Opening them is handy (FTP files straight from a workstation, browse MUSIC/SP's web pages). Keeping them host-only is a little safer, and you can still use them from the host itself at `127.0.0.1` over VNC.

### 6.2 Rules scoped to the local subnet

Run these from an **elevated** PowerShell (right-click → Run as administrator). `LocalSubnet` means "any address on the same network as this PC", so the rules never admit anything from the Internet even if a port were somehow forwarded.

```powershell
# 3270 terminals and VNC from the LAN
New-NetFirewallRule -DisplayName "Sim390 TN3270 (LAN)" -Direction Inbound -Protocol TCP `
    -LocalPort 623 -RemoteAddress LocalSubnet -Profile Private -Action Allow
New-NetFirewallRule -DisplayName "TightVNC (LAN)" -Direction Inbound -Protocol TCP `
    -LocalPort 5900 -RemoteAddress LocalSubnet -Profile Private -Action Allow

# EITHER open MUSIC/SP FTP and HTTP to the LAN ...
New-NetFirewallRule -DisplayName "MUSIC/SP FTPD-HTTPD (LAN)" -Direction Inbound -Protocol TCP `
    -LocalPort 621,801 -RemoteAddress LocalSubnet -Profile Private -Action Allow

# ... OR keep them host-only (loopback 127.0.0.1 is never filtered)
# New-NetFirewallRule -DisplayName "MUSIC/SP FTPD-HTTPD block" -Direction Inbound -Protocol TCP `
#     -LocalPort 621,801 -Action Block
```

To see or change them later: **Windows Security → Firewall & network protection → Advanced settings → Inbound Rules**.

> **Block beats allow.** In Windows Firewall, a Block rule wins over any Allow rule for the same traffic. If FTP from a workstation suddenly won't connect, look for a forgotten block rule on 621.

### 6.3 The first-run firewall prompt

When Sim390 first listens on a port, Windows pops up *"Windows Defender Firewall has blocked some features of this app"*.

- **Cancel** is the tidy choice: your port rules above already let in what's needed, and nothing else.
- **Allow** creates program rules for `Sim390_17.exe` that open *every* port it listens on, for the Private profile. That's workable on a home LAN, but it overrides your careful port list (except where a Block rule applies).

Windows sometimes creates those program rules anyway. Check **Inbound Rules** for entries named after Sim390 and delete or disable them if you want only your port rules to apply.

---

## 7. Remote management with TightVNC

Once the host is in its corner, you manage Windows itself from a workstation with **TightVNC**. (You use MUSIC/SP itself through wc3270, not VNC.)

### 7.1 Install

1. Download TightVNC from the official site, tightvnc.com.
2. On the **host**, choose **Custom** setup and install **TightVNC Server** only.
3. Tick **Register TightVNC Server as a system service** so it runs before anyone logs on and survives a log-off.
4. On each **workstation**, install **TightVNC Viewer** only.

### 7.2 Passwords

TightVNC asks for two passwords during setup. Set both:

- **Password for remote access**: what the viewer types to connect. VNC passwords are limited to **8 characters**, so pick 8 good ones.
- **Administrative password**: protects the server's settings from being changed by anyone sitting at, or remoted into, the host.

VNC's password check is old and weak, and the screen contents travel **unencrypted**. That's acceptable on a home LAN behind a router with no port forwarding. It is not acceptable on the Internet.

### 7.3 Access control

In TightVNC Server's **Configuration → Access Control** tab, add rules so only your workstations get in:

| IP range | Action |
|---|---|
| `192.168.1.169` | Allow |
| `192.168.1.151` | Allow |
| `0.0.0.0 - 255.255.255.255` | Deny |

Also on the **Server** tab, turn off **Serve Java Viewer to Web clients** (it would open port 5800 for a browser-based viewer you don't need).

### 7.4 Headless tips

- **Keep a monitor connected, or fit a dummy plug.** With no display attached, Windows may give VNC a tiny low-resolution desktop, or none. A second monitor (with a laptop's lid closed) or a cheap HDMI "dummy plug" fixes that.
- **Screen blanking is fine.** The display may turn off after 30 minutes; VNC still works.
- **Don't sign out from the VNC session.** If you sign out, the Startup-folder programs (Sim390 among them) stop. Just close the viewer.

---

## 8. Power and performance

### 8.1 Power settings

A server must never sleep. From an elevated PowerShell (or set the same things in **Control Panel → Power Options**):

```powershell
powercfg /change standby-timeout-ac 0          # never sleep on mains power
powercfg /change hibernate-timeout-ac 0        # never hibernate
powercfg /change monitor-timeout-ac 30         # blank the screen after 30 minutes
powercfg /hibernate off                        # also turns off Fast Startup
powercfg /setacvalueindex SCHEME_CURRENT SUB_BUTTONS LIDACTION 0            # laptop lid: do nothing
powercfg /setacvalueindex SCHEME_CURRENT SUB_PROCESSOR PROCTHROTTLEMIN 100  # CPU never clocks down
powercfg /setacvalueindex SCHEME_CURRENT 2a737441-1930-4402-8d77-b2bebba308a3 48e6b7a6-50f5-4782-a5d4-53bb8f07e226 0  # USB selective suspend off
powercfg /setactive SCHEME_CURRENT
```

And stop Windows powering down the network card:

```powershell
Get-NetAdapter -Physical | ForEach-Object { Disable-NetAdapterPowerManagement -Name $_.Name }
```

**Laptops:** use the maker's utility to cap the battery at about 80%, since the laptop is plugged in around the clock. On ASUS it's **Battery Health Charging** in MyASUS; Lenovo, Dell, HP and Acer have their own equivalents. The cap greatly extends the battery's life, and an 80% battery still carries the host through a short power cut.

### 8.2 Give Sim390 a little priority

Start Sim390 at **Above normal** priority so Windows background work doesn't slow the emulated processor. The startup shortcut in section 9 does this. Avoid *High* or *Realtime*: they can starve Windows itself.

### 8.3 Keep the virus scanner off the disk image

Microsoft Defender scans files as they're written. `musicxd.vol` is written constantly, so exclude the folder:

```powershell
Add-MpPreference -ExclusionPath "C:\MUSIC_SP"
```

The exclusion covers only that folder; Defender keeps protecting everything else. Don't put downloads or installers in `C:\MUSIC_SP`.

### 8.4 Trim services you don't need

These services do nothing useful on a dedicated host. Disable them in **services.msc** (Startup type: Disabled), or with PowerShell. **Write down each one's previous startup type first** so you can undo it.

| Service name | What it is | Why it can go |
|---|---|---|
| `DiagTrack`, `dmwappushservice` | Telemetry | Background uploads to Microsoft |
| `WerSvc` | Windows Error Reporting | Crash uploads |
| `MapsBroker`, `lfsvc` | Maps, Geolocation | A server doesn't move |
| `RetailDemo` | Store demo mode | Never needed |
| `Fax`, `PhoneSvc` | Fax, Phone Link | Not used |
| `XblAuthManager`, `XblGameSave`, `XboxNetApiSvc`, `XboxGipSvc` | Xbox | Not a games machine |
| `SysMain` | Superfetch | Little benefit on an always-on box |
| `WSearch` | Search indexer | Constant disk work; Start-menu search still finds apps |
| `Spooler` | Print Spooler | Sim390 "prints" to `printout.txt`, not to Windows. Keep it if the host has a real printer. |
| `bthserv` | Bluetooth | Only if you use no Bluetooth mouse or keyboard |

Example, with a backup of the old settings:

```powershell
$trim = 'DiagTrack','dmwappushservice','WerSvc','MapsBroker','lfsvc','RetailDemo','Fax','PhoneSvc',
        'XblAuthManager','XblGameSave','XboxNetApiSvc','XboxGipSvc','SysMain','WSearch','Spooler'
New-Item -ItemType Directory C:\HostSetup -Force | Out-Null
Get-Service -Name $trim -ErrorAction SilentlyContinue | Select-Object Name,StartType |
    Export-Csv C:\HostSetup\services-backup.csv -NoTypeInformation
foreach ($s in $trim) {
    Stop-Service $s -Force -ErrorAction SilentlyContinue
    Set-Service  $s -StartupType Disabled -ErrorAction SilentlyContinue
}
```

To undo: `Import-Csv C:\HostSetup\services-backup.csv | ForEach-Object { Set-Service $_.Name -StartupType $_.StartType }`

**Leave these alone:** Windows Time (MUSIC/SP takes its clock from Windows), Windows Update, Microsoft Defender, Windows Firewall, DHCP Client, DNS Client, TightVNC Server, and any vendor service that runs the battery charge limit (on ASUS, *ASUS System Control Interface*).

Also turn off **Game Bar / Game DVR** (**Settings → Gaming**), which records in the background on some PCs.

### 8.5 Startup apps

In **Settings → Apps → Startup**, turn off anything you don't need: Teams, Copilot, Widgets, game launchers, vendor "armoury" or RGB tools, and Edge's *Startup boost* (in Edge's own settings). Keep anything the host's job depends on (section 12).

OneDrive can stay if it's useful to you, as long as it doesn't sync `C:\MUSIC_SP` (see 5.1).

---

## 9. Starting everything unattended

The goal: power on (or a Windows Update reboot), and MUSIC/SP is up and taking terminal connections a minute or two later, with nobody at the keyboard.

```
 Power on ─▶ Windows boots ─▶ Autologon signs in ─▶ Startup folder runs Sim390
          ─▶ Sim390 reads sim390.cfg ─▶ AUTOIPL 201 ─▶ MUSIC/SP up, port 623 listening
```

### 9.1 Automatic sign-on

Programs in the Startup folder only run once someone signs in. **Sysinternals Autologon** (free, from Microsoft) signs in your account at boot and stores the password encrypted in the registry:

1. Download Autologon from Microsoft's Sysinternals site.
2. Run it, enter the account's password, click **Enable**.

This is a trade-off: anyone who can physically power on the host reaches a signed-in desktop. In a home that's usually fine. Press **Win+L** to lock the screen after you finish working at the console. Sim390 keeps running behind the lock screen.

### 9.2 Start Sim390 at sign-on

1. Press **Win+R**, type `shell:startup`, press Enter.
2. Right-click in the folder → **New → Shortcut**. For the location, enter this, all on one line:
   ```
   C:\Windows\System32\cmd.exe /c start "" /abovenormal "C:\MUSIC_SP\Sim390_17.exe"
   ```
3. Name it **Sim390**.
4. Right-click the shortcut → **Properties**:
   - **Start in:** `C:\MUSIC_SP` (Sim390 looks for `sim390.cfg` in this folder).
   - **Run:** Minimized (hides the brief cmd window).
   - Optional: **Change Icon...** → browse to `C:\MUSIC_SP\Sim390_17.exe` to show Sim390's icon.

### 9.3 Auto-IPL

In `sim390.cfg`:

```
autoipl 201 blankcmd
```

`201` is the system disk, and `blankcmd` answers MUSIC/SP's first console prompt so start-up finishes without an operator. For a maintenance start *without* IPL, run `Sim390_17.exe NOAUTOIPL` by hand.

### 9.4 Test it

Restart the host and don't touch it. From a workstation, wait a couple of minutes, then connect wc3270 to the host on port 623. If the MUSIC/SP sign-on screen appears, the unattended chain works. Run this test again after any big change.

---

## 10. Security checklist

The host's security comes from layers. Each one assumes the one in front might fail.

| Layer | What to do |
|---|---|
| **Router** | No port forwarding to the host, no DMZ, UPnP off if you don't need it, a strong router admin password, current router firmware. |
| **Windows Firewall** | Network profile set to Private. Port rules scoped to `LocalSubnet`. Stray program rules for Sim390 removed or understood. |
| **Sim390** | `remote3270filter` lists only localhost and your LAN (or named workstations) and ends with `deny all`. |
| **MUSIC/SP** | **Change the `$000` sign-on password from the distribution default before any terminal connects over the network.** Change the `$000` **Batch password** too: it's what a submitted job's `/PASSWORD=` line is checked against, so a known default lets anyone run jobs as `$000`. Give every other userid its own password. |
| **TightVNC** | Both passwords set; Access Control limited to your workstations; Java viewer off. |
| **Windows** | Strong account password, automatic updates on, Defender on (with only the `C:\MUSIC_SP` exclusion), screen locked when you walk away. |
| **Secrets** | Keep passwords, VNC settings and any app keys (for example a mail bridge's password or TLS key) on the host. Never commit them to GitHub, even in a private repo. |

**What's unencrypted, and why that's OK here.** TN3270 (623), MUSIC/SP FTP (621) and HTTP (801), and VNC (5900) all send passwords and data in clear text, as they did in the 1990s. On a home LAN behind a router, the people who could listen in are already inside your house. The moment any of these is reachable from the Internet, that stops being true. So: **LAN only, no exceptions.** Use a VPN for remote use.

---

## 11. Windows Update, backups and routine maintenance

### 11.1 Keep Windows from rebooting under MUSIC/SP

A forced restart kills Sim390 without a clean MUSIC/SP shutdown. Tell Windows not to restart on its own while you're signed in (Autologon keeps you signed in, so this effectively means "wait for me"). From an elevated PowerShell:

```powershell
$au = "HKLM:\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU"
New-Item -Path $au -Force | Out-Null
Set-ItemProperty -Path $au -Name NoAutoRebootWithLoggedOnUsers -Type DWord -Value 1
```

This is honoured reliably on **Pro**; Home may still restart eventually. Either way, also set **Settings → Windows Update → Advanced options → Active hours** to cover the hours you use the system.

Updates still download and install; only the restart waits. Windows will nag more each week, so do the restart yourself during your monthly maintenance.

### 11.2 Monthly maintenance (and backup)

Pick a regular time, such as the weekend after Patch Tuesday (the second Tuesday of each month):

1. Sign off any terminals (`off`).
2. At the Sim390 console, shut down MUSIC/SP with `stop`, and wait for it to finish.
3. Exit Sim390.
4. **Back up the disk image** with a dated name, and record its checksum:
   ```
   copy C:\MUSIC_SP\musicxd.vol C:\MUSIC_SP\backups\musicxd_2026-12-06.vol
   certutil -hashfile C:\MUSIC_SP\backups\musicxd_2026-12-06.vol MD5
   ```
   Copy the backup somewhere off the host too: a USB drive, another PC, or a cloud folder (copying a *stopped* backup into OneDrive is fine).
5. Let Windows Update install and restart.
6. Check MUSIC/SP comes back by itself (section 9.4).

Only copy `musicxd.vol` while Sim390 is stopped. A copy taken while it's running may be inconsistent.

Also, now and then:

- **Trim `printout.txt`** (with Sim390 stopped). With `append`, it grows forever.
- **Daylight saving time.** If your MUSIC/SP configuration has a manual daylight-saving flag (this system's is `DAYLIGHT_SAVING_NOW` in `$TCP:TCPIP.CONFIG`), change it in March and November.

---

## 12. Optional extra services

The host can run other programs that MUSIC/SP talks to. Anything MUSIC/SP reaches at `127.0.0.1` must run **on the host itself**, because Sim390 passes MUSIC/SP's sockets through to the host's own network stack: `127.0.0.1` inside MUSIC/SP *is* the host PC.

This project's host also runs:

- **Proton Mail Bridge**, a local IMAP/SMTP gateway to a Proton Mail account, listening on loopback only. It's set to *Open on startup*, so it relies on Autologon like Sim390.
- **A small mail relay** (Python) between MUSIC/SP's **NETMAIL** tools and the Bridge, also loopback-only, started hidden from the Startup folder.

Neither is needed to run MUSIC/SP. If you add services like these, keep them on loopback, leave them out of the firewall's inbound rules, and keep their passwords and keys on the host.

---

## 13. Connecting from the workstations

**3270 terminals.** Any TN3270 client works. This project uses **wc3270** (Windows member of the x3270 family):

```
host:   192.168.1.181      (your host's reserved address)
port:   623
model:  3279-4             (43 x 80, colour)
```

Sim390 has four remote terminal slots (`0F4`–`0F7` in `sim390.cfg`), so up to four sessions at once. Each MUSIC/SP userid can be signed on only once at a time.

**FTP** (if port 621 is open to the LAN): `ftp`, then `open 192.168.1.181 621`. From the host itself, `open 127.0.0.1 621` always works.

**Web** (if port 801 is open to the LAN): `http://192.168.1.181:801/`

**Windows desktop:** TightVNC Viewer to `192.168.1.181` (port 5900 is the default).

---

## 14. Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| wc3270 times out | Firewall rule missing, or network set to Public | Check the 623 rule and the network profile (4.2, 6.2). |
| wc3270 connects then drops at once | `remote3270filter` doesn't allow that workstation | Add its address or subnet above `deny all`; restart Sim390. |
| All four remote sessions busy | Old sessions not signed off | Sign them off, or add more `remote3270` lines. |
| Host's address changed | No DHCP reservation, or Wi-Fi random MAC on | Section 4.1. |
| Sim390 didn't start after a reboot | Autologon off, or shortcut's *Start in* wrong | Sections 9.1 and 9.2. |
| Sim390 started but won't IPL | `musicxd.vol` missing, renamed, or a path with blanks | Check the `diskf512` line in `sim390.cfg`. |
| Printer marked invalid at start-up | `printout.txt` doesn't exist | `type nul > C:\MUSIC_SP\printout.txt` |
| FTP from a workstation refused, but works on the host | A Block rule on 621 | Block beats allow (6.2). |
| VNC shows a tiny or black screen | No monitor attached | Connect one or fit an HDMI dummy plug (7.4). |
| MUSIC/SP feels slow | Power plan throttling, Defender scanning the `.vol`, or a busy background task | Sections 8.1–8.4; check Task Manager. |
| PowerShell says "running scripts is disabled" | Default execution policy | Run a script once with `powershell -ExecutionPolicy Bypass -File .\script.ps1` from an elevated prompt. |

---

## 15. Setup checklist

- [ ] Fresh Windows 10/11 install, drivers, all updates
- [ ] Local account with a strong password
- [ ] DHCP reservation on the router; Wi-Fi random MAC off
- [ ] Network profile set to Private
- [ ] Router: no port forwarding, no DMZ, UPnP off if unused
- [ ] `C:\MUSIC_SP` in place, outside any synced folder; `printout.txt` exists
- [ ] `sim390.cfg`: `remote3270filter` for the LAN, ending `deny all`; `autoipl 201 blankcmd`
- [ ] Firewall rules: 623 and 5900 from LocalSubnet; 621/801 your choice
- [ ] TightVNC Server as a service; both passwords; Access Control; Java viewer off
- [ ] Power: no sleep/hibernate, lid does nothing, CPU min 100%, NIC power saving off
- [ ] Laptop: battery capped at ~80%
- [ ] Defender exclusion for `C:\MUSIC_SP`
- [ ] Unneeded services and startup apps off (old settings saved)
- [ ] Autologon on; Sim390 Startup shortcut at Above normal
- [ ] No auto-restart for Windows Update; active hours set
- [ ] `$000` sign-on **and** Batch passwords changed from the defaults
- [ ] Unattended reboot test passed
- [ ] First dated backup of `musicxd.vol` with MD5

---

*MUSIC/SP is the work of McGill University. Sim390 and the MUSIC/SP demonstration release were made available by the late Dave Edwards. MUSIC/SP 6.2 UM1 is an independent, personal, non-commercial project, not affiliated with or endorsed by McGill University.*
