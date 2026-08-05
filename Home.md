# VEGAS — Community DXVK builds for Adreno

**VEGAS** is a performance fork of DXVK (GPLAsync backport) tuned for **Qualcomm Adreno GPUs** on Android emulation (Star Emulator / Winlator): async shader compilation, FSR 1.0 upscaling, motion-compensated framegen, TBDR-aware governor.

> **Where to get files:** all builds and artifacts (including `vegas-config-*` `dxvk.conf`) are stationed on **github.com/isygold/Vegas-Private** (Actions tab) **before** they are promoted to releases here. If a file isn't attached to a release on this repo, check Vegas-Private first.

## Quickstart (2 steps)

1. **Star Emulator** → Contents → install the `vegas-2.4.1-*.wcp` package (VEGAS type)
2. **Winlator** → install the `dxvk-2.4.1-*.wcp` package (DXVK type — identical DLLs)

No config file required — works out of the box. Only create/point a `dxvk.conf` if you want to tweak behavior.

## Guide pages

- [[Installation]] — WCP types, where configs are read from
- [[Configuration]] — the full `dxvk.conf` reference
- [[FAQ]] — the recurring questions
- [[Where are the builds and configs?]] — releases vs artifacts

## Current release

**v2.4.1-3137660 — Final Stable Release** (release-v2.4.1 line): GPLAsync, FSR 1.0, framegen, TBDR governor v4.2.1d, telemetry config keys.
