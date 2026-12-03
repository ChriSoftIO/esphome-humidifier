# Diseño propuesto para upstream: dominio `humidifier` nativo en ESPHome

## 1. Resumen

ESPHome expone hoy los humidificadores como un conjunto de switches, numbers, selects y sensores. Home Assistant ya tiene un dominio `humidifier` nativo, pero la integración de ESPHome no puede crearlo porque la API nativa de ESPHome no tiene mensajes de entidad para humidificador.

Este documento propone un dominio de entidad de primera clase:

- entidad base `humidifier` y plataforma `template.humidifier`;
- mensajes de API nativa para descubrimiento, estado y comandos;
- mapeo al dominio `humidifier` de Home Assistant;
- enlace opcional `active` a un binary sensor para que `action` refleje la nebulización real, no una potencia inferida;
- una plataforma `hygrostat` separada para control de humedad en bucle cerrado (experimental, no necesaria para el primer PR).

El objetivo es una entidad local, sin nube, que se comporte como un humidificador real en Home Assistant sin inventar estados de hardware que no se hayan observado.

## 2. Motivación

Un humidificador no es solo un interruptor. Los usuarios de Home Assistant esperan:

- control de encendido/apagado;
- humedad actual y objetivo;
- modo de funcionamiento (`auto`, `manual`, `sleep`, etc.);
- clase de dispositivo (`humidifier` o `dehumidifier`);
- una `action` que distinga `humidifying`, `drying`, `idle` y `off`.

Hoy son entidades separadas. Un dominio nativo da una sola tarjeta, una sola máquina de estados y una sola superficie de servicios.

## 3. Objetivos y no objetivos

### Objetivos

- Añadir un dominio `humidifier` nativo al núcleo de ESPHome.
- Ofrecer una plataforma `template` que enlace entidades existentes (switch de potencia, sensor de humedad, number de objetivo, select de modo y binary sensor `active` opcional).
- Añadir mensajes de descubrimiento, estado y comando a la API nativa.
- Mapear la entidad al dominio `humidifier` de Home Assistant.
- Mantener la compatibilidad con los patrones de entidad y API existentes de ESPHome.
- Probar host, ESP32 y HA; documentar la evidencia en hardware.

### No objetivos del primer PR

- Regulación de humedad en bucle cerrado. Eso corresponde a una plataforma `hygrostat` separada.
- Integraciones en nube o protocolos de fabricante.
- Inferir `active` a partir de la potencia. La actividad debe observarse o enlazarse explícitamente.
- Cambiar el comportamiento existente de thermostat/climate.

## 4. Modelo de entidad

### Entidad base

`humidifier::Humidifier` extiende `Entity` de ESPHome y expone:

| Miembro | Tipo | Significado |
|---|---|---|
| `current_humidity` | `float` | Humedad relativa medida, opcional |
| `target_humidity` | `float` | Humedad relativa solicitada |
| `mode` | string/enum | Modo de funcionamiento actual |
| `active` | `bool` | Si el aparato está humidificando/deshumidificando activamente |
| `device_class` | enum | `humidifier` o `dehumidifier` |
| traits | struct | mínimo/máximo/paso, modos soportados, clase de dispositivo |

Operaciones:

- `turn_on()`, `turn_off()`
- `set_target_humidity(float)`
- `set_mode(string)`
- `publish_state()`

El modelo debe distinguir el estado **ordenado** del estado **observado**. Un comando no es una confirmación; la entidad publica lo que reporta el aparato.

### Semántica de `active`

`active` no debe deducirse solo de `power`. Un humidificador puede estar encendido pero inactivo porque ha alcanzado el objetivo, el depósito está vacío o está en pausa.

Regla propuesta:

- Si hay un binary sensor `active` enlazado, `active = sensor.has_state() && sensor.state`.
- Si no hay sensor `active`, `active = false` (desconocido/inactivo), no `power`.
- `power` sigue siendo un enlace independiente.

Este es el comportamiento implementado en `template.humidifier` del prototipo y verificado en hardware real.

## 5. API nativa

### Mensajes

Mensajes protobuf propuestos:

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

### Asignación de IDs

El prototipo usó IDs experimentales **165–167**, pero **no están reservados upstream**. Un PR real debe coordinar IDs nuevos con los maintainers de `aioesphomeapi` y con los responsables de la API de ESPHome. No se deben fusionar IDs experimentales como si estuvieran reservados.

### Superficie de API

- `ListEntities` debe anunciar `HumidifierInfo`.
- `SubscribeStates` debe publicar `HumidifierState`.
- `HumidifierCommand` debe aceptarse desde el cliente.
- `api_connection`, `api_server`, `list_entities`, `subscribe_state`, web server y MQTT necesitan el tratamiento correspondiente si se añade el dominio.

## 6. Mapeo a Home Assistant

Home Assistant ya tiene `humidifier.HumidifierEntity`. La integración de ESPHome necesita:

- crear una entidad `humidifier` a partir de `HumidifierInfo`;
- mapear `on`, `current_humidity`, `target_humidity`, `mode` y `active`;
- calcular `action` así:
  - `off` cuando `on == false`;
  - `idle` cuando `active == false`;
  - `drying` para `device_class=dehumidifier` cuando está activo;
  - `humidifying` en el resto;
- exponer los servicios `turn_on`, `turn_off`, `set_humidity`, `set_mode`.

La integración de HA debe actualizarse en la misma ventana de release que `aioesphomeapi`, porque la versión fijada del cliente no conocerá los mensajes nuevos.

## 7. Configuración de ESPHome

Esquema mínimo propuesto:

```yaml
humidifier:
  - platform: template
    name: "Humidificador del dormitorio"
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

Los enlaces son opcionales cuando el aparato no expone esa parte. `active` es opcional y debe ser un `binary_sensor`.

Reglas de validación:

- `active` requiere `power`.
- `target_humidity` debe ser una entidad number.
- `mode` debe ser una entidad select con las opciones soportadas.
- `min_humidity < max_humidity`; el paso debe dividir el rango.
- Los estados de origen desconocidos o inválidos no deben producir estados inventados.

## 8. Plataformas

### `template.humidifier`

Enlaza entidades existentes y expone un humidificador nativo. Es la plataforma mínima útil y la que se ejercitó en el prototipo.

### `hygrostat`

Controlador experimental en bucle cerrado que enciende/apaga un switch según la humedad. Es útil pero ortogonal; no debe bloquear el primer PR del dominio de entidad. El higrostato del prototipo solo humidifica y rechaza el modo deshumidificador; tiene limitaciones conocidas de timeout.

### MQTT y web server

El soporte MQTT y web server es deseable, pero puede ir después del trabajo de API nativa. El prototipo tiene implementaciones parciales; no están probadas E2E por completo.

## 9. Plan de pruebas

- Tests unitarios del modelo, transiciones de estado y validación.
- Fixtures host para entidades enlazadas, incluida la regresión de `active`.
- Fixtures de compilación ESP32 para IDF y Arduino.
- Test E2E de API nativa con `aioesphomeapi`.
- Test E2E de Home Assistant con una instancia aislada y cliente modificado.
- Verificación en hardware real al menos en un aparato; documentar comandos, modos, interbloqueos y estados observados.
- Tests de regresión para las entidades existentes al añadir el dominio.

## 10. Compatibilidad y despliegue

Un cambio upstream completo abarca cuatro repositorios:

1. `esphome/esphome` — dominio de entidad, API, web/MQTT, tests.
2. `esphome/aioesphomeapi` — mensajes protobuf y API de cliente.
3. `home-assistant/core` — mapeo en la integración de ESPHome.
4. `esphome/esphome-docs` — documentación.

La integración de HA fija `aioesphomeapi`; la versión nueva del cliente debe publicarse y fijarse antes de que HA pueda consumir los mensajes. Por eso un PR de un solo repositorio no basta.

## 11. Proceso upstream

El intento anterior (`esphome/esphome#6678`) se cerró el 30/07/2026. El maintainer que lo cerró dijo que un dominio `humidifier` nuevo necesita coordinación más allá del repositorio de ESPHome (API nativa y Home Assistant) y **un diseño apadrinado por un maintainer primero**. El lugar recomendado para mantenerlo visible es `esphome/feature-requests`; la petición existente es `esphome/feature-requests#1859`.

Secuencia propuesta:

1. Publicar este diseño en `#1859` y pedir un maintainer sponsor.
2. Si hay sponsor, portar el prototipo a la `dev` más reciente y dividir el trabajo en los cuatro PRs anteriores.
3. Reservar los IDs de API antes de publicarlos.
4. Añadir tests y docs en la misma serie.
5. Solo entonces abrir el PR de ESPHome.

Sin sponsor, es probable que el PR se cierre por stale o por estar fuera de alcance.

## 12. Evidencia actual del prototipo

- El fixture host `linked_active` pasa; `active` está enlazado a un binary sensor.
- El E2E aislado de HA pasa con un `aioesphomeapi` modificado.
- Hardware real: Levoit Classic 300S, ESP32, despliegue por OTA; la API reporta `active=True`; HA muestra `humidifying` con 70 % actual, objetivo 75 %, modo `AUTO`.
- Limitaciones: no se han verificado todos los comandos/modos/interbloqueos; hay variantes de hardware; el E2E de MQTT/web está incompleto. Los parches públicos están rebasados sobre ESPHome `dev` en `aab6c12`; el fixture host compila y pasa, incluida la regresión de `active`. El PR upstream sigue necesitando sponsor y reserva de IDs.

## 13. Preguntas abiertas para maintainers

- ¿`active` debe ser un trait obligatorio o un binary sensor enlazado opcional?
- ¿`mode` debe ser string o un enum tipado con opciones por aparato?
- ¿Qué IDs de API están libres y cómo se reservan entre `aioesphomeapi` y ESPHome?
- ¿`hygrostat` debe ser una plataforma separada o formar parte del dominio humidifier?
- ¿Cuál es el orden preferido de despliegue en la integración de HA?

## 14. Seguridad y atribución

Este repositorio está saneado: no hay credenciales, claves privadas, volcados de dispositivo ni secretos de producción. Las instantáneas upstream del prototipo no se publican. Véase `NOTICE.es.md` para licencias y atribución.
