# NanoVNA Antenna Check firmware

Alternative firmware for two NanoVNA V2 instruments, made for checking ham radio
antennas in the field: SWR at your frequency, where the dip is, whether to
lengthen or shorten, the 2:1 bandwidth, cable length and loss.

| Instrument | Screen | Firmware files |
|---|---|---|
| NanoVNA V2 Plus4 (NanoRFE / HCXQS) | 4", 480 x 320 | `...-en.bin`, `...-it.bin` |
| S-A-A-2 / NanoVNA V2_2 | 2.8", 320 x 240 | `...-v2_2-en.bin`, `...-v2_2-it.bin` |

English and Italian interface, one file per language.

> **Unofficial firmware, use it at your own risk.** The bootloader is never
> overwritten: you can always go back to the official firmware the same way you
> installed this one. Keep the official firmware file of your instrument.

## Start here
1. [[Installing]]: flash it from the browser, no software to install.
2. [[Calibration]]: once, before measuring.
3. [[Antenna Check]]: pick a band, read the SWR.

## The tools
- [[Antenna Check]]: SWR at the target, dip, lengthen / shorten hint, SWR chart of the band.
- [[Multi-band Scan]]: the best SWR of every band of a group, in one pass.
- [[Tune Mode]]: one frequency, live, for adjusting a tuner or trimming a whip.
- [[Charts]]: SWR, Smith and R + jX over the band, with a marker.
- [[Cable Check and Coax Test]]: length, far end, loss per band, Z0 and velocity factor.
- [[Settings]]: IARU region, band presets, touch calibration, firmware update.
- [[Troubleshooting]]

![Main menu](images/main-menu.png)

Source code, releases and issues: [the repository](https://github.com/francescocozzi/NanoVNA-V2Plus4-AntennaCheck).
