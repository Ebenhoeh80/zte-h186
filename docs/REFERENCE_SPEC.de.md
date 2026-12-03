# ZTE H186 Integration: Referenzspezifikation

[English](REFERENCE_SPEC.md) | [Deutsch](REFERENCE_SPEC.de.md)

> **Geltungsbereich und Stand.** Dieses Dokument beschreibt die Home-Assistant-Custom-Integration
> `custom_components/zte_h186` (Domäne `zte_h186`) wie sie auf `origin/main` im Commit `f97a6d0`
> liegt (Merge von PR #38, 2026-12-01), Manifest-Version `1.7.2`, Tag `v1.7.2`.
> Jede technische Aussage ist auf eine Quelle in Abschnitt 17 zurückgeführt. Aussagen, die die
> Quellen nicht belegen, sind mit **(unbelegt)** (nicht belegt) oder als **Lücke** markiert.
> Die Datei `docs/HomeAssistant.md` im Repository beschreibt einen älteren, teilweise anderen
> Aufbau; wo sie dem Code widerspricht, gilt der Code, und der Widerspruch steht als Befund F-07.
>
> **Datenschutz.** Keine Zugangsdaten, Passwörter, Session-IDs, Seriennummern, MAC-Adressen oder
> Adressen realer Geräte erscheinen in diesem Dokument. Beispiele verwenden Platzhalter wie
> `<modem-address>`, `<serial>`, `<sid>`, `<token>`.

## 1. Zusammenfassung

| Thema | Inhalt |
|---|---|
| **Zweck** | Nur-Lese-Telemetrie eines ZTE H186 VDSL2/ADSL2+ DSL-Modems (Leitungsraten, SNR-Marge, Dämpfung, Sendeleistung, Profil, Modulation, CRC/FEC-Zähler, Showtime) in Home Assistant über die **lokale Weboberfläche** des Modems. Keine Cloud, kein MQTT. Quelle: `README.md`, `manifest.json`. |
| **Unterstützte Geräte** | ZTE H186 (README nennt "H186A", Manifest und Code verwenden das Modell `H186`). Andere ZTE-DSL-Modems mit denselben Endpunkten `getpage.lua` / `internet_dsl_interface_lua.lua` sind "wahrscheinlich", aber **nicht geprüft** (README, Supported Devices). Providerfirmware, Bonding und mehrere DSL-Instanzen: **(unbelegt)**. |
| **Unterstützte Firmware** | **Lücke.** Der Code nennt keine Firmwareversion. Die Integration liest die Firmwareangaben zur Laufzeit (`SoftwareVer`, `BootVer`, `ModelFirmwareVer`, `HardwareVer`, siehe 3.6), es gibt aber keine geprüfte Firmware-Matrix. Einzige belegte Aussage: Gerätedaten wurden am 2026-11-20 an einem echten H186 gelesen (`docs/IDENTITY.md`). |
| **Home Assistant** | Mindestversion `2025.8.0` (`hacs.json`). Abhängigkeiten: das mit Home Assistant gelieferte `aiohttp` und `yarl`; `requirements` im Manifest ist leer (`manifest.json`, `requirements.txt`). |
| **Funktionen** | Config Flow (Benutzer, DHCP-Erkennung, Rekonfiguration, Neuanmeldung), Options Flow (Abfrageintervall 15-600 s, Sitzung nach jedem Abruf freigeben), 27 Sensoren, 2 Binärsensoren, 1 Aktualisierungs-Button, Diagnose, vier Sprachen (en, de, fr, es). |
| **Verhalten** | Nur lesend. Ein Coordinator, eine Abfrage pro Intervall (Standard 60 s). Geräte und Entitäten werden über die **Seriennummer** des Modems identifiziert, nicht über die Adresse (`docs/IDENTITY.md`). |
| **Reifegrad** | Selbst erklärte Home-Assistant-**Gold**-Stufe (`manifest.json` `quality_scale: gold`, `quality_scale.yaml`). In dieser Prüfung nicht unabhängig verifiziert. Version `1.7.2` veröffentlicht; der Abschnitt Unreleased enthält nur Änderungen am Companion-Dashboard (CHANGELOG). Drei offene Issues: #39, #40, #41 (Abschnitt 15); die Korrekturen stehen in den offenen PRs #43 (zu #39) und #44 (zu #41). |
| **Gesamtnote** | **B-** (Abschnitt 12). |

## 2. Architektur

### 2.1 Komponenten und Module

| Modul (`custom_components/zte_h186/`; Zeilenzahl = nicht leere Zeilen) | Schicht | Verantwortung |
|---|---|---|
| `api.py` (603 Zeilen) | Protokoll / Transport | HTTP-Client für die Weboberfläche: Login-Handshake, Sitzungsbehandlung, Gerätedaten, DSL-Daten, Logout; XML-Parser; Wertetabelle `DSL_FIELDS`; Hostprüfung `validate_host`; Größenbegrenzungen. |
| `identity.py` (63) | Fachregeln | Identität über Seriennummer, generierte gegenüber vom Nutzer gewählten Titeln, Vergleich von Hosts. |
| `const.py` (73) | Konstanten | Domäne, Konfigurationsschlüssel, Standardwerte, Abfragegrenzen, DSL-Statusenum, `DSL_RAW_KEYS` als Allow-List für Diagnose. |
| `coordinator.py` (115) | Anwendung | `DataUpdateCoordinator`; übersetzt Client-Fehler in HA-Ausnahmen; zählt abgewiesene Anmeldungen; optionale Sitzungsfreigabe. |
| `__init__.py` (219) | Lebenszyklus | Einrichtung, Entladen, Migration (`async_migrate_entry`), Identitätsprüfung, Registermigration, Logout beim Stopp. |
| `config_flow.py` (307) | Oberfläche | Konfigurations-, DHCP-, Rekonfigurations- und Neuanmeldungs-Flow; Options Flow. |
| `entity.py` (44) | Entitäts-Basis | `ZteH186Entity`: Präfix der Unique-IDs, Geräteinformation, `CoordinatorEntity`-Basis. |
| `sensor.py` (299) | Plattform | 27 Sensorbeschreibungen; Normalisierung des DSL-Status `_normalize_dsl_status`. |
| `binary_sensor.py` (63) | Plattform | `dsl_link`, `line_noise_warning`. |
| `button.py` (30) | Plattform | `refresh_stats` (sofortige Aktualisierung des Coordinators). |
| `diagnostics.py` (76) | Unterstützung | Geschwärzter Diagnose-Download. |
| `strings.json`, `translations/{en,de,es,fr}.json`, `icons.json` | Oberflächentexte | Übersetzungen für Konfigurations- und Optionsdialoge, Entitäten, Ausnahmen. |
| `quality_scale.yaml`, `manifest.json`, `brand/` | Metadaten | Selbsteinschätzung der HA-Qualitätsstufe, Manifest, Markenbilder. |

Repository-Bestandteile außerhalb der Integration: `zte_h186_stats.py` (Kommandozeilen-Client mit
26 Parametern und JSON-Ausgabe; referenziert von `tests/test_zte_h186_all_parameters.py`),
`server.ts` / `src/` (Node-Companion-Dashboard mit SSRF-geprüftem Proxy, nicht Teil der
Home-Assistant-Integration; siehe CHANGELOG "Unreleased"), `scripts/` (`check_versions.py`
Versionsprüfung, `anonymize_capture.py` Anonymisierer für Mitschnitte), `store-age-secret.sh`
(Helfer für age-verschlüsselte Geheimnisse laut `docs/SECURITY.md`).

### 2.2 Schichten

```mermaid
flowchart TB
    UI["UI: config_flow.py, Texte und Übersetzungen"] --> LIFE["Lebenszyklus: __init__.py"]
    LIFE --> COORD["coordinator.py: DataUpdateCoordinator"]
    COORD --> API["api.py: ZteH186ApiClient"]
    API --> HTTP["aiohttp-Sitzung, Cookie-Jar unsafe=True"]
    HTTP --> MODEM["ZTE H186 Weboberfläche (unverschlüsseltes HTTP)"]
    COORD --> PLAT["sensor.py, binary_sensor.py, button.py"]
    PLAT --> ENT["entity.py: ZteH186Entity"]
    ENT --> REG["HA-Entitäts- und Geräteregister"]
    ID["identity.py"] --> LIFE
    ID --> ENT
    ID --> UI
    CONST["const.py"] --> API
    CONST --> COORD
    DIAG["diagnostics.py"] --> COORD
```

Abhängigkeitsrichtung: Plattformen und Flows hängen vom Coordinator und vom Client ab; der Client
hängt von Home Assistant nur über die übergebene oder erzeugte `aiohttp`-Sitzung ab. Ausnahme:
`binary_sensor.py` importiert die private Hilfsfunktion `_normalize_dsl_status` aus `sensor.py`
(Befund F-10).

### 2.3 Datenfluss

1. Der Coordinator ruft `ZteH186ApiClient.async_get_dsl_stats()` alle `scan_interval` Sekunden auf.
2. Der Client stellt sicher, dass eine Sitzung besteht (ggf. Login-Handshake), fragt die DSL-XML-Daten ab und parst sie zu `ZteH186Data`. Fehlende Werte bleiben `None`.
3. Der Coordinator speichert `ZteH186Data` und benachrichtigt alle Entitäten.
4. Sensoren bilden Felder über `value_fn` auf Zustände ab, Binärsensoren über `is_on_fn`.
5. Diagnose liest `coordinator.data`, `coordinator.device_info` und den Eintrag, geschwärzt.

### 2.4 Sequenzdiagramme

**Einrichtung eines Konfigurationseintrags (Normalfall mit Identitätsprüfung):**

```mermaid
sequenceDiagram
    participant HA as Home Assistant
    participant I as __init__.py
    participant C as ZteH186ApiClient
    participant M as Modem
    HA->>I: async_setup_entry
    I->>I: Host-basierte Unique-IDs migrieren
    I->>C: Client anlegen (keine Sitzung übergeben)
    I->>C: async_get_dsl_stats (erste Aktualisierung)
    C->>M: Login-Handshake (4 Anfragen)
    C->>M: DSL-Datenanfrage
    M-->>C: XML mit DSL-Werten
    I->>C: async_get_device_info
    C->>M: Statusseite, danach Geräteinformations-XML
    M-->>C: Seriennummer, MAC, Versionen
    I->>I: Seriennummer mit gespeicherter vergleichen, Register und Eintrag migrieren
    I->>HA: Plattformen sensor, binary_sensor, button weiterleiten
```

**Abfrage mit abgelaufener Sitzung (einmalige Neuanmeldung):**

```mermaid
sequenceDiagram
    participant Co as Coordinator
    participant C as ZteH186ApiClient
    participant M as Modem
    Co->>C: async_get_dsl_stats
    C->>M: GET DSL-Daten mit gespeicherter SID
    M-->>C: SessionTimeout oder Status ungleich 200
    C->>C: SID verwerfen, erneut anmelden
    C->>M: Login-Handshake
    C->>M: GET DSL-Daten erneut
    alt Antwort gültig
        M-->>C: XML-Werte
        C-->>Co: ZteH186Data
    else weiterhin SessionTimeout
        C-->>Co: ZteH186AuthError
        Co-->>Co: UpdateFailed oder ConfigEntryAuthFailed (siehe 3.8)
    end
```

**Login-Handshake (intern, unter der Client-Sperre):**

```mermaid
sequenceDiagram
    participant C as Client
    participant M as Modem
    C->>M: GET / (Login-Seite, folgt Weiterleitungen)
    M-->>C: HTML mit Sitzungstoken-Variable
    C->>C: Hex-Token dekodieren, nur prüfen
    C->>M: GET logintoken_lua.lua
    M-->>C: numerisches Login-Token
    C->>C: Hash = SHA-256(Passwort + Token)
    C->>M: POST / mit Username, Password, action=login, ohne Weiterleitungen
    M-->>C: Set-Cookie SID (auch bei Ablehnung)
    C->>M: GET DSL-Statusseite mit SID, ohne Weiterleitungen
    alt Seite enthält den Verweis auf den DSL-Endpunkt
        M-->>C: 200, vorbereitete Seite
        C->>C: angemeldet
    else
        C-->>C: ZteH186AuthError
    end
```

**Freigabe der Sitzung (Option `release_session` oder Herunterfahren):**

```mermaid
sequenceDiagram
    participant Co as Coordinator oder __init__
    participant C as Client
    participant M as Modem
    Co->>C: async_logout (Best Effort)
    C->>M: POST / mit IF_LogOff=1 und SID-Cookie
    M-->>C: beliebige Antwort
    C->>C: SID verwerfen, als nicht angemeldet markieren
    Note over C,M: Fehler werden auf Debug-Ebene protokolliert und ignoriert
```

### 2.5 Entwurfsentscheidungen

| Nr. | Entscheidung | Begründung / Beleg | Quelle |
|---|---|---|---|
| D-1 | Identität = Seriennummer des Modems; Adresse ist nur Daten. | Die Adresse ändert sich mit DHCP; Eintrag-, Entitäts- und Geräte-IDs müssen überleben. | `docs/IDENTITY.md` Regeln 1-5 |
| D-2 | Ein Coordinator, eine Anfrage pro Abfrage im Normalbetrieb. | Geringe Last für ein kleines eingebettetes Gerät. | `coordinator.py`, `README.md` Data Updates |
| D-3 | Toleranter Parser: fehlende Werte sind `None`, nie `0`. | Eine Leitung im Training oder Down lässt Messwerte absichtlich weg. | `api.py` `parse_dsl_values`, CHANGELOG 1.3.0 |
| D-4 | Der Client besitzt seine `aiohttp.ClientSession` mit `CookieJar(unsafe=True, quote_cookie=False)`. | Cookies von IP-Adressen werden mit der Standard-Cookie-Richtlinie abgelehnt. | `api.py` `_get_session`, CHANGELOG 1.0.1 |
| D-5 | Explizite `SID`-Kopfzeile bei authentifizierten Anfragen; `allow_redirects=False` bei E4-E7. Der Logout-POST (E8) ist eine Ausnahme (F-14). | Cookies dürfen nicht an ein Weiterleitungsziel gelangen (CHANGELOG 1.7.1). | `api.py`, `tests/test_redirect_safety.py` |
| D-6 | Abmelden nach dem Abruf ist optional (`release_session`, Standard aus). | Das Modem erlaubt eine Admin-Sitzung; dauerhaftes Abmelden kostet etwa sechs Anfragen pro Abfrage. | `const.py`, `README.md` Options |
| D-7 | Neuanmeldung erst nach zwei aufeinanderfolgenden Ablehnungen im Betrieb. | Eine belegte Admin-Sitzung ist die übliche Ursache einer einzelnen Ablehnung. | `coordinator.py` `AUTH_FAILURES_BEFORE_REAUTH` |
| D-8 | Diagnose verwendet eine Allow-List der DSL-Schlüssel. | Andere Schlüssel können identifizierende Daten enthalten. | `const.py` `DSL_RAW_KEYS`, `diagnostics.py` |
| D-9 | Strikte Größenbegrenzung der Antworten (512 KiB Seiten, 4 KiB Token, 256 KiB XML). | Schützt den Speicher vor einer Antwort, die kein Modem ist. | `api.py` Konstanten |
| D-10 | Nur lesend. Der Client enthält keine Schreibanfrage zur Konfiguration. | Absichtlich. | `README.md` Known Limitations, `api.py` |

### 2.6 Abhängigkeiten

| Abhängigkeit | Art | Versionsquelle | Hinweis |
|---|---|---|---|
| Home Assistant Core | Laufzeit | `hacs.json` Minimum `2025.8.0` | Stellt `aiohttp`, `yarl`, `voluptuous` bereit. |
| `aiohttp` | Laufzeit (mitgeliefert) | `requirements.txt` `aiohttp>=3.14.5` | Nicht in `manifest.json` `requirements` eingetragen. |
| `pytest-homeassistant-custom-component`, `pytest-cov` | Test | `requirements_test.txt` (ungepinnt) | Zieht die passende HA-Version nach. |
| `ruff==0.17.6`, `mypy` | Lint/Typen | `requirements_test.txt` | Ruff absichtlich gepinnt. |
| Node-22-Werkzeuge, Vite, Vitest, Node-Server `server.ts` | Nur Companion | `package.json`, `package-lock.json`, `validate.yml` | Nicht Teil der Integration. |
| `dependabot` | Wartung | `.github/dependabot.yml`, Commits "build(deps)" | Aktualisiert pip, npm und GitHub Actions. |

## 3. API-Dokumentation

### 3.0 Konventionen

- **Basis-URL:** `http://<host>` (unverschlüsselt). Der Host wird von `validate_host` geprüft (IPv4, IPv6 in eckigen Klammern oder Hostname, optionaler Port, optionales `http://` oder `https://`; kein Pfad, keine Abfrage, keine Zugangsdaten). Ein `https://`-Basis wird von der Prüfung und `_format_base_url` akzeptiert; das Modem ist laut `SECURITY.md` nur über HTTP dokumentiert.
- **Authentifizierung:** Cookie `SID`, ausgegeben vom Login-`POST /`. Der Login-POST (E3) sendet nur `Cookie: _TESTCOOKIESUPPORT=1`; jede spätere authentifizierte Anfrage (E4-E8) sendet `Cookie: SID=<sid>; _TESTCOOKIESUPPORT=1`.
- **Cache-Umgehung:** Parameter `_=<Epoch-ms>` bei den beiden XML-Endpunkten.
- **Zeitlimits:** 15 s gesamt je Anfrage (Argument `timeout`, Standard; gilt für die vom Client selbst angelegte Sitzung, die die Integration immer nutzt), 5 s für Logout (`asyncio.timeout(5)`), 5 s für die Modell-Abfrage (`asyncio.timeout(5)`, siehe E1); der Coordinator umschließt die gesamte Aktualisierung mit 30 s (`asyncio.timeout(30)`).
- **Serialisierung:** eine `asyncio.Lock` je Client; alle Modemaufrufe, einschließlich Logout (E8), laufen nacheinander.
- **Weiterleitungen:** Jede Anfrage der E4-E7 mit `SID` nutzt `allow_redirects=False`. Login-Seite und Token-GET (E1, E2) folgen Weiterleitungen (siehe F-05). Der Logout-POST (E8) trägt ebenfalls `SID`, setzt aber kein `allow_redirects=False`; aiohttp folgt bei POST standardmäßig Weiterleitungen (F-14).

### 3.1 E1: Login-Seite (Abfrage und Login-Schritt 1)

| Punkt | Wert |
|---|---|
| Zweck | Login-Seite lesen. Im Login-Schritt 1 (prüfen, dass die Token-Variable existiert) und von `async_probe_model` (ohne Anmeldung), um den `<title>` zu lesen. |
| Authentifizierung | Keine. |
| Methode und Pfad | `GET /` |
| Anfrage | Kein Body. Login-Schritt 1 folgt Weiterleitungen; die Abfrage nutzt `allow_redirects=False` und die von der Konfiguration übergebene gemeinsame Sitzung von Home Assistant (`config_flow.py` 213), nicht die eigene Client-Sitzung. |
| Antwort | HTML. Muss `_sessionTmpToken = '<Hex-Escapes>'` (JavaScript-Variable) enthalten. Abfrage: `<title>` mit HTML-Zeichenreferenzen, z. B. Modellname. |
| Parameter | Keine. |
| Erfolg | HTTP 200. |
| Fehler | Status ungleich 200 beim Login: `ZteH186ConnectionError`. Verbindung oder Zeitlimit beim Login: `ZteH186ConnectionError` (`api.py` 423-426). Fehlende Token-Variable: `ZteH186ProtocolError`. Abfrage: jeder Fehler ergibt `None` (kein H186). Antwort über 512 KiB: `ZteH186ProtocolError`. |
| Wiederholung | Keine auf Anfrageebene. Die Abfrage wird beim nächsten Intervall wiederholt; die Einrichtung über den Backoff `ConfigEntryNotReady` von Home Assistant. |
| Sitzung | Legt keine Sitzung an. |

### 3.2 E2: Login-Token

| Punkt | Wert |
|---|---|
| Zweck | Numerische Aufgabe für den Passwort-Hash abrufen. |
| Authentifizierung | Keine (Referer = Login-Seite). |
| Methode und Pfad | `GET /function_module/login_module/login_page/logintoken_lua.lua` |
| Anfrage | Kopfzeile `Referer: <base>/`. |
| Antwort | Body mit dem Dezimal-Token. Der Client nimmt die erste Ziffernfolge (`re.search(r"(\d+)")`). Maximal 4 KiB. |
| Fehler | Status ungleich 200: `ZteH186ConnectionError` ("Login token endpoint returned HTTP ..."), damit kein falscher Hash gesendet wird (Test `test_token_endpoint.py`). Keine Ziffern: `ZteH186ProtocolError`. Verbindung oder Zeitlimit: `ZteH186ConnectionError` ("Failed to fetch login token", `api.py` 441-442). |
| Wiederholung | Keine. |
| Sitzung | Vom Modem gesetzte Cookies gehen in die gemeinsame Jar. |

### 3.3 E3: Login-Übermittlung

| Punkt | Wert |
|---|---|
| Zweck | Anmelden; `SID` erhalten. |
| Authentifizierung | Keine. |
| Methode und Pfad | `POST /` (Formulardaten). |
| Request-Body | `Username=<Benutzer>`, `Password=<Hash>`, `action=login`. Hash = kleingeschriebenes Hex-SHA-256 von `Passwort + Token` (UTF-8). **Kein** Feld `_sessionTOKEN` (CHANGELOG 1.3.0: Hinzufügen ergibt eine nicht autorisierte SID). |
| Kopfzeilen | `Referer: <base>/`, `Content-Type: application/x-www-form-urlencoded`, `Cookie: _TESTCOOKIESUPPORT=1`. |
| Weiterleitungen | Deaktiviert (`allow_redirects=False`). |
| Antwort | `Set-Cookie: SID=<sid>; ...`. Der Client nimmt die erste `SID` aus den rohen `Set-Cookie`-Kopfzeilen, fällt auf `resp.cookies` und dann auf die Cookie-Jar zurück. |
| Fehler | Keine SID: `ZteH186AuthError` ("no SID session cookie received"). Verbindung oder Zeitlimit: `ZteH186ConnectionError`. |
| Wiederholung | Keine innerhalb des Handshakes. |
| Sitzung | Setzt `_sid` zu Beginn zurück (`api.py` 415). Übernimmt die SID aus der Antwort (479-480) vor der Autorisierungsprüfung in Schritt 4. Die SID einer abgelehnten Anmeldung bleibt daher gespeichert und wird nicht abgemeldet (F-11, Issue #41, PR #44). `_is_authenticated` wird erst nach Schritt 4 gesetzt. |

### 3.4 E4: DSL-Statusseite (Vorbereitung, Login-Schritt 4)

| Punkt | Wert |
|---|---|
| Zweck | Die Sitzung in den Zustand bringen, den das Modem erwartet, bevor Daten angefordert werden (`docs/PROTOCOL.md`: "erforderlich"). |
| Authentifizierung | `SID`. |
| Methode und Pfad | `GET /getpage.lua?pid=1002&nextpage=Internet_AdminInternetStatus_DSL_t.lp` |
| Anfragekopfzeilen | `Referer: <base>/`, `Cookie: SID=<sid>; _TESTCOOKIESUPPORT=1`, `allow_redirects=False`. |
| Antwort | HTML, das auf `internet_dsl_interface_lua.lua` verweist. |
| Erfolgsprüfung | HTTP 200 **und** der Verweis ist vorhanden. Sonst `ZteH186AuthError` ("did not authorize the session"). |
| Fehler | Verbindung oder Zeitlimit: `ZteH186ConnectionError`. |
| Wiederholung | Keine. |

### 3.5 E5: Statusseite für Gerätedaten (Vorbereitung)

| Punkt | Wert |
|---|---|
| Zweck | Zweite Seite, die das Modem vor der Gerätedaten-Anfrage braucht (`docs/IDENTITY.md`). |
| Authentifizierung | `SID`. |
| Methode und Pfad | `GET /getpage.lua?pid=1002&nextpage=ManagDiag_StatusManag_t.lp` |
| Anfrage | `Cookie: SID=<sid>; _TESTCOOKIESUPPORT=1`, `allow_redirects=False`. Der Body wird gelesen und verworfen (maximal 512 KiB). Der Statuscode wird nicht geprüft. |
| Fehler | Verbindung oder Zeitlimit: `ZteH186ConnectionError`. |

### 3.6 E6: Gerätedaten

| Punkt | Wert |
|---|---|
| Zweck | Identität des Modems: Seriennummer, MAC-Adresse, Modell, Hardware-, Software-, Boot- und DSL-Firmwareversionen. |
| Authentifizierung | `SID`. |
| Methode und Pfad | `GET /common_page/ManagReg_lua.lua?_=<Epoch-ms>` (nach E5) |
| Anfragekopfzeilen | `X-Requested-With: XMLHttpRequest`, `Accept: application/xml, text/xml, */*; q=0.01`, `Referer: <base>/getpage.lua?...ManagDiag...`, `Cookie: SID=<sid>; _TESTCOOKIESUPPORT=1`, `allow_redirects=False`. |
| Antwort | XML `<ajax_response_xml_root>` mit Name-Wert-Paaren (Format in 3.9). Verwendete Schlüssel: `SerialNumber`, `MACAddress`, `ModelName`, `HardwareVer`, `SoftwareVer`, `BootVer`, `ModelFirmwareVer`, `IF_ERRORSTR`. `systemTime` steht in `docs/IDENTITY.md`, wird aber nicht gelesen. |
| Erfolg | HTTP 200, kein `SessionTimeout`, `IF_ERRORSTR` leer oder `SUCC`, Seriennummer passt zu `^[A-Za-z0-9]{6,32}$`. |
| Parameter | Keine. |
| Fehler | `SessionTimeout` oder Status ungleich 200: als abgelaufene Sitzung behandelt (eine Neuanmeldung). Scheitert die Wiederholung ebenso: `ZteH186ProtocolError` ("did not return its device information", `api.py` 558-559). Fehlertext des Modems: `ZteH186ProtocolError`. Seriennummer fehlt oder ist ungültig: `ZteH186ProtocolError`. Verbindung oder Zeitlimit: `ZteH186ConnectionError` (`api.py` 603-605). Maximal 256 KiB. |
| Wiederholung | Eine Neuanmeldung und eine Wiederholung von E5 und E6 innerhalb von `async_get_device_info`. |
| Sitzung | Wird einmal je Einrichtung von `__init__._async_ensure_identity` genutzt (`__init__.py` 91). Ein `ZteH186Error` dort behält die gespeicherte Seriennummer, die Einrichtung läuft weiter (nur Warnung, wenn keine gespeichert ist; `__init__.py` 92-104). Eine abweichende Seriennummer löst `ConfigEntryError` `wrong_modem` aus. Ebenso bei der Prüfung im Config Flow (`config_flow.py` 109-118), Zuordnung siehe 3.8. |

### 3.7 E7: DSL-Leitungsdaten (die Abfrage)

| Punkt | Wert |
|---|---|
| Zweck | Alle Leitungsmesswerte in einer Antwort. |
| Authentifizierung | `SID`. |
| Methode und Pfad | `GET /common_page/internet_dsl_interface_lua.lua?_=<Epoch-ms>` |
| Anfragekopfzeilen | `X-Requested-With: XMLHttpRequest`, `Accept: application/xml, text/xml, */*; q=0.01`, `Referer: <base>/getpage.lua?...Internet_AdminInternetStatus_DSL_t.lp`, `Cookie: SID=<sid>; _TESTCOOKIESUPPORT=1`, `allow_redirects=False`. |
| Antwort | XML wie in 3.9. Die Werte stehen in der Tabelle in Abschnitt 5.2. |
| Erfolg | HTTP 200, kein `SessionTimeout`, `IF_ERRORSTR` leer oder `SUCC`, mindestens ein DSL-Wert vorhanden (`Status` oder ein bekannter Schlüssel). |
| Parameter | Außer der Cache-Umgehung `_` keine. |
| Fehler | Verbindung oder Zeitlimit bei der Anfrage: `ZteH186ConnectionError` (`api.py` 671-674). Fehler der Neuanmeldung selbst (`ZteH186AuthError`, `ZteH186ConnectionError`) werden unverändert weitergereicht. Status ungleich 200 oder `SessionTimeout`: Neuanmeldung, danach ein Wiederholungsversuch. Wiederholung mit Status ungleich 200: `ZteH186ProtocolError` ("after re-login"). Wiederholung weiterhin `SessionTimeout`: `ZteH186AuthError`. Fehlertext des Modems: `ZteH186ProtocolError`. Kein DSL-Wert: `ZteH186ProtocolError`. Status `Up` mit fehlenden Pflichtwerten: einmalige Warnung je verschiedener Menge, Werte `None`. |
| Wiederholung | Eine Neuanmeldung und eine Wiederholung je Aufruf. Kein Backoff. Die nächste Abfrage beginnt von vorn. |
| Sitzung | Neuanmeldung, wenn `_sid` fehlt oder abgelaufen ist. |

### 3.8 Fehlerzuordnung zu Home Assistant

| Client-Ausnahme | Verhalten des Coordinators (`coordinator.py`) | Wirkung auf Entitäten | Reparatur / Neuanmeldung |
|---|---|---|---|
| `ZteH186AuthError` bei der Einrichtung (erste Aktualisierung, noch keine Daten) | `ConfigEntryAuthFailed` | Einrichtung stoppt, Neuanmeldungs-Flow startet. | Neuanmeldungs-Flow. |
| `ZteH186AuthError` im Betrieb, erste Ablehnung | `UpdateFailed` ("auth_retry") | Entitäten nicht verfügbar bis zur nächsten Abfrage. | Keine. |
| `ZteH186AuthError` im Betrieb, zweite Ablehnung in Folge | `ConfigEntryAuthFailed` ("auth_failed") | Neuanmeldungs-Flow. | Neuanmeldungs-Flow. |
| `ZteH186ConnectionError` | `UpdateFailed` ("cannot_connect") | Nicht verfügbar. | Keine. |
| `TimeoutError` (30 s) | `UpdateFailed` ("update_timeout") | Nicht verfügbar. | Keine. |
| `ZteH186ProtocolError` | `UpdateFailed` ("protocol_error"); Sitzung wird freigegeben, wenn `release_session` aktiv ist. | Nicht verfügbar. | Keine. |
| `ZteH186Error` bei der Identitätsabfrage während der Einrichtung (`__init__.py` 92-104) | Kein Fehler; Warnung nur, wenn keine Seriennummer gespeichert ist | Einrichtung geht weiter | Keine. |
| `ConfigEntryError` `wrong_modem` oder `duplicate_modem` (`__init__.py` 108-123) | Einrichtung schlägt fehl; Client wird geschlossen (`__init__.py` 62-64) | Eintrag nicht geladen | Nur Meldung (Übersetzungsschlüssel). |

Auth-Ablehnungen (`ZteH186AuthError`) geben in keinem Zweig von `coordinator.py` 79-95 die Sitzung frei; das gilt auch für die Zweige Zeitlimit und Verbindungsfehler. Nur Protokollfehler und erfolgreiche Abfragen geben die Sitzung frei, wenn `release_session` aktiv ist (F-11).

Prüfung im Config Flow (`config_flow.py` 109-118, nicht Teil des Coordinators): `ZteH186AuthError` → `invalid_auth`; `ZteH186ConnectionError` → `cannot_connect`; jeder andere `ZteH186Error` (etwa `ZteH186ProtocolError`) → `cannot_connect`, mit protokollierter Warnung; jede andere Ausnahme → `unknown`, mit protokolliertem Traceback.

Einrichtung: Ein fehlgeschlagene erste Aktualisierung mit `UpdateFailed` lässt Home Assistant die Einrichtung später erneut versuchen (`ConfigEntryNotReady`, Standardverhalten von `async_config_entry_first_refresh`; das ist Verhalten von HA, nicht durch die Tests des Repositorys geprüft).

### 3.9 XML-Antwortformat

Das Beispiel ist veranschaulichend (erfundene Werte und Parameternamen), kein Mitschnitt:

```xml
<ajax_response_xml_root>
  <IF_ERRORSTR>SUCC</IF_ERRORSTR>
  <Downstream_current_rate>116798</Downstream_current_rate>
  <Instance>
    <ParaName>Some_parameter</ParaName>
    <ParaValue>some value</ParaValue>
  </Instance>
</ajax_response_xml_root>
```

- Jedes Element mit nicht leerem Text wird zu `Name -> Text` (Tag ohne Namensraum).
- Jede `Instance` liefert `ParaName -> ParaValue`-Paare.
- Spätere Duplikate überschreiben frühere stillschweigend (F-12).
- Parsen: Regex für das Wurzelelement mit `DOTALL`, danach `xml.etree.ElementTree`. Ungültige Syntax ergibt `ZteH186ProtocolError`.
- Der Parser ist `xml.etree.ElementTree`; der Code behält keine Struktur außer dem flachen Wörterbuch. Wie DTD-definierte Entitäten behandelt werden, ist im Repository nicht geprüft **(unbelegt)**. Testfixtures sind synthetisch (`tests/fixtures/*.xml`).

### 3.10 E8: Logout (Freigabe der Sitzung)

| Punkt | Wert |
|---|---|
| Zweck | Die einzige Admin-Sitzung des Modems freigeben (Logout-Anfrage der Weboberfläche). |
| Authentifizierung | `SID` (wird gesendet, falls vorhanden). |
| Methode und Pfad | `POST /` |
| Request-Body | `IF_LogOff=1`, `IF_LanguageSwitch=` (Formulardaten). |
| Kopfzeilen | `Cookie: SID=<sid>; _TESTCOOKIESUPPORT=1`, `Referer: <base>/`. |
| Antwort | Body wird gelesen und ignoriert (maximal 512 KiB). Status wird nicht geprüft. |
| Zeitlimit | 5 s. |
| Weiterleitungen | Nicht deaktiviert (aiohttp-Standard bei POST). Ausnahme von der SID-Regel in Abschnitt 3.0 (F-14). |
| Fehler | Zeitlimit, Client-Fehler, Protokollfehler: auf Debug-Ebene protokolliert, nie ausgelöst. |
| Wiederholung | Keine. |
| Sitzung | Setzt `_sid` und `_is_authenticated` immer zurück, auch wenn die Anfrage fehlschlägt. Übersprungen, wenn keine Sitzung oder SID vorhanden ist. |
| Nachweis | Implementiert und mit einer Fake-Sitzung getestet (`tests/test_api_identity.py`). Wirkung am echten Modem: **(unbelegt)** im Repository, obwohl `IDENTITY.md` und CHANGELOG 1.5.0 die beabsichtigte Wirkung beschreiben. |

### 3.11 Zusammenfassung der Sitzungsbehandlung

| Aspekt | Verhalten |
|---|---|
| Anlage | Lazy beim ersten Aufruf. Der Client legt nur eine Sitzung an, wenn keine übergeben wurde (`_custom_session=False`). Die Integration übergibt nicht die gemeinsame Sitzung von Home Assistant (`inject-websession` ist `todo`). Ausnahme ist die Modell-Abfrage im Config Flow, sie nutzt die gemeinsame Sitzung (`config_flow.py` 213). |
| Lebensdauer | Login beim ersten Aufruf, danach zwischengespeichert in `_sid`. Neuanmeldung bei `SessionTimeout`, Status ungleich 200 oder nach Logout. |
| Logout | Beim Entladen (`__init__.py` 251-257), beim Stopp von Home Assistant (58-60), nach fehlgeschlagener Einrichtung (62-64), vor einer Prüfung im Config Flow, die einen laufenden Eintrag betrifft (`config_flow.py` 95-97), und nach jeder erfolgreichen Abfrage oder einem Protokollfehler, wenn `release_session` aktiv ist (`coordinator.py` 112-122). |
| Nebenläufigkeit | Eine Sperre je Client; Dialoge nutzen einen eigenen Client, melden aber zuvor laufende Einträge ab. |
| Speicherung | SID nur im Speicher (`_sid`) und in der Cookie-Jar. Die Debug-Ausgabe zeigt die ersten vier Zeichen (F-03). |

## 4. Reverse-Engineering-Erkenntnisse

Vertrauensgrade: **Hoch** = an einem echten Modem bestätigt (dokumentierte Beobachtung, behobener Fehler oder Hinweis aus echter Hardware) **und** durch Code und Tests abgedeckt. **Mittel** = nur mit synthetischen Fixtures umgesetzt und getestet oder ohne Gerätenachweis dokumentiert. **Niedrig** = dokumentiert oder angenommen, im Repository nicht verifiziert.

| ID | Erkenntnis | Vertrauensgrad | Beleg |
|---|---|---|---|
| RE-01 | Die Login-Seite speichert ein Sitzungstoken als JavaScript-Variable mit `\xNN`-Hex-Escapes. | Hoch | Code `_decode_session_token`; Fälle in `tests/test_api.py`; `docs/PROTOCOL.md`. |
| RE-02 | Das dekodierte Seiten-Token wird beim Login **nicht** gesendet. Es hinzuzufügen führt zu einer nicht autorisierten SID. | Hoch | Code-Kommentar in `_async_login_internal`; CHANGELOG 1.3.0 "Login was completely broken" (Korrektur). |
| RE-03 | Login = `SHA-256(Passwort + numerisches Token)`, hex-kodiert, Feld `Password`. | Hoch | Code; CHANGELOG 1.3.0 ("matches the modem's own web form"). |
| RE-04 | Das Login-Token kommt von `logintoken_lua.lua` als Dezimalzeichenkette. | Hoch | Code; Fehlertest für HTTP-Fehler am Token-Endpunkt. |
| RE-05 | Eine SID wird auch bei abgelehnten Zugangsdaten gesetzt. Der eigentliche Test ist, ob die Statusseite danach den Verweis auf den DSL-Endpunkt enthält. | Hoch | Code-Kommentar in `_async_login_internal`; Test `test_unauthorized_session_raises_auth_error` (`test_api.py`); CHANGELOG 1.3.0 und 1.7.1. |
| RE-06 | Die DSL-Datenanfrage wird nur beantwortet, wenn in derselben Sitzung die DSL-Statusseite angefordert wurde. | Hoch | `docs/PROTOCOL.md` "erforderlich"; Testhilfe `fake_modem`. |
| RE-07 | Die Gerätedaten werden nur beantwortet, wenn zuvor die Statusseite `ManagDiag_StatusManag` angefordert wurde. | Hoch | `docs/IDENTITY.md` ("Verified on a real H186 on 2026-11-20"). |
| RE-08 | Eine falsche oder nicht autorisierte Sitzung wird mit der Zeichenkette `SessionTimeout` und HTTP 404 oder ähnlich beantwortet. | Hoch | CHANGELOG 1.3.0; Codeprüfungen; `session_timeout.xml` (synthetisch). |
| RE-09 | Das Modem erlaubt eine Admin-Sitzung gleichzeitig; eine nicht abgemeldete Sitzung blockiert den nächsten Login minutenlang. | Mittel | `docs/IDENTITY.md` ("for some minutes"), CHANGELOG 1.5.0, README Known Limitations. Keine Zeitmessung im Repository. |
| RE-10 | Logout ist `POST /` mit `IF_LogOff=1` und `IF_LanguageSwitch`. | Mittel | Code und Fake-Tests; Endpunkt übernommen aus dem Logout-Link der Weboberfläche (`docs/IDENTITY.md`). Wirkung im Repository nicht gemessen. |
| RE-11 | Das Modem braucht eventuell das Cookie `_TESTCOOKIESUPPORT=1` beim Login. | Mittel | Code-Kommentar "Some ZTE firmware builds require"; keine Firmware-Matrix. |
| RE-12 | DSL-Werte: Raten in kbit/s (Teiler 1000 auf Mbit/s), Rauschmarge, Dämpfung, Leistung und INP in Zehnteln (Teiler 10). | Mittel | `DSL_FIELDS` und `conftest.py` (Werte als "from real hardware" beschrieben); synthetische Fixtures. |
| RE-13 | Showtime (`Showtime_start`) in Sekunden; Datenpfad und Kapselung sind Text. | Niedrig | Feldreferenz in `docs/HomeAssistant.md` ("folgt der Bash-Vorlage ... keine allgemeine Firmwaregarantie"). |
| RE-14 | Einheiten von INP und Interleaving-Verzögerung (Symbole und ms) sowie die Richtung der Fehlerzähler (Up/Down) sind **(unbelegt)**. | Niedrig | `docs/HomeAssistant.md` verlangt unabhängige Bestätigung am Gerät. |
| RE-15 | Der `<title>` der Login-Seite trägt den Modellnamen mit HTML-Zeichenreferenzen. | Mittel | `_decode_references` und Tests der Modellabfrage; die DHCP-Erkennung hängt davon ab. |
| RE-16 | Das Modem nutzt ein festes Hersteller-MAC-Präfix, auf das die DHCP-Erkennung prüft. | Mittel | Eintrag `dhcp` in `manifest.json`; `docs/IDENTITY.md`: MAC stimmt mit dem Netz überein (echtes Gerät). |
| RE-17 | Das DSL-Antwortfeld `Status` nimmt Werte wie `Up`, `Down`, trainingsähnliche Werte, `Show Time`, `Connected` an. | Mittel | Zuordnung in `_normalize_dsl_status` und CHANGELOG 1.7.1; keine vollständige Liste der Firmwarezustände. |
| RE-18 | Das Modem sperrt das Admin-Konto nach wiederholten Fehlanmeldungen (`DisplayLockTime`). | Niedrig | Nur README Known Limitations; kein Codepfad, kein Mitschnitt. |
| RE-19 | Mitschnitte echter Geräte müssen anonymisiert werden, bevor sie zu Fixtures werden. | Hoch | `scripts/anonymize_capture.py`, `docs/PROTOCOL.md`, Tests `test_anonymize_capture.py`. |

## 5. Gerätemodell

### 5.1 Identität und Geräteregister

| Feld | Quelle | Gespeichert in |
|---|---|---|
| Unique-ID des Konfigurationseintrags | `SerialNumber` (E6) | `entry.unique_id` |
| Titel | `ZTE H186 (<serial>)` (generiert); ein vom Nutzer gewählter Titel bleibt | `entry.title` |
| Geräte-Kennung | `(zte_h186, <serial>)` | Geräteregister |
| Gerätename | `ZTE H186` | Geräteregister |
| Hersteller | `ZTE` | Geräteregister |
| Modell | `ModelName`, Rückfall `H186` | Geräteregister |
| Seriennummer | Gespeicherte Seriennummer, im Geräteregister angezeigt | Geräteregister, `entry.data["serial_number"]` |
| Hardware- / Softwareversion | `HardwareVer` / `SoftwareVer` | Geräteregister (nur wenn bekannt) |
| MAC-Adresse | `MACAddress`, normalisiert auf `aa:bb:cc:dd:ee:ff` | `entry.data["mac_address"]` (nicht in den Geräteverbindungen) |
| Konfigurations-URL | Basis-URL des Modems | Geräteregister |

Die Unique-IDs der Entitäten sind `<serial>_<key>`. Frühere Unique-IDs waren `<host>_<key>` (Versionen 1.0 bis 1.2.x) und `<entry id>_<key>` (Versionen 1.3.0 bis 1.4.1). Beide werden migriert (`__init__._async_migrate_host_to_entry_id`, `_async_migrate_registries`; CHANGELOG 1.3.0 und 1.5.0).

### 5.2 Entitätszuordnung (27 Sensoren, 2 Binärsensoren, 1 Button)

Einheiten und Klassen wie in `sensor.py`. "Diag" = `EntityCategory.DIAGNOSTIC`. Standardnamen aus `strings.json` (en).

| Schlüssel (Entität) | Modemschlüssel | Einheit / Klasse | Kategorie | Hinweise |
|---|---|---|---|---|
| `downstream_sync` | `Downstream_current_rate` /1000 | Mbit/s, DATA_RATE, MEASUREMENT | Haupt | Pflicht bei Up. |
| `upstream_sync` | `Upstream_current_rate` /1000 | Mbit/s, DATA_RATE | Haupt | Pflicht bei Up. |
| `downstream_max` | `Downstream_max_rate` /1000 | Mbit/s, DATA_RATE | Haupt | Erreichbare Rate. |
| `upstream_max` | `Upstream_max_rate` /1000 | Mbit/s, DATA_RATE | Haupt | Erreichbare Rate. |
| `downstream_capacity_ratio` | berechnet Sync / Max | % | Diag | `None`, wenn Sync oder Max fehlt. |
| `downstream_snr` | `Downstream_noise_margin` /10 | dB, SIGNAL_STRENGTH | Haupt | Pflicht bei Up. |
| `upstream_snr` | `Upstream_noise_margin` /10 | dB, SIGNAL_STRENGTH | Haupt | Pflicht bei Up. |
| `downstream_attenuation` | `Downstream_attenuation` /10 | dB | Haupt | Pflicht bei Up. |
| `upstream_attenuation` | `Upstream_attenuation` /10 | dB | Haupt | Pflicht bei Up. |
| `downstream_power` | `Downstream_power` /10 | dBm | Diag | Optional. |
| `upstream_power` | `Upstream_power` /10 | dBm | Diag | Optional. |
| `profile` | `CurrentProfile` | Text | Haupt | Pflicht bei Up. |
| `modulation` | `Module_type` | Text | Haupt | Pflicht bei Up. |
| `dsl_status` | `Status` | ENUM: connected, disconnected, initializing, idle, no_signal, disabled | Haupt | Normalisiert; Rohwert nur in der Diagnose. |
| `data_path` | `Data_path` | Text | Diag | Optional. |
| `link_encapsulation` | `tLinkEncapsulationUsed` | Text | Diag | Optional. |
| `showtime` | `Showtime_start` | s, DURATION | Diag | Kein Summenzähler (CHANGELOG 1.3.0). |
| `downstream_interleave_depth` | `DownInterleavedepth` | Ganzzahl | Diag | Optional. |
| `upstream_interleave_depth` | `UpInterleaveDepth` | Ganzzahl | Diag | Optional. |
| `downstream_interleave_delay` | `DownInterleaveDelay` | ms, DURATION | Diag | Optional. Einheit (RE-14). |
| `upstream_interleave_delay` | `UpInterleaveDelay` | ms, DURATION | Diag | Optional. Einheit (RE-14). |
| `downstream_inp` | `DownstreamInp` /10 | Symbole | Diag | Einheit (RE-14). |
| `upstream_inp` | `UpstreamInp` /10 | Symbole | Diag | Einheit (RE-14). |
| `downstream_crc` | `DownCrc_errors` | Anzahl, TOTAL_INCREASING | Diag | Rücksetzverhalten **(unbelegt)** (F-08). |
| `upstream_crc` | `UpCrc_errors` | Anzahl, TOTAL_INCREASING | Diag | Rücksetzverhalten **(unbelegt)** (F-08). |
| `downstream_fec` | `Fec_errors` | Anzahl, TOTAL_INCREASING | Diag | Korrigierte Fehler. |
| `upstream_fec` | `Atuc_fec_errors` | Anzahl, TOTAL_INCREASING | Diag | Korrigierte Fehler. |
| `dsl_link` (binär) | `Status` und `Downstream_current_rate` | CONNECTIVITY; an, wenn Status verbunden und Sync > 0 | Haupt | |
| `line_noise_warning` (binär) | SNR beider Richtungen | PROBLEM, Diag; an, wenn eine SNR < 6,0 dB; `None`, wenn eine fehlt | Diag | Schwelle fest im Code. |
| `refresh_stats` (Button) | keiner | löst `async_request_refresh` aus | Diag | `PARALLEL_UPDATES = 1`. |

Das README nennt "27 sensors". Die Zählung in `sensor.py` stimmt überein.

### 5.3 Normalisierung des DSL-Status

Der Rohwert wird kleingeschrieben, Leerzeichen, Bindestriche und Unterstriche werden entfernt, dann gilt:
`up`, `connected`, `showtime` ergeben `connected`; `down`, `disconnected` ergeben `disconnected`; `idle`, `disabled`, `nosignal` ergeben `no_signal`. Token mit `init`, `train`, `handshake`, `establish` oder `config` ergeben `initializing`. Alles andere ergibt `disconnected`. `None` bleibt `None`.

### 5.4 Bekannte Einschränkungen

- Messwerte erscheinen nur in Showtime. Eine Leitung im Down- oder Trainingszustand lässt die meisten Felder weg (`README` Known Limitations).
- Nur eine Admin-Sitzung. Parallele Browser-Anmeldungen können die Integration bis zur nächsten Abfrage stören (`README`, `SECURITY.md`).
- Nur lesend, absichtlich. Kein Schreib-Endpunkt ist implementiert.
- Nur unverschlüsseltes HTTP (kein TLS). Ein `https://`-Präfix wird in der Adresse akzeptiert, das Modem ist aber nur über HTTP dokumentiert.
- Adressänderung wird durch das Identitätsdesign (D-1) verkraftet, das Modem muss aber unter der gespeicherten Adresse erreichbar bleiben, bis es neu konfiguriert oder per DHCP wiedergefunden wird.
- Der Standardhost im Config Flow liegt im privaten Adressbereich (siehe Code `STEP_USER_DATA_SCHEMA`); er ist nur ein Vorschlag.

### 5.5 Firmware-Besonderheiten

| Thema | Bekannte Fakten | Status |
|---|---|---|
| Sitzungsmodell | Eine Admin-Sitzung; SID braucht Vorbereitung über die Statusseite; Gerätedaten brauchen eine zweite Statusseite. | Am Gerät bestätigt (RE-06, RE-07). |
| Login-Besonderheiten | Kein Feld `_sessionTOKEN`; Cookie `_TESTCOOKIESUPPORT=1`. | Am Gerät bestätigt (RE-02); Notwendigkeit des Cookies Mittel (RE-11). |
| Unvollständige Antworten | Eine Leitung, die Up meldet, kann Werte weglassen; die Warnung nennt sie. | Code und Tests (`test_fixtures.py`, `test_parser.py`). Reales Beispiel **(unbelegt)**. |
| Abdeckung der Firmwareversionen | Nur Modelltitel "H186" und Versionen, zur Laufzeit gelesen. | Lücke: keine Matrix geprüfter Firmwareversionen. |
| Verkabelung | Das Root-`docs/HomeAssistant.md` und das README beschreiben ein Schema mit zwei Ports (WAN und LAN), DHCP des Modems aus. | Einrichtungshinweis, nicht durch das Repository verifiziert (siehe Hinweis in `docs/HomeAssistant.md`). |

## 6. Home-Assistant-Konformität

Bewertungsskala: **Erfüllt** (eingehalten und in Code oder Tests belegt), **Teilweise** (teilweise eingehalten), **Offen** (nicht eingehalten), **Befreit** (in `quality_scale.yaml` als ausgenommen erklärt). Regelnamen folgen `quality_scale.yaml`.

| Bereich | Regel / Anforderung | Erklärt | Bewertung | Beleg |
|---|---|---|---|---|
| Config Flow | config-flow, test-before-configure, unique-config-entry | done | Erfüllt | `config_flow.py`: prüft Anmeldung, DSL-Daten und Gerätedaten, bevor angelegt wird; Unique-ID = Seriennummer. |
| Config Flow | config-flow-test-coverage | done | Erfüllt (nicht ausgeführt) | `tests/test_config_flow.py` (9 Testfunktionen). |
| Rekonfiguration | reconfiguration-flow | done | Erfüllt | `async_step_reconfigure`; behält Identität; weist anderes Modem ab (`wrong_device`). |
| Neuanmeldung | reauthentication-flow | done | Erfüllt | `async_step_reauth_confirm`; Regel mit zwei Ablehnungen. |
| Optionen | Options Flow mit Neuladen | done | Erfüllt | `OptionsFlowWithReload`; Bereich 15-600 s. |
| Erkennung | discovery, discovery-update-info | done | Erfüllt | DHCP über MAC-Präfix; bekanntes Modem bekommt neue Adresse; Seitentitel wird vor dem Angebot geprüft. |
| Reparaturen | repair-issues | exempt | Befreit (begründet) | Neueingabe der Zugangsdaten übernimmt die Neuanmeldung. Die Roadmap im README nennt einen Reparaturhinweis als Idee. |
| Unique-IDs | entity-unique-id, has-entity-name | done | Erfüllt | `<serial>_<key>`, `_attr_has_entity_name = True`. |
| Geräteregister | devices | done | Erfüllt, siehe F-01 | `entity.py` setzt die optionalen Felder als Wörterbucheinträge; Issue #39. |
| Coordinator | appropriate-polling, common-modules | done | Erfüllt | `DataUpdateCoordinator`, 60 s Standard, Bereich 15-600 s. |
| Laufzeitdaten | runtime-data | done | Erfüllt | `ConfigEntry[ZteH186DataUpdateCoordinator]`, `entry.runtime_data`. |
| Ausnahmen | exception-translations, action-exceptions | done/exempt | Erfüllt | Übersetzte Meldungen für `UpdateFailed` und `ConfigEntryAuthFailed` in vier Sprachen. |
| Nicht verfügbar | entity-unavailable, log-when-unavailable | done | Erfüllt | `CoordinatorEntity`; Warnungen werden auf eine je Änderung reduziert. |
| Entladen | config-entry-unloading | done | Erfüllt | `async_unload_entry` schließt den Client (Logout). |
| Parallele Aktualisierungen | parallel-updates | done | Erfüllt | `PARALLEL_UPDATES` in jeder Plattform. |
| Diagnose | diagnostics | done | Erfüllt | Geschwärzt; Allow-List (Abschnitt 7.4). |
| Übersetzungen | entity-translations, icon-translations | done | Erfüllt | `strings.json`, `icons.json`, vier Sprachdateien. Gleichheit der Sprachdateien in dieser Prüfung nicht kontrolliert. |
| Kategorien | entity-category, entity-device-class | done | Erfüllt | Diag-Kategorien; Geräteklassen für Raten, SNR, Leistung, Dauer. |
| Standardmäßig deaktiviert | entity-disabled-by-default | exempt | Befreit (begründet) | Ausführliche Messwerte stehen in der Diag-Kategorie. |
| Async | async-dependency | done | Erfüllt | Nur aiohttp, keine blockierende E/A im Client. |
| Sitzungsinjektion | inject-websession | todo | Offen | Der Client besitzt seine Sitzung (Logik `_custom_session`). |
| Typisierung | strict-typing | todo | Teilweise | `mypy` strikt in der CI für `custom_components`; kein `py.typed`-Marker (`quality_scale.yaml`). |
| Tests | test-coverage, test-before-setup | done | Teilweise | 156 Testdefinitionen; CI-Schwelle 90 %; in dieser Prüfung nicht ausgeführt (Abschnitt 9). |
| Abhängigkeiten | dependency-transparency | done | Erfüllt | Keine Drittanbieter-Abhängigkeiten. |
| Manifest | Manifest-Schlüssel, Kategorien | done | Erfüllt | `quality_scale: gold`, `iot_class: local_polling`, `integration_type: device`, `codeowners`, `issue_tracker`. |
| Hassfest/HACS | CI-Jobs | - | (unbelegt) | `.github/workflows/validate.yml` führt HACS und hassfest aus; Ergebnisse in dieser Prüfung nicht gesehen. |

Gesamtnote Home-Assistant-Konformität: **B** (Abschnitt 12). Die Gold-Angabe ist eine
Selbsteinschätzung. Die offenen Punkte F-01 (Issue #39) und F-02 (Issue #40) betreffen sie direkt.

## 7. Sicherheit

### 7.1 Zugangsdaten

| Thema | Aktueller Stand | Quelle |
|---|---|---|
| Speicherung | Benutzername, Passwort, Host, Seriennummer und MAC im Konfigurationseintrag (`.storage`). Klartext in der HA-Speicherung und in Backups. | `SECURITY.md` Bedrohungsmodell; `__init__.py`. |
| Passwort in Formularen | Maskiertes `TextSelector` (`PASSWORD`) in Benutzer-, Rekonfigurations- und Neuanmeldungsdialog. | `config_flow.py`; Test `test_password_fields_are_masked`. |
| Passwort auf dem Netz | Nie im Klartext. Nur `SHA-256(Passwort + Token)`. Das Token gilt pro Anmeldung nur einmal (angenommen, **(unbelegt)**). | `api.py`. |
| Passwort in Protokollen | Wird nicht protokolliert. Ausnahmetexte enthalten das Passwort nicht. | Codeprüfung. |
| Passwort in der Diagnose | Geschwärzt (`CONF_PASSWORD`). | `diagnostics.py` `TO_REDACT`. |
| Wechsel | Der Neuanmeldungs-Flow nimmt ein neues Passwort an; das alte wird nicht gegen einen Verlauf geprüft. | `config_flow.py`. |
| Hashing | Passwort wird im Speicher als Zeichenkette gehalten; Python bietet keine garantierte Löschung (als Bedrohung **(unbelegt)**). | Code. |

### 7.2 Sitzung

- `SID` bleibt nur im Speicher (`_sid`) und in der `CookieJar`. Sie wird nicht in den Speicher geschrieben.
- Sie geht nur an das konfigurierte Modem (`allow_redirects=False` bei den SID-Anfragen E4-E7, Test `test_redirect_safety.py`; der Logout-POST E8 setzt es nicht, F-14).
- Abmeldung beim Entladen, beim Stopp, nach fehlgeschlagener Einrichtung und optional nach jeder Abfrage (`release_session`).
- Die Debug-Zeile zeigt die ersten vier Zeichen der SID, gefolgt von `***` (F-03).
- Eine Anmeldung, deren POST-Antwort eine SID trägt, die aber nicht autorisiert ist, lässt diese SID gespeichert und nicht abgemeldet (Issue #41). Ob das Modem diese Sitzung belegt hält, ist am Gerät **(unbelegt)**.

### 7.3 Übertragung

- Unverschlüsseltes HTTP. Wer im LAN den Verkehr mitlesen kann, sieht die Daten und kann die Sitzung übernehmen (`SECURITY.md` "No encryption").
- Die Adressprüfung lehnt andere Schemata, Pfade, Abfragen, Zugangsdaten in der Adresse und ungültige Hostnamen ab (`validate_host`, `test_limits.py`, `test_host_scheme.py`).
- Antworten sind größenbegrenzt (D-9).

### 7.4 Protokollierung und Diagnose

| Punkt | Verhalten |
|---|---|
| Debug- und Info-Meldungen | Enthalten bei manchen Verbindungsfehlern die Basis-URL (`Unable to reach modem at <base>`). Diese Texte landen im Home-Assistant-Protokoll, wo die Schwärzung der Diagnose nicht greift (F-04). |
| Warnung bei fehlenden Werten | Nennt die fehlenden Modemschlüssel, keine Adresse. |
| Diagnose | Schwärzt Host, Seriennummer, MAC, Titel, Unique-ID, Passwort, Benutzername; entfernt Adress-, URL- und MAC-Muster aus der letzten Ausnahme; zeigt nur die Allow-List `DSL_RAW_KEYS`; andere Schlüssel nur namentlich. Getestet durch `test_diagnostics_whole_output_has_no_identifiers`. |
| Companion-Skript | `docs/SECURITY.md` weist an, die Dateien unter `secrets/` nicht in Git zu legen und `store-age-secret.sh` zu nutzen. Diese Geheimnisse dienen dem CLI, nicht der Integration. |

### 7.5 Datenschutz der Repository-Inhalte

- Testdaten sind synthetisch (`tests/fixtures/*.xml`, `conftest.py`); `scripts/anonymize_capture.py` bereinigt echte Mitschnitte vor einer Weitergabe.
- **F-06:** Offener Punkt: Das öffentliche CHANGELOG (Eintrag 1.5.1, `CHANGELOG.md` und `CHANGELOG.de.md`) enthält in einem Beispieltitel eine öffentliche Gerätekennung. Entscheidung ausstehend; der Wert wird hier nicht wiederholt.
- **F-09:** `metadata.json` beschreibt eine andere Anwendung (`ZTE H186 DSL Statistics & Monitor`, Fähigkeit `MAJOR_CAPABILITY_SERVER_SIDE_GEMINI_API`). Es wirkt wie ein Artefakt eines Generators und wird von der Integration nicht genutzt.

### 7.6 Übersicht Geheimnisspeicherung

| Geheimnis | Wo es liegen darf | Wo es nicht liegen darf |
|---|---|---|
| Modem-Passwort | HA-Konfigurationseintrag (Integration), age-verschlüsselte Datei (CLI) | Git, Issues, Protokolle, Diagnose |
| SID | Prozessspeicher und Cookie-Jar | Protokolle (über das Debug-Präfix hinaus), Dateien, Diagnose |
| Seriennummer, MAC | HA-Konfigurationseintrag und Register | Öffentliche Repository-Beispiele, Issues |
| Privater age-Schlüssel | `~/.config/age/keys.txt` (außerhalb des Repositorys) | Repository, Issues |

### 7.7 Sicherheitsbefunde

| ID | Befund | Schwere | Status |
|---|---|---|---|
| F-03 | Die ersten vier SID-Zeichen werden auf Debug-Ebene protokolliert. | Niedrig | Offen. |
| F-04 | Verbindungsfehler mit der Basis-URL gelangen in das HA-Protokoll. | Niedrig | Offen. |
| F-05 | Login-Seite und Token-GETs folgen Weiterleitungen (kein `allow_redirects=False`), während SID-tragende Anfragen es nicht tun. | Mittel | Offen. Risiko als gering eingeschätzt, da in diesem Schritt keine SID gesendet wird, wohl aber Cookies aus der gemeinsamen Jar (**Auswirkung unbelegt**). |
| F-06 | Öffentliche Gerätekennung in einem Beispieltitel des CHANGELOG (Eintrag 1.5.1, DE und EN). | Mittel | Offen; Entscheidung ausstehend. |
| F-11 | Nicht autorisierte Sitzung wird nicht abgemeldet (Issue #41). | Mittel | Offen, siehe Abschnitt 13. |
| F-13 | Unverschlüsseltes HTTP, eine Sitzung, Zugangsdaten im Klartext im HA-Speicher (Bedrohungsmodell). | Hoch (systembedingt) | In `SECURITY.md` dokumentiert; im Integrationscode nicht behebbar. |
| F-14 | Logout-POST (E8) trägt die SID, folgt aber Weiterleitungen (kein `allow_redirects=False`, `api.py` 341-348). Widerspricht D-5 und L-4. | Mittel | Offen. Weiterleitungsziele und Wirkung **(unbelegt)**. |

## 8. Performance

| Aspekt | Wert / Verhalten | Quelle |
|---|---|---|
| Abfrageintervall | 60 s Standard; 15 s Minimum; 600 s Maximum (der Options Flow erzwingt den Bereich; `scan_interval` aus den Daten wird nicht geprüft, **Lücke**). | `const.py`, `config_flow.py`. |
| Anfragen je Abfrage, Normalbetrieb | 1 (DSL-Daten), wenn die Sitzung gültig ist. | `api.py`, `README.md`. |
| Anfragen je Abfrage bei abgelaufener Sitzung | 1 fehlgeschlagen + 4 Login + 1 Wiederholung = 6. | Abschnitt 3.7. |
| Anfragen je Abfrage mit `release_session` | Etwa 6 (Login 4, Daten 1, Logout 1), wie dokumentiert. Gemessener Wert **(unbelegt)**. | `README.md`, `strings.json`. |
| Anfragen bei der Einrichtung | Login (4), DSL (1), Gerätedaten (2 plus Login, falls nötig); die Prüfung im Config Flow wiederholt dasselbe. | Abschnitte 3.3-3.6. |
| Button | Löst sofortige Aktualisierung aus; Home Assistant bündelt Aktualisierungsanfragen (Debouncer). | `button.py`. |
| Zeitlimits | 15 s je Anfrage, 30 s je Aktualisierung, 5 s Logout, 5 s Modellabfrage. | Abschnitt 3.0. |
| Speicher | Antworten sind auf 512 KiB / 4 KiB / 256 KiB begrenzt, bevor geparst wird. | `api.py`. |
| Nebenläufigkeit | Eine Sperre je Client, keine parallelen Modemaufrufe. | `api.py`. |
| Lastrisiko | Häufige Abfragen mit `release_session` erhöhen die Zahl der Anmeldungen; die Sperre des Modems (RE-18, unbelegt) kann durch wiederholt falsche Passwörter ausgelöst werden. | `README.md` Known Limitations. |
| Messungen | **Lücke:** Im Repository gibt es keine Zeit- oder Lastmessung. | - |

## 9. Testanalyse

### 9.1 Bestandsaufnahme

| Bereich | Dateien | Testdefinitionen (Suche nach `def test_`, 156 Treffer insgesamt) | Hinweise |
|---|---|---|---|
| API-Client | `test_api.py` (473 Zeilen, unittest-Stil, 19), `test_api_identity.py` (16), `test_token_endpoint.py` (1), `test_host_scheme.py` (1), `test_limits.py` (8), `test_redirect_safety.py` (2), `test_session_timeout_retry.py` (1) | 48 | Nutzt `fake_http.py` und synthetisches XML. |
| Parser und Fixtures | `test_parser.py` (8), `test_fixtures.py` (10), `test_zte_h186_all_parameters.py` (2) | 20 | Fixtures in `tests/fixtures/`. |
| Identität und Migration | `test_identity.py` (512 Zeilen) | 32 | Größte Testdatei. |
| Konfigurations- und Optionsdialoge | `test_config_flow.py` | 9 | Gemockter Client. |
| Plattformen | `test_sensor.py` (3), `test_binary_sensor.py` (5), `test_button.py` (3) | 11 | |
| Lebenszyklus | `test_init.py` (7), `test_release_session.py` (6), `test_secret_config.py` (5) | 18 | |
| Diagnose | `test_diagnostics.py` | 2 | Prüft, dass keine Kennung austritt. |
| Werkzeuge | `test_anonymize_capture.py` (6), `test_check_versions.py` (3), `test_release_docs.py` (7) | 16 | |
| Companion | `src/server/validateHost.test.ts` (Vitest) | (Anzahl unbelegt) | Nicht Teil der HA-Integration. |

### 9.2 Abdeckung und CI

- Die CI führt `pytest tests --cov=custom_components/zte_h186 --cov-fail-under=90` aus (`validate.yml`). Die Schwelle ist ein Tor. Der erreichte Wert ist in dieser Prüfung **(unbelegt)**.
- `mypy custom_components` im strikten Modus (`pyproject.toml`).
- Ruff-Lint und -Formatierung für `custom_components tests scripts`.
- Abdeckung der HA-Testsuite: `quality_scale.yaml` behauptet eine vollständige Testabdeckung von Einrichtung, Plattformen und Dialogen; eine gemessene Zahl steht nicht im Repository.

### 9.3 Was diese Prüfung nicht leisten konnte

- Die Testsuite ausführen: `homeassistant` ist in der Prüfumgebung nicht installiert, und `requirements_test.txt` vermerkt, dass Home Assistant nicht nativ unter Windows läuft (`fcntl`). **Lücke**, kein Befund über den Code.
- Den Abdeckungsprozentsatz prüfen.

### 9.4 Bekannter Stand der Testsuite

Issue #40 meldet 56 fehlschlagende Tests (176 bestanden) auf dem Branch `qa/categories-172`, mit einfachen Assertion-Fehlern in Identitäts-, Init-, Release-Session- und Sensortests. Laut Issue sind die Fehler mit und ohne die Änderung an `DeviceInfo` identisch. Ob `main` betroffen ist, ist **(unbelegt)**; das Issue fordert einen Lauf auf `main`. PR #43 und PR #44 melden auf `origin/main` 232 bestanden und 0 fehlgeschlagen; das sind Angaben der PR-Autoren und in dieser Prüfung nicht reproduziert.

### 9.5 Mocking

- `conftest.py` ersetzt `ZteH186ApiClient` mit `autospec=True` auf Integrationsebene und auf Config-Flow-Ebene (`mock_client`).
- `fake_http.py` baut eine gefälschte `aiohttp`-Sitzung mit `MagicMock`; sie antwortet über Teilzeichenketten der URL und liefert feste Bodies. Sie modelliert keine Cookies, Weiterleitungen, Zeitlimits oder Chunking über `iter_chunked` hinaus.
- Folge: Die Sitzungslogik wird gegen einen festen Ablauf getestet, nicht gegen das Verhalten des Modems. Firmware-Unterschiede sind deshalb nur durch von Hand anonymisierte Fixtures abgedeckt.

### 9.6 Lücken

- Issue #41 verlangt einen Test, der nach einer nicht autorisierten Anmeldung einen Logout-Aufruf erwartet. Ob im Testcode eine Prüfung dieses Aufrufs existiert, ist **(unbelegt)**; die Liste der Testnamen zeigt keinen solchen Test.
- Issue #39 verlangt einen Unit-Test für die optionalen Gerätefelder; keiner ist namentlich aufgeführt.
- Kein End-to-End-Test mit einem echten oder aufgezeichneten Modem.
- Kein Test für `scan_interval`-Werte, die direkt in `data` stehen.

### 9.7 Geschätzte Testreife

Geschätzte Stufe **3 von 5** (strukturierte Unit- und Integrationstests mit Mocks, CI-Schwelle, Fixtures; keine Tests mit aufgezeichnetem Gerät, gemeldete fehlschlagende Suite, keine gemessene Abdeckung in dieser Prüfung). Schätzung, keine Messung.

## 10. Lessons Learned

Quellen: Commit-Betreffs auf `origin/main`, CHANGELOG, Issues.

| Nr. | Lektion | Beleg |
|---|---|---|
| L-1 | Ein vorsorglich ergänztes Feld hat den Login vollständig zerstört. Das Webformular des Herstellers genau nachbilden. | Korrektur in 1.3.0 (`_sessionTOKEN`), CHANGELOG 1.3.0. |
| L-2 | Eine nicht abgemeldete Admin-Sitzung blockiert den nächsten Login. Abmelden gehört zum Lebenszyklus, nicht nur zum Entladen. | 1.5.0 "The integration logs off from the modem"; `docs/IDENTITY.md`. |
| L-3 | Die Identität gehört nicht in die Adresse. Adresse und Titel waren die falschen Schlüssel. | `docs/IDENTITY.md`, 1.5.0. |
| L-4 | Weiterleitungen können Cookies abfließen lassen. Bei SID-Anfragen abschalten. | Sicherheitskorrektur 1.7.1, `test_redirect_safety.py`; der Logout-POST (E8) ist noch nicht erfasst (F-14). |
| L-5 | Eine Fehlerseite ist keine Aufgabe. Die Antwort prüfen, bevor man sie hasht. | 1.7.1 "A failing login-token endpoint", `test_token_endpoint.py`. |
| L-6 | Fehlende Werte müssen `None` sein, nie `0`. | 1.3.0 "Missing line metrics report unknown instead of 0". |
| L-7 | Diagnose muss per Allow-List, nicht per Deny-List arbeiten. | Korrektur 1.6.0, `DSL_RAW_KEYS`. |
| L-8 | Downgrades hinterlassen halb migrierte Register. Migrationen müssen idempotent sein und bei jeder Einrichtung laufen. | 1.5.x `_async_migrate_registries` und Tests in `test_identity.py`. |
| L-9 | HA-Deprecations erscheinen im Protokoll der Nutzer, nicht in der CI. | Issue #39 (DeviceInfo), 1.4.1 (`async_get_device`). |
| L-10 | Ein Testtor ist nur aussagekräftig, wenn die Suite auf dem Release-Branch grün ist. | Issue #40. |
| L-11 | Dokumentation driftet. Mehrere Seiten beschreiben nicht mehr vorhandene Funktionen. | F-07, F-08, F-09. |
| L-12 | Synthetische Fixtures brauchen einen Anonymisierer, der von Hand geprüft wird. | `scripts/anonymize_capture.py`, `docs/PROTOCOL.md`. |

## 11. Wissen für Maintainer

### 11.1 Stolperfallen

1. **Die Login-Übermittlung nicht ändern.** Gesendet werden nur `Username`, `Password`, `action` (RE-02).
2. **Die Vorbereitungsanfragen beibehalten.** Ohne die DSL-Statusseite oder die Statusseite für Gerätedaten scheitert die nächste Anfrage (RE-06, RE-07).
3. **`SessionTimeout` nicht als Messwert behandeln.** Es wird bei jeder Antwort geprüft.
4. **Die einzelne Sitzung respektieren.** Jeder neue Anmeldepfad muss abmelden (Issue #41, `release_session`).
5. **Seriennummer und Adresse nie vergleichen.** Die Hilfsfunktionen aus `identity.py` verwenden.
6. **Der Standardhost im Config Flow ist nur ein Vorschlag.** Tests verwenden eine Adresse aus dem privaten Bereich; echte Adressen gehören nicht in Tests oder Fixtures.
7. **`binary_sensor.py` hängt an einer privaten Funktion von `sensor.py`.** Eine Änderung an `_normalize_dsl_status` wirkt auf beide Plattformen (F-10).
8. **Options Flow und Konfigurationsdaten enthalten beide `scan_interval`.** Der Coordinator liest zuerst die Optionen, dann die Daten.
9. **`CONFIG_ENTRY_MINOR_VERSION` = 2** wird in `__init__` geprüft; eine neue Migration muss es erhöhen und `async_migrate_entry` muss weiter `entry.version <= 1` liefern.
10. **`TO_REDACT` der Diagnose und `DSL_RAW_KEYS` sind sicherheitsrelevant.** Der Test `test_diagnostics_whole_output_has_no_identifiers` schützt sie.

### 11.2 Fehlersuche

| Symptom | Zuerst prüfen | Codepfad |
|---|---|---|
| Einrichtung: "Invalid username or password" | Passwort, Sperre (RE-18), andere Browser-Sitzung. | `_async_login_internal` Schritt 4 → `ZteH186AuthError`. |
| Einrichtung: "Failed to connect" | Adresse, Route, Port 80. | `ZteH186ConnectionError` in jedem Schritt. |
| Entitäten nicht verfügbar | Coordinator-Protokoll (`protocol_error`, `auth_retry`, `update_timeout`). | `coordinator._async_update_data`. |
| Wiederholte Neuanmeldung | Zwei Ablehnungen in Folge; Sitzungszustand am Modem prüfen. | `AUTH_FAILURES_BEFORE_REAUTH`. |
| Meldung "anderes Modem" | Seriennummer am gespeicherten Adresse stimmt nicht. | `__init__._async_ensure_identity`. |
| Doppelte Entitäten nach Downgrade | Behandlung von Kollisionen. | `_async_migrate_registries`. |
| Warnung fehlende Werte | Modem hat Schlüssel bei Up weggelassen; Namen stehen in der Meldung. | `async_get_dsl_stats`, `parse_dsl_values`. |
| Gerätedaten fehlen | Anfrage der Gerätedaten, `SessionTimeout`. | `async_get_device_info`, Test `test_api_identity.py`. |
| Diagnose ist leer | Coordinator-Daten sind `None` (noch keine erfolgreiche Abfrage). | `diagnostics.py`. |

Debug-Protokollierung: `custom_components.zte_h186` auf Debug-Ebene zeigt Login-Schritte, Meldungen über abgelaufene Sitzungen und Fehler beim Logout. Vor dem Weitergeben eines Mitschnitts mit `scripts/anonymize_capture.py` bereinigen.

### 11.3 Technische Schulden

| ID | Punkt | Auswirkung |
|---|---|---|
| TD-1 | `api.py` hat 603 Zeilen mit Protokoll, Parsen, Prüfung und E/A. | Schwerere Prüfung und Wiederverwendung. |
| TD-2 | Privater Import zwischen Modulen (`binary_sensor` → `sensor._normalize_dsl_status`). | Kopplung. |
| TD-3 | `docs/HomeAssistant.md` (Root) beschreibt ein entferntes Kommandozeilenpaket und eine Funktion, die nicht im Repository liegt. | Irreführende Wartung. |
| TD-4 | Testdateien in gemischtem Stil (unittest-Klassen in `test_api.py`, pytest sonst). | Lint-Ausnahmen in `pyproject.toml`. |
| TD-5 | Die Integration legt eine eigene HTTP-Sitzung an (`inject-websession` todo). | Blockiert Platinum. |
| TD-6 | `metadata.json` ist ein fremdes Artefakt. | Verwirrung. |
| TD-7 | Companion-Dashboard (`server.ts`, Node) liegt im selben Repository und Build. | Vermischter Geltungsbereich. |
| TD-8 | Die Dokumente der Sprachen fr und es sind kürzer als die englischen (`docs/fr/*`, `docs/es/*`). | Ungleiche Doku-Stände. |

## 12. Qualitätsbewertung nach Kategorien

Skala: A (sehr gut) bis E (ungenügend). Grundlage sind die Belege in Abschnitt 17.

| Kategorie | Note | Begründung |
|---|---|---|
| Architektur und Modularität | **B** | Klare Schichten und Abläufe; `api.py` zu groß; ein privater Import zwischen Modulen. |
| Protokollumsetzung | **B** | Handshake entspricht dem beobachteten Firmware-Verhalten; Token-Regex ist locker; nicht angemeldete GETs folgen Weiterleitungen. |
| Fehlerbehandlung und Robustheit | **B+** | Typisierte Fehler, übersetzte Ausnahmen, eine Neuanmeldung, klare Neuanmeldungsregeln; kein Backoff. |
| Identität und Migration | **A-** | Identität über Seriennummer, idempotente Migrationen, viele Tests; komplexe Regeln. |
| Sicherheit | **C+** | Gute Maskierung der Zugangsdaten, Allow-List der Diagnose und Weiterleitungskorrektur; HTTP und eine Sitzung sind systembedingt; SID-Präfix im Debug; Issue #41 offen. |
| Datenschutz und Protokollierung | **B-** | Diagnose geschwärzt; Basis-URL in HA-Meldungen; Beispielseriennummer zu prüfen. |
| Performance | **A-** | Eine Anfrage je Abfrage im Normalbetrieb; Größenbegrenzungen; Sperre. Keine Messungen. |
| Home-Assistant-Konformität | **B** | Breite Abdeckung; Gold selbst erklärt; #39 offen; inject-websession und strikte Typisierung fehlen. |
| Tests | **C+** | Viele Tests und CI-Schwelle; #40 meldet Fehler; hier nicht ausgeführt; starke Mocks. |
| Dokumentation | **C** | Gutes README, IDENTITY und SECURITY; Root-`docs/HomeAssistant.md` veraltet; Übersetzungen ungleich; Metadaten-Artefakt. |
| CI, Release und Lieferkette | **B** | Gepinnte Workflows, minimale Rechte, CodeQL, Dependabot, Versionsprüfung; HACS- und hassfest-Ergebnisse nicht gesichtet. |
| Wartbarkeit | **B** | Typisiert, mit Ruff und strikt mypy geprüft; klare Konstanten; Größe von `api.py` und gemischte Namen. |
| **Gesamt** | **B-** | Solide, dokumentierte Technik mit klarem Identitätsmodell; offene Fehler (#41, #39, #40) und veraltete Dokumentation halten die Note unter B. |

## 13. Lückenanalyse

| Nr. | Bereich | Ziel (Gold / eigene Regel) | Ist-Zustand | Lücke | Priorität | Quelle |
|---|---|---|---|---|---|---|
| G-1 | Fehler | Nicht autorisierte Sitzung wird abgemeldet | Bleibt bestehen; die nächste Anmeldung verwirft die SID ohne Logout | Risiko der Sitzungsblockade | P1 | Issue #41, PR #44, `api.py` 479-529 |
| G-2 | HA-Deprecation | Gerätedaten als Dataclass | Wörterbucheinträge für `serial_number`, `hw_version`, `sw_version` auf `main` | Deprecation-Warnung im Nutzerprotokoll | P1 | Issue #39, PR #43, `entity.py` 46-51 |
| G-3 | Tests | Grüne Suite auf dem Release-Branch | 56 Fehler gemeldet auf `qa/categories-172`; PR #43 und PR #44 melden 232 bestanden, 0 fehlgeschlagen auf `origin/main` (Angabe der PR-Autoren, nicht reproduziert) | Release-Tor nicht vertrauenswürdig | P1 | Issue #40 |
| G-4 | Doku | Doku entspricht dem Code | Root-`docs/HomeAssistant.md` beschreibt entferntes Paket, `secrets.yaml`, `local_source_address()`, "kein Logout-Endpunkt" | Falsche Betriebsanleitung | P1 | Abschnitt 16, F-07 |
| G-5 | Datenschutz | Keine Seriennummern im öffentlichen Text | Öffentliche Gerätekennung in einem CHANGELOG-Beispiel (offener Punkt) | Mögliche Datenpreisgabe | P2 | F-06 |
| G-6 | Protokoll | Kein SID-Bruchstück im Protokoll | Vier Zeichen auf Debug-Ebene | Geringe Geheimnispreisgabe | P2 | F-03 |
| G-7 | Protokoll | Keine Adresse im HA-Protokoll | Basis-URL in manchen Fehlermeldungen | Geringe Datenschutzlücke | P2 | F-04 |
| G-8 | Parser | Verankertes Token-Parsen | `\d+` erster Treffer | Anfällig bei Firmwareänderung | P2 | `api.py` 444-447 |
| G-9 | Statistik | Zählersemantik bekannt | CRC/FEC mit `TOTAL_INCREASING` ohne geprüftes Rücksetzverhalten | Falsche Langzeitstatistik nach Resync | P2 | F-08 |
| G-10 | Architektur | Keine privaten Importe zwischen Modulen | `binary_sensor` importiert `sensor._normalize_dsl_status` | Kopplung | P3 | F-10 |
| G-11 | Platinum | Injizierte Web-Sitzung | Client besitzt seine Sitzung | Platinum blockiert | P3 | `quality_scale.yaml` |
| G-12 | Typisierung | `py.typed`, strikte Liste | Nicht vorhanden | Platinum blockiert | P3 | `quality_scale.yaml` |
| G-13 | Reparatur | Reparaturhinweis bei nicht erreichbarem Modem | Nicht umgesetzt (Roadmap-Idee) | Fehlender Hinweis für Nutzer | P3 | README Roadmap |
| G-14 | Sprachen | Vier Sprachen (Repo-Regel 03) | Spezifikation nur in en und de (Auftragsumfang); fr und es kürzer | Ungleiche Doku | P3 | `instructions/03_four_languages_i18n_rules.md` |
| G-15 | Firmware | Matrix geprüfter Firmwareversionen | Keine | Unbekannte Kompatibilität | P2 | Abschnitt 5.5 |
| G-16 | Messung | Abdeckungs- und Lastwerte | Keine im Repository | Unbekannte Qualitätsfakten | P3 | Abschnitt 8, 9 |
| G-17 | Artefakte | Keine fremden Metadaten | `metadata.json` beschreibt eine andere Anwendung | Verwirrung | P3 | F-09 |
| G-18 | Abhängigkeiten | Versionspins für Laufzeit | `requirements.txt` nur mit Untergrenze; Tests ungepinnt außer Ruff | Reproduzierbarkeit | P3 | `requirements_test.txt` |

## 14. Auditbericht

### 14.1 Zusammenfassung

Die Integration ist für ein Gerät mit undokumentiertem Web-Protokoll solide entwickelt. Stärken sind das Identitätsmodell, die Migrationslogik, die Fehlerzuordnung, die Größenbegrenzungen und die Schwärzung der Diagnose. Schwächen sind die offenen Fehler bei der Sitzungsbehandlung (#41), eine HA-Deprecation (#39), ein unzuverlässiges Testtor (#40) und eine Dokumentation, die ein früheres Produkt beschreibt. Die Gold-Angabe ist für die im Code prüfbaren Regeln glaubwürdig, wurde in dieser Prüfung aber nicht mit hassfest oder der HA-Testsuite verifiziert.

### 14.2 Priorisierte Empfehlungen

| Priorität | Maßnahme | Schließt | Aufwand |
|---|---|---|---|
| P1 | Vor dem Auslösen des Autorisierungsfehlers nach einer abgelehnten Anmeldung abmelden; Test ergänzen, der einen Logout-Aufruf erwartet. | G-1, Issue #41, PR #44 | Klein |
| P1 | Korrektur der DeviceInfo-Felder (Dataclass, PR #43) zusammenführen und Test für optionale Felder ergänzen. | G-2, Issue #39 | Klein |
| P1 | Testsuite auf `main` unter Linux oder WSL ausführen; die 56 Fehler eingrenzen; jeden beheben oder dokumentieren. | G-3, Issue #40 | Mittel |
| P1 | Root-`docs/HomeAssistant.md` überarbeiten oder entfernen und auf diese Spezifikation und das `README.md` verweisen. | G-4, F-07 | Klein |
| P2 | SID-Präfix aus der Debug-Zeile entfernen. | G-6, F-03 | Trivial |
| P2 | Entscheidung über die öffentliche Gerätekennung im CHANGELOG (DE und EN) treffen; ggf. durch einen Platzhalter ersetzen. | G-5, F-06 | Trivial |
| P2 | Token-Regex verankern (`^\s*\d+\s*$`) und einen Test mit zusätzlichem Text ergänzen. | G-8 | Klein |
| P2 | Host aus Warnungen entfernen, die im HA-Protokoll landen, oder nur den Modemnamen behalten. | G-7, F-04 | Klein |
| P2 | CRC/FEC-Zustandsklasse entscheiden: `TOTAL_INCREASING` mit Hinweis behalten oder `TOTAL` nach geprüftem Rücksetztest. | G-9, F-08 | Klein |
| P2 | Firmware-Matrix (Modelltitel, Versionen, beobachtete Zustände) in `docs/` anlegen. | G-15 | Mittel |
| P3 | `_normalize_dsl_status` in ein gemeinsames Modul verschieben. | G-10, F-10 | Klein |
| P3 | Die Web-Sitzung von Home Assistant injizieren, `py.typed` ergänzen. | G-11, G-12 | Mittel |
| P3 | `metadata.json` entfernen oder verschieben. | G-17, F-09 | Trivial |
| P3 | Dokumente für fr und es ergänzen oder als ältere Stände kennzeichnen. | G-14 | Mittel |

### 14.3 Roadmap

| Phase | Umfang | Abnahmekriterium |
|---|---|---|
| 1. Stabilisieren (nächste Version) | P1-Punkte: #41, #39, grüne Suite, Korrektur der Dokumentation. | `pytest` mit Abdeckungsschwelle auf `main` grün; kein offenes P1-Issue. |
| 2. Härten | P2-Punkte: Protokollhygiene, verankertes Parsen, Zählersemantik, Firmware-Matrix, gemessene Abdeckung. | Sicherheitsbefunde F-03, F-04, F-06 geschlossen; Firmware-Matrix veröffentlicht. |
| 3. Platinum-Reife | P3-Punkte: injizierte Sitzung, `py.typed`, gemeinsame Hilfsfunktionen, Reparaturhinweis (Roadmap-Idee), Sprachparität. | Die Quality-Scale-Datei enthält keine `todo`-Einträge mehr. |

## 15. Offene Issues als Befunde

| ID | Issue | Status | Befund in dieser Spezifikation |
|---|---|---|---|
| F-01 | #39 DeviceInfo: optionale Felder als Wörterbucheinträge | **Offen** (Fehler). Auf `origin/main` setzt `entity.py` weiterhin `device_info["serial_number"]`, `["hw_version"]`, `["sw_version"]`. Korrektur in PR #43 (Branch `fix/deviceinfo-keyword-args`, offen). | Geräte in Abschnitt 5.1; Konformitätstabelle. |
| F-02 | #40 Testsuite auf `qa/categories-172`: 56 Fehler | **Offen** (Fehler). In dieser Prüfung nicht reproduziert (keine Home-Assistant-Testumgebung). Ob `main` betroffen ist, ist **(unbelegt)**; PR #43 und PR #44 melden 232 bestanden, 0 fehlgeschlagen auf `origin/main` (Angabe der PR-Autoren, nicht reproduziert). | Abschnitt 9.4. |
| F-05 | (kein Issue) Nicht angemeldete GETs folgen Weiterleitungen | Offen, Beobachtung aus dem Code (Abschnitt 3.0). | Abschnitt 7.7. |
| F-11 | #41 Nicht autorisierte Sitzung wird nach fehlgeschlagener Anmeldung nie abgemeldet | **Offen** (Fehler, P1; Korrektur in PR #44, offen). Code auf `main` bestätigt: SID wird vor der Autorisierungsprüfung gespeichert (`api.py` 479-480); nicht autorisierte Sitzung wird ohne Logout ausgelöst (525-529); die nächste Anmeldung verwirft die SID ohne Logout (415). | Abschnitte 3.3, 7.2, 13 G-1. |

Weitere Befunde mit den IDs F-03, F-04, F-06 bis F-10, F-12 bis F-14 stehen in Abschnitt 7.7, 7.5, 5.2, 4, 11.3 und 3.10.

Befundindex (kurz):

| ID | Titel | Abschnitt |
|---|---|---|
| F-03 | SID-Präfix im Debug-Protokoll | 7.7 |
| F-04 | Basis-URL in Warn- und Fehlermeldungen im HA-Protokoll | 7.7 |
| F-06 | Seriennummernähnlicher Titel im CHANGELOG | 7.5 |
| F-07 | Root-`docs/HomeAssistant.md` beschreibt ein nicht existierendes Produkt und widerspricht dem Code (siehe Tabelle unten) | 16 |
| F-08 | CRC/FEC-`state_class` TOTAL_INCREASING, obwohl die Doku das Rücksetzverhalten für unbekannt erklärt | 5.2 |
| F-09 | `metadata.json` gehört zu einer anderen Anwendung | 7.5 |
| F-10 | Privater Import zwischen Modulen | 2.2 |
| F-12 | Spätere doppelte XML-Schlüssel überschreiben frühere ohne Warnung | 3.9 |
| F-13 | Unverschlüsseltes HTTP, einzelne Admin-Sitzung, Zugangsdaten im Klartext im HA-Speicher | 7.7 |
| F-14 | Logout-POST ohne Weiterleitungssperre | 3.10, 7.7 |

## 16. Widersprüche in der Dokumentation

| Aussage im Repository | Fundstelle | Widersprechender Beleg | Urteil |
|---|---|---|---|
| Sinngemäß: Ein belegter Logout-Endpunkt ist nicht implementiert; parallele Browser-Anmeldungen müssen gesondert geprüft werden. | `docs/HomeAssistant.md` Zeile ~355 | `api.py` `_async_logout_internal` sendet die Logout-Anfrage; `IDENTITY.md` beschreibt sie. | Veraltet. |
| Zugangsdaten liegen in `/config/secrets.yaml` (Abschnitt Installation, alter YAML-Pfad) | `docs/HomeAssistant.md` | `config_flow.py` speichert sie im Konfigurationseintrag; die Integration liest keine `secrets.yaml`. | Für die Integration veraltet. |
| `zte-h186-package.yaml` und `zte-h186-stats.py` als Paketdateien | `docs/HomeAssistant.md`, `docs/en|de|fr|es/HomeAssistant.md` | Nicht in `git ls-files`; das Repository hat `zte_h186_stats.py`. | Nicht vorhanden. |
| `local_source_address()` mit fester Netzprüfung | `docs/HomeAssistant.md` Abschnitt "Netzfreigabe" | Funktion nicht im Repository. | Nicht vorhanden. |
| "CRC/FEC erhalten ohne belegte Rücksetzsemantik keine state_class" | `docs/HomeAssistant.md` | `sensor.py` setzt `TOTAL_INCREASING` für CRC und FEC. | Widerspruch (F-08). |
| "Die 26 Felder entsprechen der Bash-Vorlage" und 26 Sensoren | `docs/HomeAssistant.md` | Integration hat 27 Sensoren (`README.md`, `sensor.py`). | Für die Integration veraltet. |
| "Authentic 5-step handshake" | `README.md` Abschnitt Sicherheit | Code setzt vier nummerierte Schritte plus Vorbereitung in `_async_login_internal` um; `docs/PROTOCOL.md` listet 5 Punkte. | Formulierung; nicht falsch, aber uneinheitlich. |
| Modellbezeichnung "H186A" | `README.md` Supported Devices | Manifest und Code verwenden `H186`. | Namensuneinheitlichkeit. |

## 17. Quellen

| Ref | Quelle | Verwendet für |
|---|---|---|
| S-1 | `custom_components/zte_h186/*.py` (origin/main f97a6d0) | Abschnitte 2, 3, 5, 7, 8 |
| S-2 | `custom_components/zte_h186/strings.json`, `quality_scale.yaml`, `manifest.json` | Abschnitte 5, 6 |
| S-3 | `tests/*.py`, `tests/fixtures/*.xml` | Abschnitte 3, 9 |
| S-4 | `git log` (90 Commits auf `origin/main`; Tags `v1.0.0` bis `v1.7.2`) | Abschnitte 10, 14 |
| S-5 | `CHANGELOG.md` | Abschnitte 4, 10 |
| S-6 | `README.md`, `SECURITY.md`, `docs/SECURITY.md`, `docs/PROTOCOL.md`, `docs/IDENTITY.md`, `docs/README.md`, `docs/en/*` | Abschnitte 1, 3, 4, 5, 7 |
| S-7 | `docs/HomeAssistant.md` (Root) | Abschnitt 16 |
| S-8 | GitHub-Issues #39, #40, #41 (nur lesend, `gh issue list`/`view`) | Abschnitte 13, 15 |
| S-9 | `.github/workflows/validate.yml`, `pyproject.toml`, `requirements*.txt`, `hacs.json`, `metadata.json` | Abschnitte 2.6, 6, 9 |
| S-10 | `instructions/*.md` | Abschnitt 13 G-14 |

## 18. Unbelegt und Lücken (nicht belegt)

- Unterstützte und geprüfte Firmwareversionen: **Lücke**.
- Testergebnis auf `main`, Abdeckungsprozentsatz und Laufzeit: **(unbelegt)** in dieser Prüfung; Home Assistant nicht installiert.
- Ergebnisse der hassfest- und HACS-Workflows: **(unbelegt)**.
- Wirkung der Logout-Anfrage am echten Modem (RE-10): **(unbelegt)** über die dokumentierte Absicht hinaus.
- Dauer der Sperre durch die einzelne Sitzung (RE-09): **(unbelegt)**.
- Einheiten von INP, Interleaving-Verzögerung, Richtung der Fehlerzähler (RE-14): **(unbelegt)**.
- Mechanismus und Schwelle der Kontosperre (RE-18): **(unbelegt)**.
- Öffentliche Gerätekennung im CHANGELOG (F-06): offener Punkt, Entscheidung ausstehend.
- Wirkung der Weiterleitungs-GETs auf die Cookie-Weitergabe (F-05): **(unbelegt)**.
- Verhalten von `scan_interval`-Werten, die direkt in `data` stehen: **Lücke**.
- Performance- und Lastwerte: **Lücke**.
- Wiederholung von `ConfigEntryNotReady` bei der ersten Aktualisierung: aus dem Standardverhalten von HA übernommen, im Repository nicht geprüft.
- Andere ZTE-Modelle: **(unbelegt)**; das README sagt "wahrscheinlich".
