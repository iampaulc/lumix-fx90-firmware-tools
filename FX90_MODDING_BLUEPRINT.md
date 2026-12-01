# Panasonic Lumix DMC-FX90 - Reverse Engineering & Modding Blueprint

- **Firmware**: `FX90_V20.bin` (v2.00, 45727232 bytes)
- **MD5**: `f9460762776b875a53b6eef9c6655775` (verified)
- **SHA-256**: `66165060314fac8c31c3f8aac2bea50695a49530282ecc0aa8c1889b008289c2`
- **SDRAM VMA**: `0x7b400000`
- **Ghidra 12.2 C**: **18,555 functions** (99.75% clean, 778,485 lines, 18.76 MB)

## Partitions (21)

| # | Name | File Offset | Size | Flash Address |
| :--- | :--- | :--- | :--- | :--- |
| `00` | `boot` | `0x600` | `0x7800` (30 KB) | `0x00000000` |
| `01` | `program` | `0x7e00` | `0x8b0000` (8896 KB) | `0x00080000` |
| `02` | `storage` | `0x8b7e00` | `0x0` (0 KB) | `0x00c80000` |
| `03` | `eep_ow_a` | `0x8b7e00` | `0x2000` (8 KB) | `0x00c80000` |
| `04` | `eep_ow_b` | `0x8b9e00` | `0x2000` (8 KB) | `0x00ca0000` |
| `05` | `eep_adj` | `0x8bbe00` | `0x3000` (12 KB) | `0x00cc0000` |
| `06` | `eep_fix` | `0x8bee00` | `0x5000` (20 KB) | `0x00cc3000` |
| `07` | `history` | `0x8c3e00` | `0x20000` (128 KB) | `0x00ce0000` |
| `08` | `opedata` | `0x8e3e00` | `0x28000` (160 KB) | `0x00d00000` |
| `09` | `osdover` | `0x90be00` | `0x480000` (4608 KB) | `0x00d40000` |
| `10` | `osddata` | `0xd8be00` | `0x268000` (2464 KB) | `0x011c0000` |
| `11` | `packfile` | `0xff3e00` | `0x580000` (5632 KB) | `0x01480000` |
| `12` | `ninsho_fc1` | `0x1573e00` | `0x4000` (16 KB) | `0x01ba0000` |
| `13` | `ninsho_fc2` | `0x1577e00` | `0x1c000` (112 KB) | `0x01bc0000` |
| `14` | `web_uploade` | `0x1593e00` | `0x800000` (8192 KB) | `0x01c00000` |
| `15` | `frame_pack` | `0x1d93e00` | `0x200000` (2048 KB) | `0x03000000` |
| `16` | `avchd_info` | `0x1f93e00` | `0x4000` (16 KB) | `0x03200000` |
| `17` | `wifi_prog` | `0x1f97e00` | `0x1fc000` (2032 KB) | `0x03220000` |
| `18` | `eep_net_a` | `0x2193e00` | `0x4000` (16 KB) | `0x03420000` |
| `19` | `eep_net_b` | `0x2197e00` | `0x4000` (16 KB) | `0x03440000` |
| `20` | `wifi_data` | `0x219be00` | `0xa00000` (10240 KB) | `0x03480000` |

## X-Ray Scan

```text
=== LUMIX FIRMWARE X-RAY: FX90 v2.00 ===
Partitions: 21
Program VMA (detected): 0x7b400000
Free Code Cave (0xFF) : 0x883424..0x8affff (179.0 KB)
  DMC-          -> 0xff10:"DMC-FX90", 0x647ee3:"DMC-FX90", 0x649830:"DMC-FX90****"
  .upd          -> 0x64b3b5:"A:\\FX90e.upd", 0x64b3c1:"A:\\FX90.upd"
  .AHX          -> 0x64b3cb:"\\FX90.AHX", 0x64b3d6:"\\FX90E.AHX"
  FIRMWARE.BIN  -> 0x601299:"B:\\FIRMWARE.BIN", 0x6012a9:"A:\\FIRMWARE.BIN"
  ROMDATA.BIN   -> 0x60127b:"$j{B:\\ROMDATA.BIN", 0x60128a:"A:\\ROMDATA.BIN"
  SETUP.ADJ     -> 0x5e2337:"E_{B:\\SETUP.ADJ", 0x5e2345:"A:\\SETUP.ADJ"
  .RW2          -> 0x608262:".RW2", 0x64b4d8:".RW2"
  .RAW          -> 0x608274:".RAW", 0x64b4d2:".RAW"
  AVCHD         -> 0x528405:"Lumix.AVCHD.DSC.", 0x528610:"K{AVCHD_ROOT", 0x528cf5:"{\\PRIVATE\\AVCHD"
OSD Magic / Battery   : 0x204c4446 / lockout @ not found
```
