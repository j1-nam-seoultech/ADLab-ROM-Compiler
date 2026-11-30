# Contents verification of all ROM sizes

Each size was compiled with its own random hex map (`contents/ROM_RxC_random.hex`, fixed seed) and checked four independent ways: the bit map decoded from the final GDS, the ETRI Calibre LVS, the RTL testbench over every address (Xcelium), and an Xyce transistor-level read of **every address** of the netlist Calibre extracted from the final GDS, at ss 4.5 V 85 C, tt 5 V 27 C and ff 5.5 V -40 C (20 MHz, 0.05 pF per Q). The extracted netlist carries no wire parasitics.

| Size | Words x bits | GDS readback | ETRI DRC | ETRI LVS | native LVS | RTL testbench | Xyce read ss / tt / ff (wrong bits / bits) | Bit map |
|---|---|---|---:|---|---|---|---|---|
| ROM_8x8 | 8 x 8 | match (0 wrong) | 0 | CORRECT | MATCH | PASS ROM_8x8: 16 reads, 0 errors | 0/64 / 0/64 / 0/64 | [png](ROM_8x8/ROM_8x8_bitmap.png) |
| ROM_16x8 | 16 x 8 | match (0 wrong) | 0 | CORRECT | MATCH | PASS ROM_16x8: 32 reads, 0 errors | 0/128 / 0/128 / 0/128 | [png](ROM_16x8/ROM_16x8_bitmap.png) |
| ROM_32x8 | 32 x 8 | match (0 wrong) | 0 | CORRECT | MATCH | PASS ROM_32x8: 64 reads, 0 errors | 0/256 / 0/256 / 0/256 | [png](ROM_32x8/ROM_32x8_bitmap.png) |
| ROM_64x8 | 64 x 8 | match (0 wrong) | 0 | CORRECT | MATCH | PASS ROM_64x8: 128 reads, 0 errors | 0/512 / 0/512 / 0/512 | [png](ROM_64x8/ROM_64x8_bitmap.png) |
| ROM_8x16 | 8 x 16 | match (0 wrong) | 0 | CORRECT | MATCH | PASS ROM_8x16: 16 reads, 0 errors | 0/128 / 0/128 / 0/128 | [png](ROM_8x16/ROM_8x16_bitmap.png) |
| ROM_16x16 | 16 x 16 | match (0 wrong) | 0 | CORRECT | MATCH | PASS ROM_16x16: 32 reads, 0 errors | 0/256 / 0/256 / 0/256 | [png](ROM_16x16/ROM_16x16_bitmap.png) |
| ROM_32x16 | 32 x 16 | match (0 wrong) | 0 | CORRECT | MATCH | PASS ROM_32x16: 64 reads, 0 errors | 0/512 / 0/512 / 0/512 | [png](ROM_32x16/ROM_32x16_bitmap.png) |
| ROM_64x16 | 64 x 16 | match (0 wrong) | 0 | CORRECT | MATCH | PASS ROM_64x16: 128 reads, 0 errors | 0/1024 / 0/1024 / 0/1024 | [png](ROM_64x16/ROM_64x16_bitmap.png) |
| ROM_8x32 | 8 x 32 | match (0 wrong) | 0 | CORRECT | MATCH | PASS ROM_8x32: 16 reads, 0 errors | 0/256 / 0/256 / 0/256 | [png](ROM_8x32/ROM_8x32_bitmap.png) |
| ROM_16x32 | 16 x 32 | match (0 wrong) | 0 | CORRECT | MATCH | PASS ROM_16x32: 32 reads, 0 errors | 0/512 / 0/512 / 0/512 | [png](ROM_16x32/ROM_16x32_bitmap.png) |
| ROM_32x32 | 32 x 32 | match (0 wrong) | 0 | CORRECT | MATCH | PASS ROM_32x32: 64 reads, 0 errors | 0/1024 / 0/1024 / 0/1024 | [png](ROM_32x32/ROM_32x32_bitmap.png) |
| ROM_64x32 | 64 x 32 | match (0 wrong) | 0 | CORRECT | MATCH | PASS ROM_64x32: 128 reads, 0 errors | 0/2048 / 0/2048 / 0/2048 | [png](ROM_64x32/ROM_64x32_bitmap.png) |

Total Xyce-read bits over all sizes and corners: 20160, wrong: 0.
Negative control: the 8x8 macro compiled from its random map, compared against a different
map (the built-in demo pattern), gives 21 wrong bits in the GDS readback and 21 / 64 in the
Xyce read - exactly the 21 bits in which the two maps differ, so the checks do detect
contents that differ.

Note: the Xyce reads of the four 16-column sizes were rerun (compile kept) after a fix in the
verification script (the extracted netlist wraps the top port list
onto a continuation line); their first logs show that parser error.

## Contents of this folder

- `contents/ROM_RxC_random.hex`: the hex map each size was compiled with.
- `ROM_RxC/verification.json`: all results of that size; `ROM_RxC_bitmap.png`: hex map vs Xyce reads (red = mismatch).
- `ROM_RxC/readout/read_{ss,tt,ff}_table.csv`: every address, expected and read word.
- `ROM_RxC/signoff/`: ETRI Calibre DRC, antenna and LVS reports of that compile; `README_compile.md`: the compile summary
  (its links point into the full output folder, which is not included).
- GDS and other large outputs are not included; the verification scripts are not published.

Compiled with ADLab ROM Compiler 0.1.5 on the ADLab server, 2026-11-30 / 12-01.
