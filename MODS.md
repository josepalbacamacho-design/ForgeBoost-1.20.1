# Inventario y dependencias

## Cliente

| Mod | Función | Dependencias / notas |
|---|---|---|
| Embeddium | Renderizado y FPS | No usar con Sodium, Rubidium u OptiFine |
| Cloth Config API | Biblioteca de configuración para mods compatibles | Solo cliente en este pack; Forge 1.20.1 |
| OptiCore | Panel y configuración centralizada de optimizaciones | Solo cliente; Forge 1.20.1 |
| RetroIris | Backports de Iris/Sodium y optimizaciones de shaders | Oculus + Embeddium; solo cliente |
| ShadowLOD | LOD de entidades, sombras y renderizado | Cliente y servidor; Embeddium/Oculus opcionales |

| Entity Culling | Oculta entidades no visibles | Solo cliente; no afecta la simulación del servidor |
| ImmediatelyFast | Optimiza GUI, partículas y renderizado inmediato | Solo cliente |
| Dynamic FPS | Reduce consumo cuando la ventana no está activa | Solo cliente |
| BadOptimizations | Ajustes generales de cliente | Solo cliente |
| Cull Leaves | Renderizado eficiente de hojas | MidnightLib |
| Remove Reloading Screen | Evita pantalla de recarga innecesaria | Solo cliente |
| Saturn | Optimización de memoria y reducción de asignaciones | Cliente y servidor |
| Oculus (opcional) | Shaders | Embeddium; solo cliente |
| GGTU (opcional) | Upscaling/frame generation con shaders | Embeddium + Oculus; solo cliente |

## Cliente y servidor

| Mod | Función | Dependencias / notas |
|---|---|---|
| ModernFix | Memoria, carga y correcciones | Instalar en ambos lados |
| FerriteCore | Reduce uso de memoria | Instalar en ambos lados |
| Clumps | Agrupa orbes de experiencia | Ambos lados |
| FastFurnace | Optimiza hornos | Placebo |
| FastWorkbench | Optimiza mesas de trabajo | Placebo |
| Placebo | Biblioteca para los dos mods anteriores | Dependencia |
| Packet Fixer | Corrige paquetes demasiado grandes | Validar con el servidor concreto |
| OptiLoad | Cachea partes lentas del arranque y carga | Cliente y servidor; Forge 47+ |

## Solo servidor

| Mod | Función | Dependencias / notas |
|---|---|---|
| Radium | Optimización de lógica/ticks | No combinar con Canary |
| AI Improvements | Optimiza la IA y reduce coste de entidades | Solo servidor; también funciona en singleplayer |
| Alternate Current | Optimiza redstone | Servidor |
| Let Me Despawn | Reduce entidades persistentes innecesarias | Almanac |
| Almanac | Biblioteca de Let Me Despawn | Dependencia |
| Ksyxis | Optimiza carga inicial de chunks | Añadir solo después de probar mundos existentes |

## Bibliotecas

- **Kotlin for Forge:** incluida como dependencia opcional de compatibilidad para mods Kotlin; no es necesaria para todo el núcleo.
- **MidnightLib:** necesaria para Cull Leaves.

## Fuera por conflicto o falta de verificación

- Sodium Extra y Reese's Sodium Options: pertenecen al ecosistema Sodium y no tienen build Forge 1.20.1 válida para este pack.
- Rubidium y OptiFine: no se combinan con Embeddium.
- Canary: no se combina con Radium.
- NoisiumForked y Monkism Accelerated: no se incluyen sin una build Forge 1.20.1 oficial y verificable.
- VoidEngine, KubeJS, Architectury API y Rhino fueron retirados del pack.
