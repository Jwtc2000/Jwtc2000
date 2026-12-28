<img src="assets/header.svg" width="100%" alt="Jordan W.T. Campbell, IT critical systems and AI automation, CompTIA A+ certified">

**I turn everyday problems into working software by directing AI coding agents.**\
Seattle, WA · [linkedin.com/in/jwtc2k](https://linkedin.com/in/jwtc2k) · [CompTIA A+ on Credly](https://www.credly.com/badges/0a5f2c6a-318c-4e13-9175-d55652e7a493/public_url)

I support critical routing systems at FedEx by day. In my own projects I define the problem, direct Claude to
write the code, test the result and decide what ships.

## <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Jwtc2000/Jwtc2000/main/assets/icons/code-dark.svg"><img src="https://raw.githubusercontent.com/Jwtc2000/Jwtc2000/main/assets/icons/code-light.svg" width="22" align="absmiddle" alt=""></picture> Projects

### [Fareleaf](https://fareleaf.com): trip receipts in, a finished expense report out

Photograph a receipt and Fareleaf reads the merchant, date and amount, files it under the right day of the trip,
and exports one PDF with every receipt attached. It works offline, needs no account, and keeps receipts on the device.

- **Checks:** automated tests run on every pull request. A separate Jenkins pipeline scans for secrets, vulnerable
  dependencies and insecure code.
- **How it was built:** written with Claude, credited in the commits.
  I caught that it wasn't reading receipts
  well enough, and tested it again and again on made-up receipts and my own real ones as the reading improved.
- **Results (December 2026, version 1.46.5):** read the total correctly on 275 of 300 deliberately degraded test receipts,
  generated after the reading rules were set, and on 12 of 14 of my own real ones.

[<kbd>Open Fareleaf ↗</kbd>](https://fareleaf.com) [<kbd>View the code ↗</kbd>](https://github.com/Jwtc2000/Receipts-Express)

<a href="https://fareleaf.com"><img src="assets/fareleaf-banner.png" width="100%" alt="Fareleaf: a scanned coffee receipt with its details filled in, a Chicago trip report sorted by day, and the finished expense report PDF"></a>

### [Stringer](https://github.com/Jwtc2000/stringer): live incident feed and map for Seattle news stringers

Combines Seattle Fire 911 calls and National Weather Service alerts in one feed and map. An optional scanner
pipeline is designed to turn police dispatch radio into text with a Whisper speech model, pick out the call type and
address, and serve the calls to the app.

- **Built for wrong answers:** every machine transcript is marked unverified, is never shown as top priority, and is
  deleted after 24 hours by default.
- **How it was built:** I directed Claude, which wrote the code.
- **Status:** the scanner has never run on a real radio. Its automated tests use made-up transcripts.

[<kbd>Open Stringer ↗</kbd>](https://jwtc2000.github.io/stringer/) [<kbd>View the code ↗</kbd>](https://github.com/Jwtc2000/stringer)

### [qemu-vnc-pointer-audio](https://github.com/Jwtc2000/qemu-vnc-pointer-audio): two fixes for old systems in virtual machines

Fixes a drifting pointer and missing sound when Windows 95 runs in QEMU over VNC. It started with a 1997 CD-ROM
game I wanted to play on my phone. Claude wrote the code. I defined the problem, tested on the real system and
decided when a fix was not good enough. [How it was built](https://github.com/Jwtc2000/qemu-vnc-pointer-audio#how-this-was-built)
includes the fixes that were wrong.

### [Strait Up: Port Angeles](https://github.com/Jwtc2000/PA-Vacation): my hometown as a browser game

A walkable, multiplayer Port Angeles built from open map data and lidar. It is an unofficial spin-off of
[UW Simulator](https://github.com/TheAgencyMGE/uw-simulator) by Ryan Panda and contributors, whose engine,
multiplayer server and map pipeline it builds on. I added the Port Angeles region by
directing Claude.

## <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Jwtc2000/Jwtc2000/main/assets/icons/briefcase-dark.svg"><img src="https://raw.githubusercontent.com/Jwtc2000/Jwtc2000/main/assets/icons/briefcase-light.svg" width="22" align="absmiddle" alt=""></picture> Experience

**FedEx** · Special Assignment Critical Systems Support Specialist · *Jan 2025–present*\
First point of contact for employees and contracted Service Providers across the Northwest Region on routing
systems (web, Java and AS400). Supported six Network 2.0 launches on site in five states. Trained two waves of new
specialists and wrote the Train The Trainer guides.

**Mike Libera & Associates Real Estate** · Technology Support Specialist, part-time contractor · *Oct 2016–Dec 2024*\
Sole technical support for the office. Moved its QuickBooks accounting off a Windows XP machine in use for over a
decade and into a virtual machine.

**Peninsula Area Public Access** · Media Specialist & Training Facilitator, part-time contractor · *Mar 2018–Aug 2020, volunteer from 2016*\
Took over the station's IT operations when the IT Manager left, and kept its playout server and Proxmox VE
hypervisor running to closure. Trained 15+ community members and volunteers.

## <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Jwtc2000/Jwtc2000/main/assets/icons/wrench-dark.svg"><img src="https://raw.githubusercontent.com/Jwtc2000/Jwtc2000/main/assets/icons/wrench-light.svg" width="22" align="absmiddle" alt=""></picture> Tools

**AI and code:** Claude, Claude Code, Python, TypeScript and React (AI-assisted), GitHub Actions, Jenkins\
**Systems:** Proxmox VE, Docker, Ubuntu Server, Windows 11, macOS, ServiceNow, Microsoft 365\
**Live production:** TriCaster, cameras, audio mixers, encoders

## <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Jwtc2000/Jwtc2000/main/assets/icons/cap-dark.svg"><img src="https://raw.githubusercontent.com/Jwtc2000/Jwtc2000/main/assets/icons/cap-light.svg" width="22" align="absmiddle" alt=""></picture> Certifications & education

- **CompTIA A+**, July 2026 · [verify on Credly](https://www.credly.com/badges/0a5f2c6a-318c-4e13-9175-d55652e7a493/public_url)
- **B.S. Cybersecurity & Information Assurance**, WGU (in progress)
- Two Northwest Emmy® Student Production Award nominations (NATAS Northwest)

<img src="assets/colorbars.svg" width="100%" alt="">
