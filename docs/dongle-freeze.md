# Dongle hard freeze (split central)

Status: mitigated 2026-12-09, **not root-fixed**. Read this before touching the
dongle's split/BLE config or blaming the display.

## Symptom

The dongle is the split central. While running normally (USB host link, two BLE
peripheral links), the whole keyboard and pointer die: no keys, no trackball,
display stops. It never recovers by itself. Only unplugging and re-plugging the
dongle brings it back.

This is not the display idling out and it is not dongle deep sleep:

- `zmk/app/src/activity.c` only calls `sys_poweroff()` when
  `!is_usb_power_present()`, and the dongle is USB-powered.
- The screen's own 600 s idle timeout (`DONGLE_SCREEN_IDLE_TIMEOUT_S`) blanks the
  backlight but a key event wakes it; it does not kill HID.

A hard freeze that needs a power cycle means the CPU halted on a fatal error,
not that a widget stopped drawing.

## Likely root cause

ZMK v0.3 pulls Zephyr `v3.5.0+zmk-fixes`. Its controller's `radio_disable()` in
`subsys/bluetooth/controller/ll_sw/nordic/hal/nrf5/radio/radio.c` does not call
`radio_tmr_status_reset()`. Upstream Zephyr commit `355648a69f51` adds it:

> without this, disabling PPI/DPPI under race conditions lets the radio
> transition into Tx or Rx and puts the controller's state out of sync ...
> the Central role was not transmitting in the next interval ... defer
> iterations reach the maximum events enqueued in the pipeline.

That matches ZMK issue **#3480** ("Upstream fix to nRF52840 split-keyboard
freeze"): central becomes unresponsive until power-cycled, roughly once per
22 h on a one-peripheral-link Sofle. The Flake dongle runs **two** peripheral
links, so the scheduling pressure is higher.

When the pipeline overflows, the controller hits `LL_ASSERT_OVERHEAD`. Zephyr
3.5 has no `CONFIG_RESET_ON_FATAL_ERROR` (checked against the 3.5 Kconfig), so
`k_fatal_halt` / `arch_system_halt()` stops the core permanently. That is the
"must unplug it" behaviour.

## Mitigation in this repo

`boards/shields/anywhy_flake/anywhy_flake_dongle.conf` now sets:

```conf
CONFIG_BT_CTLR_ADVANCED_FEATURES=y
CONFIG_BT_CTLR_ASSERT_OVERHEAD_START=n
CONFIG_ZMK_SPLIT_BLE_PREF_INT=12
CONFIG_ZMK_SPLIT_BLE_CENTRAL_POSITION_QUEUE_SIZE=20
```

What each does:

- `BT_CTLR_ASSERT_OVERHEAD_START=n` skips a late radio event instead of
  asserting. A rare skipped connection event is recoverable; a halt is not.
- `ZMK_SPLIT_BLE_PREF_INT=12` widens the split connection interval from 7.5 ms
  to 15 ms.
- `ZMK_SPLIT_BLE_CENTRAL_POSITION_QUEUE_SIZE=20` absorbs key bursts instead of
  overflowing the 5-entry default. ZMK issue **#3534** (same v0.3 split central
  dropping links under heavy chorded input) found interval + queue changes cut
  its occurrence by over 90%.

### Kconfig trap

`BT_CTLR_ASSERT_OVERHEAD_START` is inside the controller's
`menu "Advanced features"`, which is `visible if BT_CTLR_ADVANCED_FEATURES`.
While that menu is hidden, Kconfig **ignores** an `=n` assignment and keeps the
symbol's `default y`. This is why the mitigation carries
`CONFIG_BT_CTLR_ADVANCED_FEATURES=y`: it only changes menu visibility, not any
controller default.

Verify a build actually took the mitigation:

```sh
grep -E 'BT_CTLR_ADVANCED_FEATURES|BT_CTLR_ASSERT_OVERHEAD_START|ZMK_SPLIT_BLE_PREF_INT|ZMK_SPLIT_BLE_CENTRAL_POSITION_QUEUE_SIZE' build/zephyr/.config
```

Expected:

```
CONFIG_BT_CTLR_ADVANCED_FEATURES=y
# CONFIG_BT_CTLR_ASSERT_OVERHEAD_START is not set
CONFIG_ZMK_SPLIT_BLE_PREF_INT=12
CONFIG_ZMK_SPLIT_BLE_CENTRAL_POSITION_QUEUE_SIZE=20
```

A build that prints `warning: BT_CTLR_ASSERT_OVERHEAD_START ... assigned 'n'
but got 'y'` did not take it.

## Still open

1. **Confirm before trusting the mitigation.** Build the eyes dongle with the
   `zmk-usb-logging` snippet (mutually exclusive with `studio-rpc-usb-uart`)
   and capture USB serial until it freezes. Look for `ASSERTION FAIL`,
   `LL_ASSERT_OVERHEAD`, or `prepare_cb: Actual EVENT_OVERHEAD_START_US`.
2. **Root fix.** Backport `radio_tmr_status_reset()` into the Zephyr 3.5 fork
   and point `config/west.yml` at it, or move to a ZMK/Zephyr pair that already
   contains `355648a69f51` / `10ba6d0cb38b`. The ZMK v0.3 pin exists to debug a
   split-BLE security failure, so do not bump it casually.
3. **Separate latent bug.** `CONFIG_ZMK_SPLIT_BLE_CENTRAL_BATTERY_LEVEL_FETCHING=y`
   plus `zmk/app/src/split/central.c` writes `peripheral_battery_levels[source]`
   without a bounds check. On a non-peripheral BLE disconnect `source` is
   `(uint8_t)-EINVAL` (`234`) and the write lands outside a 2-byte array
   (ZMK issue **#3522**). It is probably not what freezes a USB-host dongle, but
   it can corrupt controller state. Disable battery fetching or add the bounds
   check before blaming anything else.

## Local build note

Do not try to build this repo from the root of its own west workspace without
accounting for `zephyr/module.yml`: the repo's `zephyr/` directory is the same
path `west update` checks Zephyr out into, so Zephyr's module scan never sees
the repo as a module and `anywhy_flake_dongle` is "not found". A working local
recipe copies `boards/` plus `zephyr/module.yml` to a sibling directory and
passes that as `ZMK_EXTRA_MODULES` / `ZEPHYR_EXTRA_MODULES`. CI currently builds
the same shields successfully, so treat the collision as a local-workspace
problem, not a reason to change the repo layout; if a local build reports the
shield missing, check that `anywhy_flake` was actually in the module scan
(`build/zephyr_settings.txt` should contain `"BOARD_ROOT": .../boards`).
