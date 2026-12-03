# ESPHome native humidifier — experimental prototype

This repository is a **public, sanitized snapshot** of an experimental implementation of a native `humidifier` entity domain for ESPHome, together with the companion changes needed in `aioesphomeapi` and Home Assistant.

> Español: [README.es.md](README.es.md)

> **Status: experimental. Not upstream. Not production-ready.**
>
> ESPHome does not currently ship a `humidifier` domain. The previous upstream attempt was closed because a new entity domain needs a maintainer-sponsored design and coordination across ESPHome, the native API and Home Assistant. See [`UPSTREAM.md`](UPSTREAM.md).

## What is here

| Path | Contents |
|---|---|
| `components/humidifier/` | ESPHome C++/Python base entity |
| `components/template/humidifier/` | Template platform, including optional `active` link |
| `components/hygrostat/` | Experimental hygrostat platform |
| `patches/` | Patches rebased on current development branches |
| `tests/components/humidifier/` | Host/ESP32 fixtures and Python validation |
| `DESIGN.md` | Proposed upstream design |
| `UPSTREAM.md` | Upstream process, feature request and PR split |

## Evidence

- Host fixtures pass, including the linked `active` regression.
- The ESPHome patch applies cleanly to current `dev` (`aab6c12`) and the host fixture compiles and prints `HOST_ASSERTIONS_PASSED`; the linked-active fixture prints `LINKED_ACTIVE_PASS`.
- The Home Assistant adapter was exercised against an isolated HA instance with a modified `aioesphomeapi`.
- The corrected firmware was deployed by OTA to a **Levoit Classic 300S**; the device reports `HumidifierState(active=True)` and Home Assistant shows `humidifying`.
- No credentials, device dumps, private keys or production secrets are included.

These results validate the prototype path, not every command, mode, interlock or hardware variant. See `DESIGN.md` for the limitations and the upstream plan.

## Current bases

The patches were regenerated against these branch heads and apply cleanly:

| Repo | Branch | Base commit |
|---|---|---|
| `esphome/esphome` | `dev` | `aab6c120364aa4192d1e9e5884b710d595d79e2a` |
| `esphome/aioesphomeapi` | `main` | `63588e2461e636ebc7e1f643c318c2750a3515fe` |
| `home-assistant/core` | `dev` | `c7a83dce152a971fa7c59b45ac791e00bf540370` |
| `esphome/esphome-docs` | `current` | `06713aa898bbe5708a2dc82fb2e6116e883b516f` |

## Important limitation

Home Assistant's standard ESPHome integration cannot create `humidifier.*` entities from this prototype: it needs the companion `aioesphomeapi` and HA changes. Do not install this on a production Home Assistant without a backup and a clear rollback plan.

## License and attribution

The patches and source excerpts derive from upstream projects with their own licenses. See [`NOTICE.md`](NOTICE.md). ESPHome C++ runtime code is GPLv3; ESPHome Python code is MIT; Home Assistant is Apache-2.0; `aioesphomeapi` is MIT. Preserve upstream notices and headers.
