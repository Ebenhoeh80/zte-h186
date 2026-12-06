# ZTE H186 Home Assistant Integration (HACS)

[![Sponsor auf GitHub](https://img.shields.io/badge/%E2%9D%A4%20Sponsor%20auf%20GitHub-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/Ebenhoeh80)
[![Über PayPal spenden](https://img.shields.io/badge/%E2%9D%A4%20Über%20PayPal%20spenden-00457C.svg?style=for-the-badge&logo=paypal&logoColor=white)](https://www.paypal.com/pool/9p84qTHCFr?sr=wccr)
[![Buy Me a Coffee](https://img.shields.io/badge/%E2%98%95%20Buy%20me%20a%20coffee-FFDD00.svg?style=for-the-badge&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/daneben)

<p align="center">

  <img src="images/icon.png" alt="ZTE H186 DSL Modem" width="240">
</p>

[![hacs_badge](https://img.shields.io/badge/HACS-Custom-orange.svg)](https://github.com/hacs/default)
[![GitHub Release](https://img.shields.io/github/v/release/Ebenhoeh80/zte-h186)](https://github.com/Ebenhoeh80/zte-h186/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Quality Scale: Gold](https://img.shields.io/badge/Quality%20Scale-Gold-ffd700.svg)](https://developers.home-assistant.io/docs/core/integration-quality-scale/)
[![Languages: en, de, fr, es](https://img.shields.io/badge/Languages-en%20%7C%20de%20%7C%20fr%20%7C%20es-brightgreen.svg)](#-internationalisierung-i18n)

[English](README.md) · **Deutsch** · [Français](README.fr.md) · [Español](README.es.md)

Eine native, asynchrone Home Assistant Custom Integration für das **ZTE H186 DSL-Modem**. Liest DSL-Leitungstelemetrie (Sync-Raten, Störabstandsmargen SNR, Leitungsdämpfung, CRC/FEC-Fehlerzähler, Übertragungsprofil und Showtime-Laufzeit) in Echtzeit direkt aus der lokalen Weboberfläche des Modems aus.

---

## 🚀 Funktionen

- **UI-Einrichtung (Config Flow)**: Schnelle Einrichtung direkt in der Home Assistant Benutzeroberfläche (*Einstellungen > Geräte & Dienste > Integration hinzufügen*). Kein YAML erforderlich.
- **Neukonfigurations-Flow**: Komfortables Ändern von Modem-IP, Hostname oder Passwort ohne Verlust von Entitäts-IDs, Dashboards oder Langzeitstatistiken.
- **Optionen-Flow**: Anpassbares Abfrageintervall von 15 bis 600 Sekunden (Standard: 60 Sekunden).
- **Session-Caching & Effizienz**: Hält die authentifizierte Sitzung aktiv und fängt Timeouts automatisch ab.
- **Volle 4-Sprachen-Unterstützung (i18n)**: Automatische Lokalisierung in Englisch, Deutsch, Französisch und Spanisch.
- **27 Sensoren**:
  - **Bandbreite & Synchronisation**: Downstream & Upstream Sync-Rate (Mbit/s), erreichbare Kapazität (Mbit/s), Leitungsauslastung (%).
  - **Signalqualität**: Downstream & Upstream Störabstandsmarge (SNR in dB), Leitungsdämpfung (dB), Sendeleistung (dBm).
  - **Framing & Latenz**: DSL-Profil (z. B. 17a, 35b), Modulationsstandard (VDSL2), Datenpfad (Fast/Interleaved), Interleave-Tiefe & Verzögerung, Impulsschutz (INP).
  - **Laufzeit & Fehler**: Showtime-Dauer, unkorrigierte CRC-Fehler, korrigierte FEC-Bitfehler.
- **Binärsensoren**:
  - `dsl_link`: Physikalischer DSL-Verbindungsstatus.
  - `line_noise_warning`: Warnanzeige bei kritischem SNR-Abfall unter 6,0 dB.
- **Aktionsbutton**:
  - `refresh_stats`: Sofortiges manuelles Abfragen der Modemwerte.
- **Diagnose-Export**: Bereinigte Diagnose-Dumps mit maskierten Passwörtern per Klick.

---

## 📦 Installation via HACS

### Methode 1: HACS Custom Repository (Empfohlen)

1. **Home Assistant** öffnen.
2. Zu **HACS** > **Integrationen** navigieren.
3. Auf das Drei-Punkte-Menü (⋮) oben rechts klicken und **Benutzerdefinierte Repositories** wählen.
4. Repository-URL eintragen:
   ```text
   https://github.com/Ebenhoeh80/zte-h186
   ```
5. Typ **Integration** wählen und auf **Hinzufügen** klicken.
6. **ZTE H186 DSL Modem** auswählen und auf **Herunterladen** klicken.
7. Home Assistant neu starten.

### Methode 2: Manuelle Installation

1. Das Release-Archiv `zte_h186.zip` herunterladen.
2. Den Ordner `custom_components/zte_h186` in dein Home-Assistant-Verzeichnis kopieren:
   ```text
   /config/custom_components/zte_h186
   ```
3. Home Assistant neu starten.

---

## ⚙️ Konfiguration

1. In Home Assistant zu **Einstellungen** > **Geräte & Dienste** navigieren.
2. Unten rechts auf **Integration hinzufügen** klicken.
3. Nach **ZTE H186 DSL Modem** suchen.
4. Verbindungsdaten eingeben:
   - **IP-Adresse oder Hostname**: `<MODEM-LAN-IP>` (feste Verwaltungs-IP des Modems)
   - **Benutzername**: `admin`
   - **Passwort**: Passwort der Modem-Weboberfläche
5. Auf **Absenden** klicken. Home Assistant prüft die Verbindung und legt das Gerät und alle Entitäten automatisch an.

> 💡 **Hardware-Verkabelung & Netzwerk**: Für eine umfassende Anleitung zur physischen Port-Verkabelung (Rot WAN, Gelb LAN, Grau DSL), Deaktivierung des integrierten DHCP-Servers und Zuweisung einer statischen IP siehe die [Verkabelungs- und Managementanleitung](docs/de/HomeAssistant.md#verkabelung-und-lokale-verwaltung-des-modems).

### Optionen

Über den Dialog **Konfigurieren** der Integration lässt sich einstellen:

- **Aktualisierungsintervall (Sekunden)**: wie oft das Modem abgefragt wird, von 15 bis 600 Sekunden (Standard 60).
- **Modem-Sitzung nach jeder Aktualisierung freigeben** (Standard: aus): Das Modem erlaubt nur eine Admin-Sitzung. Ist die Option an, meldet sich Home Assistant nach jeder Aktualisierung vom Modem ab, damit du die Weboberfläche des Modems jederzeit öffnen kannst. Das kostet pro Aktualisierung etwa sechs statt einer Anfrage, daher ein Aktualisierungsintervall von 120 Sekunden oder mehr verwenden.

---

## 📊 Entitätsübersicht

| Entitäts-ID-Muster | Typ | Einheit | Beschreibung |
|---|---|---|---|
| `sensor.zte_h186_downstream_sync` | Sensor | Mbit/s | Aktuelle Downstream-Sync-Rate |
| `sensor.zte_h186_upstream_sync` | Sensor | Mbit/s | Aktuelle Upstream-Sync-Rate |
| `sensor.zte_h186_downstream_max` | Sensor | Mbit/s | Maximal erreichbare Downstream-Rate |
| `sensor.zte_h186_upstream_max` | Sensor | Mbit/s | Maximal erreichbare Upstream-Rate |
| `sensor.zte_h186_downstream_capacity_ratio` | Sensor (Diag.) | % | Verhältnis Downstream-Sync zu Kapazität |
| `sensor.zte_h186_downstream_snr` | Sensor | dB | Downstream-Störabstandsmarge (SNR) |
| `sensor.zte_h186_upstream_snr` | Sensor | dB | Upstream-Störabstandsmarge (SNR) |
| `sensor.zte_h186_downstream_attenuation` | Sensor | dB | Downstream-Leitungsdämpfung |
| `sensor.zte_h186_upstream_attenuation` | Sensor | dB | Upstream-Leitungsdämpfung |
| `sensor.zte_h186_downstream_power` | Sensor (Diag.) | dBm | Downstream-Sendeleistung |
| `sensor.zte_h186_upstream_power` | Sensor (Diag.) | dBm | Upstream-Sendeleistung |
| `sensor.zte_h186_profile` | Sensor | - | DSL-Trägerprofil (z. B. 17a, 35b) |
| `sensor.zte_h186_modulation` | Sensor | - | Modulationsstandard (z. B. VDSL2) |
| `sensor.zte_h186_dsl_status` | Sensor (Enum) | - | DSL-Linkstatus: `connected`, `disconnected`, `initializing`, `idle`, `no_signal`, `disabled` (lokalisiert) |
| `sensor.zte_h186_showtime` | Sensor (Diag.) | s | Fortlaufende Showtime-Laufzeit |
| `sensor.zte_h186_downstream_crc` | Sensor (Diag.) | Fehler | Unkorrigierte Downstream-CRC-Fehler |
| `sensor.zte_h186_upstream_crc` | Sensor (Diag.) | Fehler | Unkorrigierte Upstream-CRC-Fehler |
| `sensor.zte_h186_downstream_fec` | Sensor (Diag.) | Fehler | Korrigierte Downstream-FEC-Fehler |
| `sensor.zte_h186_upstream_fec` | Sensor (Diag.) | Fehler | Korrigierte Upstream-FEC-Fehler |
| `binary_sensor.zte_h186_dsl_link` | Binärsensor | - | Aktive physische Linkverbindung |
| `binary_sensor.zte_h186_line_noise_warning` | Binärsensor | - | Warnung bei SNR < 6,0 dB |
| `button.zte_h186_refresh_stats` | Button | - | Sofortige Telemetrieabfrage auslösen |

*Hinweis: Technische Framing-Metriken (`interleave_depth`, `interleave_delay`, `inp`, `data_path`, `link_encapsulation`) sind der Diagnose-Kategorie zugeordnet, damit das Standard-Dashboard übersichtlich bleibt.*

---

## 🖥️ Unterstützte Geräte

Diese Integration ist für das **ZTE H186A** VDSL2/ADSL2+-DSL-Modem entwickelt und verifiziert (das Modell, das der deutsche ISP 1&1 bzw. GENEXIS-Varianten mit derselben ZTE-Web-Firmware ausliefern). Sie kommuniziert **ausschließlich mit der lokalen Weboberfläche** des Modems – es ist kein Cloud-Konto beteiligt.

Sie funktioniert wahrscheinlich auch mit anderen ZTE-DSL-Modems, die dieselben Firmware-Endpunkte `getpage.lua` / `internet_dsl_interface_lua.lua` und den Login-Handshake `_sessionTmpToken` + `SHA-256(password + challenge)` verwenden. Wenn du ein weiteres Modell bestätigst, öffne bitte ein Issue, damit es hier aufgeführt wird.

## 🔧 Unterstützte Funktionen

- **Nur lesende DSL-Leitungstelemetrie** – die Integration *liest* ausschließlich Leitungsstatistiken; sie ändert nie die Modemkonfiguration.
- 27 Sensoren, 2 Binärsensoren und 1 Aktionsbutton (siehe [Entitätsübersicht](#-entitätsübersicht)).
- Neukonfigurations-Flow (Host/Zugangsdaten ändern), Optionen-Flow (Abfrageintervall), Re-Authentifizierungs-Flow und herunterladbare Diagnose.

## 🔄 Datenaktualisierung

Die Integration verwendet **lokales Polling**. Ein `DataUpdateCoordinator` ruft alle Leitungsstatistiken in einer einzigen authentifizierten Anfrage in einem festen Intervall ab (Standard **60 s**, über den Optionen-Flow zwischen 15 und 600 s konfigurierbar). Die authentifizierte Sitzung wird zwischengespeichert und nach einem modulseitigen Sitzungs-Timeout automatisch neu aufgebaut, sodass jede Abfrage eine einzige leichtgewichtige Anfrage ist. Der Button **DSL-Statistiken jetzt aktualisieren** löst bei Bedarf sofort eine Abfrage aus.

Wenn eine Abfrage fehlschlägt, werden die Entitäten `unavailable` und der Fehler wird einmal protokolliert; eine abgelehnte Anmeldung wird bei der nächsten Abfrage einmal wiederholt (das Modem erlaubt nur eine Admin-Sitzung, eine belegte Sitzung ist die übliche Ursache); erst zwei abgelehnte Anmeldungen in Folge starten den Re-Authentifizierungs-Flow von Home Assistant, statt endlos zu wiederholen.

## 💡 Anwendungsfälle & Automatisierungsbeispiele

**Benachrichtigen, wenn die DSL-Leitung ausfällt:**
```yaml
automation:
  - alias: "DSL-Leitung verloren"
    triggers:
      - trigger: state
        entity_id: binary_sensor.zte_h186_dsl_link
        to: "off"
        for: "00:01:00"
    actions:
      - action: notify.mobile_app_phone
        data:
          title: "DSL-Leitung down"
          message: "Die DSL-Leitung ist seit über einer Minute getrennt."
```

**Bei nachlassender Leitungsqualität warnen (niedrige SNR-Marge):**
```yaml
automation:
  - alias: "DSL-Rauschwarnung"
    triggers:
      - trigger: state
        entity_id: binary_sensor.zte_h186_line_noise_warning
        to: "on"
    actions:
      - action: notify.mobile_app_phone
        data:
          message: >
            Die SNR-Marge fiel unter 6 dB (Downstream {{ states('sensor.zte_h186_downstream_snr') }} dB).
```

Die Langzeit-Sensoren für `Sync-Rate`, `SNR-Marge` und `CRC/FEC-Fehler` eignen sich außerdem gut für Verlaufs- und Statistik-Karten, um eine langsame Verschlechterung der Leitung über Wochen zu erkennen.

## ⚠️ Bekannte Einschränkungen

- **Ein Modem pro Konfigurationseintrag.** Die H186-Web-Firmware erlaubt nur eine Admin-Websitzung, daher kann ein zweiter Client (z. B. ein im Modem angemeldeter Browser) die Sitzung der Integration ungültig machen, bis die nächste Abfrage sich neu authentifiziert. Mit der Option **Modem-Sitzung nach jeder Aktualisierung freigeben** (siehe Optionen) meldet sich die Integration nach jeder Aktualisierung ab, sodass die Weboberfläche dazwischen frei ist.
- **Login-Sperre.** Die Firmware sperrt das Admin-Konto nach wiederholten fehlgeschlagenen Anmeldungen vorübergehend (`DisplayLockTime`). Schnelle Zugangsdatenänderungen vermeiden.
- **Felder erst in Showtime gefüllt.** Während die Leitung down ist oder trainiert, lässt das Modem die meisten Metriken weg; diese Sensoren melden `unknown`, bis die Leitung wieder steht.
- **Nur lesend.** Modemeinstellungen lassen sich über diese Integration bauartbedingt nicht ändern.

## 🩺 Fehlerbehebung

| Symptom | Wahrscheinliche Ursache / Lösung |
|---|---|
| Einrichtung scheitert mit *„Invalid username or password"* | Admin-Passwort in der Weboberfläche des Modems prüfen. Beachte die Sperre nach wiederholten Fehlversuchen – einige Minuten warten. |
| Einrichtung scheitert mit *„Failed to connect"* | Verwaltungs-IP/Hostname prüfen und ob Home Assistant die LAN-Schnittstelle des Modems erreicht. |
| Entitäten zeigen `unavailable` | Eine Abfrage ist fehlgeschlagen (Modem-Neustart, Sitzungskonflikt, Netzwerkaussetzer). Es erholt sich bei der nächsten erfolgreichen Abfrage; **Einstellungen → System → Protokolle** prüfen. |
| Die Integration fordert eine erneute Authentifizierung | Die gespeicherten Zugangsdaten wurden abgelehnt – das aktuelle Passwort im Re-Auth-Dialog eingeben. |

Für eine Fehlermeldung lade **Diagnose** von der Geräteseite herunter (Zugangsdaten werden automatisch maskiert) und hänge sie an ein [GitHub-Issue](https://github.com/Ebenhoeh80/zte-h186/issues) an.

## 🗑️ Entfernen

Die Integration unter **Einstellungen → Geräte & Dienste → ZTE H186 DSL Modem → ⋮ → Löschen** entfernen. Damit werden der Konfigurationseintrag, sein Gerät und alle Entitäten gelöscht. Um auch den Code zu entfernen, in **HACS** löschen (oder bei manueller Installation `custom_components/zte_h186` entfernen) und Home Assistant neu starten.

---

## 🌐 Internationalisierung (i18n)

Die Integration unterstützt nativ 4 Sprachen:
- 🇬🇧 **Englisch (`en`)** – Kanonische Quellsprache
- 🇩🇪 **Deutsch (`de`)** – Vollständige deutsche Übersetzung
- 🇫🇷 **Französisch (`fr`)** – Traduction technique complète
- 🇪🇸 **Spanisch (`es`)** – Localización técnica en español

Die Übersetzungen gelten automatisch für:
- Einrichtungs- und Neukonfigurationsdialoge
- Options-Dialoge
- Fehler- und Abbruchmeldungen
- Alle 27 Sensornamen und Beschreibungen
- Diagnose-Attribute

Um weitere Übersetzungen beizutragen, siehe [CONTRIBUTING.md](CONTRIBUTING.md).

---

## 🔒 Sicherheit & Architektur

- **Token-Challenge-Handshake**: Implementiert den echten 5-Schritte-Handshake von ZTE: JavaScript-`_sessionTmpToken`-Hex-Dekodierung, Abruf des numerischen Challenge-Tokens, `SHA-256(password + challenge)`-POST, Beibehaltung des `SID`-Sitzungscookies und Sitzungs-Priming.
- **Schutz der Zugangsdaten**: Passwörter werden nie im Klartext protokolliert. Diagnose-Downloads maskieren automatisch alle Zugangsdatenfelder.
- **Laufzeitdaten**: Folgt der modernen Home-Assistant-Architektur mit `entry.runtime_data = coordinator`.

---

## 🗺️ Roadmap & Ideen

Geplant und in Prüfung — **gib dem ein 👍, was dir wichtig ist**, und bring eigene Ideen ein:

- 💡 Reparatur-Hinweis, wenn das Modem nicht erreichbar ist

➡️ Alle Ideen & Abstimmung: **[Discussions → Ideas](https://github.com/Ebenhoeh80/zte-h186/discussions/categories/ideas)**

---

## 📄 Lizenz

Dieses Projekt ist unter der MIT-Lizenz lizenziert – siehe [LICENSE](LICENSE).  
Copyright (C) 2026 Daniel Ebenhöh.

---

## ❤️ Projekt unterstützen

<div align="center">

**Ich entwickle und pflege diese Integration in meiner Freizeit und trage die laufenden Kosten – meine Zeit, Strom sowie die Entwicklungswerkzeuge und IT-Ausstattung, die ich dafür nutze – aus eigener Tasche.**
Wenn sie dir Zeit oder Ärger erspart, hilft eine kleine freiwillige Spende, das Projekt am Laufen zu halten. Jeder Beitrag, egal wie klein, freut mich riesig. Vielen Dank! 🙏

Sponsoring ist freiwillig und begründet keinen Anspruch auf Support, Funktionen oder Antwortzeiten.

</div>

[![Sponsor auf GitHub](https://img.shields.io/badge/%E2%9D%A4%20Sponsor%20auf%20GitHub-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/Ebenhoeh80)
[![Über PayPal spenden](https://img.shields.io/badge/%E2%9D%A4%20Über%20PayPal%20spenden-00457C.svg?style=for-the-badge&logo=paypal&logoColor=white)](https://www.paypal.com/pool/9p84qTHCFr?sr=wccr)
[![Buy Me a Coffee](https://img.shields.io/badge/%E2%98%95%20Buy%20me%20a%20coffee-FFDD00.svg?style=for-the-badge&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/daneben)
