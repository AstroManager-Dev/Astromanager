# DWARFLAB Open Source Research Index
Stand: 2026-11-26 | Status: Recherche, keine Implementierungsfreigabe.

## Methodik
GitHub-Suchen: dwarflab, dwarf telescope, dwarf3 astrophotography, dwarf ii telescope. Original-READMEs ausgewertet, Forks nicht als unabhängige Implementierungen gezählt. Aussagen sind Upstream-Selbstauskünfte, keine eigenen Laufzeittests. Lizenzangaben aus README/Vorbefund, Lizenztexte und Commit-Pins offen. A = zuerst evaluieren, B = ergänzend, C = historisch/gering oder riskant. Keine scheinpräzisen Qualitätsscores.

## Kandidatenregister
| Repository | Funktion / Einschränkung | Lizenz-Vorbefund | Priorität |
|---|---|---|---|
| [acocalypso/dwarfAlp](https://github.com/acocalypso/dwarfAlp) | Alpaca-Treiber, Simulation | GPL-3.0 laut Vorbefund | A |
| [alikh31/dwarflab-sdk](https://github.com/alikh31/dwarflab-sdk) | TypeScript SDK, 310+ Kommandos, BLE, WebSocket, HTTP; DWARF 3 Firmware 1.5.x laut Autor | MIT | A |
| [alikh31/dwarflab-viewer](https://github.com/alikh31/dwarflab-viewer) | Desktop, Livevideo, EQ, GoTo, Fokus, Album; SDK-basiert | MIT | A |
| [stevejcl/Dwarfium-Lite-Suite](https://github.com/stevejcl/Dwarfium-Lite-Suite) | Dokumentation der Suite; keine eigenständige Steuerungsimplementierung | MIT (Dokumentation) | B |
| [stevejcl/astro_dwarf_session](https://github.com/stevejcl/astro_dwarf_session) | NiceGUI, Multi-Gerät, Aufnahmeprogramme und Zeitplanung | MIT | A |
| [stevejcl/dwarfium-scope-archive](https://github.com/stevejcl/dwarfium-scope-archive) | Archiv, Backup, Darks, Siril, Transfer | MIT | A |
| [stevejcl/dwarfium-hub](https://github.com/stevejcl/dwarfium-hub) | Updates, SHA-256, Installation | offen | B |
| [ducklordvader1/dwarf3_webserver](https://github.com/ducklordvader1/dwarf3_webserver) | Flask, rund 60 REST-Endpunkte, RTSP/MJPEG | offen | A |
| [fayyaazmushtaque/DwarfFlow](https://github.com/fayyaazmushtaque/DwarfFlow) | Siril 1.4.4, OSC v0.2.1, Darks/Flats, Registrierung, Stacking; HOO/Ha/Mosaik offen | offen | A |
| [ovitrac/dwarf3](https://github.com/ovitrac/dwarf3) | Python, reproduzierbares Stacking, Framebewertung, Reports; 0.22.0-beta | offen | A |
| [nunux1971/astrocheck](https://github.com/nunux1971/astrocheck) | FWHM, Exzentrizität, Rotation, Drizzle, Kalibrierung, Siril-Export | offen | A |
| [KarlKrey/DwarfPlanner](https://github.com/KarlKrey/DwarfPlanner) | Wetter, DSO-Ranking, Höhenkurven, Mond, Aufnahmeparameter | MIT | A |
| [nunux1971/astroplan](https://github.com/nunux1971/astroplan) | Browserbasierte Zielplanung, Instrumente, Filter | offen | B |
| [cparnin/clearskies](https://github.com/cparnin/clearskies) | Wetterbasierte Push-Hinweise, Horizontmaske, ntfy | offen | A |
| [Borderlane-HA/PenguAstro-DWARF-3-Home-Assistant-Integration](https://github.com/Borderlane-HA/PenguAstro-DWARF-3-Home-Assistant-Integration) | Read-only standardmäßig, Telemetrie, Livebilder; 0.4.2 Wake-up Hardwaretest offen | offen | B |
| [bscholer/home-assistant-dwarf](https://github.com/bscholer/home-assistant-dwarf) | Telemetrie, Livevideo, Steuerung, Relay; DWARF 3 laut Autor getestet | offen | B |
| [Xunil99/ha-dwarf-mini](https://github.com/Xunil99/ha-dwarf-mini) | Home Assistant, Mini; Phase 2 nicht hardwaregetestet | offen | B |
| [pudney-creates/DwarfDesk-Releases](https://github.com/pudney-creates/DwarfDesk-Releases) | Windows Beta, Backup, SHA-256, Restore; Release-Repo, Quellcode nicht bestätigt | offen | B |
| [aeinstein/DwarfMac](https://github.com/aeinstein/DwarfMac) | SwiftUI, UDP Discovery, RTSP, Telemetrie | offen | B |
| [LV-Lorrelith/Dwarf3-Desktop-Viewer](https://github.com/LV-Lorrelith/Dwarf3-Desktop-Viewer) | Desktop-Steuerung, Livevideo | offen | B |
| [gyillikci/dwarf3tostellarium](https://github.com/gyillikci/dwarf3tostellarium) | Python Stellarium-Brücke; keine eingebaute Sicherheit | offen | B |
| [ducklordvader1/dwarf3_to_stellarium](https://github.com/ducklordvader1/dwarf3_to_stellarium) | Stellarium TCP/GoTo; keine Authentifizierung | offen | B |
| [DwarfTelescopeUsers/DwarfApp_js](https://github.com/DwarfTelescopeUsers/DwarfApp_js) | Next.js, DWARF II Beta | offen | C |
| [Vulisha/Dwarf2Lx200Adapter](https://github.com/Vulisha/Dwarf2Lx200Adapter) | LX200, ältere experimentelle Implementierung; keine Geräteinstallation übernehmen | offen | C |
| [dwarfastromedia-design/fits.dwarfastro.com](https://github.com/dwarfastromedia-design/fits.dwarfastro.com) | Browser-FITS-Bearbeitung, GHS/Asinh/MTF | offen | B |
| [Linux1492beta/dwarf-solar-studio](https://github.com/Linux1492beta/dwarf-solar-studio) | Streamlit, Astropy, SunPy, Sonnenanalyse | offen | B |
| [tepliyk/dwarf-mini-aavso](https://github.com/tepliyk/dwarf-mini-aavso) | Photometrie, Sensorkalibrierung, AAVSO-Export | offen | B |
| [gkarabiyik/dwarf_fits_to_tiff](https://github.com/gkarabiyik/dwarf_fits_to_tiff) | 8-bit Graustufen-TIFF, Metadaten; kein wissenschaftliches Masterformat | offen | C |
| [guymarshall/clean_dss_dwarf_files](https://github.com/guymarshall/clean_dss_dwarf_files) | Löschskript einschließlich Metadaten; nicht übernehmen/ausführen | offen | C |
| [vinz486/dwarfelt](https://github.com/vinz486/dwarfelt) | Konzept verteiltes Teleskop; Architektur TBD | offen | C |

## Weitere Suchtreffer
Noch keine belastbare Funktions- oder Lizenzprüfung; Dwarf2DataUtility README lieferte 404, dwarflabs-api README überwiegend CAD-Experimente, kein bestätigtes SDK.
- [vprenner/dwarf2lx200adaptergo](https://github.com/vprenner/dwarf2lx200adaptergo)
- [felipexlr50/Dwarf2Goto](https://github.com/felipexlr50/Dwarf2Goto)
- [DwarfTelescopeUsers/DwarfTest_C_Sharp](https://github.com/DwarfTelescopeUsers/DwarfTest_C_Sharp)
- [defunct-username/Dwarf2DataUtility](https://github.com/defunct-username/Dwarf2DataUtility)
- [grosseruser/dwarf2-html](https://github.com/grosseruser/dwarf2-html)
- [TherealJoeyw/dwarf-ii-research](https://github.com/TherealJoeyw/dwarf-ii-research)
- [jeamy/zwerg_ii](https://github.com/jeamy/zwerg_ii)
- [philspins/MightyDwarf](https://github.com/philspins/MightyDwarf)
- [seanmclucas/dwarf-eclipse-controller](https://github.com/seanmclucas/dwarf-eclipse-controller)
- [guymarshall/fix_dwarf_telescope_temperatures](https://github.com/guymarshall/fix_dwarf_telescope_temperatures)
- [juren53/Dwarf-Mini-FAQ](https://github.com/juren53/Dwarf-Mini-FAQ)
- [FUNco247/dwarflab](https://github.com/FUNco247/dwarflab)
- [ivmailgithub/dwarflabs-api](https://github.com/ivmailgithub/dwarflabs-api)

## Vergleichsmatrix und Zielbild (Vorschlag)
| Modul | Vergleichskandidaten | Abnahme |
|---|---|---|
| Geräteadapter | DwarfAlp, SDK, Webserver | Discovery, Telemetrie, Reconnect, Firmwarematrix, exklusiver Steuerungslock |
| UI | Viewer, Webserver, DwarfMac | Tele/Wide, mobile Bedienung, Fehlerzustände |
| Aufnahmeplanung | DwarfPlanner, AstroPlan, ClearSkies | Ephemeriden, Horizont, Wetter, Ranking, Zeitfenster |
| Automatisierung | Astro Dwarf Session | Zeitplan, Abbruch, Wiederanlauf, Konflikte |
| Archiv | Scope Archive, DwarfDesk als Referenz | FITS/JSON, Prüfsummen, idempotenter Import, unveränderte RAWs |
| Verarbeitung | DwarfFlow, dwarf3, AstroCheck | identische Testdaten, Dark/Flat-Matching, FWHM, SNR, Laufzeit/RAM, lineare FITS |
| Bildstudio | FITS Studio, Solar Studio | nichtdestruktive Bearbeitung, Ausgabepräzision |
| Monitoring | PenguAstro, HA DWARF | lesender Zugriff, Ereignisse, App-Koexistenz |

## Evaluierungsablauf
1. Upstream-Commit, Lizenztext/SPDX, Abhängigkeiten, Releases, Aktivität, Issues, CI und Sicherheitsrisiken je Kandidat erfassen.
2. Reuse-first: bestehende AstroManager Flask-/SQLite-/RAW-Pipeline schützen; pro Modul Alternativen vergleichen, nicht alles installieren. MIT-Kandidaten bevorzugt prüfen, GPL-Pflichten gesondert bewerten; ohne Lizenznachweis keine Codeübernahme.
3. Isolierte ARM64-Tests auf Pi 5 mit Simulation/Fixtures; Ressourcen, Exitcodes, Logs, reproduzierbare Builds dokumentieren. Keine produktiven Mounts/Ports.
4. Hardwaretests separat freigeben; zuerst lesend, dann kontrollierte Steuerung. Keine Firmwareänderungen, öffentlichen Endpunkte oder unbeaufsichtigten Bewegungen.
5. Bildverarbeitung mit Kopien gleicher RAW-Sessions vergleichen, Originale schreibgeschützt, keine automatische Löschung. Regressionstests und Nutzerabnahme vor Integration.
6. Je Kandidat Ergebnisstatus, Commit, Lizenz, Testdatum, Testumgebung, Messwerte, Fehler, Entscheidung (reuse/adapt/reference/reject) nachtragen.

Bestehende Detailplanung: [DwarfAlp-Evaluierung](DwarfAlp-Evaluierung.md). Kein Auftrag, keine Installation, keine verbindliche Architekturentscheidung durch diesen Index.
