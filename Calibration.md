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

1. **RANGE** chooses what to calibrate:
   - the current sweep: one band, the most accurate;
   - **HF + 6 m** (1.8-54 MHz);
   - **all ham bands** (1.8-450 MHz).
   With a wide range, Antenna Check reuses the one calibration on every band
   inside it.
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
  an HF calibration). The reading is not corrected: calibrate that band with
  "current sweep".
- **NO CAL**: nothing applied.

In [[Multi-band Scan]] a band outside the calibration shows **no cal** on its row.

## Check it
Right after calibrating, put the LOAD back on PORT 1: Antenna Check should read
about **1.0x**. With nothing connected, or a short, the SWR is very high: that
is right.
