# Troubleshooting

**Every antenna and every load reads a high SWR.**
In this order:
1. **Battery**: a flat battery gives wrong readings. Charge it or run on USB power.
2. **Port**: the antenna goes on **PORT 1 (CH0)**: left on the Plus4, **right**
   on the S-A-A-2 V2_2. On the other port everything looks like an open circuit.
3. **Calibration**: look at the top right of Antenna Check. With NO CAL or
   CAL RANGE, or after flashing a V2_2 from the official firmware, do a new
   [[Calibration]]. Then the LOAD should read about 1.0x.

**CAL RANGE, or "no cal" on a scan row.** The band is outside the saved
calibration: calibrate it with "current sweep", or a wider range.

**Taps land in the wrong place.** Settings → Touch calibration (the jog and its
push work without touch).

**The web flasher does not see the instrument.** Use Chrome or Edge on a
computer; check that the screen is white (bootloader); try another USB cable
(some only charge). On Linux your user may need access to serial ports.

**Going back to the official firmware.** See [[Installing]].

Something else? Open an [issue](https://github.com/francescocozzi/NanoVNA-V2Plus4-AntennaCheck/issues),
ideally with a screenshot: `python3 tools/nanovna_screenshot.py screen.png`
captures the screen over USB.
