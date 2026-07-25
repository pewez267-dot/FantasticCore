# Fantastic Core

Mod server-side para Minecraft Forge 1.20.1: mundos dinámicos, teletransporte y gestión segura de dimensiones.

## Build

Requiere JDK 17. El workflow de GitHub Actions usa Gradle 8.8, porque ForgeGradle 6.x no soporta Gradle 9.x.

```bash
gradle build
```

El jar aparece en `build/libs/`.

## Estado

Este repositorio fue creado automáticamente para separar Fantastic Core del repositorio Rangos. La implementación auditada debe entrar aquí antes de publicar un release: no voy a etiquetar un jar que no haya pasado compilación real.
