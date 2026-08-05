# Configuration

All VEGAS features are controlled from `dxvk.conf` (or the environment). Everything is default-tuned — only set what you need.

```ini
# Master switch: Auto (Adreno only), True (force-on), False (force-off)
dxvk.enableStarProfile = Auto

# Frame generation: Auto (tier-gated), True (force), False (disable)
vegas.enableFramegen = Auto

# FSR upscaler: Auto (back buffer < 85% of surface), True (force), False (disable)
vegas.enableUpscaler = Auto

# Async shader compilation: True (default), False
dxvk.enableAsync = True

# GPL async state cache: False (default), True
dxvk.gplAsyncCache = False

# Manual tier override (advanced): 0=auto, 1=entry, 2=mid, 3=high-end
vegas.forceTier = 0

# Compiler thread count (advanced): 0=auto (hardware concurrency, max 64)
dxvk.numCompilerThreads = 0

# Draw profiling: per-frame draw-count CSV dump to /sdcard/vegas_<game>_drawcount.csv
# (off by default — zero production impact)
vegas.profileDraws = true

# FG telemetry: frame-generation fill/bind/readback stats to logcat
vegas.telemetry = true
```

The equivalent environment variables still work and are OR-combined with these keys:
- `VEGAS_PROFILE_DRAWS=1` ↔ `vegas.profileDraws = true`
- `vegas_telemetry=1` ↔ `vegas.telemetry = true`
- `DXVK_ASYNC=0` → disable async compilation
- `DXVK_GPLASYNCCACHE=1` → enable GPL state cache

## Per-game presets (auto, no config needed)
- **Unity engine:** bake thresholds `{200, 400, 700}` — auto-detected from the executable name
- **General:** bake thresholds `{100, 200, 350}`

All other parameters (draw thresholds, bind skip, HAAE pacing, quality scaling) are auto-tuned by the VEGAS engine.
