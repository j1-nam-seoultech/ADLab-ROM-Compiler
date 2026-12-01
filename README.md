# ADLab ROM Compiler

Mask-ROM macro compiler for the ETRI 0.5 um 2P3M 5 V CMOS process (AD Lab, SeoulTech).
It generates hard blocks for core-level integration (no pad ring) in twelve fixed sizes:
8, 16, 32, 64 rows x 8, 16, 32 columns (one row = one word).

## Download

From **[Releases](https://github.com/j1-nam-seoultech/ADLab-ROM-Compiler/releases)**. Nothing else to install.

- **Windows 10/11 (64-bit):** download `ADLab_ROM_Compiler_<version>_windows_exe.zip`, unzip, and run
  `ADLab_ROM_Compiler.exe`.
- **Linux (x86-64, glibc 2.17 or newer):** download `ADLab_ROM_Compiler_<version>_linux_exe.tar.gz`, then
  `tar xzf ADLab_ROM_Compiler_<version>_linux_exe.tar.gz && cd ADLab_ROM_Compiler && ./ADLab_ROM_Compiler`.
- **User manual:** `ADLab_ROM_Compiler_User_Manual_<version>.pdf` (English) and
  `ADLab_ROM_Compiler_User_Manual_<version>_ko.pdf` (한국어): installation, a worked example
  (7-segment decoder ROM), GUI, contents format, command line, outputs, integration, verification,
  troubleshooting.

Windows 사용자는 `..._windows_exe.zip`을 풀고 `ADLab_ROM_Compiler.exe`를, Linux 사용자는 `..._linux_exe.tar.gz`를
풀고 `./ADLab_ROM_Compiler`를 실행하세요. 한국어 사용설명서는 `..._User_Manual_<version>_ko.pdf`입니다.

## Screenshots

The GUI after compiling ROM_16x16: pick a size, edit the contents, press Compile, and look
through the results in the tabs.

**Layout:** chip_top snapshot of the final GDS with every pin labelled.

![Layout tab](docs/screenshots/gui_layout.png)

| Section block diagram | Contents editor |
|---|---|
| ![Section block diagram](docs/screenshots/gui_sections.png) | ![Contents editor](docs/screenshots/gui_contents.png) |
| **Slides** (paged in the window) | **Results** (sign-off, timing, block package) |
| ![Slides](docs/screenshots/gui_slides.png) | ![Results](docs/screenshots/gui_results.png) |

**All twelve sizes** (same scale per column count) and **area / timing over the sizes:**

![All sizes](docs/screenshots/all_sizes_chip_top.png)

![Scaling](docs/screenshots/scaling.png)

## What it produces

For every compile: timing libraries (`.lib`, ss/tt/ff), `.lef`, a Verilog model with
`specify` timing, the final `.gds`, `.cdl`/`.spi` netlists, structured RTL and testbench,
DRC/LVS reports, a chip_top snapshot with pin positions, a section block diagram and slides.
The GUI also has a table editor for the ROM contents (hex / binary).

## Verification

[verification/README.md](verification/README.md): every size compiled with its own random
hex map and checked by GDS readback, ETRI LVS, RTL simulation and Xyce transistor-level
reads of every address at ss/tt/ff - 0 wrong bits out of 20,160.

## License and source

The executable is distributed under GPL-3.0 ([LICENSE](LICENSE)). It contains the
application's Python source files, and third-party components listed in
[THIRD_PARTY.md](THIRD_PARTY.md). Source code of the application is available on request
from AD Lab, SeoulTech (https://ad-lab-seoultech.jexone-nam.chatgpt.site).
