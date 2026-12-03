# Camino upstream

## Estado actual

- ESPHome `dev` (comprobado en `aab6c12`, versión `2027.1.0-dev`) **no** tiene el dominio `humidifier`.
- Los parches de este repositorio están rebasados sobre las ramas de desarrollo actuales y aplican limpios, pero **no** están upstream.
- El PR upstream anterior, `esphome/esphome#6678`, se cerró el 30/07/2026.
- El maintainer que lo cerró dijo que un dominio `humidifier` nuevo necesita coordinación con la API nativa y Home Assistant, y **un diseño apadrinado por un maintainer primero**.
- La feature request existente es `esphome/feature-requests#1859` — “Add humidifier component”.

## Lo que no hay que hacer

No abras un PR a `esphome/esphome` que contenga solo este prototipo o el arreglo de `active`. Se cerrará: el dominio no está en upstream, los IDs de API no están reservados y el cliente de HA no está actualizado.

## Secuencia propuesta

1. **Reactivar `#1859`** con una propuesta de diseño concisa y un enlace a este repositorio. Pide explícitamente un maintainer sponsor.
2. **Conseguir el acuerdo del sponsor** sobre el modelo de entidad, los IDs de API y la división por repositorios.
3. **Usa los parches rebasados** de este repositorio como punto de partida; vuelve a comprobarlos contra las cabeceras de rama antes de abrir un PR.
4. **Dividir el trabajo**:
   - núcleo/API/web/MQTT de ESPHome + tests;
   - protobuf/cliente de `aioesphomeapi`;
   - integración de ESPHome en Home Assistant;
   - `esphome-docs`.
5. **Reservar los IDs de API** con los maintainers de `aioesphomeapi`; no publiques IDs experimentales como definitivos.
6. **Añadir tests y docs** antes de pedir revisión.
7. **Abrir el PR de ESPHome** solo cuando el sponsor y la coordinación de IDs estén en marcha.

## Borrador de comentario para #1859

> Tengo un prototipo funcional de un dominio `humidifier` nativo para ESPHome, con una plataforma template que enlaza entidades existentes de potencia, humedad, objetivo y modo, y un binary sensor `active` opcional. Está probado en host, en una instancia aislada de Home Assistant con un `aioesphomeapi` modificado y en un Levoit Classic 300S real por OTA.
>
> El diseño está en `DESIGN.md` de este repositorio: modelo de entidad, mensajes protobuf propuestos, mapeo a HA, semántica de `active` y despliegue en cuatro repositorios. El PR anterior (#6678) se cerró porque esto necesita un diseño apadrinado por un maintainer y coordinación de API/HA. ¿Habría algún maintainer dispuesto a apadrinar la discusión de diseño? Puedo dividir la implementación en PRs de ESPHome, `aioesphomeapi`, HA y docs cuando se acuerden el modelo y los IDs.

## Notas

- Este repositorio no es un repositorio oficial de ESPHome.
- Los parches del prototipo están rebasados sobre las ramas de desarrollo actuales; vuelve a comprobar los commits base antes de abrir un PR.
- El repositorio público está saneado; las instantáneas y los datos del dispositivo del prototipo privado no se incluyen.
