# Changelog

## 0.1.1 - 2026-12-16

- Installs on every server platform: the manifest no longer limits it to Windows. Verified on a Linux server running Open Game Master 0.47.0 with the release browser, gameplay, rotation and install suites, in the Linux desktop client and in a phone-sized browser.
- QA scripts follow current hosts: a walk is confirmed by a second tap on the same tile, and a fight ends with one of the host's outcomes (`truce`).
- `npm run package:addon` names the ZIP after the manifest version.

## 0.1.0 — 2026-10-18

- Optional sandboxed Godot board view using ODM API v1; no gameplay server or permissions.
- 27 approved skins, original pixel artwork, standees and upright token names.
- Four-way animated rotation, north arrow, global-audio-aware swish, pan/zoom and reduced motion.
- Authorized fog, reachability, shared drawings, tile/token interaction and host action-ring anchors.
- Prebuilt single-thread Web export and independently reproducible source/build tooling.

Known: measurement/advanced targeting/private pictures use Board. Requires official ODM 0.28.1; PR #399 supplies the framework support. Windows Chrome verified; other platforms and desktop unverified. Published at https://github.com/laurentsparks-art/isometric-tabletop/releases/tag/v0.1.0.
