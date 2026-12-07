# Neos Colony AutoRestart – Projektstatus

Stand **07.12.2026** · **Aktiv**

Windows-Clienthilfe zum kontrollierten Neustart nach einem bestätigten AutoModpack-Update.

## Repository und Entwicklungszweige

- [Matzenko/Neos-Colony-AutoRestart](https://github.com/Matzenko/Neos-Colony-AutoRestart/tree/main) · `main` · Quell-/Dokumentationsstand `735291e5c18d` · sichtbare Tags v1.0.1, v1.0.0

## Versionsstand

- Aktuell geprüft oder dokumentiert · Öffentlich v1.0.1, lokal dokumentierter späterer Kandidat 1.0.2-rc.1
- Rückfall · Öffentlich v1.0.0
- Produktiv · Aktuell installierte Client-JAR nicht erneut bestätigt.

## Funktionsumfang und Architektur

NeoForge-Listener ordnet den RestartScreen dem tatsächlich abgeschlossenen AutoModpack-Update zu. Externer Windows-Helfer wartet auf das Ende der JVM und startet dieselbe Installation einmal mit ihrem ursprünglichen Startkontext.

## Entscheidungen und relevante Fehler

Kein Neustart bei normalem Beenden. Kein automatischer Serverbeitritt aus diesem Mechanismus. Vor Erstverteilung kann die neue Mod naturgemäß noch nicht im laufenden Client arbeiten. Die GUI-Anpassung beobachtet auch einen im Ereignis ersetzten RestartScreen.

## Hardware und Umgebung

Die Anforderungen stehen bei den Build- und Laufzeitverfahren. Weitere standortspezifische Voraussetzungen sind bisher nicht belegt.

## Build, Test, Installation und Rückfall

Windows x64, Java 21, Minecraft 1.21.1, NeoForge 21.1.251 und exakt AutoModpack 4.0.6. `build.ps1`, `src` und `docs/DISTRIBUTION.md` im Quellrepository. Client distribution über den separaten AutoModpack-Hostbestand prüfen und gegebenenfalls ersten Neustart manuell einplanen.

## Bestätigter Teststand

Separater Hostordner wurde mit Original-AutoModpack getestet. Ältere Windows-Abnahmen dokumentieren kontrollierte Neustarts. Spätere personalisierte Starter-Integration ist ein eigener, separat zu prüfender Ablauf.

## Schutz und Veröffentlichungen

Vollständigen Quellcode, Git-Historie, Ressourcen und unintegrierte Änderungen erhalten. Nur erfolgreich geprüfte Pakete gemäß Projektfreigabe bereitstellen. Produktive Welten und Original-JARs bleiben geschützt. Windows-Startkontext, offizielle AutoModpack-JAR und Clientschutz erhalten.

## Offene Arbeiten

Die aktuell verteilte Version und vollständigen Ablauf vom echten Download bis zur wiederaufgenommenen Launcher-Sitzung bei Bedarf abgleichen.

## Maßgebliche Quellen

`README.md`, `CHANGELOG.md`, `build.ps1`, `docs/DISTRIBUTION.md`.
