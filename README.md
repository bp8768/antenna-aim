# Antenna Aiming Tool

A single-file field tool for aiming a directional LTE antenna from a phone.

Open `index.html` — or the GitHub Pages URL — in Safari or Chrome, then
**Add to Home Screen**. It runs entirely offline: no build step, no
dependencies, no network calls, no analytics.

## Two sites

| Site | Path | Clear paths |
|---|---|---|
| Gateway mast | `/` | 5 of 23 |
| Site SBA | `/site-sba/` | 1 of 23 |

Each build carries its own terrain analysis and its own browser storage, so a
survey logged at one site cannot overwrite the other. Pick the right one before
you start logging.

**Site SBA sits about 25 m lower than the gateway mast, and it costs it almost
everything.** Only one of the 23 towers has a clear path from there — tower 13,
36 km out at 283° magnetic — and that tower is the least certain in the set: it
was never matched in the public structure registry and its height is assumed.
At that site the map narrows very little, so sweep the full circle and let the
measurements decide.

## What it does

- Log RSRP / SINR / RSRQ per bearing, per carrier, read off a cellular router.
- A polar plot updates live as readings are added.
- A map tab plots every tower by range and bearing with its line-of-sight
  verdict, and draws the terrain profile along any path on request. Terrain is
  computed before the trip and baked in, so it works with no signal.
- The recommendation scores every bearing by the **weaker** of two carriers
  inside the antenna's beam, then aims at the centre of the best run — the
  goal is keeping two carriers, not maximising one.
- The bearing is decided in a single polarization; a slant is recommended only
  if it beats the swept one on both carriers.
- Readings are stored in the browser's `localStorage` on that device only.
  Export to CSV, JSON, or a printable PDF.

## Terrain method

USGS NED 10 m elevation, 4/3 earth curvature, ITU-R P.526 single knife-edge
diffraction, first Fresnel zone at 900 MHz. A path counts as clear when the
whole first Fresnel zone misses the ground, grazing when terrain intrudes into
it, and blocked when the straight line hits dirt.

Published builds carry range, bearing, height and terrain physics only — no
coordinates, no registry numbers, no tower owners, no place names.

Equipment these builds are written around: Nextivity CEL-FI LPDA-R
(A62-V44-201) antenna, Teltonika RUT241 as the signal meter.
