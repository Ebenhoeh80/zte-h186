# Changelog

[English](CHANGELOG.md) · [Deutsch](CHANGELOG.de.md)

Alle wesentlichen Änderungen an der ZTE-H186-Home-Assistant-Integration werden in dieser Datei dokumentiert.

Das Format basiert auf [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
dieses Projekt folgt [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.7.4] - 2026-12-14

### Behoben
- **CLI und Begleit-Dashboard verwenden jetzt den bestätigten Login-Payload.** `_sessionTOKEN` wird beim Login nicht mehr gesendet; es konnte dazu führen, dass die Modem-Firmware eine nicht autorisierte SID ausstellt. Die `_sessionTmpToken`-Variable der Login-Seite bleibt dort, wo erforderlich, als Protokollmarker geprüft.
- Die Oberfläche des Begleit-Dashboards bewirbt nicht mehr das veraltete Release-Archiv `v1.3.0` oder eine veraltete Bronze-Qualitätsstufe.

### Geändert
- `lucide-react`, Vite und `@vitejs/plugin-react` auf die durch die Repository-Prüfungen geprüften aktuellen Patch-/Minor-Stände aktualisiert.
- Englische und deutsche Architektur- sowie API-/Protokoll-Referenzseiten ergänzt und im Dokumentationsindex verlinkt.
- Legacy-Seiten zu Home Assistant und die historische Referenzspezifikation ausdrücklich als historischen Kontext gekennzeichnet, damit aktuelle Einrichtung und Protokolldetails nicht aus veralteten Seiten abgeleitet werden.

### Dokumentation
- `README.de.md` vervollständigt: Entitätsübersicht, unterstützte Geräte und Funktionen, Datenaktualisierung, Automatisierungsbeispiele, bekannte Einschränkungen, Fehlerbehebung, Entfernen und Sicherheit ergänzt, dazu die fehlenden i18n- und Contributing-Verweise. Die deutsche Fassung deckt jetzt dieselben Themen ab wie die englische.
- Sprachleiste und Badge-Anker in `README.md`, `README.de.md`, `README.fr.md` und `README.es.md` angeglichen; die französische und spanische README haben jetzt dieselben Abschnitte wie die englische (Entitätsübersicht, unterstützte Geräte und Funktionen, Datenaktualisierung, Anwendungsfälle, bekannte Einschränkungen, Fehlerbehebung, Entfernen, i18n, Sicherheit und Architektur). Der englische Verkabelungslink zeigt auf `docs/en/HomeAssistant.md`.
- Der GitHub-Sponsors-Link (`github: Ebenhoeh80`) ist in `.github/FUNDING.yml` ergänzt, damit das Repository den Sponsor-Button anzeigt.

## [1.7.3] - 2026-12-04

### Behoben
- **Die Modem-Sitzung wird freigegeben, wenn eine Anmeldung nicht autorisiert bleibt.** Der H186 erlaubt nur eine Admin-Sitzung gleichzeitig. Wenn die Anmeldung eine Sitzungs-ID lieferte, die Statusseite die Autorisierung aber nicht bestätigte, blieb die Sitzung offen und blockierte spätere Anmeldungen bis zum Timeout. Der Client sendet jetzt die Abmeldung, bevor er den Authentifizierungsfehler auslöst. Behebt #41.
- **Optionale `DeviceInfo`-Felder werden als Keyword-Argumente übergeben.** `DeviceInfo` ist in aktuellem Home Assistant ein Dataclass; das Setzen optionaler Felder als Dictionary-Einträge schlug fehl. Die optionalen Felder werden zuerst aufgebaut und per Konstruktor übergeben; unbekannte Werte bleiben weiterhin ausgespart, damit die Registry vorhandene Daten behält. Refs #39.

### Sicherheit
- Stats Dashboard (`server.ts`, nicht Teil der Home-Assistant-Integration): Rate Limits hinzugefügt (600 Anfragen pro Minute allgemein, 20 pro Minute für `/api/modem/*`, da jede Modemanforderung eine Anmeldung durchführt und zu viele Anmeldungen das Modem sperren können). Nur in der Entwicklung wird `/api` begrenzt.

### Geändert
- Nicht verwendete Imports und Variablen in `server.ts` und `src/App.tsx` entfernt (CodeQL-Hinweise).

## [1.7.2] - 2026-11-23

### Behoben
- **Das Manifest deklariert jetzt eine Integrationskategorie** (`computers_network.routers_network`), wodurch
  die HACS-Validierungswarnung entfällt und die Integration im Marketplace-
  Katalog auffindbar wird. Eine automatisierte Prüfung hält das Manifest mit der Regel für ein bis drei Kategorien kompatibel.

## [1.7.1] - 2026-11-23

### Behoben
- **Die Sitzungs-ID verlässt das Modem nicht mehr.** Alle Anfragen, die das Admin-`SID`-Cookie enthalten, setzen jetzt
  `allow_redirects=False`, damit ein Redirect das Cookie nicht an einen anderen Host weiterleiten kann. Eine abgelaufene
  Sitzung wird ebenfalls zuverlässig erkannt, statt als Protokollfehler gemeldet zu werden.
- **Eine Sitzung, die nach einer erneuten Anmeldung abgelaufen bleibt, startet jetzt eine Reauthentication** statt
  die Entities dauerhaft nicht verfügbar mit einem Protokollfehler zu belassen.
- **Ein fehlerhafter Login-Token-Endpunkt wird als Verbindungsproblem gemeldet.** Eine Fehlerseite wird nicht mehr
  als numerische Challenge gelesen (z. B. `404`), was zuvor einen falschen Passwort-Hash und
  eine irreführende Meldung "check username and password" erzeugte.
- **URL-Schemas mit gemischter Groß-/Kleinschreibung werden korrekt akzeptiert.** `HTTP://192.0.2.1` wird nicht mehr zu
  `http://HTTP://192.0.2.1` und schlägt weiterhin mit `cannot_connect` fehl.
- **`dsl_link` stimmt mit `dsl_status` überein.** Rohwerte wie `Show Time`, `show-time` oder
  `Connected ` werden in beiden Entities auf dieselbe Weise normalisiert, sodass Automations korrekt auslösen.
- **Ein vom Benutzer gewählter Titel wird beibehalten.** `ZTE H186 (Wohnzimmer)` wird nicht mehr als
  generierter Titel betrachtet und beim nächsten Setup nicht mit der Seriennummer überschrieben.

### Geändert
- Die Release-Dokumentation ist wieder konsistent: Die Sicherheitsrichtlinie nennt das unterstützte Release, die
  manuelle Installation benennt das tatsächliche `zte_h186.zip`-Asset, die Release-Checkliste deckt alle sechs
  Versionsquellen ab und die übersetzten Roadmaps bewerben keine bereits ausgelieferten Funktionen mehr. Vier plus eine
  automatisierte Prüfung schützen diese Dateien.

## [1.7.0] - 2026-11-21

### Hinzugefügt
- **Option "Modemsitzung nach jedem Update freigeben"** (`release_session`, standardmäßig aus). Das Modem
  erlaubt nur eine Admin-Sitzung; mit eingeschalteter Option meldet sich die Integration nach jedem erfolgreichen Update ab
  (und nach einem Protokollfehler), sodass die Weboberfläche des Modems jederzeit geöffnet werden kann. Kosten: etwa sechs
  Anfragen pro Update statt einer, daher wird ein Updateintervall von 120 Sekunden oder mehr empfohlen.

## [1.6.0] - 2026-11-21

### Hinzugefügt
- **Sicherheitsrichtlinie** (`SECURITY.md`) mit unterstützten Versionen, Bedrohungsmodell (das Modem spricht klares
  HTTP, eine Admin-Sitzung) und privater Meldung; ein CodeQL-Workflow für Python und JavaScript/TypeScript.
- **Adressvalidierung** in den Setup- und Reconfigure-Dialogen: eine IP-Adresse oder ein Hostname, optional mit
  Port oder führendem `http://` / `https://`; alles andere (andere Schemas, Pfade, Zugangsdaten) wird abgelehnt,
  bevor das Modem kontaktiert wird.
- **Capture-Anonymizer** `scripts/anonymize_capture.py` und eine Beschreibung, wie Captures in
  `docs/PROTOCOL.md` hinzugefügt werden; synthetische Test-Fixtures; Tests für die Binärsensoren und die Refresh-Button.
- **CI:** eine Prüfung der Versionskonsistenz (`scripts/check_versions.py`), `mypy` für die Integration, Ruff gepinnt in
  `requirements_test.txt`.

### Geändert
- **Das Passwortfeld ist maskiert** in den Setup-, Reconfigure- und Re-Authentications-Dialogen.
- **Reauthentifizierung wird später angefragt:** Während die Integration läuft, wird ein abgelehnter Login beim
  nächsten Poll erneut versucht (normalerweise ist die einzelne Admin-Sitzung des Modems beschäftigt, zum Beispiel weil seine Web-
  oberfläche geöffnet ist); erst zwei in Folge abgelehnte Logins starten die Reauthentication. Beim Setup startet sie sofort.
- **Tolerante Parsierung:** Wenn das Modem die Leitung als Up meldet, aber einige Werte auslässt, sind diese Werte
  unbekannt und eine Warnung benennt sie; die anderen Entities bleiben funktionsfähig. Nur eine Antwort ohne einen einzigen DSL-Wert
  ist ein Fehler. Schlüssel und Divisoren stehen jetzt in einer Tabelle im Code.
- **Antworten des Modems sind größenbeschränkt** (512 KiB für Seiten, 4 KiB für das Login-Token, 256 KiB für XML).
- **CI:** Der gemeinsame Release-Workflow ist auf einen Commit gepinnt; Workflows laufen mit nur-lesenden Berechtigungen.

### Behoben
- **Diagnose enthält keine identifizierenden Daten mehr:** Die rohe Antwort des Modems wird auf eine Liste bekannter
  DSL-Werte reduziert (andere Schlüssel werden nur benannt), der letzte Fehler enthält keine Adresse und die Geräteversionen werden
  aufgenommen. Seriennummer, Hardware-Adresse, Titel und Adresse bleiben redigiert.
- **Der Fallback zum Auslesen der Sitzungs-ID aus dem Cookie-Jar** funktionierte nie (er übergab eine Zeichenkette, wo ein URL-
  Objekt benötigt wurde, und der Fehler wurde verschluckt); jetzt funktioniert er.

### Entfernt
- Die veraltete `public/zte-h186-v1.3.0.zip`; der Download-Button des Dashboards verweist jetzt auf das ZIP des
  neuesten GitHub-Releases.

## [1.5.1] - 2026-11-20

### Geändert
- **Der Eintragstitel zeigt die Seriennummer in Klammern:** "ZTE H186 (ZTEE09RKCA00542)". Ein Eintrag mit
  generiertem Titel wird beim nächsten Start umbenannt; ein selbst gewählter Titel bleibt.

## [1.5.0] - 2026-11-20

### Geändert
- **Das Modem wird anhand seiner Seriennummer identifiziert, nicht anhand seiner Adresse.** Die Unique ID des Eintrags, sein Titel
  (`ZTE H186 <serial>`), das Gerät und die Unique IDs der Entities verwenden jetzt die vom Modem gemeldete Seriennummer.
  Zuvor identifizierten Adresse (ältere Installationen) oder die ID des Config Entries sie. Vorhandene
  Einträge werden beim nächsten Start migriert, ohne Entities, Historie, Bereiche oder Namen zu verlieren; ein selbst gewählter Titel bleibt.
  Siehe [`docs/IDENTITY.md`](docs/IDENTITY.md).
- **Das Gerät zeigt, was das Modem meldet:** Seriennummer, Modell, Hardware- und Software-Version.
- **Ein anderes Modem an der gespeicherten Adresse wird nicht übernommen:** Setup, Reconfigure und Reauthentication
  vergleichen die Seriennummer und lehnen ein Modem ab, das nicht zu dem Eintrag gehört. Ein zweiter Eintrag für dasselbe Modem
  wird mit einer klaren Meldung beendet, statt jedes Gerät doppelt anzulegen.
- **DHCP-Discovery:** Ein bekanntes Modem, das eine neue Adresse erhalten hat, wird verfolgt (Erkennung anhand seiner Hardware-Adresse); ein
  neues H186 wird unter *Discovered* angeboten.

### Behoben
- **Die Integration meldet sich vom Modem ab.** Das Modem erlaubt nur eine Admin-Sitzung, und Versionen bis
  1.4.1 meldeten sich nie ab. Nach einem Reload, Neustart oder Setup-Dialog wurde daher der nächste Login einige
  Minuten lang abgelehnt und eine nicht benötigte Reauthentication gestartet. Der Client meldet sich jetzt ab, wenn er geschlossen wird, nach
  einem fehlgeschlagenen Setup und bevor ein Dialog einen laufenden Eintrag prüft.

## [1.4.1] - 2026-11-20

### Geändert
- **Release-ZIP.** `hacs.json` verwendet jetzt `zip_release`, und ein Workflow hängt `zte_h186.zip`
  an jedes Release an.

### Behoben
- **Keine Deprecation-Warnung mehr unter Home Assistant 2026.11.** Die einmalige
  Migration des Legacy-Host-basierten Geräts suchte das Gerät mit
  `device_registry.async_get_device`, was veraltet ist (Identifiers sind nicht
  mehr config-entry-übergreifend eindeutig) und in Home Assistant
  2027.8 nicht mehr funktionieren würde. Jetzt wird das Gerät nur in diesem Config Entry gesucht, mit einem Fallback auf
  den alten Aufruf unter älteren Home-Assistant-Versionen. Ein Test deckt die Migration ab.

## [1.4.0] - 2026-11-14

Dieses Release führt die Integration zur **Gold**-Stufe der Home-Assistant-Quality-Scale.

### Hinzugefügt
- **Icon-Übersetzungen** (`icons.json`): Alle Entity-Icons werden jetzt
  zentral pro Übersetzungsschlüssel definiert, einschließlich zustandsbezogener Icons für den DSL-Status.
- **Übersetzte Ausnahmen**: Fehler bei Coordinator-Updates (Authentifizierung, Verbindung,
  Timeout, Protokoll) erzeugen jetzt lokalisierte Meldungen über `translation_key` in allen
  vier Sprachen.
- **DSL-Status ist jetzt ein Enum-Sensor**: Der rohe Modemwert wird in einen
  festen, lokalisierten Optionensatz normalisiert (`connected`, `disconnected`, `initializing`,
  `idle`, `no_signal`, `disabled`) mit einem sicheren Fallback, sodass der Status immer
  gültig ist. Der Rohwert bleibt in der Diagnose verfügbar.
- `quality_scale.yaml` dokumentiert den Status jeder Regel der Quality Scale.
- Erweiterte Dokumentation: unterstützte Geräte, unterstützte Funktionen, Daten-Update-
  Verhalten, Automationsbeispiele für Anwendungsfälle, bekannte Einschränkungen, Fehlerbehebung
  und Entfernungshinweise.

### Geändert
- Die Quality Scale des Manifests wurde von **Bronze** auf **Gold** angehoben.
- Die Refresh-Button verwendet nicht mehr die irreführende `update`-Device Class; sie trägt jetzt
  über `icons.json` ein passendes Refresh-Icon.
- README-Entity-IDs korrigiert (das Legacy-`<ip>`-Segment ist nach der Registry-Migration von
  1.3.0 nicht mehr Teil der Entity-IDs).

## [1.3.0] - 2026-11-14

Dieses Release behebt einen fehlerhaften Login, härtet den begleitenden Webserver ab und
modernisiert die Integration in Richtung der Home-Assistant-Silber-Quality-Scale.

### ⚠️ Breaking Changes
- **Die minimale Home-Assistant-Version ist jetzt 2025.8** (`OptionsFlowWithReload`,
  `AddConfigEntryEntitiesCallback`, Entity-Registry-Migration).
- **Entity Unique IDs und die Geräteidentität basieren jetzt auf dem Config Entry,
  nicht auf der Modem-IP.** Vorhandene Entities und das Gerät werden beim Upgrade automatisch
  migriert, sodass die Historie erhalten bleibt; das Gerät heißt jetzt "ZTE H186" ohne
  das IP-Suffix.
- **Fehlende Leitungsmetriken melden jetzt "unknown" statt 0.** Während die Leitung
  down/training ist, sind SNR, Dämpfung, Leistung, Profil und Modulation jetzt unknown
  statt irreführender `0.0` / `"None"`.
- Der rohe XML-Attribut-Dump wurde vom DSL-Status-Sensor entfernt (Recorder-Übergröße);
  die vollständigen Rohwerte bleiben weiterhin über die Diagnose verfügbar.
- `showtime` ist kein `TOTAL_INCREASING`-Wert mehr (die Laufzeit setzt sich beim Resync zurück).

### Behoben
- **Der Login war vollständig defekt:** Der Client sandte ein zusätzliches `_sessionTOKEN`-Feld,
  sodass das Modem eine nicht autorisierte Sitzung ausgab und jedes Polling mit
  `SessionTimeout` / HTTP 404 scheiterte. Der Login entspricht jetzt dem eigenen Formular des Modems.

### Sicherheit (Begleit-Dashboard `server.ts`)
- Path Traversal im Brand-Image-Proxy behoben (beliebiges Lesen von LAN-Dateien).
- `ZTE_MODEM_PASSWORD` wird nur für den konfigurierten Host verwendet (schließt ein Passwort-Hash-
  Orakel); offenes CORS entfernt; der Server bindet standardmäßig an `127.0.0.1`
  (`HOST` zum Überschreiben); jede Upstream-Anfrage verwendet `redirect: 'manual'` und ein
  8-Sekunden-Timeout (SSRF-/Hang-Härtung).

### Hinzugefügt
- Reauthentication-Flow: Falsche oder geänderte Zugangsdaten lösen einen Home-Assistant-
  Reauth-Prompt aus statt stiller Wiederholungen.
- Die Diagnose enthält jetzt die vollständig normalisierten Daten, rohe XML-Werte und die letzte
  Exception (Benutzername/Host/Passwort redigiert).
- `data_description`-Hilfetext für die Setup-Felder (en/de/fr/es).

### Geändert / intern
- Neue `ZteH186Entity`-Basisklasse; `PARALLEL_UPDATES`; Leistung verwendet die dBm-Einheits-
  Konstante; `configuration_url` wird vom API-Client abgeleitet (IPv6-sicher).
- Tooling: Ruff (Lint + Format), mypy und pytest-Konfiguration; `requires-python` 3.13.
- CI überarbeitet: Python 3.13, Ruff-Jobs, ein Node-Job (tsc / Vitest / Vite Build),
  `permissions` und `concurrency`.
- Hostvalidierung in `src/server/validateHost.ts` ausgelagert mit 29 Vitest-SSRF-
  Fällen (ersetzt einen nur für den Dev-Server bestimmten Test, der in CI stillschweigend übersprungen wurde).
- Den ungenutzten `register_static_path`-Brand-Hack entfernt (Core stellt `brand/` seit 2026.3 bereit).

## [1.2.1] - 2026-11-13

### Geändert
- **Lizenz von GPL-3.0-only auf MIT geändert** — permissiver und der faktische
  Standard im Home-Assistant-/HACS-Ökosystem. Aktualisiert: `LICENSE`, jeder SPDX-
  Header, `pyproject.toml`, `package.json`, README-Lizenz-Badges/-Abschnitte
  (en/de/fr/es) und Governance-Dokumente.
- **Versionskonsistenz wiederhergestellt:** `manifest.json`, `package.json` und
  `pyproject.toml` vom veralteten `1.0.0` auf `1.2.1` angehoben. Diese Dateien wurden selbst
  nach der Erstveröffentlichung nie über `1.0.0` hinaus aktualisiert, obwohl Tags bis v1.2.0 erreichten, sodass HACS
  und Home Assistant die Integration als `1.0.0` meldeten.
- Release-Archive-Referenzen von `zte-h186-v1.0.0.zip` auf `zte-h186-v1.2.1.zip` aktualisiert.

### Behoben
- Changelog nachgetragen: Die Releases v1.0.1 bis v1.2.0 fehlten in dieser Datei.

## [1.2.0] - 2026-10-26

### Geändert
- Vollständige Projektprüfung: SSRF-Schutz für den begleitenden Webserver, Unterstützung für das Brand-Icon-
  Proxy von Home Assistant, Manifest-/CI-Anpassungen und mehrsprachige
  Dokumentation sowie Navigation.

## [1.1.1] - 2026-10-25

### Hinzugefügt
- Integration-Brand-Icon.

## [1.1.0] - 2026-10-25

### Geändert
- Vollständige Internationalisierung (i18n): Alle nutzersichtbaren Texte wurden auf das Übersetzungs-
  Framework migriert; englische, deutsche, französische und spanische Lokalisierungsdateien hinzugefügt.

## [1.0.1] - 2026-10-25

### Behoben
- aiohttp-Behandlung von IP-Adress-Cookies; Config-Flow-Eingaben werden jetzt bei
  Validierungsfehlern beibehalten.

## [1.0.0] - 2026-10-25

### Hinzugefügt
- Vollständige HACS-Integration für ZTE-H186-DSL-Modems.
- Config Flow (UI-basierte Einrichtung), dynamischer Reconfigure Flow (Modem-IP/Passwort ändern,
  ohne Entities oder Historie zu verlieren) und Options Flow (Pollingintervall 15–600 s).
- Vollständiger asynchroner API-Client mit `aiohttp` und `DataUpdateCoordinator`.
- 27 Sensor-Entities für Synchronisationsgeschwindigkeiten, erreichbare Datenraten, SNR-Margins, Dämpfung,
  Sendeleistung, Leitung framing, Laufzeit und CRC/FEC-Fehlerzähler.
- Binärsensoren für die physische DSL-Konnektivität und die Warnung bei niedrigem SNR.
- Aktions-Button zum Auslösen eines sofortigen Modem-Pollings.
- Diagnoseunterstützung mit automatischer Passwortredaktion.
- Zweisprachige Lokalisierung (Englisch und Deutsch) und moderne ConfigEntry-Runtime-Data-Architektur.
