# FAQ

## How is VEGAS different from stock DXVK?
Stock DXVK is designed for desktop GPUs with an immediate-mode renderer. Adreno GPUs are Tile-Based Deferred Renderers (TBDR) — accumulating too many draws before flushing the tile buffer causes catastrophic performance collapse. VEGAS addresses this with a TBDR-aware governor (draw-load density metric, closed-loop submission pacing from real GpuIdleTicks, atomic-split dual-mode with a 600-draw tile-overflow safety floor), a tier system that auto-tunes bake thresholds per GPU capability, and bind-skip optimization.

## Which GPUs are supported?
Qualcomm Adreno GPUs running Turnip Vulkan driver (Mesa 25.x+). Tier 1: 5xx, 6xx < 620 (entry). Tier 2: 6xx 620-689, 7xx < 730 (mid). Tier 3: 690+, 7xx >= 730, 8xx+ (high-end). Non-Adreno GPUs (Mali, PowerVR) run in stock DXVK mode unless `dxvk.enableStarProfile = True` is forced.

## Where does VEGAS read its config from?
`DXVK_CONFIG_FILE` environment variable, `/storage/emulated/0/Winlator/`, `/storage/emulated/0/Download/`, or `/storage/emulated/0/`. See [[Configuration]].

## What's the difference between the DXVK-type and VEGAS-type WCP packages?
Identical DLLs — only `profile.json` metadata differs. `dxvk-*.wcp` (type DXVK) is for stock Winlator; `vegas-*.wcp` (type VEGAS) is for Star Emulator's custom installer.

## What does the master switch do?
`dxvk.enableStarProfile`: **Auto** (default) enables all VEGAS features on Adreno, disables elsewhere. **True** force-enables regardless of GPU. **False** hard-disables everything — the DLL behaves like stock DXVK. Use False as an emergency escape for problematic games.

## The game crashes or doesn't launch — what should I try?
(1) `dxvk.enableStarProfile = False` — if it launches, it's a VEGAS-specific issue. (2) `vegas.forceTier = 1` — conservative thresholds, framegen disabled. (3) `dxvk.numCompilerThreads = 2`. (4) Logcat with `DXVK_LOG_LEVEL=debug`. If it still crashes with the master switch off, it's DXVK/driver compatibility, not VEGAS.

## Does frame generation increase FPS?
No. Framegen synthesises in-between frames — the display shows more frames but the GPU renders at the native framerate. It's a smoothness feature, not a performance feature. For real FPS gains use FSR upscaling or the TBDR-aware governor.

## How do I report a bug?
Every session auto-generates `vegas-<game>.report.json` and `vegas-<game>.issue.md` (pre-formatted GitHub issue) in the game directory — paste it at github.com/isygold/vegas-releases/issues.
