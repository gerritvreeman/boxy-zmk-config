# Boxy

Minimal ZMK configuration and shield definition for the Boxy wireless split keyboard.

## Hardware

- Controller: nice!nano v2 on each half
- Matrix per half: 4 rows by 6 columns
- Diodes: column-to-row
- Columns: Pro Micro pins `1, 0, 2, 3, 4, 5`
- Rows: Pro Micro pins `6, 7, 8, 9`
- Central: left half
- Peripheral: right half over Bluetooth

## Firmware builds

The GitHub Actions workflow follows ZMK `main` (nightly) and produces:

- `boxy_left`: flash on the left nice!nano
- `boxy_right`: flash on the right nice!nano
- `settings_reset`: clears saved Bluetooth bonds when troubleshooting

The initial keymap intentionally assigns all 48 positions to `&none`.

## Build on GitHub

1. Create an empty GitHub repository.
2. Copy this repository's contents into it and push the `main` branch.
3. Open the repository's **Actions** tab and select the latest successful build.
4. Download and unzip the `firmware` artifact.

## Flash

1. Connect one nice!nano by USB.
2. Double-tap its reset button to expose the `NICENANO` drive.
3. Copy the matching `.uf2` file to that drive.
4. Flash `boxy_left` to the left half and `boxy_right` to the right half.

If the halves fail to pair, flash `settings_reset` to both halves, then flash the normal right and left firmware again.
