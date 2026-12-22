# ForgeBoost 1.20.1

Modpack público de **rendimiento para Minecraft Java 1.20.1 + Forge**, diseñado para mejorar los FPS y los tiempos de carga en el cliente, y reducir el coste de ticks, entidades y red en el servidor.

## Instalación

Descarga el archivo [`ForgeBoost-1.0.0.mrpack`](./ForgeBoost-1.0.0.mrpack) y ábrelo con un launcher compatible con Modrinth. El paquete físico contiene los 30 JAR, incluidos **AI Improvements** y **Saturn**. También incluye opcionalmente el shader **§lE-LITEshaders5.1.5.zip** directamente en `mods/`, junto a los JAR, para que cada usuario pueda moverlo a la carpeta de shaders de su launcher. También se conserva `modrinth.index.json` como manifiesto reproducible. El pack requiere **Minecraft 1.20.1**, **Forge 47.x** y **Java 17**.

Los mods marcados como `client` no deben copiarse al servidor dedicado. Los marcados como `server` no deben copiarse al cliente. El manifiesto ya declara estas restricciones mediante `env.client` y `env.server`.

## Núcleo incluido

- **Cliente/FPS:** Embeddium, Cloth Config API, OptiCore, RetroIris, ShadowLOD, Fast IP Ping, ImmediatelyFast, Entity Culling, Cull Leaves, Dynamic FPS, BadOptimizations, Remove Reloading Screen y Saturn.
- **Memoria y carga:** ModernFix, FerriteCore, Memory Leak Fix y Saturn. AllTheLeaks queda como complemento externo recomendado.
- **Servidor/TPS:** OptiLoad, ShadowLOD, ServerCore, AI Improvements, Radium, Alternate Current, Clumps, FastFurnace, FastWorkbench, Let Me Despawn, Ksyxis y Packet Fixer.
- **Compatibilidad:** Placebo, MidnightLib, Almanac y Kotlin for Forge según el mod que los necesite.
- **Shaders:** Oculus y ForgeGGTU fueron retirados del pack. RetroIris permanece como complemento opcional de Embeddium, pero sus funciones de shaders requieren instalar un cargador compatible aparte.

## Decisiones de compatibilidad

- No se incluyen **Sodium Extra** ni **Reese's Sodium Options**: no tienen una versión Forge 1.20.1 válida para esta base. Se incluye **Cloth Config API** como biblioteca de configuración para mods compatibles. **RetroIris** es un complemento de Oculus + Embeddium y **ShadowLOD** optimiza sombras y LOD.
- No mezclar **Embeddium** con Sodium, Rubidium u OptiFine. Oculus y ForgeGGTU ya no forman parte del núcleo.
- No mezclar **Radium** con Canary. Este pack elige Radium para la optimización de lógica del servidor.
- **FastFurnace** y **FastWorkbench** requieren **Placebo**. **RetroIris** no sustituye por sí solo a Oculus; para shaders necesita un cargador compatible.
- **Cull Leaves** requiere **MidnightLib**.
- **Let Me Despawn** requiere **Almanac**.

## Mods examinados pero no incluidos en el núcleo

**Noisium/NoisiumForked**, **Monkism Accelerated** y **VoidEngine** no se incluyen en el núcleo actual. **Adaptive Optimization** y **AllTheLeaks** tienen archivos Forge 1.20.1 en CurseForge; sus enlaces y dependencias están documentados en `EXTERNAL-MODS.md`, mientras Adaptive Optimization se mantiene fuera del núcleo hasta hacer una prueba de regresión con el pack completo.

## Pruebas recomendadas

1. Probar primero el cliente sin shaders y medir FPS medios, 1% low y tiempo de carga.
2. Probar el servidor con `/forge tps` o Spark y una escena con aldeanos, redstone y generación de chunks.
3. Activar Oculus + GGTU solo después de validar el núcleo.
4. Si aparece un crash, retirar primero el último mod añadido y revisar `logs/latest.log` y el primer `Caused by` del crash report.

## Fuentes

Las versiones y hashes del manifiesto se obtuvieron de la API oficial de Modrinth. La auditoría detallada queda en `audit-data.json`; las decisiones de compatibilidad están explicadas en `MODS.md`.
