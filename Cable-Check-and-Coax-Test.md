# Cable Check and Coax Test

## Cable Check
Main menu → **Cable Check**. Connect the cable to PORT 1, far end **open** or
**shorted** (not terminated), and press **MEASURE**.

![Cable Check](images/cable-check.png)

- **Length**: from the delay and the velocity factor of the coax chosen with
  **COAX**. It is only as accurate as that VF.
- **Far end**: open or shorted.
- **Loss on** a band: one way, through the whole cable. The jog changes band.
- **TABLE**: the loss on every ham band of your region. On short cables the
  loss is too small to read, and the page says so.

![Loss table](images/cable-table.png)

## Coax Test
Main menu → **Coax Test**: finds the impedance Z0 and the velocity factor of an
unknown coax.

1. Far end **open**, **MEASURE**; then **shorted**, **MEASURE**.
2. Z0 = √(Z open × Z short) needs neither length nor VF; the cable should be at
   least about 30 cm.
3. Enter the cable's real length (jog, or tap the row) to get the VF.
   **USE VF** makes it Cable Check's *Custom* coax.
