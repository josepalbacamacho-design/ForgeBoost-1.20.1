# ForgeBoost 1.20.1

Modpack público de **rendimiento para Minecraft Java 1.20.1 + Forge**, diseñado para mejorar los FPS y tiempos de carga del cliente y reducir el coste de ticks, entidades y red en el servidor.

## Instalación

Descarga [`ForgeBoost-1.0.0.mrpack`](./ForgeBoost-1.0.0.mrpack) y ábrelo con un launcher compatible con Modrinth. El paquete contiene **33 JAR** y el shader **§lE-LITEshaders5.1.5.zip** dentro de `mods/`, junto al resto de archivos. El shader se puede mover manualmente a la carpeta de shaders del launcher.

Requiere **Minecraft 1.20.1**, **Forge 47.x** y **Java 17**. Los mods marcados como `client` no deben copiarse al servidor dedicado; los marcados como `server` no deben copiarse al cliente. El manifiesto declara estas restricciones en `env.client` y `env.server`.

## Núcleo incluido

- **FPS/renderizado:** Embeddium, ImmediatelyFast, Entity Culling, Cull Leaves, Dynamic FPS, FPS Reducer, BadOptimizations, Remove Reloading Screen, OptiCore, RetroIris, ShadowLOD, Fast IP Ping y Saturn.
- **Carga/arranque:** ModernFix, OptiLoad, Smooth Boot (Reloaded), LightSpeedRe, FerriteCore y Memory Leak Fix.
- **Servidor/TPS:** ServerCore, Radium, AI Improvements, Alternate Current, Clumps, FastFurnace, FastWorkbench, Let Me Despawn, Ksyxis, ShadowLOD y Saturn.
- **Bibliotecas:** Cloth Config API, MidnightLib, Placebo, Almanac y Kotlin for Forge.
- **Shaders:** Oculus y ForgeGGTU no forman parte del pack. RetroIris permanece como complemento opcional de Embeddium; el cargador de shaders se instala aparte.

## Decisiones de compatibilidad

- No se mezclan **Embeddium** con Sodium, Rubidium u OptiFine.
- No se mezclan **Radium** y Canary.
- **FastFurnace** y **FastWorkbench** requieren **Placebo**; **Cull Leaves** requiere **MidnightLib**; **Let Me Despawn** requiere **Almanac**.
- **FPS Reducer** y **Dynamic FPS** se solapan al reducir el consumo cuando el cliente está inactivo. FPS Reducer se añadió por solicitud explícita; si ambos throttling resultan redundantes, se puede desactivar uno desde su configuración.
- **Smooth Boot Reloaded**, **OptiLoad** y **LightSpeedRe** optimizan la carga desde mecanismos diferentes. Sus metadatos Forge 1.20.1 no declaran incompatibilidades duras ni dependencias obligatorias entre ellos.
- Entity Culling, Memory Leak Fix y el resto de mods aparecen una sola vez; no se duplican archivos ni proyectos.

## Mods examinados pero no incluidos

**Noisium/NoisiumForked**, **Monkism Accelerated**, **VoidEngine**, **Adaptive Optimization** y **AllTheLeaks** permanecen fuera del núcleo actual por conflicto, falta de verificación completa o necesidad de una prueba de regresión adicional. Oculus, ForgeGGTU y Packet Fixer fueron retirados por decisión del pack.

## Pruebas recomendadas

1. Probar primero el cliente sin shaders y medir FPS medios, 1% low y tiempo de arranque.
2. Probar el servidor con `/forge tps` o Spark en una escena con aldeanos, redstone y generación de chunks.
3. Configurar FPS Reducer y Dynamic FPS para evitar dos umbrales de inactividad contradictorios.
4. Si aparece un crash, retirar primero el último mod añadido y revisar `logs/latest.log` y el primer `Caused by` del crash report.

## Fuentes

Las versiones y hashes del manifiesto se obtuvieron de la API oficial de Modrinth. La auditoría detallada está en `audit-data.json`; el inventario y las decisiones de compatibilidad están en `MODS.md`; la investigación de los candidatos añadidos está en `RESEARCH-PERFORMANCE-2026-12-21.md`.
