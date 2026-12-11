<div align="center">
  <img src=".github/assets/umr-cover.jpg" width="400" height="400" alt="UMR-Motiv mit gekröntem Schleim, Axolotl, Spinne und Oktopus">
  <h1>Useless Mobs Reworked</h1>
  <p>Übersehene Minecraft-Mobs bekommen neue Fähigkeiten und Beute. Im Deep Ocean warten Walruinen, versunkene Knochenruinen und Riesenkalmare.</p>
  <p><strong>Minecraft Java 1.20.1</strong> · <strong>Forge 47.4.16</strong> · <strong>Java 17</strong></p>
  <p>
    <a href="https://github.com/AleksZyro/UMR-Neu/releases/tag/v1.0.0-alpha.4"><img src=".github/assets/alpha-4-download.png" width="232" height="50" alt="Alpha 4 herunterladen"></a>
  </p>
  <p>
    <a href="#installieren">Installieren</a>
    · <a href="#selbst-bauen">Selbst bauen</a>
    · <a href="CONTRIBUTING.md">Mitwirken</a>
    · <a href="https://github.com/AleksZyro/UMR-Neu/issues/new?template=bug_report.md">Fehler melden</a>
  </p>
</div>

---

## Wähle deine Ausgabe

| Ausgabe | Was dich erwartet | Alpha-4-Download |
| --- | --- | --- |
| **UMR Complete** | Die überarbeiteten Mobs und der Deep Ocean. Dazu kommt **Repath** mit Bossen, Pfaden und Endgame-Ausrüstung. | [Complete-JAR](https://github.com/AleksZyro/UMR-Neu/releases/download/v1.0.0-alpha.4/usless_mobs-1.0.0.jar) |
| **UMR Core** | Die überarbeiteten Mobs und der Deep Ocean, ohne Repath. | [Core-JAR](https://github.com/AleksZyro/UMR-Neu/releases/download/v1.0.0-alpha.4/usless_mobs-core-1.0.0.jar) |

In Complete ist das eingebaute Datenpaket **UMR Repath** für neue Welten standardmässig aktiv. Du kannst es beim Erstellen einer Welt unter **Datenpakete** abschalten.

## Installieren

1. Starte ein Profil für Minecraft **1.20.1** mit Forge **47.4.16**.
2. Lege **GeckoLib 4.8.4** und **TerraBlender 3.0.1.10** in den `mods`-Ordner. **Curios** und **JEI** sind optional.
3. Lege genau **eine** der beiden UMR-JARs in denselben Ordner und starte das Spiel.

Alpha 4 ist ein Vorabrelease. Die SHA-256-Prüfsummen stehen bei den [Release-Dateien](https://github.com/AleksZyro/UMR-Neu/releases/tag/v1.0.0-alpha.4).

## Selbst bauen

Verwende ein **Java-17-JDK**. Beim ersten Build lädt der Gradle-Wrapper die Abhängigkeiten.

```powershell
.\gradlew.bat build
.\gradlew.bat build -Pumr_edition=core
```

Unter Linux und macOS verwendest du `./gradlew` mit denselben Argumenten.

| Ausgabe | Lokale JAR |
| --- | --- |
| Complete | `build/libs/usless_mobs-1.0.0.jar` |
| Core | `build-core/libs/usless_mobs-core-1.0.0.jar` |

## Team und Lizenz

UMR wird von **Andrin Maag** und **Aleksandar Nikolic** entwickelt. [Momik-jpg](https://github.com/Momik-jpg) · [AleksZyro](https://github.com/AleksZyro)

Dieses Repo basiert auf der [ursprünglichen UMR-Version](https://github.com/Momik-jpg/UMR/commit/74b552cf8503aee68fa16df275d6cb20caa5ab98) und steht unter [GPL-3.0-only](LICENSE).
