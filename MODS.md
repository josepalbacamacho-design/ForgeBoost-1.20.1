# Inventario y dependencias

## Cliente

| Mod | Función | Dependencias / notas |
|---|---|---|
| Embeddium | Renderizado y FPS | No usar con Sodium, Rubidium u OptiFine |
| Cloth Config API | Biblioteca de configuración | Forge 1.20.1; se conserva como biblioteca del pack |
| OptiCore | Panel y configuración de optimizaciones | Solo cliente; Forge 1.20.1 |
| RetroIris | Compatibilidad/optimización de shaders | Embeddium; el cargador de shaders se instala aparte |
| ShadowLOD | LOD de entidades, sombras y renderizado | Cliente y servidor; Embeddium/Oculus opcionales |
| Entity Culling | Oculta entidades no visibles | Solo cliente |
| Cull Leaves | Renderizado eficiente de hojas | Requiere MidnightLib |
| ImmediatelyFast | Optimiza GUI, partículas y renderizado inmediato | Solo cliente |
| Dynamic FPS | Reduce consumo cuando la ventana no está activa | Solo cliente |
| FPS Reducer | Reduce FPS/CPU cuando no hay actividad | Solo cliente; se solapa con Dynamic FPS, sin dependencia obligatoria |
| BadOptimizations | Ajustes generales de cliente | Solo cliente |
| Remove Reloading Screen | Evita pantalla de recarga innecesaria | Solo cliente |
| Fast IP Ping | Evita búsquedas DNS inversas al hacer ping | Solo cliente; sin dependencias |
| LightSpeedRe | Caché y carga concurrente de recursos para acelerar el arranque | Solo cliente; sin dependencias |
| Saturn | Optimización de memoria y asignaciones | Cliente y servidor |

## Cliente y servidor

| Mod | Función | Dependencias / notas |
|---|---|---|
| ModernFix | Memoria, carga y correcciones | Instalar en ambos lados |
| FerriteCore | Reduce uso de memoria | Instalar en ambos lados |
| Memory Leak Fix | Corrige fugas de memoria conocidas | Forge 1.20.1 |
| Clumps | Agrupa orbes de experiencia | Ambos lados |
| FastFurnace | Optimiza hornos | Requiere Placebo |
| FastWorkbench | Optimiza mesas de trabajo | Requiere Placebo |
| Placebo | Biblioteca de FastFurnace/FastWorkbench | Dependencia |
| OptiLoad | Cachea partes lentas del arranque y carga | Cliente y servidor |
| Smooth Boot (Reloaded) | Ajusta hilos/prioridades durante la carga | Forge 1.20.1; cliente y servidor opcionales |
| ShadowLOD | Reduce coste de LOD y sombras | Cliente y servidor |

## Solo servidor

| Mod | Función | Dependencias / notas |
|---|---|---|
| Radium | Optimización de lógica/ticks | No combinar con Canary |
| ServerCore | Optimización de ticks y rendimiento del servidor | Sin dependencias |
| AI Improvements | Optimiza la IA y reduce coste de entidades | Servidor |
| Alternate Current | Optimiza redstone | Servidor |
| Let Me Despawn | Reduce entidades persistentes innecesarias | Requiere Almanac |
| Almanac | Biblioteca de Let Me Despawn | Dependencia |
| Ksyxis | Optimiza carga inicial de chunks | Probar primero en mundos existentes |

## Bibliotecas

- **Kotlin for Forge:** compatibilidad opcional para mods Kotlin.
- **MidnightLib:** necesaria para Cull Leaves.
- **Placebo:** necesaria para FastFurnace y FastWorkbench.

## Fuera por conflicto o falta de verificación

- Sodium Extra, Reese's Sodium Options, Rubidium y OptiFine: no se combinan con Embeddium en este pack.
- Canary: no se combina con Radium.
- NoisiumForked y Monkism Accelerated: sin build Forge 1.20.1 oficial y verificable para este conjunto.
- VoidEngine y sus dependencias KubeJS, Architectury API y Rhino: retirados por decisión del pack.
- Oculus, ForgeGGTU y Packet Fixer: retirados por decisión del pack.
- Entity Culling y Memory Leak Fix ya están incluidos una sola vez; no volver a agregarlos.

## Revisión de solapamientos

FPS Reducer y Dynamic FPS realizan throttling cuando el cliente está inactivo. Se incluyen porque FPS Reducer fue solicitado explícitamente, pero conviene configurar umbrales coherentes y retirar uno si el usuario observa comportamiento duplicado. Smooth Boot Reloaded, OptiLoad y LightSpeedRe actúan principalmente en carga/arranque y no reemplazan al renderizador Embeddium; no declaran incompatibilidad dura entre sí en sus metadatos oficiales.
