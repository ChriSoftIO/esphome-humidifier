# Humidificador nativo para ESPHome — prototipo experimental

Este repositorio es una **instantánea pública y saneada** de una implementación experimental de un dominio de entidad `humidifier` nativo para ESPHome, junto con los cambios necesarios en `aioesphomeapi` y Home Assistant.

> **Estado: experimental. No está upstream. No es apto para producción.**
>
> ESPHome no incluye actualmente un dominio `humidifier`. El intento anterior se cerró porque un dominio nuevo necesita un diseño apadrinado por un maintainer y coordinación entre ESPHome, la API nativa y Home Assistant. Véase [`UPSTREAM.es.md`](UPSTREAM.es.md).

## Qué hay aquí

| Ruta | Contenido |
|---|---|
| `components/humidifier/` | Entidad base de ESPHome en C++/Python |
| `components/template/humidifier/` | Plataforma template, con enlace opcional `active` |
| `components/hygrostat/` | Plataforma higrostato experimental |
| `patches/` | Parches rebasados sobre las ramas de desarrollo actuales |
| `tests/components/humidifier/` | Fixtures host/ESP32 y validación en Python |
| `DESIGN.es.md` | Diseño propuesto para upstream |
| `UPSTREAM.es.md` | Proceso upstream, feature request y división de PRs |

## Evidencia

- Los fixtures host pasan, incluida la regresión de `active` enlazado.
- El parche de ESPHome aplica limpio sobre la `dev` actual (`aab6c12`); el fixture host compila y muestra `HOST_ASSERTIONS_PASSED`, y el fixture de actividad enlazada muestra `LINKED_ACTIVE_PASS`.
- El adaptador de Home Assistant se probó contra una instancia aislada de HA con un `aioesphomeapi` modificado.
- El firmware corregido se desplegó por OTA en un **Levoit Classic 300S**; el aparato reporta `HumidifierState(active=True)` y Home Assistant muestra `humidifying`.
- No se incluyen credenciales, volcados del dispositivo, claves privadas ni secretos de producción.

Estos resultados validan el camino del prototipo, no todos los comandos, modos, interbloqueos ni variantes de hardware. En `DESIGN.es.md` están las limitaciones y el plan upstream.

## Bases actuales

Los parches se regeneraron contra estas cabeceras de rama y aplican limpios:

| Repo | Rama | Commit base |
|---|---|---|
| `esphome/esphome` | `dev` | `aab6c120364aa4192d1e9e5884b710d595d79e2a` |
| `esphome/aioesphomeapi` | `main` | `63588e2461e636ebc7e1f643c318c2750a3515fe` |
| `home-assistant/core` | `dev` | `c7a83dce152a971fa7c59b45ac791e00bf540370` |
| `esphome/esphome-docs` | `current` | `06713aa898bbe5708a2dc82fb2e6116e883b516f` |

## Limitación importante

La integración estándar de ESPHome en Home Assistant no puede crear entidades `humidifier.*` con este prototipo: necesita los cambios compañeros en `aioesphomeapi` y HA. No lo instales en una Home Assistant de producción sin copia de seguridad y un plan de vuelta atrás claro.

## Licencia y atribución

Los parches y fragmentos de código derivan de proyectos upstream con sus propias licencias. Véase [`NOTICE.es.md`](NOTICE.es.md). El código C++ de ESPHome es GPLv3; el código Python de ESPHome es MIT; Home Assistant es Apache-2.0; `aioesphomeapi` es MIT. Conserva los avisos y cabeceras upstream.
