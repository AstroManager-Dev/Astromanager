# DwarfAlp – Reuse-First-Evaluierung
Stand: 2026-11-26. Status: vorgeschlagen, nicht implementiert. Nutzerauftrag: Evaluierung dokumentieren.

## Quellen
- https://github.com/acocalypso/dwarfAlp
- https://acocalypso.github.io/dwarfAlp/
- Upstream README, pyproject.toml, Entwicklerleitfaden und API Observatory als Referenzen; exakter Upstream-Commit und Lizenztext vor Umsetzung erneut prüfen.

## Ziel und Vorbefund
DwarfAlp ist ein Kandidat für die Wiederverwendung der inoffiziellen DWARF-Kommunikation über ASCOM Alpaca. Laut bisheriger Dokumentationssichtung: Python, FastAPI/Uvicorn, WebSockets, Protobuf, Simulation, Kamera-, Fokus-, Filter- und Teleskopsteuerung; DWARF-3-Hardwaretests werden upstream beschrieben. GPL-3.0 laut Vorbefund; Lizenzpflichten und Abhängigkeiten vor Weitergabe prüfen. Keine eigenen Laufzeit- oder Hardwaretests erfolgt. API-Abdeckung, FITS-Abruf und Kompatibilität je Firmware anhand Quellcode und Tests bestätigen.

## Architekturvorschlag
Bestehende Flask-Webanwendung, SQLite-Pipeline, RAW-Import, Zielobjekt-Resolver und Datenmodell erhalten. DwarfAlp zunächst als separaten Headless-Dienst auf ARM64 evaluieren; Adapter über Alpaca/HTTP statt direkter Kopie von Treibercode. Keine konkurrierenden Steuerungssitzungen. Bestehende RAW-Pipeline für FITS-Import wiederverwenden, idempotenter Import und Integritätsprüfung. Android/Web als Clients; optional später direkter mobiler Kotlin-Protokolladapter nach Lizenz- und Machbarkeitsprüfung. Keine öffentliche Exposition; privater Zugriff, Authentifizierung, begrenzte Steuerungsrechte, Timeouts und sicherer Abbruch. Keine Firmwareänderungen.

## Roadmap und Abnahmekriterien
1. Upstream-Commit pinnen, Lizenz, Abhängigkeiten, Code, Issues und Testabdeckung auditieren. Funktionsmatrix DWARF 2/3/Mini mit Evidenz.
2. Isolierter ARM64-Headless-Docker-Build, keine produktiven Mounts oder Ports. Simulation und automatisierte Nicht-Hardware-Tests; reproduzierbare Logs, Ressourcenverbrauch und Exitcodes. Upstream-CLI und Testbefehle vor Ausführung verifizieren.
3. Separat freigegebener DWARF-3-Test: Firmwareversion, lesender Status, dann kontrollierte Kamera-/Filter-/Fokus-/Bewegungstests, Abbruch und Verbindungsverlust. Keine unbeaufsichtigten Bewegungen oder Sonnenbeobachtung.
4. AstroManager-Adapter: Discovery, Verbindungszustand, Befehlsserialisierung, Fehlerabbildung, Telemetrie, Liveansicht und Aufnahmeparameter. Bestehende Funktionen regressionsprüfen.
5. FITS/NAS: Download, Prüfsummen, Dubletten, Metadaten, Wiederanlauf und bestehende RAW-Importpipeline. Keine automatische Löschung am Gerät.
6. Web/Android-Oberfläche und Aufnahmeplaner: Wetter, Sichtbarkeit, Mond, Ziele und Sequenzen. Bestehendes Design erhalten; APK-Build ausschließlich Nutzer.
7. Optionaler autarker Android-Modus ohne Server nach separater Architekturentscheidung.

## Offene Prüfungen
Vollständiges Quellcode-Audit, Lizenzprüfung, ARM64-Wheels (insbesondere GUI/Multimedia), Docker-Build, Simulation, reale Firmware-Kompatibilität, FITS-Transfer, Sicherheits- und Regressionstests. Keine Installation, Ausführung, Auftragsdelegation oder Releasefreigabe durch diesen Dokumentationseintrag. Priorität: hoch als Evaluierungskandidat, keine Implementierungszusage.
