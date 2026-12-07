# ForgeBoost 1.20.1

Modpack público de **rendimiento para Minecraft Java 1.20.1 + Forge**, diseñado para mejorar los FPS y los tiempos de carga en el cliente, y reducir el coste de ticks, entidades y red en el servidor.

## Instalación

Descarga el archivo [`ForgeBoost-1.0.0.mrpack`](./ForgeBoost-1.0.0.mrpack) y ábrelo con un launcher compatible con Modrinth. El paquete físico contiene los 32 JAR, incluidos **VoidEngine**, **KubeJS**, **Architectury API** y **Rhino**. También se conserva `modrinth.index.json` como manifiesto reproducible. El pack requiere **Minecraft 1.20.1**, **Forge 47.x** y **Java 17**.

Los mods marcados como `client` no deben copiarse al servidor dedicado. Los marcados como `server` no deben copiarse al cliente. El manifiesto ya declara estas restricciones mediante `env.client` y `env.server`.

## Núcleo incluido

- **Cliente/FPS:** Embeddium, TexTrue's Embeddium Options, ImmediatelyFast, Entity Culling, Cull Leaves, Dynamic FPS, BadOptimizations, BetterF3, Remove Reloading Screen y VoidEngine.
- **Memoria y carga:** ModernFix y FerriteCore. AllTheLeaks queda como complemento externo recomendado.
- **Servidor/TPS:** Radium, Alternate Current, Clumps, FastFurnace, FastWorkbench, Mobtimizations, Let Me Despawn, Ksyxis y Packet Fixer.
- **Compatibilidad:** Placebo, MidnightLib, Almanac, CoroUtil, Cloth Config API y Kotlin for Forge según el mod que los necesite.
- **Dependencias de VoidEngine:** KubeJS, Architectury API y Rhino se incluyen obligatoriamente en el cliente.
- **Shaders opcionales:** Oculus + GGTU. Se basan en Embeddium y solo se instalan en el cliente.

## Decisiones de compatibilidad

- No se incluyen **Sodium Extra** ni **Reese's Sodium Options**: no tienen una versión Forge 1.20.1 válida para esta base. Se usa **TexTrue's Embeddium Options**.
- No mezclar **Embeddium** con Sodium, Rubidium u OptiFine.
- No mezclar **Radium** con Canary. Este pack elige Radium para la optimización de lógica del servidor.
- **Oculus** y **GGTU** son opcionales. Si se activan, deben instalarse juntos con Embeddium y solo en el cliente.
- **FastFurnace** y **FastWorkbench** requieren **Placebo**.
- **Cull Leaves** requiere **MidnightLib**.
- **Let Me Despawn** requiere **Almanac**.
- **Mobtimizations** requiere **CoroUtil**.
- **BetterF3** requiere **Cloth Config API**.

## Mods examinados pero no incluidos en el núcleo

**Noisium/NoisiumForked** y **Monkism Accelerated** no se incluyen todavía porque no pude verificar un archivo oficial descargable y sus dependencias. **VoidEngine** sí se añadió al manifiesto como mod de cliente con su archivo Forge 1.20.1 oficial. **Adaptive Optimization** y **AllTheLeaks** tienen archivos Forge 1.20.1 en CurseForge; sus enlaces y dependencias están documentados en `EXTERNAL-MODS.md`, mientras Adaptive Optimization se mantiene fuera del núcleo hasta hacer una prueba de regresión con el pack completo.

## Pruebas recomendadas

1. Probar primero el cliente sin shaders y medir FPS medios, 1% low y tiempo de carga.
2. Probar el servidor con `/forge tps` o Spark y una escena con aldeanos, redstone y generación de chunks.
3. Activar Oculus + GGTU solo después de validar el núcleo.
4. Si aparece un crash, retirar primero el último mod añadido y revisar `logs/latest.log` y el primer `Caused by` del crash report.

## Fuentes

Las versiones y hashes del manifiesto se obtuvieron de la API oficial de Modrinth. La auditoría detallada queda en `audit-data.json`; las decisiones de compatibilidad están explicadas en `MODS.md`.
