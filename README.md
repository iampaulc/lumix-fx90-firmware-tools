# Panasonic Lumix DMC-FX90 - Full Firmware Reverse Engineering, Decompilation & Modding Toolkit

Complete reverse engineering and full **Ghidra MN103S C decompilation (18,555 functions / 778,485 lines of C)** for the **Panasonic Lumix DMC-FX90** (v2.00, MN103S / AM33, uITRON RTOS), powered by our universal **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`lumix_fw_tool.mjs`).

## Highlights

- **Firmware Format (UPD `encMode=1`)**:
  - Stream cipher: **MT19937** + plaintext bit-parity index skip.
  - MD5: `f9460762776b875a53b6eef9c6655775`.
  - SHA-256: `66165060314fac8c31c3f8aac2bea50695a49530282ecc0aa8c1889b008289c2`.
- **Full C Decompilation Included (`decompiled/fx90_program_all.c`)**:
  - `01_program.bin` mapped at exact SDRAM execution base **`0x7b400000`** (`mn10300:LE:32:default`).
  - **18,555 functions** decompiled (**99.75% clean**, **778,485 lines of C**, ~18.76 MB) + searchable index (`decompiled/functions_index.txt`).

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `lumix_fw_tool.mjs` | Universal zero-dependency CLI ([open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)) |
| `decompiled/fx90_program_all.c` | Full Ghidra 12.2 C decompilation of `01_program.bin` (`@0x7b400000`) |
| `decompiled/functions_index.txt` | Address, size, and name index of all discovered functions |
| `FX90_V20.bin` | Official v2.00 firmware image |
| `FX90_MODDING_BLUEPRINT.md` | Memory map, SDRAM base & modding targets |
| `HANDOFF.md` | Quick-start guide to resume modding on any PC |
| `ghidra_scripts/ExportAllC.java` | Headless Ghidra 12.x C export script |

---

## Quick Usage

```bash
node lumix_fw_tool.mjs wrap-elf decrypted_partitions/01_program.bin fx90_program.elf auto
```
