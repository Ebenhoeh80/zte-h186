# Architektur

[English](ARCHITECTURE.md) · [Deutsch](ARCHITECTURE.de.md)

## Systemgrenze

ZTE H186 besteht aus drei getrennten Bestandteilen:

1. **Home-Assistant-Integration** — `custom_components/zte_h186/` bietet lokales Polling, Config-/Reconfigure-/Reauth-Flows, Entitäten, Diagnose und Identity-Migration.
2. **Begleit-Dashboard** — `server.ts` und `src/` stellen einen lokalen Express-/Vite-Monitor bereit. Es ist nicht für die Home-Assistant-Laufzeit erforderlich und kein Bestandteil der Integration.
3. **CLI-Werkzeug** — `zte_h186_stats.py` liest DSL-Daten mit Text- und JSON-Ausgabe.

Die Integration benötigt keine Cloud. Der einzige externe Geräteendpunkt ist die lokale Weboberfläche des Modems. Der vorgesehene Datenfluss ist ausschließlich lesend.

## Laufzeitarchitektur

```mermaid
flowchart LR
    UI[HA-Config-/Options-Flows] --> LIFE[Integrations-Lifecycle]
    LIFE --> COORD[DataUpdateCoordinator]
    COORD --> API[ZteH186ApiClient]
    API --> HTTP[aiohttp / Modem-LAN]
    HTTP --> MODEM[ZTE-H186-Weboberfläche]
    COORD --> ENT[Sensoren / Binärsensoren / Button]
    ENT --> HA[Home-Assistant-Register]
    DIAG[Diagnose] --> COORD
```

### Verantwortlichkeiten

| Komponente | Verantwortung |
|---|---|
| `__init__.py` | Setup, Entladen, Migration, Identitätsprüfung und Plattformweiterleitung |
| `config_flow.py` | Benutzereinrichtung, DHCP-Erkennung, Rekonfiguration, Reauthentifizierung und Optionen |
| `coordinator.py` | Abfrageplan, Fehlerzuordnung und Sitzungsfreigabe |
| `api.py` | Anmeldung, Sitzungsverwaltung, HTTP-Grenzen, Modemaufrufe und XML-Parsing |
| `identity.py` | Seriennummer-Identität und Regeln für Titel-/Hostmigration |
| `entity.py` | Gemeinsame Geräte-/Entitätsmetadaten und Coordinator-Anbindung |
| `sensor.py` | 27 Sensorbeschreibungen und Wertzuordnung |
| `binary_sensor.py` | DSL-Link- und Leitungslärm-Warnzustände |
| `button.py` | Sofortige Aktualisierung |
| `diagnostics.py` | Geschwärzte Diagnoseausgabe |

## Aktualisierungsablauf

1. Der Coordinator ruft `ZteH186ApiClient.async_get_dsl_stats()` im konfigurierten Intervall auf.
2. Der Client verwendet die vorhandene SID oder führt den Login-Handshake aus.
3. Nach dem Aufruf der Statusseite wird der DSL-XML-Endpunkt abgefragt.
4. Bekannte DSL-Schlüssel werden typisiert; fehlende Werte bleiben `unknown`/`None`.
5. Der Coordinator aktualisiert die Entitäten in Home Assistant.

## Lifecycle

- **Einrichtung:** Host und Zugangsdaten prüfen, Erstabruf, Identitätsdaten lesen und Gerät/Entitäten registrieren oder migrieren.
- **Reconfigure/Reauth:** Prüfen, dass derselbe Modem über die Seriennummer gemeint ist.
- **DHCP-Erkennung:** Bekannte MAC einer bestehenden Entry zuordnen oder neuen H186 anbieten.
- **Entladen:** Client-Sitzung schließen und optional die Modemsitzung freigeben.
- **Fehler:** Abgelaufene Sitzungen lösen einmalige Neuanmeldung aus; wiederholte Authentifizierungsfehler starten die HA-Reauthentifizierung.

## Identität und Migration

Die Modemseriennummer ist die dauerhafte Home-Assistant-Identität. Host/Adresse sind operative Konfiguration und können sich ändern. Geräte- und Entitäts-Unique-IDs werden migriert, ohne Register-Namen, Bereiche oder Historie zu verlieren.

## Sicherheitsgrenzen

- Das Modem spricht nur Plain HTTP; Hosts werden geprüft und Pfade, Zugangsdaten oder nicht unterstützte Schemes abgewiesen.
- Jede SID-tragende Anfrage deaktiviert Redirects, mit Ausnahme des ausdrücklich geprüften Logout-Pfads.
- Antwortgrößen sind begrenzt.
- Die Diagnose verwendet eine Allow-List und schwärzt Host, Zugangsdaten, SID und Serienkennung.
- Das Begleit-Dashboard bindet standardmäßig an Loopback und schützt mit SSRF- und Rate-Limit-Regeln.

## Verifikation

Die Python-Suite prüft API, Parser, Identität, Migration, Redirects, Größenbegrenzungen und Sitzungsverhalten. Die Node-Suite prüft Hostvalidierung und den Dashboard-Build. CI führt Ruff, Python-Tests, Hassfest, HACS-Validierung und Node-Lint/Test/Build aus.
