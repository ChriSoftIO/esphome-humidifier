# Proposed upstream design: native `humidifier` domain for ESPHome

> Español: [DESIGN.es.md](DESIGN.es.md)

## 1. Summary

ESPHome currently exposes humidifier-like devices as a collection of switches, numbers, selects and sensors. Home Assistant already has a native `humidifier` domain, but the ESPHome integration cannot create it because the ESPHome native API has no humidifier entity messages.

This document proposes a first-class ESPHome entity domain:

- `humidifier` base entity and `template.humidifier` platform;
- native API messages for discovery, state and commands;
- mapping to the Home Assistant `humidifier` domain;
- optional `active` binary-sensor link so `action` reflects real misting, not inferred power state;
- a separate `hygrostat` platform for closed-loop humidity control (experimental, not required for the first PR).

The goal is a local, cloud-free entity that behaves like a real humidifier in Home Assistant, without pretending to know hardware state that has not been observed.

## 2. Motivation

A humidifier is not just a switch. Home Assistant users expect:

- `on`/`off` power control;
- current and target humidity;
- operation mode (`auto`, `manual`, `sleep`, etc.);
- device class (`humidifier` or `dehumidifier`);
- an `action` that distinguishes `humidifying`, `drying`, `idle` and `off`.

Today these are separate entities. A native domain gives one card, one state machine and one service surface.

## 3. Goals and non-goals

### Goals

- Add a native `humidifier` entity domain to ESPHome core.
- Provide a `template` platform that links existing ESPHome entities (power switch, humidity sensor, target number, mode select and optional active binary sensor).
- Add native API discovery, state and command messages.
- Map the entity to Home Assistant's `humidifier` domain.
- Keep the design compatible with ESPHome's existing entity/API patterns.
- Test host, ESP32 and HA paths; document hardware evidence.

### Non-goals for the first PR

- Closed-loop humidity regulation. That belongs in a separate `hygrostat` platform.
- Cloud integrations or vendor-specific protocols.
- Automatic inference of `active` from power state. Activity must be observed or explicitly linked.
- Changing existing thermostat/climate behaviour.

## 4. Entity model

### Base entity

`humidifier::Humidifier` extends ESPHome's `Entity` and exposes:

| Member | Type | Meaning |
|---|---|---|
| `current_humidity` | `float` | Measured relative humidity, optional |
| `target_humidity` | `float` | Requested relative humidity |
| `mode` | string/enum | Current operation mode |
| `active` | `bool` | Whether the device is actively humidifying/drying |
| `device_class` | enum | `humidifier` or `dehumidifier` |
| traits | struct | min/max/step, supported modes, device class |

Operations:

- `turn_on()`, `turn_off()`
- `set_target_humidity(float)`
- `set_mode(string)`
- `publish_state()`

The model should distinguish **commanded** state from **observed** state. A command is not confirmation; the entity publishes what the device reports.

### `active` semantics

`active` must not be derived from `power` alone. A humidifier can be powered on but idle because the target is reached, the tank is empty, or the device is in a pause state.

Proposed rule:

- If an `active` binary sensor is linked, `active = sensor.has_state() && sensor.state`.
- If no `active` sensor is linked, `active = false` (unknown/idle), not `power`.
- `power` remains an independent link.

This is the behaviour implemented in the prototype's `template.humidifier` and verified on real hardware.

## 5. Native API

### Messages

Proposed protobuf messages:

```proto
message HumidifierInfo {
  fixed32 key = 1;
  string object_id = 2;
  float min_humidity = 3;
  float max_humidity = 4;
  float humidity_step = 5;
  repeated string supported_modes = 6;
  HumidifierDeviceClass device_class = 7;
}

message HumidifierState {
  fixed32 key = 1;
  bool on = 2;
  float current_humidity = 3;
  float target_humidity = 4;
  string mode = 5;
  bool active = 6;
}

message HumidifierCommand {
  fixed32 key = 1;
  bool on = 2;
  float target_humidity = 3;
  string mode = 4;
}
```

### ID allocation

The prototype used experimental IDs **165–167**, but they are **not reserved upstream**. A real PR must coordinate new IDs with the `aioesphomeapi` maintainers and ESPHome's API owners. Do not merge experimental IDs as if they were reserved.

### API surface

- `ListEntities` must advertise `HumidifierInfo`.
- `SubscribeStates` must publish `HumidifierState`.
- `HumidifierCommand` must be accepted from the client.
- `api_connection`, `api_server`, `list_entities`, `subscribe_state`, web server and MQTT paths need corresponding handling if the domain is added.

## 6. Home Assistant mapping

Home Assistant already has `humidifier.HumidifierEntity`. The ESPHome integration needs to:

- create a `humidifier` entity from `HumidifierInfo`;
- map `on`, `current_humidity`, `target_humidity`, `mode` and `active`;
- compute `action` as:
  - `off` when `on == false`;
  - `idle` when `active == false`;
  - `drying` for `device_class=dehumidifier` when active;
  - `humidifying` otherwise;
- expose services `turn_on`, `turn_off`, `set_humidity`, `set_mode`.

The HA integration must be updated in the same release window as `aioesphomeapi`, because the pinned client version will not know the new messages.

## 7. ESPHome configuration

Proposed minimal schema:

```yaml
humidifier:
  - platform: template
    name: "Bedroom humidifier"
    power: bedroom_humidifier_power
    current_humidity: bedroom_humidity
    target_humidity: bedroom_target_humidity
    mode: bedroom_humidifier_mode
    active: bedroom_misting
    min_humidity: 30
    max_humidity: 80
    humidity_step: 1
    modes: [AUTO, MANUAL, SLEEP]
    device_class: humidifier
```

Links are optional where the underlying device does not expose them. `active` is optional and should be a `binary_sensor`.

Validation rules:

- `active` requires `power`.
- `target_humidity` must be a number entity.
- `mode` must be a select entity with supported options.
- `min_humidity < max_humidity`; step must divide the range.
- Unknown/invalid source states must not produce fabricated state.

## 8. Platforms

### `template.humidifier`

Links existing entities and exposes a native humidifier. This is the smallest useful platform and the one exercised in the prototype.

### `hygrostat`

Experimental closed-loop controller that turns a switch on/off based on humidity. It is useful but orthogonal; it should not block the first entity-domain PR. The prototype's hygrostat only humidifies and rejects dehumidifier mode; it has known timeout limitations.

### MQTT and web server

MQTT and web server support are desirable but can follow the native API work. The prototype has partial implementations; they are not fully E2E tested.

## 9. Testing plan

- Unit tests for model/state transitions and validation.
- Host fixture tests for linked entities, including `active` regression.
- ESP32 compile fixtures for IDF and Arduino.
- Native API E2E test with `aioesphomeapi`.
- Home Assistant E2E test with an isolated HA instance and modified client.
- Hardware verification on at least one real device; document commands, modes, interlocks and observed states.
- Regression tests for existing entities when the domain is added.

## 10. Compatibility and rollout

A complete upstream change spans four repositories:

1. `esphome/esphome` — entity domain, API, web/MQTT, tests.
2. `esphome/aioesphomeapi` — protobuf messages and client API.
3. `home-assistant/core` — ESPHome integration mapping.
4. `esphome/esphome-docs` — documentation.

The HA integration pins `aioesphomeapi`; the new client version must be released and pinned before HA can consume the messages. This is why a single-repo PR is not sufficient.

## 11. Upstream process

The previous attempt (`esphome/esphome#6678`) was closed on 2026-07-30. The closing maintainer stated that a new `humidifier` entity domain needs coordination beyond the ESPHome repository (native API and Home Assistant) and **a maintainer-sponsored design first**. The recommended place to keep it visible is `esphome/feature-requests`; the existing request is `esphome/feature-requests#1859`.

Proposed sequence:

1. Post this design in `#1859` and ask for a maintainer sponsor.
2. If sponsored, port the prototype to the latest `dev` and split the work into the four PRs above.
3. Reserve API IDs before publishing them.
4. Add tests and docs in the same series.
5. Only then open the ESPHome PR.

Without a sponsor, a PR will likely be closed as stale or out of scope.

## 12. Current prototype evidence

- Host fixture `linked_active` passes; `active` is linked to a binary sensor.
- Isolated HA E2E passes with a modified `aioesphomeapi`.
- Real hardware: Levoit Classic 300S, ESP32, OTA deployment; API reports `active=True`; HA shows `humidifying` with current 70 %, target 75 %, mode `AUTO`.
- The public patches are rebased onto ESPHome `dev` at `aab6c12`; the host fixture compiles and passes, including the linked `active` regression. The upstream PR still needs a maintainer sponsor and API ID reservation.

## 13. Open questions for maintainers

- Should `active` be a required trait or an optional linked binary sensor?
- Should `mode` be a string or a typed enum with per-device options?
- Which API IDs are available, and how should they be reserved across `aioesphomeapi` and ESPHome?
- Should `hygrostat` be a separate platform or part of the humidifier domain?
- What is the preferred HA integration rollout order?

## 14. Security and attribution

This repository is sanitized: no credentials, private keys, device dumps or production secrets. The prototype's upstream snapshots are not published. See `NOTICE.md` for licenses and attribution.
