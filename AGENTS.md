# AGENTS.md

This file provides guidance to Command Code when working with code in this repository.

## What this repo is

West-manifest / build-config repo for **Anywhy Flake** (branded "Asterisk Flat"), a 57-key split keyboard with integrated PMW3610 trackball and a dongle that drives a Pacman-status-screen on ST7789P3 display. Board is `nice_nano_v2` (nRF52840) throughout.

It is NOT a from-scratch driver module — it supplies **shields** (hardware definitions) and the **keymap/config** that combine with upstream ZMK and the external modules pulled via `config/west.yml`.

**Current branch `asterisk-flat`** pins ZMK to `v0.3` while debugging split-BLE security failures. ZMK Studio is enabled (`CONFIG_ZMK_STUDIO=y`) with locking disabled.

All firmware variants build from this one branch; the variants are expressed as shields and
`build.yaml` targets, not as separate branches.

## Build system

CI builds via standard `zmkfirmware/zmk/.github/workflows/build-user-config.yml@v0.3`, driven by `build.yaml`:

| Artifact | Board | Shield(s) | Notes |
|---|---|---|---|
| `flake_left` | nice_nano_v2 | anywhy_flake_left | |
| `flake_right_v3` | nice_nano_v2 | anywhy_flake_right_v3 | current board, PMW3610 |
| `flake_right_v2` | nice_nano_v2 | anywhy_flake_right_v2 | previous board, PMW3610 |
| `flake_right_ps2` | nice_nano_v2 | anywhy_flake_right_ps2 | PS/2 trackpoint board |
| `flake_dongle` | nice_nano_v2 | anywhy_flake_dongle pacman_adapter | studio-rpc-usb-uart snippet |
| `flake_dongle_logging` | nice_nano_v2 | anywhy_flake_dongle pacman_adapter | + zmk-usb-logging snippet |
| `flake_dongle_eyes` | nice_nano_v2 | anywhy_flake_dongle dongle_screen | animated eyes |
| `flake_dongle_oled` | nice_nano_v2 | anywhy_flake_dongle dongle_display oled_adapter_pro_micro_128x32 | 128x32 SSD1306 |
| `flake_dongle_snake` | nice_nano_v2 | anywhy_flake_dongle snake_adapter | needs `CONFIG_HEAP_MEM_POOL_SIZE` |
| `settings_reset` | nice_nano_v2 | settings_reset | |

Local west build (from a workspace that imports this repo as `config/`), adding exactly one
display adapter to the dongle:
```
west build -b nice_nano_v2 -- -DSHIELD="anywhy_flake_left"
west build -b nice_nano_v2 -- -DSHIELD="anywhy_flake_right_v3"   # or _v2 / _ps2
west build -b nice_nano_v2 -- -DSHIELD="anywhy_flake_dongle pacman_adapter"
west build -b nice_nano_v2 -- -DSHIELD="anywhy_flake_dongle dongle_screen"
```

## External dependencies (west.yml)

| Project | Remote | Revision | Purpose |
|---|---|---|---|
| `zmk` | zmkfirmware | v0.3 | Core firmware |
| `zmk-pmw3610-driver` | badjeff | main | PMW3610 trackball (right_v3/v2) |
| `kb_zmk_ps2_mouse_trackpoint_driver` | badjeff | main | PS/2 trackpoint (right_ps2) |
| `zmk-pacman-module` | hailee0710 | main | Pacman display; owns the `sitronix,st7789p3` binding |
| `zmk-dongle-eyes` | hailee0710 | v0.3-lvgl8-framebuffer-port | Animated-eyes display |
| `zmk-dongle-display` | englmaxi | v0.3 | englmaxi status screen |
| `zmk-oled-adapter` | mctechnology17 | main | 128x32 OLED panel node |
| `snake-module` | joaopedropio | directionals | Snake + buzzer display |
| `zmk-feature-status-led` | hailee0710 | 3e8e3e9 | Status LED breathing (peripherals) |

Only **one** module may provide a given devicetree `compatible`. `zmk-dongle-eyes` used to ship
its own `sitronix,st7789p3` binding; because Zephyr scans every module's `dts_root` regardless of
enabled shields, that collided with pacman's and broke **all** builds. It now borrows pacman's.

`zephyr/module.yml` sets `board_root: .` so this repo is a valid west module.

## Shield architecture: split keyboard with dongle

Five shields under `boards/shields/anywhy_flake/`, sharing `anywhy_flake.dtsi` and
`Kconfig.shield`/`Kconfig.defconfig`. The right half is split by **hardware revision**, because
the three revisions genuinely differ in wiring — that is not a feature toggle:

| Shield | Right-half kscan | Pointing device |
|---|---|---|
| `anywhy_flake_right_v3` | cols `P0.09 P0.10 P1.11 P1.13 P0.20 P0.17`, rows `P0.06 P0.08 P1.04 P1.06 P0.31` | PMW3610 SPI `SCK P1.00 / MOSI-MISO P0.24 / CS P0.22 / IRQ P0.11` |
| `anywhy_flake_right_v2` | cols `P0.06 P0.08 P0.17 P0.20 P0.22 P0.24`, rows `P0.09 P1.06 P1.04 P0.11 P1.00` | PMW3610 SPI `SCK P0.02 / MOSI-MISO P1.15 / CS P0.29 / IRQ P0.31` |
| `anywhy_flake_right_ps2` | same cols as v2, rows `P0.09 P1.06 P1.04 P0.31 P0.02` | PS/2 UART `SCL P0.11 / SDA P1.00 / RST P1.15` |

The PS/2 revision moved two row pins off `P0.11`/`P1.00` to free them for SCL/SDA — that is why
it cannot share v2's row map.

### Shared DTSI (`anywhy_flake.dtsi`)
Defines the 57-key `large_layout` physical layout, `large_transform` (12 columns x 5 rows matrix transform), and `position_map`. All shields include this file. A transform change here affects left/right/dongle builds together.

### `anywhy_flake_left` (peripheral)
- Real `zmk,kscan-gpio-matrix` on left-half GPIO pins (6 cols, 5 rows)
- Standard key scanning, no pointing device, no display
- Includes `anywhy_flake_status_led.dtsi`; config: debounce 5ms, idle timeout 15s

### `anywhy_flake_right_v3` / `_v2` / `_ps2` (peripherals)
- Real `zmk,kscan-gpio-matrix` on the pins tabulated above
- `col-offset = <6>` on the transform (right half uses columns 6-11)
- `_v3` and `_v2` include `anywhy_flake_3610.dtsi`. That file takes its pins from
  `FLAKE_3610_SPIM_*` / `FLAKE_3610_CS_GPIO` / `FLAKE_3610_IRQ_GPIO` macros the overlay defines
  before including it, defaulting to the v3 wiring. Do not hardcode pins in the dtsi again.
- `_ps2` includes `anywhy_flake_trackpoint_split.dtsi` and `anywhy_flake_ps2.dtsi` (PS/2 node plus
  a mandatory interrupt-priority table — PS/2 needs GPIOTE above the BT controller)
- **All three include `anywhy_flake_status_led.dtsi` and set the status-LED options in their
  `.conf`.** The status LED is a peripheral feature, never a dongle one.

### `anywhy_flake_dongle` (central)
- No physical keys (`mock_kscan` stub)
- Enables **both** `&trackball_listener` and `&trackpoint_listener`; a listener whose split
  device never publishes is inert, so one dongle build serves every right-half revision
- **Does not set `zephyr,display`.** Each display adapter shield owns its display node and sets
  it; that decoupling is what removed the need for a branch per display
- `CONFIG_ZMK_SPLIT_ROLE_CENTRAL=y`, 3 BT profiles, battery level fetching/proxy
- Config: debug logging enabled, idle timeout 30min, deep sleep

### Split input bridges
- `anywhy_flake_split_input.dtsi` — `trackball_split` / `trackball_listener` with per-layer input
  processors (base: `zip_xy_scaler` 1:4 + `zip_xy_transform` X+Y invert; layer 2: scroll via
  `zip_xy_to_scroll_mapper` + `zip_scroll_scaler` 1:16)
- `anywhy_flake_trackpoint_split.dtsi` — `trackpoint_split` / `trackpoint_listener` for PS/2

## Stage model: Kconfig shield gating

`Kconfig.shield` creates `SHIELD_ANYWHY_FLAKE_{DONGLE,LEFT,RIGHT_V3,RIGHT_V2,RIGHT_PS2}` bools via `shields_list_contains`. `Kconfig.defconfig` gates on these:
- Any shield enables `CONFIG_ZMK_SPLIT=y`
- Dongle sets `CONFIG_ZMK_SPLIT_ROLE_CENTRAL=y`, `CONFIG_SPI=y` (when display), dedicated display work queue

## Config/keymap files

- `config/anywhy_flake.keymap` — 3 layers: base, fn, scroll. Custom behaviors: `lt` (layer-tap), `mkt` (layer-mouse-key-tap hold-preferred), `mk` macro. Mouse-key combos for left/right click, middle click, MB4/MB5, left shift. `mt` flavor is `tap-preferred`.
- `config/anywhy_flake.conf` — BLE TX power +8, experimental features ON, soft-off OFF, deep sleep 30min, Studio ON (locking OFF), battery report 60s
- `config/anywhy_flake.json` — ZMK Studio metadata, layout geometry for keymap editor

## Gatekeeper file

`keymap.svg` at repo root is a visual reference for the physical layout. Regenerate when key positions change (check for `keymap-drawer` config).

## Known issues

- **Dongle hard freeze** (whole HID dead, needs replug): see
  [docs/dongle-freeze.md](docs/dongle-freeze.md). ZMK v0.3/Zephyr 3.5 missing
  `radio_tmr_status_reset()` in `radio_disable()`, fatal `LL_ASSERT_OVERHEAD`
  halts instead of rebooting. Mitigation is in `anywhy_flake_dongle.conf`;
  root fix still open.

## Delegation

For ZMK-specific work (Devicetree overlays, DTSI, Kconfig, keymap, behaviors, display widgets, west manifest, build failures), delegate to the `zmk-dev` agent. It has detailed documentation at `.commandcode/agents/zmk-dev.md` covering ZMK APIs, module architecture, debugging Devicetree issues, and build troubleshooting patterns.

For trivial mechanical edits to the keymap or .conf files that don't require ZMK expertise, edit directly.
