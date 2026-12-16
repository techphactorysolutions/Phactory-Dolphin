# Phactory Dolphin

Personal iPhone build of [DolphiniOS](https://github.com/OatmealDome/dolphin-ios), the GameCube and Wii emulator, made automatically by GitHub Actions. No Mac needed.

## Get the app

1. Open this repo's **Releases** page on your iPhone and download **Phactory-Dolphin.ipa**.
2. Share the file to **SideStore** (or open SideStore → My Apps → **+**) and install it.
3. Open **StikDebug** and launch Phactory Dolphin from there to turn on JIT.
4. In Dolphin, tap **+** and pick your game dump from the Files app or iCloud Drive.

If JIT won't turn on, go to Dolphin's settings and set the CPU engine to **Cached Interpreter**. It's slower, but it runs.

## Make a new build

Actions → **Build iPhone app** → **Run workflow**. Leave the field as `master` for the newest DolphiniOS code, or type a release tag such as `v5.0.0b6`. A build takes roughly 30–60 minutes.

## Notes

- Games aren't included. Use dumps of discs you own.
- DolphiniOS and Dolphin are GPL-2.0. This repo only holds the build script; the source comes straight from upstream.
