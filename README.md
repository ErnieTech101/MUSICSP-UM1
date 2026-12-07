<img width="872" height="459" alt="image" src="https://github.com/user-attachments/assets/6123aee1-e6d0-436a-8398-50462d397301" />

[README.md](https://github.com/user-attachments/files/35916773/README.md)
# MUSIC/SP 6.2 User-Mod UM1

> [!NOTE]  
> This project utilizes Claude.ai. Every effort is made to produce independent
> thought, effort, research and coding but A.I. assistance is used when needed to
> work through many of the complex aspects of successfully exploring, customizing
> expanding and enjoying MUSIC/SP.

**User Modified Multi-User System for Interactive Computing / System Product**

This project's goal is to create a small, working, single-user mainframe operaing system
environment that talks to today's Internet, while keeping the look, feel and programming
model of a 1990s IBM mainframe time-sharing system. 

After extensive exploration of the freely-available mainframe OSs that could be used as
a personal, non-commercial way to learn about mainframes, I determined the easiest and
most approachable route to achieving this goal was to restore and extend McGill University's
terminated MUSIC/SP mainframe operating system, running under the Sim390 ESA/390 emulator on an
ordinary Windows PC and accessed through wc3270 terminal sessions.

MUSIC/SP is not public domain; it is an unsupported IBM mainframe operating system 
originally developed at McGill University and later adopted as an IBM product. While no active 
copyright holder maintains it, McGill University allowed a subset 'demo' version of it to be
available for educational for personal, non‑commercial use. This project builds upon that 
fully-functional 'demo'.

There is no stated prohibition against modification of MUSIC/SP panels and menus for customization 
and learning purposes nor is there a restriction on development of new features and programs 
using available language compilers and interpreters. No actual change to the MUSIC/SP system 
code has been performed as part of this project.

What exactly is the UM1 version of MUSIC/SP?
--------------------------------------------
User Mod 1 is a fork of the original MUSIC/SP Demo from Dave Edwards with the initail UM1 mods, 
customizations and new functionality installed. As additional modifications, programs and
improvements are developed, they'll be released with detailed instructions for application to
UM1 rather than releasing an entire new musicxd.vol file.

Why do this?
------------

Enjoyment. MUSIC/SP is one of the few complete mainframe operating systems from its era 
that an individual can legally obtain and run today. Working with it shows how a real 
production system was put together: how the nucleus is generated, how terminal I/O and carriage
control work, and how TCP/IP was grafted onto an operating system designed before the Internet.

Experimentation. The interesting question is not only how the system worked, but what it can 
still be made to do. Getting a REXX program on an emulated S/390 to fetch a Gopher menu from a 
server on the other side of the world, or to send mail through a modern encrypted mail
service, is a direct test of how well the original design has aged.

Historical perspective. MUSIC/SP served over 250 universities, colleges and school districts 
at its peak in the late 1980s. Many students had their first contact with interactive computing 
on it. Almost nothing about it survives online, and the people who built it are fewer every year. 
Running, using and writing about the system is a small contribution to keeping that history alive.

Education. The project is documented so that others, particularly people who know Unix, Windows 
or MVS but have never touched MUSIC/SP, can follow the reasoning and the method. The change log, 
procedures and lessons learned are part of the output, not an afterthought.

In practical terms:

> **Not an official McGill University release.** MUSIC/SP is the work of McGill University.
> This is an independent project, not affiliated with, endorsed by or supported by McGill.
> This repository contains **no** MUSIC/SP internal source code. The disk images are those
> that are distributed by Dave Edward's Sim390 project. The author's own documentation and 
> programs written are written independent of McGill or Sim390.

---

## Contents

- [About the project](#about-the-project)
- [Current status](#current-status)
- [What's in this repository](#whats-in-this-repository)
- [What's been changed](#whats-been-changed)
- [Reproducing the work](#reproducing-the-work)
- [Rights and licensing](#rights-and-licensing)
- [Acknowledgements](#acknowledgements)
- [Contact](#contact)

---

## About Sim390 and MUSIC/SP

MUSIC/SP was McGill University's interactive time-sharing system for IBM mainframes,
developed and maintained for roughly three decades and used by more than 250
institutions at its peak. A demonstration release (6.2 Demo B), together with the Sim390
emulator that runs it, was made freely available for personal use by the late Dave
Edwards of McGill's MUSIC/SP team.

This project starts from that release and has four aims:

- **Research:** learn how a real production mainframe OS was built and generated.
- **Experimentation:** connect a 1990s system to today's Internet services.
- **Historical perspective:** keep a little-documented system running and written about.
- **Education:** document the method so people who know Unix or Windows can follow it.

The system keeps the name MUSIC/SP but is clearly marked as a modified build: "UM1"
(User Modified, build 1) appears in every version string, and the sign-on screen carries
a "User Modified" tagline and a not-an-official-release notice. All McGill copyright
notices are left intact. UM1 is ErnieTech's ongoing modifications.

---

## Current status

*Last updated: 2026-12-05*

| Area | Status | Why |
|---|---|---|
| Base system (6.2 Demo B + UPD1, UPD2) | ✅ Running | Essential |
| Rebuilt nucleus with UM1 sign-on screen | ✅ Done | Note UM1 status |
| Gopher client (REXX) | ✅ Working | Utilized Sim390 TCPIP stack |
| Internet mail: send and receive (REXX + PC relay) | ✅ Working | External to McGill Univ |
| Dedicated home server, LAN 3270 access | ✅ Done | Create sandboxed LAN environment |
| Rename of remaining text strings to MUSIC/SP UM1 | 🔄 In progress | Note UM1 status |
| Mail renamed to `EMAIL` | ✅ Done | Avoid conflict with MAIL |
| Remove McGill "Challenge" line from sign-on | 📋 Planned | Not in McGill Univ Environment |
| UPD3 / UPD4 | ⏸ On hold (needs FORTG package) | FORTG package not located |

---

## What's in this repository

You'll find the original Sim390_17 & MUSIC/SP distribution as provided by Dave Edwards back in the mid-2000's. This distro
has none of the UM1 modifications applied and can be used as it was released. Look in the Releases section.

MUSICSP-UM1.zip is the initial release of UserMod 1, which this Github repo is geared towards. Subsequent mods will be
in the Releases section are to applied to UM1, not the origininal MUSIC/SP.

Lots of tutorials, detailed instructions for use & administration of UM1. Much of which applies to the original version.

Technical information on how MUSIC/SP works, the internal mapping of the musicxd.vol file, the TCP/IP features of Sim390,
3270 emulation and Windows hosting of Sim390.

A complete source of MUSIC/SP knowledge and quite a bit of IBM S-series 'Heavy Iron' mainframe information as well

---

## Status of UM1 project as of 12/5/2026

- **Updates:** UPD1 and UPD2 are applied; archive checksums verified.
- **Identity:** version and host strings marked 6.2 UM1; new sign-on logo assembled
  into a rebuilt nucleus, keeping McGill's block letters.
- **Cleanup:** McGill DNS, domain and university-only menu items being removed - ongoing.
- **New:** Gopher client and Internet mail, written in REXX. Required [Proton Mail Bridge](https://github.com/ProtonMail/proton-bridge/releases)

**Deliberately not changed:** the MUSIC/SP name and logo, all McGill copyright notices,
internal build settings the system depends on, and the core system itself.

---

## Reproducing the work

Nothing here will run on its own. To follow along you need:

1. The MUSIC/SP 6.2 Demo B release and Sim390 emulator, from existing archives
   (see the H390-MUSIC group on groups.io).
2. Updates UPD1 and UPD2.
3. The procedures in [`docs/`](docs/) for installing commands and rebuilding the nucleus.

---

## Rights and licensing

MUSIC/SP is **not** open-source software. The demo release was shared free of charge
for personal, non-commercial use. This project respects those terms:

- Nothing is sold, and the modified system is not redistributed.
- Only the author's own work is published here.
- If McGill University or any other rights-holder has a concern, please get in touch
  and material will be removed promptly.

The author's own documents and programs in this repository may be freely copied and
shared for non-commercial purposes. *(Replace this line with a formal license, e.g.
CC BY-NC 4.0 for docs and MIT for code, if you decide on one.)*

---

## Acknowledgements

To McGill University and the MUSIC/SP team who built and supported the system; to the
late Dave Edwards, whose Sim390 emulator and demo release keep MUSIC/SP alive; to Moshix
for everything he does for the mainframe emulation community, Dr. Rene Ferland; and to 
the [H390-MUSIC groups.io](https://groups.io/g/H390-MUSIC/topics) community.

---

## Contact Me

At ernietech@proton.me

