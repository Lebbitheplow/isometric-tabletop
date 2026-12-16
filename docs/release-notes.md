# Isometric Tabletop 0.1.1

Thanks to Kaleb Lutterman ([@Lebbitheplow](https://github.com/Lebbitheplow)) for [PR #1](https://github.com/laurentsparks-art/isometric-tabletop/pull/1), which removes the Windows-only installation restriction. The approved Godot renderer, artwork, permissions and minimum host version are unchanged.

## Installation

Requires Open Game Master (formerly Open Dungeon Master) 0.28.1 or newer with addons enabled and a WebGL 2 browser.

In **Admin > Addons**, enable file installation, upload `isometric-tabletop-0.1.1.zip` and enable **Isometric Tabletop**. Open a campaign map and choose **View > Isometric**. If the catalogue offers 0.1.0, use the ZIP to get 0.1.1. The original [catalogue entry](https://github.com/Lebbitheplow/open-dungeon-master/pull/405) covers Windows only.

## Compatibility

- **Windows** was verified locally on ODM 0.28.1 with Chrome, including ZIP installation, all 27 skins at four rotations, multiplayer gameplay and uninstall.
- **Linux** was verified by the contributor on Fedora 43 with OGM 0.47.0 and Chromium. The contributor also tested rotation in the Linux desktop client and a phone-sized touch browser.
- **macOS** compatibility is expected but untested. The server uses plain Node.js and requires no native addon executable.
- **Android** players use Board. The Android app does not offer addon board views.

## Known limitations

Use Board for measurement, advanced targeting and private map pictures. If initialization or rotation stalls, reload or switch to Board. This release does not address the intermittent timeout observed in earlier tests.

## Package verification

`isometric-tabletop-0.1.1.zip` contains 31 files and is 19,501,922 bytes. Verify the download with SHA-256.

```text
9d55cff47c8a5b1845653c9b975ec6779d58c49ea4b25533c970a19d929a93ac
```
