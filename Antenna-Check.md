# Antenna Check

Main menu → **Antenna Check**. Pick a band, read the SWR.

![Antenna Check](images/antenna-check.png)

## What it shows
- **SWR AT TARGET**, large, at the target frequency, with a rating:
  five squares and a word with its SWR range.

  | Squares | Word | SWR |
  |---|---|---|
  | 5 | EXCELLENT | up to 1.2 |
  | 4 | GOOD | up to 1.5 |
  | 3 | FAIR | up to 2 |
  | 2 | POOR | up to 3 |
  | 1 | BAD | over 3 |

- **BEST SWR** in the sweep and its frequency. When the lowest SWR is at the
  edge of the sweep it reads `1.92 ← edge` (or `→ edge`): the real dip is
  further down (or up), outside the sweep.
- **Z AT TARGET**: R + jX in ohms.
- **2:1 WIDTH**: how wide the SWR stays under 2 around the dip. `>` means it
  runs past the sweep.
- **BAND EDGES**: SWR at the bottom and top of the band.
- **TARGET**: the frequency the hint aims at. **Tap the boxed value** to type it.
- The **hint**: **LENGTHEN** or **SHORTEN** and by about how much (percent,
  and how far the dip is from the target), **ON TARGET**, **FLAT, NO DIP**
  (dummy load, tuner, broadband antenna) or **NO CLEAR DIP** (best SWR over 3).
  The percentage assumes the resonance scales with length: trim a little at a
  time.
- The **chart**: SWR of the band plus half its width on each side. The band is
  shaded, the band edges and the target are yellow lines, the dip a white line,
  the 2:1 level a green dashed line.

## Controls
- **← BAND / BAND →**: previous / next band (the list depends on the
  [[Settings]] region).
- **Jog**: moves the target. **Tap on the chart**: puts the target there.
- **CENTER**: target back to the middle of the band.
- **MENU**, a jog push or a long push: back to the main menu.
- Tap the **calibration status** at the top right: opens the [[Calibration]] wizard.
