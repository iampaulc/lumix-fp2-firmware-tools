# Panasonic Lumix DMC-FP2 - Reverse Engineering & Modding Blueprint

- **Firmware**: `FP2__V11.bin` (v1.10, 7652864 bytes)
- **MD5**: `8a030b3aebf68dd90e4ce7b92ef531da` (verified)
- **SHA-256**: `d31aa32b06b4e09f74f588866b94526b9a1311def68456e4f0ed513da733c6f8`
- **SDRAM VMA**: `0x57b80000`
- **Ghidra 12.2 C**: **8,274 functions** (99.98% clean, 341,549 lines, 8.24 MB)

## Partitions (13)

| # | Name | File Offset | Size | Flash Address |
| :--- | :--- | :--- | :--- | :--- |
| `00` | `boot` | `0x600` | `0x4000` (16 KB) | `0x00000000` |
| `01` | `program` | `0x4600` | `0x2f0000` (3008 KB) | `0x00010000` |
| `02` | `storage` | `0x2f4600` | `0x0` (0 KB) | `0x00600000` |
| `03` | `eep_ow_a` | `0x2f4600` | `0x2000` (8 KB) | `0x00600000` |
| `04` | `eep_ow_b` | `0x2f6600` | `0x2000` (8 KB) | `0x00604000` |
| `05` | `eep_adj` | `0x2f8600` | `0x3000` (12 KB) | `0x00608000` |
| `06` | `eep_fix` | `0x2fb600` | `0x5000` (20 KB) | `0x0060b000` |
| `07` | `history` | `0x300600` | `0x10000` (64 KB) | `0x00610000` |
| `08` | `opedata` | `0x310600` | `0x28000` (160 KB) | `0x00620000` |
| `09` | `osdover` | `0x338600` | `0x240000` (2304 KB) | `0x00648000` |
| `10` | `osddata` | `0x578600` | `0x168000` (1440 KB) | `0x00888000` |
| `11` | `ninsho_fc2` | `0x6e0600` | `0x1c000` (112 KB) | `0x01120000` |
| `12` | `frame_pack` | `0x6fc600` | `0x50000` (320 KB) | `0x0113c000` |

## X-Ray Scan

```text
=== LUMIX FIRMWARE X-RAY: FP2 v1.10 ===
Partitions: 13
Program VMA (detected): 0x57b80000
Free Code Cave (0xFF) : 0x2b7988..0x2effff (225.6 KB)
  DMC-          -> 0xff10:"DMC-FP2", 0x232e88:"DMC-GF1"
  .upd          -> 0x2664e3:"A:\\FP2e.upd", 0x2664ee:"A:\\FP2.upd"
  .AHX          -> 0x2664f7:"\\FP2.AHX", 0x266501:"\\FP2E.AHX"
  FIRMWARE.BIN  -> 0x2432cd:"B:\\FIRMWARE.BIN", 0x2432dd:"A:\\FIRMWARE.BIN"
  ROMDATA.BIN   -> 0x2432af:"WB:\\ROMDATA.BIN", 0x2432be:"A:\\ROMDATA.BIN"
  SETUP.ADJ     -> 0x219c03:"WB:\\SETUP.ADJ", 0x219c11:"A:\\SETUP.ADJ"
  .RW2          -> 0x2457f2:".RW2", 0x266604:".RW2"
  .RAW          -> 0x2457f8:".RAW", 0x2665fe:".RAW"
OSD Magic / Battery   : 0x12345678 / lockout @ 0xeeb20
```
