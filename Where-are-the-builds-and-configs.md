# Where are the builds and configs?

**Every VEGAS build and artifact (including `vegas-config-*` `dxvk.conf`) is stationed on the development repo BEFORE it becomes a release.**

- **Development repo (all builds, artifacts, Actions runs):** https://github.com/isygold/Vegas-Private
  - Actions tab → artifact list (`dxvk-<sha>`, `wcp-vegas-*`, `wcp-dxvk-*`, `vegas-config-*`)
- **This repo (vegas-releases):** only the promoted, published releases

## Why can't I find a config file on a release?
Config artifacts (`vegas-config-*`) are uploaded as GitHub Actions artifacts by the WCP build workflow. They are not release assets — they don't appear on release pages and they expire after ~90 days. If you need one, take it from the latest successful **WCP Build** run on Vegas-Private while it's still fresh, or wait for the next release (releases always carry the current config as an asset).

## Downloads workaround
If the artifact you need is missing from a release on this repo:
1. Go to https://github.com/isygold/Vegas-Private/actions/workflows/wcpbuild.yml
2. Open the most recent successful **WCP Build** run
3. Download the `vegas-config-*` (or `wcp-*`) artifact from the run's artifact list
