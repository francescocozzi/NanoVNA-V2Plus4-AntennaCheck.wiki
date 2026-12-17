# Multi-band Scan

Main menu → **Multi-band Scan**. Sweeps every band of a group on its own and
lists the best SWR of each, with where it is.

![OTHER group](images/scan-other.png) ![LoRa/ADS-B group](images/scan-lora.png)

## Groups
**GROUP** switches between:

| Group | Bands |
|---|---|
| HF | 160 m to 10 m |
| VHF/UHF | 6 m, 4 m (R1), 2 m, 1.25 m (R2), 70 cm, 33 cm (R2), 23 cm |
| OTHER | CB, Airband, MURS, marine VHF, PMR, GMRS/FRS |
| LoRa/ADS-B | LoRa 433, 868, 915 MHz; ADS-B 978, 1090 MHz |

The ham bands and their edges follow the IARU region chosen in [[Settings]];
OTHER and LoRa/ADS-B are the same in every region.

## Reading a row
`1.31 @ 866.430`: best SWR and its frequency (MHz). `← edge` or `→ edge`: the
minimum is on the edge of the sweep, the real dip is outside it. **no cal**:
the band is outside the saved [[Calibration]].

## Controls
- **SCAN**: scan the group again.
- **OPEN**, or a second tap on a row: open that band in [[Antenna Check]].
- **Jog**: move the selection; push: open.
