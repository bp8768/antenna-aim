# Antenna Aiming Tool

A single-file field tool for aiming a directional LTE antenna from a phone.

Open `index.html` — or the GitHub Pages URL — in Safari or Chrome, then
**Add to Home Screen**. It runs entirely offline: no build step, no
dependencies, no network calls, no analytics.

- Log RSRP / SINR / RSRQ per bearing, per carrier, read off a cellular router.
- A polar plot updates live as readings are added.
- The recommendation scores every bearing by the **weaker** of two carriers
  inside the antenna's beam, then aims at the centre of the best run — the
  goal is keeping two carriers, not maximising one.
- Readings are stored in the browser's `localStorage` on that device only.
  Export to CSV, JSON, or a printable PDF.

Equipment this build is written around: Nextivity CEL-FI LPDA-R
(A62-V44-201) antenna, Teltonika RUT241 as the signal meter.
