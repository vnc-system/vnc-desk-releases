<div align="center">

# VnC Desk downloads

Run a team of named AI coding agents on your own computer, led by Bayon.

[![Latest release](https://img.shields.io/github/v/release/vnc-system/vnc-desk-releases?include_prereleases&label=Latest&style=flat-round)](https://github.com/vnc-system/vnc-desk-releases/releases/latest)

</div>

This repository holds only the installers for VnC Desk, the free desktop app for Windows and macOS. Get the newest one from **[Releases → Latest](https://github.com/vnc-system/vnc-desk-releases/releases/latest)**.

## Which file

| Your computer | File |
|---|---|
| Mac with Apple Silicon (M1 or later) | `VnC-Desk-<version>-arm64.dmg` |
| Windows (64-bit) | `VnC-Desk-Setup-<version>.exe` |

There is no build for Intel Macs yet.

## Installing a beta

The installers are not signed yet, so your computer will ask before opening them:

- **macOS:** open the `.dmg` and drag VnC Desk to Applications. The first time, right-click VnC Desk and choose **Open**, then **Open** again.
- **Windows:** run the `.exe`. If SmartScreen appears, choose **More info**, then **Run anyway**.

## Checking a download

Each release has a `SHA256SUMS.txt`. In the folder with your downloads:

- **macOS:** `shasum -a 256 -c SHA256SUMS.txt`
- **Windows (PowerShell):** `Get-FileHash .\VnC-Desk-Setup-<version>.exe -Algorithm SHA256`, then compare the hash with the one in `SHA256SUMS.txt`

## Your data

VnC Desk keeps your work on your computer. It needs no account and no server, and it uses the AI sign-ins you already have.

Versions are numbered `0.X.0-beta.N` during the beta.
