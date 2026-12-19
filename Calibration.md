# Calibration

Without a calibration the SWR you read is not the antenna's. Calibrate once
with the cable or adapter you will measure through, and save it: it is loaded
at every power-on.

You need an OPEN, a SHORT and a LOAD (50 Ω) standard. THRU is optional and not
needed for antennas.

**Which port**: the antenna port is **PORT 1 (CH0, S11)**. On the Plus4 it is
on the left, on the S-A-A-2 V2_2 on the **right**. The wizard draws it.

## The wizard
Main menu → **Calibrate**, or tap the calibration status (NO CAL / CAL OK /
CAL RANGE) at the top right of Antenna Check.

1. **RANGE** chooses what to calibrate. Each press moves to the next:

   | Range | Region 1 | What it is for |
   |---|---|---|
   | Current sweep | the band on screen | one band, the most accurate |
   | HF + 6 m | 1.7-53 MHz | every HF band and 6 m |
   | VHF/UHF | 49-1330 MHz | 6 m to 23 cm |
   | OTHER | 26.7-471 MHz | CB, Airband, MURS, marine, PMR, GMRS/FRS |
   | LoRa/ADS-B | 432.1-1110 MHz | LoRa 433/868/915, ADS-B 978/1090 |
   | All bands | 1.7-1330 MHz | every preset with one calibration |
   | Full range | 0.05-4400 MHz (V2_2: 3000) | the whole instrument |

   The ranges come from the band presets of your [[IARU region|Settings]],
   so they differ a little in regions 2 and 3; the wizard shows the exact
   edges. Each one also covers the margin Antenna Check sweeps on both sides
   of a band. Opened from Antenna Check, the wizard proposes the range of the
   band in use.

   **Wide or narrow?** The calibration has 101 points across the range; the
   first page shows how many MHz there are between two of them. With a wide
   range Antenna Check reuses one calibration on many bands, but it fills
   the gaps between points by interpolation: with "Full range" there are
   44 MHz between points, and 160 m and 80 m fall between the first two. For
   HF use **HF + 6 m**; for the best reading on one band, the current sweep.

   (These ranges are in v0.4.0-beta1 and later. Up to v0.3.2 the choices
   were current sweep, HF + 6 m from 1.8 MHz and all ham bands to 450 MHz.)
2. **START**, then connect each standard to PORT 1 as the page shows and press
   **MEASURE** (or push the jog): OPEN, SHORT, LOAD. THRU can be skipped.
3. **SAVE 0** (the yellow key, or a jog push) saves to slot 0, loaded at
   power-on; **SAVE 1** and **SAVE 2** keep other calibrations. **EXIT** keeps
   it in use until power-off without saving.

![Wizard intro](images/calwiz-intro.png) ![OPEN step](images/calwiz-open.png)

![Done](images/calwiz-done.png)

## The status label
- **CAL OK**: the band is inside the saved calibration.
- **CAL RANGE**: the band is outside it (for example 23 cm, LoRa or ADS-B with
  an HF calibration). The reading is not corrected: calibrate a range that
  contains it (VHF/UHF, LoRa/ADS-B, All bands) or the current sweep.
- **NO CAL**: nothing applied.

In [[Multi-band Scan]] a band outside the calibration shows **no cal** on its row.

## Check it
Right after calibrating, put the LOAD back on PORT 1: Antenna Check should read
about **1.0x**. With nothing connected, or a short, the SWR is very high: that
is right.
