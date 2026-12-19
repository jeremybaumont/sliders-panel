# LED Slider - Backlog

Draft GitHub issues for implementing [docs/design.md](docs/design.md).
Nothing is created on GitHub yet.
IDs (`LS-01`, ...) are placeholders for cross-references and become issue numbers once created.

Conventions:

- Every issue that touches logic ships with host tests (`pio test -e native`) and passes CI.
- "Done" means merged to `main`, CI green, and the acceptance criteria demonstrated (on hardware where stated).
- Labels: `firmware`, `hardware`, `telegram`, `display`, `infra`, `docs`, `enhancement`, `good first issue`.

## Milestones

| Milestone | Outcome | Issues |
|-----------|---------|--------|
| M0 Foundations | Project builds in CI, hardware assembled and lit | LS-01 to LS-03 |
| M1 Display | Any string scrolls smoothly on the panels | LS-04 to LS-06 |
| M2 Core logic | Sticky and overlay messages behave correctly, persisted | LS-07 to LS-09 |
| M3 Buttons | Pressing ON-AIR shows red ON-AIR (first end-to-end slice) | LS-10, LS-11 |
| M4 Telegram | `/show red 5m ON AIR` works from a phone | LS-12 to LS-17 |
| M5 Polish | OTA, diagnostics, enclosure, docs | LS-18 to LS-22 |

---

## M0 Foundations

### LS-01 Scaffold the PlatformIO firmware project and CI

Labels: `infra`, `firmware`
Depends on: none

Create the `firmware/` PlatformIO project from the proposed layout in the design doc.
Two environments: `esp32s3` (Arduino-ESP32 core 3.x, ESP32-S3 DevKitC-1 N16R8) and `native` for host tests.

Acceptance criteria:

- [ ] `pio run -e esp32s3` builds a firmware that blinks the onboard RGB LED and logs a boot banner over USB serial.
- [ ] `pio test -e native` runs a placeholder Unity test.
- [ ] GitHub Actions workflow runs the build and the native tests on every push and PR, with PlatformIO caching.
- [ ] `clang-format` config added and enforced in CI.
- [ ] `.gitignore` covers `.pio/`, and a `secrets.example.h` documents that no secrets are committed.

### LS-02 Order the hardware

Labels: `hardware`
Depends on: none

Order everything in the [hardware BOM](docs/hardware-bom.csv) (also in the Google Sheet).

Acceptance criteria:

- [ ] All required parts ordered, with the exact variants recorded in the sheet (panel size, PSU plug, button colours).
- [ ] Sheet updated with real prices paid and the actual listing links used.

### LS-03 Assemble the prototype and run a smoke test

Labels: `hardware`, `firmware`
Depends on: LS-01, LS-02

Wire the prototype following [hardware-wiring.svg](docs/assets/hardware-wiring.svg): PSU, fuse, 5V rail with injection to both panels, 74AHCT125, 330 ohm resistor, 1000uF capacitor, buttons, NPN drivers.
Add a throwaway `smoke` build environment that exercises every peripheral.

Acceptance criteria:

- [ ] Color wipe across all 512 LEDs with no flicker or color shift at the far end of panel 2.
- [ ] Each button press is logged over serial, and each button LED can be toggled.
- [ ] Measured current at 25% brightness on a full white frame is recorded in the issue.
- [ ] Photos of the wiring attached to the issue.

---

## M1 Display

### LS-04 Font module: 5x7 glyphs, UTF-8 decoding, text width

Labels: `firmware`, `display`
Depends on: LS-01

Pure C++ module `render/font` with no Arduino dependencies.

Acceptance criteria:

- [ ] Glyphs for printable ASCII plus common Latin-1 accents (é, è, à, ü, ñ, ...).
- [ ] UTF-8 decoder that maps unknown code points (including emoji) to a fallback glyph, and never crashes on invalid UTF-8.
- [ ] `textWidth(str)` returns the pixel width including 1 px letter spacing.
- [ ] Host tests cover ASCII, accents, emoji fallback, invalid byte sequences and the 160-byte limit.

### LS-05 Frame buffer and panel pixel mapping with an ASCII frame dump

Labels: `firmware`, `display`
Depends on: LS-01

Logical 64x8 frame buffer, mapped to the physical LED index of two chained serpentine 8x32 panels.
Mapping parameters (panel count, orientation, serpentine direction, flip) are configurable, because panels from different sellers differ.

Acceptance criteria:

- [ ] `xyToIndex(x, y)` is host tested for both panels and all corners.
- [ ] Native target can dump a frame as ASCII art, used by later rendering tests.
- [ ] On hardware: a test pattern (diagonal line plus corner pixels) appears in the right place.

### LS-06 Renderer: scrolling, static mode, colors, brightness and power cap

Labels: `firmware`, `display`
Depends on: LS-04, LS-05, LS-03

Render task pinned to core 1, driving the panels through FastLED on the RMT peripheral.

Acceptance criteria:

- [ ] Text scrolls right to left, entering from the right edge and fully leaving on the left before repeating.
- [ ] `auto` mode: text that fits in 64 columns is shown static and centered, longer text scrolls.
- [ ] Speed 1 to 10 maps to a documented pixels-per-second table.
- [ ] Colors: named colors from the design doc, `#rrggbb`, and an animated `rainbow`.
- [ ] Blink mode.
- [ ] Brightness 0 to 100 and `setMaxPowerInVoltsAndMilliamps(5, 4000)`.
- [ ] Stable 60 fps measured while WiFi is active (frame time logged), no visible stutter.
- [ ] Host tests render frames for scrolling and static text and compare ASCII snapshots.

---

## M2 Core logic

### LS-07 Command model and command queue

Labels: `firmware`
Depends on: LS-01

Define the `Command` variant (`Show`, `Clear`, `SetColor`, `SetSpeed`, `SetBrightness`, `TogglePreset`, `SetPreset`, ...) and the `Message` struct from the design doc.
Wrap a FreeRTOS `xQueue` behind a small interface so producers (buttons, Telegram) never touch display state.

Acceptance criteria:

- [ ] Producers on core 0 and the consumer on core 1 communicate only through the queue.
- [ ] Queue-full behavior is defined (drop oldest, log a warning) and tested.
- [ ] Native build uses an in-memory queue implementation behind the same interface.

### LS-08 Controller: sticky and overlay layers with expiry

Labels: `firmware`
Depends on: LS-07

The controller owns display state and decides what the renderer shows.
Time comes from an injected clock so the logic is fully host-testable.

Acceptance criteria:

- [ ] Rendered message = overlay if active, else sticky, else idle screen.
- [ ] A timed `Show` sets the overlay; when it expires the sticky message reappears without any new command.
- [ ] A `Show` without duration (or `forever`) replaces the sticky message and clears any overlay.
- [ ] `TogglePreset` shows the preset as sticky, or clears it if that preset is already the sticky message.
- [ ] `Clear` clears both layers.
- [ ] Controller exposes which preset is active, for button LEDs.
- [ ] Host tests cover every row above with a fake clock, including an overlay arriving while another overlay is active.

### LS-09 Config store in NVS

Labels: `firmware`
Depends on: LS-07

`config/store` module on top of `Preferences`, with a versioned schema.

Acceptance criteria:

- [ ] Stores presets (text, color per button), default color, speed, brightness, allowlist, owner chat ID, bot token and the current sticky message.
- [ ] Factory defaults match the presets table in the design doc.
- [ ] After a reboot the last sticky message, brightness and speed are restored.
- [ ] Writes are debounced so repeated changes do not wear the flash.
- [ ] Schema version stored; unknown or older versions migrate or reset to defaults with a log line.
- [ ] Native build uses an in-memory backend and is host tested.

---

## M3 Buttons

### LS-10 Button input: debounce, short press and long press

Labels: `firmware`
Depends on: LS-08, LS-06

Read the four arcade buttons on GPIO 4 to 7 with internal pull-ups, using OneButton.
This is the first end-to-end slice: press ON-AIR, see red ON-AIR scroll.

Acceptance criteria:

- [ ] Short press on buttons 1 to 3 sends `TogglePreset(n)`.
- [ ] Short press on button 4 sends `Clear`; long press (1.5 s) on button 4 shows the device IP address for 10 s.
- [ ] Long press on buttons 1 to 3 is reserved and does nothing (documented).
- [ ] No double triggers from bounce, verified on hardware with 50 rapid presses.
- [ ] Pin assignment lives in one header, matching the pin map in the design doc.

### LS-11 Button LEDs show the active preset

Labels: `firmware`
Depends on: LS-10

Drive the button LEDs on GPIO 10 to 13 through the NPN drivers.

Acceptance criteria:

- [ ] The LED of the active sticky preset is on, all others off.
- [ ] LEDs stay correct when the preset is replaced or cleared from Telegram.
- [ ] Button 4 LED is used as a status light: slow blink while WiFi is connecting, off when connected.

---

## M4 Telegram

### LS-12 WiFi provisioning portal and reconnection

Labels: `firmware`, `infra`
Depends on: LS-09

Use WiFiManager to set up WiFi on first boot or when no network is reachable.

Acceptance criteria:

- [ ] First boot opens an access point `LED-Slider-XXXX` with a captive portal.
- [ ] Portal collects WiFi credentials, the Telegram bot token and the owner's Telegram user ID, all stored through the config store.
- [ ] The panel scrolls the setup instructions (AP name) while the portal is open.
- [ ] Automatic reconnection with backoff when WiFi drops, without stopping the display.
- [ ] Holding buttons 1 and 4 together for 5 s at boot reopens the portal.

### LS-13 Command parser for Telegram text

Labels: `firmware`, `telegram`
Depends on: LS-07

Pure C++ parser turning a Telegram message into a `Command` or a user-facing error string.

Acceptance criteria:

- [ ] Implements the `/show` rules from the design doc: leading color and duration options, rest is text, quotes to escape.
- [ ] Parses `/clear`, `/color`, `/speed`, `/brightness`, `/preset`, `/status`, `/help`, `/allow`.
- [ ] Accepts the `/cmd@BotName` form Telegram uses in groups.
- [ ] Clear error messages for bad input (`/speed 42`, `/show #zzz hi`, empty text).
- [ ] Table-driven host tests with at least 40 cases.

### LS-14 Telegram client: long polling, allowlist and `/show` end to end

Labels: `firmware`, `telegram`
Depends on: LS-12, LS-13, LS-08

Net task on core 0 long-polls `getUpdates` and pushes parsed commands into the queue.

Acceptance criteria:

- [ ] `/show red 5m ON AIR` from the owner's phone appears on the panel in under 2 s and expires after 5 minutes.
- [ ] TLS verifies the Telegram certificate using the ESP32 certificate bundle (no `setInsecure()`).
- [ ] Messages from chat IDs not on the allowlist get a refusal reply, and their ID is logged.
- [ ] The update offset is persisted so messages are not replayed after a reboot.
- [ ] The bot replies with a short confirmation ("Showing for 5 min").
- [ ] Display keeps running at full frame rate during polling, and the client recovers from network errors with backoff.
- [ ] Library choice (UniversalTelegramBot vs AsyncTelegram2) recorded with a short rationale in the PR.

### LS-15 Telegram settings and info commands

Labels: `firmware`, `telegram`
Depends on: LS-14

Acceptance criteria:

- [ ] `/clear`, `/color`, `/speed`, `/brightness` work and persist through the config store.
- [ ] `/status` replies with current message, time left on the overlay, brightness, WiFi RSSI, IP, uptime and firmware version.
- [ ] `/help` replies with usage and examples.
- [ ] Commands are registered with `setMyCommands` so Telegram shows autocomplete.

### LS-16 Owner-only commands: `/preset` and `/allow`

Labels: `firmware`, `telegram`
Depends on: LS-15

Acceptance criteria:

- [ ] `/preset 2 amber LUNCH` rewrites button 2's preset and persists it.
- [ ] `/allow <id>` and `/deny <id>` manage the allowlist.
- [ ] Both commands are rejected for anyone other than the owner.
- [ ] `/status` lists the current presets.

### LS-17 Inline keyboard for quick color and duration

Labels: `firmware`, `telegram`, `enhancement`
Depends on: LS-15

Acceptance criteria:

- [ ] `/show` with no text replies with an inline keyboard: a row of colors and a row of durations, applied to the last message.
- [ ] Tapping a button updates the display and edits the bot message to reflect the choice.
- [ ] Callback queries from non-allowlisted users are ignored.

---

## M5 Polish

### LS-18 Over-the-air updates

Labels: `firmware`, `infra`
Depends on: LS-12

Acceptance criteria:

- [ ] `pio run -e esp32s3 -t upload --upload-port <ip>` flashes over WiFi.
- [ ] OTA password stored in NVS via the setup portal, not in the repo.
- [ ] Panel shows upload progress, and the device recovers cleanly from an interrupted upload.

### LS-19 Diagnostics: `/selftest`, logging, crash info

Labels: `firmware`
Depends on: LS-15

Acceptance criteria:

- [ ] `/selftest` runs a color wipe per panel and replies with average and worst frame time.
- [ ] Log levels configurable at build time; key events logged (boot, WiFi, commands, errors).
- [ ] After a crash or brownout, the next `/status` reports the reset reason.

### LS-20 Auto brightness with the BH1750 (optional)

Labels: `firmware`, `hardware`, `enhancement`
Depends on: LS-06, LS-09

Acceptance criteria:

- [ ] Brightness follows ambient light on a configurable curve, smoothed so it never flickers.
- [ ] `/brightness auto` enables it, a number disables it.
- [ ] Firmware runs normally when the sensor is absent.

### LS-21 Enclosure and diffuser

Labels: `hardware`
Depends on: LS-03

Acceptance criteria:

- [ ] Case design files (laser-cut or 3D printed) committed under `enclosure/`.
- [ ] Smoked acrylic front, optional paper diffuser layer, pixels look crisp from 3 m.
- [ ] Holes for four 30 mm buttons, DC jack and USB-C access for flashing.
- [ ] Ventilation for the PSU path and strain relief on the power cable.
- [ ] Wall mount.

### LS-22 README and user guide

Labels: `docs`
Depends on: LS-14

Acceptance criteria:

- [ ] Build and flash instructions, from clone to first message.
- [ ] How to create the bot with BotFather and find your Telegram user ID.
- [ ] Command reference matching the firmware's `/help`.
- [ ] Troubleshooting section (flicker, wrong pixel mapping, WiFi portal, token errors).
- [ ] Photo of the finished build.

---

## Icebox (not planned yet)

- MQTT / Home Assistant integration, for example ON-AIR when the camera is in use.
- Calendar-driven messages ("MEETING until 14:30").
- Local web UI as a third input source on the same command queue.
- Scheduled messages and quiet hours (display off at night).
