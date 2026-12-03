# Upstream path

> Español: [UPSTREAM.es.md](UPSTREAM.es.md)

## Current state

- ESPHome `dev` (checked at `aab6c12`, version `2027.1.0-dev`) has **no** `humidifier` domain.
- The patches in this repository are rebased onto the current development branches and apply cleanly, but they are **not** upstream.
- The previous upstream PR, `esphome/esphome#6678`, was closed on 2026-07-30.
- The closing maintainer said a new `humidifier` entity domain needs coordination with the native API and Home Assistant, and **a maintainer-sponsored design first**.
- The existing feature request is `esphome/feature-requests#1859` — “Add humidifier component”.

## What not to do

Do **not** open a PR to `esphome/esphome` containing only this prototype or the `active` fix. It will be closed: the domain is missing from upstream, the API IDs are not reserved, and the HA client is not updated.

## Proposed sequence

1. **Revive `#1859`** with a concise design proposal and a link to this repository. Ask explicitly for a maintainer sponsor.
2. **Get sponsor agreement** on the entity model, API IDs and repository split.
3. **Use the rebased patches** in this repository as the starting point; re-check them against the branch heads before opening a PR.
4. **Split the work**:
   - ESPHome core/API/web/MQTT + tests;
   - `aioesphomeapi` protobuf/client;
   - Home Assistant ESPHome integration;
   - `esphome-docs`.
5. **Reserve API IDs** with the `aioesphomeapi` maintainers; do not publish experimental IDs as final.
6. **Add tests and docs** before requesting review.
7. **Open the ESPHome PR** only after the sponsor and ID coordination are in place.

## Draft comment for #1859

> I have a working prototype of a native `humidifier` entity domain for ESPHome, with a template platform that links existing power/humidity/target/mode entities and an optional `active` binary sensor. It has been tested on host, in an isolated Home Assistant instance with a modified `aioesphomeapi`, and on a real Levoit Classic 300S over OTA.
>
> The design is in `DESIGN.md` in this repository: entity model, proposed protobuf messages, HA mapping, active semantics and the four-repo rollout. The previous PR (#6678) was closed because this needs a maintainer-sponsored design and API/HA coordination. Would a maintainer be willing to sponsor the design discussion? I can split the implementation into ESPHome, `aioesphomeapi`, HA and docs PRs once the model and IDs are agreed.

## Notes

- This repository is not an official ESPHome repository.
- The prototype's patches are rebased onto the current development branches; re-check the base commits before opening a PR.
- The public repository is sanitized; the private prototype's snapshots and device data are not included.
