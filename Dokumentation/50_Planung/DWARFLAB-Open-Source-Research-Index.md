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

## Recherchewelle 2 – 2026-11-26
Suchbegriffe: dwarf seestar, dwarf siril, dwarflab in:readme protobuf, dwarf smart telescope in:readme FITS, seestar dwarf stacking. Folgende 18 neue Repositorys anhand der Original-READMEs eingeordnet. Lizenztexte und Commit-Pins weiterhin offen.

| Repository | Funktion / Einschränkung | Priorität |
|---|---|---|
| [bscholer/astrolab](https://github.com/bscholer/astrolab) | Self-hosted Komplettlösung, Planung, Steuerung via Relay, Transfer, Stacking, Browserbearbeitung | A |
| [methenol/Astrocontroller](https://github.com/methenol/Astrocontroller) | MCP, deterministische Werkzeuge, KI-Planung, Web-UI; experimentell | A |
| [stevejcl/dwarf_python_api](https://github.com/stevejcl/dwarf_python_api) | V3 Python API, MIT laut README, BLE, Protobuf, Sessions, Siril live | A |
| [stevejcl/dwarf_test_apiV3](https://github.com/stevejcl/dwarf_test_apiV3) | MIT laut README, Test-CLI und Beispiele zur Python API; keine unabhängige Implementierung | A |
| [cgobat/indi-smartscopes](https://github.com/cgobat/indi-smartscopes) | pyINDI, Smart-Teleskope; Modellabdeckung offen | B |
| [gordtulloch/astrofiler-gui](https://github.com/gordtulloch/astrofiler-gui) | Python/PySide6, FITS-Katalog, Metadaten, Smart-Teleskop-Import | A |
| [peterbuitho/astrofiler-rs](https://github.com/peterbuitho/astrofiler-rs) | Rust, FITS/XISF, CLI, NAS, Smart-Teleskop-Import | A |
| [naztronaut/siril-scripts](https://github.com/naztronaut/siril-scripts) | Smart-Teleskop-Preprocessing, Drizzle, SPCC, Batch, Kalibrierung | A |
| [astroxyz646/dwarf2siril](https://github.com/astroxyz646/dwarf2siril) | Multi-Night, FITS-Metadaten, Windows-Build; ARM64 offen | A |
| [Dawson69/Dwarf2Siril](https://github.com/Dawson69/Dwarf2Siril) | Ordnerstruktur für Siril; verschiebt Dateien | B |
| [spec-chum/dwarf-siril-script](https://github.com/spec-chum/dwarf-siril-script) | Multi-Night, CFA-Drizzle, temperaturabhängige Darks, Mini | A |
| [mindthump/dwarf-mini-fits](https://github.com/mindthump/dwarf-mini-fits) | Dateiorganisation und Kalibrierungsvalidierung | B |
| [SJB-gif/dwarf-mini-planetary-siril](https://github.com/SJB-gif/dwarf-mini-planetary-siril) | Mond/Planeten/Sonnen-FITS, featurebasierte Registrierung | B |
| [yvinu/dwarf-fits-header-updater](https://github.com/yvinu/dwarf-fits-header-updater) | FITS-Header-Normalisierung für Mini, fehlende Temperatur nicht erfinden | A |
| [rderry/Smart-Telescope-Sort](https://github.com/rderry/Smart-Telescope-Sort) | Geräteübergreifende Dateisortierung | B |
| [kim-kyum/dwarf-nina-plugin](https://github.com/kim-kyum/dwarf-nina-plugin) | Experimentell, Kamera/FITS in Testphase, Fokus/GoTo geplant | B |
| [dkorunic/astro-recommender](https://github.com/dkorunic/astro-recommender) | Go, MIT laut README, minutengenaues Zielranking mit Wetter und Horizont | A |
| [MZqk/smart-telescope-compare](https://github.com/MZqk/smart-telescope-compare) | Strukturierte Gerätedaten; Herstellerangaben separat verifizieren | B |

### Zwei zusätzliche verlinkte Komponenten (README indirekt belegt)
- [bscholer/dwarf-relay](https://github.com/bscholer/dwarf-relay): Kommunikationsdienst von Astrolab; eigene Prüfung offen.
- [peterbuitho/astrofiler-web](https://github.com/peterbuitho/astrofiler-web): NAS-Webkatalog; eigene Prüfung offen.

### Weitere Suchtreffer ohne Funktionsprüfung
- [nebulis-app/nebulis](https://github.com/nebulis-app/nebulis)
- [nicolasnkGH/stargazer](https://github.com/nicolasnkGH/stargazer)
- [mjm1138/m110](https://github.com/mjm1138/m110)
- [pietini69/photonforge](https://github.com/pietini69/photonforge)
- [joergs-git/AstroSharper](https://github.com/joergs-git/AstroSharper)
- [mjschoenmaker/AstroPhotoTraverser](https://github.com/mjschoenmaker/AstroPhotoTraverser)
- [ManliestBen/umbra-noctis](https://github.com/ManliestBen/umbra-noctis)
- [hammadsamir/exoplanet-transit-photometry](https://github.com/hammadsamir/exoplanet-transit-photometry)
- [GMcDermottAstro/Astro-File-Organizer](https://github.com/GMcDermottAstro/Astro-File-Organizer)
- [marcosjesusm71/DeepSkySuite](https://github.com/marcosjesusm71/DeepSkySuite)
- [Marhey/astrophotography-journal](https://github.com/Marhey/astrophotography-journal)

### Aktualisierte strategische Top 10 (Vorschlag)
1. Astrolab (Gesamtreferenz)
2. DWARF Python API V3 (Python-Adapter)
3. DWARFLAB SDK (TypeScript-Adapter)
4. Astrocontroller (KI/MCP)
5. DwarfAlp (Alpaca)
6. AstroFiler (NAS/Katalog)
7. Dwarfium Scope Archive (Archiv)
8. Astro Dwarf Session (Automatisierung)
9. Naztronomy (Siril)
10. AstroCheck (Qualität)

### Erweiterte Architekturhypothese
AstroManager bleibt führend für Daten und UI. Vergleich der Geräteadapter Python V3, SDK, DwarfAlp, Relay und Webserver. Astrolab als End-to-End-Referenz, AstroFiler für Archiv und Naztronomy für geräteübergreifende Verarbeitung. Optionales MCP-Gateway für AI Hub: zunächst ausschließlich lesende Werkzeuge, später separat freigegebene deterministische Steuerungsaktionen mit Schema-Validierung, exklusivem Geräte-Lock, Zeitlimits, Abbruch, Audit und manueller Übersteuerung. Keine unmittelbare LLM-Motorsteuerung. Keine Freigabe unbeaufsichtigter Hardwareaktionen. Bestehende Daten und Schnittstellen schützen. Vergleichstests und Lizenzprüfung vor Auswahl; keine Installation oder Auftragsanlage.

Gesamtbestand: 74 eindeutige Repository-Referenzen (48 funktional eingeordnet, 26 weitere/indirekte Kandidaten). Keine technische Abnahme.
