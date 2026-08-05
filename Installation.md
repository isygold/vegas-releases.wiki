# Installation

Each release provides **two** WCP packages with identical DLLs — only the metadata differs:

| Package | Type field | For |
|---|---|---|
| `dxvk-2.4.1-*.wcp` | DXVK | Stock Winlator / general Android DXVK use |
| `vegas-2.4.1-*.wcp` | VEGAS | Star Emulator (latest build) |

## Via Star Emulator
1. Open Star Emulator
2. Go to **Contents** menu
3. Install the `vegas-2.4.1-*.wcp` package (VEGAS-native type)

## Via Stock Winlator
1. Download the `dxvk-2.4.1-*.wcp` package
2. Install it as a standard DXVK WCP package in Winlator

## Configuration file (optional)
A default `dxvk.conf` ships with each build's artifacts but is **not required** — VEGAS works out of the box. Only place a custom config if you want to override defaults.

VEGAS reads `dxvk.conf` from:
- `DXVK_CONFIG_FILE` environment variable
- `/storage/emulated/0/Winlator/`
- `/storage/emulated/0/Download/`
- `/storage/emulated/0/`

If you can't find a config file for your build here, see [[Where are the builds and configs?]].
