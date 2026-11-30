# ADLab ROM Compiler

Mask-ROM macro compiler for the ETRI 0.5 um 2P3M 5 V CMOS process (AD Lab, SeoulTech).
It generates hard blocks for core-level integration (no pad ring) in twelve fixed sizes:
8, 16, 32, 64 rows x 8, 16, 32 columns (one row = one word).

## Download

**Windows 10/11 (64-bit):** download `ADLab_ROM_Compiler_<version>_windows_exe.zip` from
**[Releases](https://github.com/j1-nam-seoultech/ADLab-ROM-Compiler/releases)**, unzip, and run
`ADLab_ROM_Compiler.exe`. Nothing else to install.

Windows 사용자는 Releases에서 `..._windows_exe.zip`을 받아 풀고 `ADLab_ROM_Compiler.exe`를 실행하세요.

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
