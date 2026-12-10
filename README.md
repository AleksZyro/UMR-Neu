# Useless Mobs Reworked

UMR überarbeitet Minecraft-Mobs und erweitert den tiefen Ozean. UMR Complete enthält ausserdem Repath mit Bossen, Pfaden und Endgame-Ausrüstung.

## Bauen

Verwende ein Java-17-JDK. Gradle lädt die Abhängigkeiten beim ersten Build.

```powershell
.\gradlew.bat build
.\gradlew.bat build -Pumr_edition=core
```

Unter Linux und macOS gelten dieselben Argumente für `./gradlew`.

| Ausgabe | JAR |
| --- | --- |
| UMR Complete | `build/libs/usless_mobs-1.0.0.jar` |
| UMR Core | `build-core/libs/usless_mobs-core-1.0.0.jar` |

## Installieren

Lade UMR Complete oder UMR Core aus den [GitHub-Releases](https://github.com/AleksZyro/UMR-Neu/releases).

Verwende Minecraft 1.20.1 mit Forge 47.4.16, GeckoLib 4.8.4 und TerraBlender 3.0.1.10. Curios und JEI sind optional. Lege genau eine der beiden UMR-JARs in den `mods`-Ordner.

Basis ist [UMR 74b552c](https://github.com/Momik-jpg/UMR/commit/74b552cf8503aee68fa16df275d6cb20caa5ab98). Es gilt [GPL-3.0-only](LICENSE).
