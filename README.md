# module_veml7700

Опциональный модуль люксметра Vishay VEML7700 (I2C) для [EspModular-Core](https://github.com/Arcanum753/EspModular-Core).
/ Optional Vishay VEML7700 I2C ambient light sensor (lux) module for EspModular-Core.

## Features

- I2C sensor at address `0x10` (`addr` = 16); reads raw ALS and converts raw→lux using the gain × integration-time table.
- Publishes only `veml7700.lux` and `veml7700.available` to `core_state`; settings are changed via the web page.
- Configurable `enabled` (shutdown), gain (`x1`/`x2`/`x1/4`/`x1/8`), integration time (25/50/100/200/400/800 ms), persistence and poll interval.
- Periodic polling via `core_task.every("veml7700_poll", ...)`; interval is re-armed on config save.
- Web page `veml7700.html` with auto-refresh readings and settings saved without page reload.
- Terminal command `lux` prints lux, availability, raw value and sensor parameters.
- Default I2C pins: ESP32 SDA=21/SCL=22, ESP8266 SDA=4/SCL=5.
- Platforms: ESP8266 and ESP32.
- Environments: `esp32-veml7700`, `esp8266-veml7700`.

## Resources (`core_state`)

Namespace `veml7700`:

| Resource | Type | Description |
|---|---|---|
| `veml7700.lux` | F32, ro | Ambient light, lux |
| `veml7700.available` | BOOL, ro | Sensor found **and** enabled |
| `veml7700.save` | function (`->`) | Deferred save of `/config_veml7700.json` |

`available = false` and `lux = 0` when the sensor is missing or disabled, so macros do not treat `0` as a real reading.

## Configuration

`/config_veml7700.json`:

```json
{"addr":16,"enabled":true,"gain":0,"it":2,"persistence":0,"pollInterval":1000}
```

| Field | Description |
|---|---|
| `addr` | I2C address (`0x10` = 16) |
| `enabled` | Sensor enabled (`true` keeps `ALS_SD = 0`) |
| `gain` | Index 0..3: `x1`, `x2`, `x1/4`, `x1/8` |
| `it` | Index 0..5: 25/50/100/200/400/800 ms |
| `persistence` | Index 0..3: 1/2/4/8 |
| `pollInterval` | Poll period, ms (minimum 200) |

## Web & Terminal

Web page: `veml7700.html` (`web/_menu.html`).

HTTP endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/veml7700/info` | CVT: settings + status (availability, lux, raw, saturation) |
| GET | `/veml7700/read` | CVT: readings only (frequent polling) |
| POST | `/veml7700/save` | Save settings and apply to sensor |
| GET | `/veml7700/ver` | Module version |

Terminal command `lux`: prints current value in lux, availability, raw value and sensor parameters.

## Installation

1. Clone this repository into `src/module_veml7700` (or run `python python/fetch_modules.py --env esp32-veml7700`).
2. Add `+<module_veml7700/>` to the target env `src_filter`.
3. Add `src/module_veml7700/module_veml7700.ini` to `extra_configs` in `platformio.ini`.
4. Build the env; the module is registered via `[registry]`.

```bash
pio run -e esp32-veml7700
pio run -e esp8266-veml7700
```

## Macro example

`web/macros/veml7700_brightness.lua` is a scenario for `module_macros` that adjusts `device_electronica7_rgb` brightness by ambient light (`<20 lx → 5`, `20..100 → 20`, `>100 → 35`) when `veml7700.available == true`. It is installed into `/macros/` in the stopped state; start it via `/macros.html` or `macro run`.

## Notes

Bit positions of `ALS_PERS`/`ALS_IT`/`ALS_GAIN` and the resolution table should be verified against the Vishay VEML7700 datasheet during further development. Thresholds/interrupts are not used; automatic gain/IT selection is not implemented.

## Documentation

See [`AGENTS.md`](AGENTS.md) for architecture, requirements and limitations.

## License / Лицензия

[MIT License](LICENSE) — распространяется в виде **«как есть» (as-is)** без гарантий и ответственности автора. При использовании в производных проектах приветствуется ссылка на репозиторий и автора: **Фарсиев Ш. А. (псевдоним — Самуил Германович Арканум, [Arcanum753](https://github.com/Arcanum753))**.
