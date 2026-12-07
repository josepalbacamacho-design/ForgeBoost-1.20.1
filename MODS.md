# Inventario y dependencias

## Cliente

| Mod | Función | Dependencias / notas |
|---|---|---|
| Embeddium | Renderizado y FPS | No usar con Sodium, Rubidium u OptiFine |
| TexTrue's Embeddium Options | Menús y opciones de Embeddium | Reemplaza Sodium Extra/Reese's Sodium Options |
| Entity Culling | Oculta entidades no visibles | Solo cliente; no afecta la simulación del servidor |
| ImmediatelyFast | Optimiza GUI, partículas y renderizado inmediato | Solo cliente |
| Dynamic FPS | Reduce consumo cuando la ventana no está activa | Solo cliente |
| BadOptimizations | Ajustes generales de cliente | Solo cliente |
| Cull Leaves | Renderizado eficiente de hojas | MidnightLib |
| BetterF3 | HUD F3 configurable | Cloth Config API |
| Remove Reloading Screen | Evita pantalla de recarga innecesaria | Solo cliente |
| VoidEngine | Optimización experimental de motor para hardware antiguo | Solo cliente; requiere KubeJS, Architectury API y Rhino; probar por separado por posible solapamiento |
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
| Mobtimizations (opcional) | Reduce coste de IA de entidades | CoroUtil; probar con mods que alteren IA |
| CoroUtil (opcional) | Biblioteca de Mobtimizations | Dependencia |

## Solo servidor

| Mod | Función | Dependencias / notas |
|---|---|---|
| Radium | Optimización de lógica/ticks | No combinar con Canary |
| Alternate Current | Optimiza redstone | Servidor |
| Let Me Despawn | Reduce entidades persistentes innecesarias | Almanac |
| Almanac | Biblioteca de Let Me Despawn | Dependencia |
| Ksyxis | Optimiza carga inicial de chunks | Añadir solo después de probar mundos existentes |

## Bibliotecas

- **Cloth Config API:** necesaria para BetterF3; también es opcional para otros mods.
- **Kotlin for Forge:** incluida como dependencia opcional de compatibilidad para mods Kotlin; no es necesaria para todo el núcleo.
- **MidnightLib:** necesaria para Cull Leaves.
- **VoidEngine:** requiere obligatoriamente **KubeJS 2001.6.5-build.26**, **Architectury API 9.2.14** y **Rhino 2001.2.3-build.10** en el cliente.

## Fuera por conflicto o falta de verificación

- Sodium Extra y Reese's Sodium Options: pertenecen al ecosistema Sodium y no tienen build Forge 1.20.1 válida para este pack.
- Rubidium y OptiFine: no se combinan con Embeddium.
- Canary: no se combina con Radium.
- NoisiumForked y Monkism Accelerated: no se incluyen sin una build Forge 1.20.1 oficial y verificable.
- VoidEngine sí está incluido, pero debe probarse en aislamiento porque es una optimización experimental y puede solaparse con otros mods de cliente.
