# Installing

The easiest way is the **[web flasher](https://francescocozzi.github.io/NanoVNA-V2Plus4-AntennaCheck/)**:
Chrome or Edge on a computer (Windows, macOS, Linux), a USB cable, nothing to install.
Phones, Firefox and Safari cannot talk to a serial port, so they cannot flash.

## Before you start
- Download the **official firmware** of your instrument from its maker and keep it:
  it is how you go back.
- Charge the battery, or keep the instrument on USB power.

## With the web flasher
1. Choose your instrument: **V2 Plus4** (4") or **S-A-A-2 / V2_2** (2.8").
2. Leave the firmware on the one marked **recommended** (the latest release, in
   the language of the page), or pick another one, or a `.bin` file you have.
   The page refuses a file built for the other instrument.
3. Put the instrument in the **bootloader**: the screen turns white.
   - From the official firmware, or any firmware: switch it off, hold the jog
     **to the left** and switch it on.
   - From this firmware: **Settings → Firmware update**, pressed twice.
4. **CONNECT**, choose the port in the browser's list, then **FLASH**.
   The instrument restarts by itself when done.

## From the command line
Binaries are on the [Releases](https://github.com/francescocozzi/NanoVNA-V2Plus4-AntennaCheck/releases) page.

    pip install pyserial progress
    python3 bootload_firmware.py -s /dev/cu.usbmodemXXXX -f firmware.bin

(`bootload_firmware.py` is in the repository; on Windows the port is `COMx`.)

## After the first flash
- **V2_2 coming from the official firmware**: its saved settings do not carry
  over. Do **Settings → Touch calibration** first if taps land in the wrong
  place, then a new [[Calibration]].
- **Plus4**: calibrations and touch calibration stay as they were.
- Updating from an older version of this firmware keeps your band, region and
  other settings.

## Going back
Same steps with the official firmware file (web flasher: "A .bin file on this
computer").
