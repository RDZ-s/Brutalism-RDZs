---
theme: Brutalist OS Theme
design: VANK & RDZs
instagram: https://www.instagram.com/__vank._
version: 0.2
---

# Brutalist OS Theme

## The Core Philosophy
This theme rejects the visual clutter of traditional retro interfaces. Built upon the principles of Industrial Brutalism, it enforces an asymmetrical grid, high-contrast color blocking, and a raw typographic hierarchy. 

It is engineered on a strict parametric architecture utilizing native XML Merging. No redundant code, no unnecessary assets.

## Hardware & Compatibility
* Target OS: ArkOS / EmuELEC (EmulationStation).
* Target Hardware: R36S and strictly 4:3 aspect ratio displays.
* Resolution: Hardcoded and optimized for 640x480. Do not use on 16:9 screens; the geometry will break.

## Installation & Maintenance
1. Download and copy the repository folder into the `/themes` directory of your SD card.
2. Select the theme from the EmulationStation main menu.

*Note on expansion:* This theme uses a Master-Slave architecture. If you add a new system to your device, you must manually create its subfolder and generate a 3-line `theme.xml` file pointing to the root master file. Reference any existing system folder to duplicate the structure.

## Quick Edit (Design System)
This theme is 100% parametric. If you need to alter the color palette or typography, DO NOT edit the individual system folders' XML files. 

Open the global `theme.xml` file located in the root directory and modify the hexadecimal codes within the `<variables>` block. The entire OS will mutate instantly.

## License & Usage (CC BY-NC 4.0)
Created by VANK & RDZs.

* Permitted: You are free to use, modify, and utilize this codebase as a chassis for your own projects.
* Condition (Attribution): You must give appropriate credit and link back to this original repository.
* Prohibited (Non-Commercial): The sale of this theme, any of its modifications, or its commercial inclusion in pre-configured hardware/consoles is strictly prohibited.

## Legal & Trademark Notice
The logos, brands, and hardware trademarks used within this theme are the intellectual property and copyright of their respective owners. They are utilized here strictly for non-commercial, cosmetic identification purposes under the fair use doctrine. This project is not affiliated with, nor endorsed by, any of these companies.