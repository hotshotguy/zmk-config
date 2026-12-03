# Repository guide

This repository is a ZMK user configuration and custom Zephyr board definition for the split Mriya58 keyboard.

## Build and validation

The GitHub Actions workflow builds through ZMK's reusable `build-user-config.yml` workflow. Its build matrix is in `build.yaml`:

- `mriya_left`
- `mriya_right`
- `nice_nano_v2` with the `settings_reset` shield

For local builds, use an isolated ZMK workspace rather than initializing west at this repository root: the west manifest's `self.path` is `config`, while the custom board module is the repository root. Place the contents of this repository's `config/` directory in the workspace's `config/` directory, then run from the workspace root:

```sh
west init -l config
west update
west zephyr-export
```

Build each half into a separate directory, replacing `/path/to/zmk-config` with this repository's root path:

```sh
west build -p -s zmk/app -d build/mriya_left -b mriya_left -- -DZMK_CONFIG="$PWD/config" -DZMK_EXTRA_MODULES="/path/to/zmk-config"
west build -p -s zmk/app -d build/mriya_right -b mriya_right -- -DZMK_CONFIG="$PWD/config" -DZMK_EXTRA_MODULES="/path/to/zmk-config"
```

CI builds with `zmkfirmware/zmk-build-arm:stable`. Its reusable workflow sets `ZMK_EXTRA_MODULES` automatically when it detects the repository's `zephyr/module.yml`.

To build the settings-reset firmware:

```sh
west build -p -s zmk/app -d build/settings_reset -b nice_nano_v2 -- -DZMK_CONFIG="$PWD/config" -DSHIELD=settings_reset
```

There is no repository test suite, single-test runner, or lint command. The firmware builds above are the configured validation; CI runs them on pushes, pull requests, and manual dispatches.

## Architecture and conventions

- `config/west.yml` is the west manifest: it pins ZMK to `v0.3.0`, imports ZMK's app manifest, and places this repository at `config/` in the workspace. The local build's `ZMK_CONFIG` path points to the nested `config/` directory.
- `zephyr/module.yml` registers the repository root as Zephyr's `board_root`. The custom board is under `boards/arm/mriya/`; changes to board support may touch the shared `mriya.dtsi`, a half-specific DTS/defconfig, and Kconfig together.
- Both half-specific DTS files include `mriya.dtsi`, which defines the shared matrix transform, row GPIOs, battery measurement, and peripherals. The right half offsets the shared transform by six columns. Preserve alignment between the transform, each half's column wiring, the keymap positions, and `config/mriya.json`'s physical layout.
- `config/mriya_left.keymap` and `config/mriya_right.keymap` both include `config/mriya.keymap`. Make normal keymap, layer, combo, macro, and behavior changes in that shared file so both halves remain consistent; the two wrapper files are the place for any intentionally side-specific keymap configuration.
- The left board is the split central, as configured in `Kconfig.defconfig` and `mriya_left_defconfig`; the right board is the peripheral. Keep these role settings consistent when changing split-board configuration.
- Keep the firmware dependency versions aligned when intentionally updating ZMK: `config/west.yml` pins the ZMK project, and `.github/workflows/build.yml` pins the reusable workflow.
