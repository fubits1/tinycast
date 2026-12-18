# Modifications

This repository is a modified version of [Tinycast](https://github.com/abue-ammar/tinycast) by Abue Ammar, released under the GNU Affero General Public License version 3 or later (see `LICENSE`).

Modified by fubits1 on 2026-12-19, based on upstream commit `9b36e135`.

## Changes

- `Tinycast/Features/Updates/Model/ReleaseFeed.swift`: `ReleaseFeed.repository` points to `fubits1/tinycast`, so the in-app updater reads this repository's releases instead of upstream's.
- `Tinycast/Palette/RootPaletteView.swift`: the palette no longer shows `RaycastBackupNotice.Pill` (the red "Notice" pill) in the footer or the collapsed header.
