# API- und Protokollreferenz

[English](API.md) · [Deutsch](API.de.md)

## Geltungsbereich

Dieses Dokument beschreibt die von der Integration bereitgestellten Home-Assistant-Schnittstellen und das lesende Modemprotokoll. Es ergänzt `ARCHITECTURE.de.md`.

## Home-Assistant-Schnittstellen

| Schnittstelle | Zweck |
|---|---|
| Config Flow | Modem hinzufügen, Serienidentität prüfen und Entry erstellen |
| DHCP-Erkennung | H186-MAC-Präfix `DCF8B9*` zuordnen oder neues Modem anbieten |
| Reconfigure Flow | Adresse/Zugangsdaten ersetzen, ohne die Entitätshistorie zu verlieren |
| Reauthentifizierung | Nach wiederholten Authentifizierungsfehlern neu anmelden |
| Options Flow | Abfrageintervall und optionales Sitzungsfreigeben setzen |
| Diagnose | Geräte- und Protokolldaten geschwärzt exportieren |
| Refresh-Button | Sofortige Coordinator-Aktualisierung auslösen |

## HTTP-Protokoll des Modems

| Schritt | Methode | Pfad | Authentifizierung |
|---|---|---|---|
| Login-Seite | `GET` | `/` | Keine |
| Login-Challenge | `GET` | `/function_module/login_module/login_page/logintoken_lua.lua` | Referer |
| Login-Übermittlung | `POST` | `/` | Formularfelder; Antwort setzt `SID` |
| Sitzungspriming | `GET` | `/getpage.lua?pid=1002&nextpage=Internet_AdminInternetStatus_DSL_t.lp` | `SID` |
| DSL-Daten | `GET` | `/common_page/internet_dsl_interface_lua.lua?_=<epoch-ms>` | `SID` |
| Abmeldung | `POST` | `/` | `SID`; optionales Logout mit Best-Effort |

### Login-Payload

Der Login verwendet:

```text
Username=<username>
Password=<sha256(password + numerische Challenge)>
action=login
```

`_sessionTOKEN` darf nicht in das Loginformular eingefügt werden. Es gehört nicht zum erfolgreichen Loginprotokoll und kann dazu führen, dass die Firmware eine nicht autorisierte SID ausstellt.

Die JavaScript-Variable `_sessionTmpToken` auf der Login-Seite wird als Protokollmarker geprüft. Sie wird nicht als `_sessionTOKEN` gesendet.

### Sitzungs- und Redirect-Regeln

- Anfragen mit `SID` deaktivieren Weiterleitungen auf Protokollebene.
- Client und Begleitserver serialisieren Modemoperationen, wo eine gemeinsame Sperre erforderlich ist.
- Nach einem Session-Timeout erfolgt eine erneute Anmeldung.
- Abgewiesene Login-Sitzungen werden vor dem Authentifizierungsfehler freigegeben.
- Logout ist optional nach dem Poll und beim Stoppen der Integration.

## API des Begleit-Dashboards

Der Begleitserver bindet standardmäßig auf `127.0.0.1`. Er stellt same-origin JSON-Routen bereit:

| Methode | Route | Zweck |
|---|---|---|
| `GET` | `/api/config` | Nicht geheime Standardwerte für Host und Benutzer |
| `POST` | `/api/modem/stats` | Simulierte oder reale Modem-Telemetrie |
| `POST` | `/api/modem/test-protocol` | Ergebnis der Protokollprüfung |
| `GET` | `/api/hacs/files` | Repository-Dateiliste |
| `GET` | `/api/download/release-zip` | ZIP des aktuellen GitHub-Releases |
| `GET` | `/api/brand/*` | Proxy für Markenassets |

Diese Routen sind lokale Werkzeugschnittstellen und keine öffentlichen Home-Assistant-APIs.

## Datenmodell

DSL-Werte werden über typisierte `ZteH186Data`-Felder und gegebenenfalls normalisiert bereitgestellt:

- Sync- und Maximalraten: Mbit/s
- SNR und Dämpfung: dB
- Sendeleistung: dBm
- Interleave-Verzögerung: ms
- INP: Symbole
- Showtime: Sekunden
- CRC/FEC: Zähler
- Fehlende Werte: `None`/`unknown`

## Grenzen und Fehler

- Login- und Statusseite: 512 KiB
- Login-Challenge: 4 KiB
- DSL-XML: 256 KiB
- Modemanfragetimeout: 15 Sekunden
- Integrations-Update-Timeout: 30 Sekunden
- Ungültige Hosts, nicht unterstützte Schemes, Pfade und Zugangsdaten werden vor einem Netzwerkzugriff abgewiesen.
