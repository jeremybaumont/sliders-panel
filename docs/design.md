# LED Slider - Design

A wall-mounted RGB LED strip-display driven by an ESP32-S3.
Physical buttons show preset messages (for example ON-AIR in red), and a Telegram bot shows any message with a chosen color and duration.
Text scrolls horizontally from right to left.

## Goals

- One press on a lit arcade button shows a preset message, a second press clears it.
- `/show` on Telegram displays any text, with optional color and duration.
- Timed messages never lose a preset: when a timed message expires, the preset comes back.
- Works without any server of ours: the ESP32 talks to the Telegram Bot API directly, no open inbound ports.
- Survives reboots: presets, settings and the current sticky message are persisted.

## Architecture

![System architecture](assets/architecture.svg)

### Hardware

| Part | Choice | Why |
|------|--------|-----|
| MCU | ESP32-S3 DevKitC-1 N16R8 | Dual core (network on core 0, rendering on core 1), RMT peripheral for glitch-free WS2812B timing while WiFi is busy, PSRAM for TLS buffers |
| Display | 2x WS2812B flexible 8x32 panels, chained | 64x8 pixels shows about 10 characters of a 5x7 font, cheap, single data wire |
| Level shifter | 74AHCT125 | WS2812B needs a data high of 0.7 x VDD (3.5V); 3.3V GPIO is out of spec and causes flicker |
| Power | 5V 10A adapter, 5A fuse, rail to both panels | Power injection at each panel prevents color shift; firmware caps the draw at 4A |
| Input | 4x 30mm LED arcade buttons | Tactile, visible from across the room, LED shows which preset is active |
| Optional | BH1750 light sensor | Auto-dims at night |

The full parts list with links is in [hardware-bom.csv](hardware-bom.csv) and in the [Google Sheet](https://docs.google.com/spreadsheets/d/1ROqJT25IpvSQDGC5XmY1KWIpkv_UA2tT-lJDDPCn25w/edit).

![Hardware wiring](assets/hardware-wiring.svg)

Pin map (ESP32-S3):

| GPIO | Function |
|------|----------|
| 16 | LED data, through 74AHCT125 and a 330 ohm series resistor |
| 4, 5, 6, 7 | Buttons 1-4, to GND, internal pull-up |
| 10, 11, 12, 13 | Button LEDs, through S8050 NPN + 1k base resistor |
| 8 (SDA), 9 (SCL) | BH1750 (optional) |

Avoid GPIO 0, 3, 45, 46 (strapping), 19/20 (native USB) and 35-37 (octal PSRAM on N16R8).

### Firmware

PlatformIO project, Arduino-ESP32 core 3.x on FreeRTOS.

| Module | Responsibility | Library |
|--------|----------------|---------|
| `net/wifi` | WiFi connect with a captive setup portal on first boot, reconnect, OTA updates | WiFiManager, ArduinoOTA |
| `net/telegram` | Long-poll `getUpdates`, send replies, inline keyboards | UniversalTelegramBot or AsyncTelegram2, ArduinoJson |
| `cmd/parser` | Turn `/show red 5m ON AIR` into a typed `Command`; pure C++, unit tested on the host | none |
| `input/buttons` | Debounce, short press (toggle preset), long press (clear all) | OneButton |
| `core/controller` | Owns display state, consumes the command queue, runs expiry timers, drives button LEDs | none |
| `render/renderer` | 60 fps frame loop, scrolling, brightness and power limiting | FastLED |
| `render/font` | 5x7 bitmap font, UTF-8 decode with fallback glyph, text width | none |
| `config/store` | Presets, defaults, allowlist, bot token, last sticky message | Preferences (NVS) |

Two FreeRTOS tasks, connected by one queue:

- **Net task (core 0)**: WiFi, Telegram polling, parsing, button polling.
  Everything that produces intent pushes a `Command` into a `xQueue`.
- **Render task (core 1)**: drains the queue into the controller, then renders a frame.
  It is the only owner of display state, so there are no locks around it.

### Display state model

The controller keeps two layers:

- **Sticky layer**: shown until cleared. Set by a preset button or by `/show` with no duration (or `forever`).
- **Overlay layer**: shown on top for a limited time. Set by `/show` with a duration.

What is rendered is the overlay if present, else the sticky message, else the idle screen (blank or a dim clock).
When the overlay expires, the sticky message comes back on its own.

```cpp
struct Message {
  std::string text;      // UTF-8, max 160 bytes
  CRGB        color;     // from name or #rrggbb
  uint32_t    durationMs;// 0 = sticky
  uint8_t     speed;     // 1..10, pixels per frame step
  Mode        mode;      // Scroll, Static (if it fits), Blink
  Source      source;    // Button, Telegram
};
```

Short text that fits in 64 columns can be shown static and centered instead of scrolled (`mode=auto`).

### Presets

| Button | Text | Color | Behavior |
|--------|------|-------|----------|
| 1 | ON-AIR | red | sticky, toggles |
| 2 | BRB | amber | sticky, toggles |
| 3 | MEETING | blue | sticky, toggles |
| 4 | CLEAR | - | clears everything, long press = show IP address |

Presets are stored in NVS and can be edited from Telegram with `/preset`.

## Flows

![Main flows](assets/flows.svg)

## Telegram bot

Commands:

| Command | Example | Effect |
|---------|---------|--------|
| `/show [color] [duration] text` | `/show red 5m ON AIR` | Show text; duration makes it an overlay, no duration makes it sticky |
| `/clear` | `/clear` | Clear overlay and sticky |
| `/color <color>` | `/color #00ffaa` | Default color for `/show` |
| `/speed <1-10>` | `/speed 6` | Scroll speed |
| `/brightness <0-100>` | `/brightness 30` | Brightness, persisted |
| `/preset <n> <color> <text>` | `/preset 2 amber LUNCH` | Rewrite a button preset |
| `/status` | `/status` | Current message, time left, WiFi RSSI, uptime |
| `/help` | `/help` | Usage |

Parsing rules for `/show`:

- Leading tokens are options, consumed while they match, the rest is the text.
- Color: a name (`red`, `green`, `blue`, `amber`, `white`, `pink`, `cyan`, `rainbow`) or `#rrggbb`.
- Duration: `30s`, `5m`, `2h`, or `forever`.
- Quote the text to show a word that looks like an option: `/show "red"`.
- `/show` with no text replies with an inline keyboard of colors and durations for the last message.

Security:

- Only chat IDs on the allowlist in NVS are obeyed; anyone else gets a polite refusal and their ID is logged so the owner can add them with `/allow <id>` (owner only).
- The bot token is entered in the WiFiManager setup portal and stored in NVS, never committed to git.
- TLS uses the ESP32 certificate bundle, so the Telegram certificate is verified.

Latency: long polling with a 20 s timeout gives sub-second delivery without hammering the API.

## Power budget

- 512 LEDs at full white would draw about 30A, which never happens with text.
- Text at 25% brightness lights roughly 20% of pixels: well under 2A.
- FastLED `setMaxPowerInVoltsAndMilliamps(5, 4000)` is the hard cap, so the 5A fuse only blows on a real fault.
- The 10A supply leaves headroom; raise the cap and the fuse together if you add full-screen color effects.

## Repository layout (proposed)

```
firmware/
  platformio.ini
  src/          main.cpp, net/, cmd/, input/, core/, render/, config/
  test/         host unit tests for parser, controller, font (pio test -e native)
docs/
  design.md, hardware-bom.csv, assets/*.svg
enclosure/      laser-cut or 3D-printed case files
```

## Testing

- Parser, controller (layering and expiry with a fake clock) and font layout are plain C++ and run on the host with `pio test -e native`.
- A `native` render target dumps frames as ASCII or PNG, so scrolling can be checked without hardware.
- On device: a `/selftest` command runs a color wipe and reports the frame time.

## Later

- MQTT / Home Assistant integration (for example ON-AIR when the camera turns on).
- Calendar-driven messages ("MEETING until 14:30").
- Web UI on the local network as a third input source, plugged into the same command queue.
