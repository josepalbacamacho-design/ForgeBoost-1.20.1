# Investigación de rendimiento — 2026-12-21

## Candidatos añadidos

### FPS Reducer 1.20.1-2.5.1

- Fuente oficial: [Modrinth](https://modrinth.com/mod/fps-reducer)
- Archivo: `FpsReducer2-forge-1.20.1-2.5.1.jar`
- Proyecto `iZ10HXDj`; versión `UfMtCXs7`; Forge 1.20.1.
- Cliente requerido; servidor no compatible; sin dependencias obligatorias.
- Reduce FPS y uso de CPU/GPU cuando la ventana está inactiva o no hay interacción.
- Solapamiento: Dynamic FPS ya hace throttling de inactividad. No se detectó incompatibilidad dura en metadatos; conviene configurar umbrales coherentes o desactivar uno si ambos resultan redundantes.
- SHA-1: `4920a2e1d17090007179a568181624847fba0993`.

### Smooth Boot (Reloaded) mc1.20.1-0.0.4

- Fuente oficial: [Modrinth](https://modrinth.com/mod/smooth-boot-reloaded)
- Archivo: `smoothboot(reloaded)-mc1.20.1-0.0.4.jar`
- Proyecto `z53V2L4P`; versión `HkfL3iGO`; Forge 1.20.1.
- Compatible con cliente y servidor; metadatos sin dependencias obligatorias.
- Ajusta cantidad y prioridad de hilos durante la carga para evitar saturación de CPU.
- OptiLoad y LightSpeedRe también mejoran carga/arranque, pero operan en mecanismos diferentes.
- SHA-1: `3fd79132dba444bd109b5de4ad75dee06a48e130`.

### LightSpeedRe 1.20.1-2.0.16

- Fuente oficial: [Modrinth](https://modrinth.com/mod/lightspeedre)
- Archivo: `lightspeed-1.20.1-2.0.16.jar`
- Proyecto `niZHUKxZ`; versión `jtsBPwOf`; Forge 1.20.1.
- Cliente requerido; servidor no compatible; sin dependencias obligatorias.
- Conserva caché de recursos y carga concurrente para acelerar el arranque; no reintroduce optimizaciones de model baking ya presentes en Minecraft 1.20.1.
- SHA-1: `fc6f8b90201b5f926d3820a69973cffe1058a32d`.

## Fuentes previamente verificadas

- [Fast IP Ping — CurseForge](https://www.curseforge.com/minecraft/mc-mods/fast-ip-ping): cliente, Forge, sin requisitos extra.
- [ServerCore — Modrinth](https://modrinth.com/mod/servercore): Forge 1.20.1, versión 1.5.2+1.20.1, servidor requerido.
- [Memory Leak Fix — Modrinth](https://modrinth.com/mod/memoryleakfix): Forge 1.20.1, versión 1.1.5.
- [Entity Culling — Modrinth](https://modrinth.com/mod/entityculling): ya presente una sola vez; no se duplica.

## Criterio y resultado

Se añadieron solo archivos con versión Forge 1.20.1 verificable, hashes calculados localmente, entornos compatibles y ninguna dependencia obligatoria nueva. Se descartaron duplicados del renderizador Embeddium, culling Entity Culling, memoria ModernFix/FerriteCore, throttling Dynamic FPS como sustituto de FPS Reducer y optimización de servidor Radium/ServerCore.

No se encontró una incompatibilidad dura declarada entre los tres candidatos nuevos y el inventario actual. Se requiere prueba de regresión en cliente y servidor, especialmente por el solapamiento FPS Reducer/Dynamic FPS y la posible interacción de Smooth Boot Reloaded con otros optimizadores de arranque.
