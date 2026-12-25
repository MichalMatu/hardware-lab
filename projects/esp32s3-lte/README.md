# ESP32-S3 LTE experiments

General LTE experiments on ESP32-S3, based on the upstream
[NoModem](https://github.com/jonathanmuller/NoModem) project (AGPL-3.0).
No NoModem code is copied into this repository. Work happens on the
fork [MichalMatu/NoModem](https://github.com/MichalMatu/NoModem);
this directory holds the experiment plan, test notes and measurements.

## Goal

Test the whole upstream project first, then adapt. Areas of interest:

- receive-only LTE cell scanning (legal, no SIM, never transmits);
- network time from broadcast system information (SIB16: GPS/UTC time,
  local time offset, DST) as an independent time source;
- cell identity and signal diagnostics;
- cost of taking over the Wi-Fi radio: time, DRAM, flash, CPU core;
- possible later use as an optional GrowClip module, only after proof
  here and with the AGPL boundary kept clear of product code.

## Safety and legality

- The cell scanner only receives. Receiving the broadcast part of LTE is
  the part every phone reads before signing in.
- Connecting transmits on licensed LTE frequencies. That is test-lab
  only, in a shielded/cabled setup with permission, never on a public
  network.
- A SoftSIM is still a subscription profile from a provider
  (for example Monogoto or Onomondo), stored as a file.
- Scan results reveal location. Do not publish raw cell, area or
  operator codes from real scans.

## Test plan

1. Fork upstream, record the exact SHA under test, change nothing.
2. Build and flash the receive-only cell scanner
   (`apps/cell_scan`) on an ESP32-S3 with at least 4 MB flash.
   A board with an antenna connector and a wideband antenna is
   preferred; the PCB antenna is tuned for 2.4 GHz.
3. Run the built-in selftest, then crystal calibration (`xtal`)
   against the first decoded cell.
4. Scan one band, then all reachable bands. Record frequency, band,
   PCI, bandwidth, SNR, operator, TAC and cell identity where SIB1
   decodes, plus scan duration, firmware size and RAM use.
5. Evaluate: which cells are visible locally, whether SIB1 decodes,
   and whether SIB16 time is broadcast by real operators.
6. Only after this baseline, adapt on the fork branch: SIB16 time
   decoding first.

## Status

- Plan recorded 2026-12-25. Fork created the same day; upstream main
  at fork time: `9d2c0de44b8a285ef93622aacff0a7deec94aa25`.
  Hardware test pending.
