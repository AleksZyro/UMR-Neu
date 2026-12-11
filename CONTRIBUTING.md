# Zu UMR beitragen

## Lokalen Build prüfen

Verwende ein **Java-17-JDK**. Der mitgelieferte Gradle-Wrapper lädt beim ersten Build die festgelegte Gradle-Version und die Projektabhängigkeiten.

```powershell
.\gradlew.bat build
.\gradlew.bat build -Pumr_edition=core
```

Unter Linux und macOS verwendest du `./gradlew` mit denselben Argumenten. Wenn die Abhängigkeiten bereits im Gradle-Cache liegen, funktionieren die Befehle auch mit `--offline`.

Prüfe beide Ausgaben, wenn du geteilten Java-Code, Ressourcen oder den Gradle-Build veränderst. Die erzeugten JARs stehen unter [Selbst bauen](README.md#selbst-bauen).

Beim Build läuft automatisch `verifyUmrJar`. Die Prüfung kontrolliert die Lizenz, Forge- und Mixin-Dateien sowie die Repath-Paketierung der gewählten Ausgabe.

## Im Spiel prüfen

```powershell
.\gradlew.bat runClient
.\gradlew.bat runClient -Pumr_edition=core
```

Die Entwicklungsprofile speichern Welten und Einstellungen separat. Complete verwendet `run/`, Core verwendet `run-core/`. Bei Gameplay- oder Ressourcenänderungen beschreibe im Pull Request kurz, was du im Spiel geprüft hast. Bei Complete ist auch relevant, ob Repath aktiv war.

## Fehler melden

Gib die UMR-Ausgabe, die Minecraft- und Forge-Version sowie die Schritte zum Nachstellen an. Bei einem Absturz hilft der relevante Abschnitt aus `latest.log` oder dem Crash-Report. [Vorlage für Fehlermeldungen](https://github.com/AleksZyro/UMR-Neu/issues/new?template=bug_report.md)
