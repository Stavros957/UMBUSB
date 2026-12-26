# UMBUSB.EXE

**Author:** Stavros957 (2026)

`UMBUSB.EXE` is a lightweight, dual-mode 16-bit MS-DOS character device driver (`UMBUSB$ `) built exclusively for **bootable MS-DOS USB sticks**.

## The Problem It Solves

On modern motherboards, BIOS USB CSM code often creates conflicts with EMM memory managers when loading drivers or programs into Upper Memory Blocks (UMBs) via `DEVICEHIGH` and `LH`. When extended LBA disk transfers (`INT 13h` `AH=42h` / `AH=43h`) target Upper Memory (`segment >= A000h`), those transfers can fail or degrade, leaving MS-DOS unable to access drive `C:\`.

## Overview

- **Conventional-memory bounce buffering.** Intercepts extended LBA hard-disk reads and writes (`DL >= 80h`) pointing into Upper Memory and bounces them through a conventional-memory buffer (`segment < A000h`), normalizing `ES:DI` so transfers never wrap past a 64 KB segment boundary.
- **Direct probe on first UMB call.** Attempts the original BIOS `INT 13h` transfer directly first; if it succeeds, it continues with zero copying, and if it fails, it permanently switches to bounce mode.
- **Automatic UMB allocation fallback.** Intercepts `INT 21h` `AH=48h` when a UMB-only allocation strategy (`40h`..`42h`) fails with error `08h`, temporarily retries with the matching conventional-memory strategy (`00h`..`02h`), and restores the caller's original strategy.
- **Small resident footprint.** Keeps less than 2 KB resident in memory (discarding initialization code after startup) and requires MS-DOS major version 6 or higher.

## Target Environment

- **Operating systems.** MS-DOS 6.22, MS-DOS 7.10, and MS-DOS 8.00.
- **Compatible memory managers.** `EMM386.EXE`, `JEMM386.EXE`, `QEMM386.SYS`.

For more information, please refer to the included `.txt` file.
