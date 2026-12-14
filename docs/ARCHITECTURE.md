# Architecture

[English](ARCHITECTURE.md) · [Deutsch](ARCHITECTURE.de.md)

## System boundary

ZTE H186 consists of three separate deliverables:

1. **Home Assistant integration** — `custom_components/zte_h186/` provides local polling, config/reconfigure/re-authentication flows, entities, diagnostics and identity migration.
2. **Companion dashboard** — `server.ts` and `src/` provide a local Express/Vite monitor. It is not required by Home Assistant and is not part of the integration runtime.
3. **CLI utility** — `zte_h186_stats.py` reads DSL data and supports text and JSON output.

The integration has no cloud dependency. Its only external device endpoint is the modem's local web interface. Read-only telemetry is the intended data-flow direction.

## Runtime architecture

```mermaid
flowchart LR
    UI[Home Assistant config/options flows] --> LIFE[Integration lifecycle]
    LIFE --> COORD[DataUpdateCoordinator]
    COORD --> API[ZteH186ApiClient]
    API --> HTTP[aiohttp / modem LAN]
    HTTP --> MODEM[ZTE H186 web interface]
    COORD --> ENT[Sensor / binary sensor / button platforms]
    ENT --> HA[Home Assistant registries]
    DIAG[Diagnostics] --> COORD
```

### Component responsibilities

| Component | Responsibility |
|---|---|
| `__init__.py` | Setup, unload, migrations, identity checks and platform forwarding |
| `config_flow.py` | User setup, DHCP discovery, reconfigure, re-authentication and options |
| `coordinator.py` | Poll scheduling, update/error mapping and session-release policy |
| `api.py` | Authentication, session handling, HTTP limits, modem requests and XML parsing |
| `identity.py` | Serial-number identity and title/host migration rules |
| `entity.py` | Shared device/entity metadata and coordinator integration |
| `sensor.py` | 27 sensor descriptions and value mapping |
| `binary_sensor.py` | DSL link and line-noise warning states |
| `button.py` | On-demand refresh action |
| `diagnostics.py` | Redacted diagnostic export |

## Update sequence

1. The coordinator calls `ZteH186ApiClient.async_get_dsl_stats()` at the configured interval.
2. The client reuses its authenticated SID or performs the login handshake.
3. The DSL XML endpoint is requested after the status page is primed.
4. Known DSL keys are normalized to typed values; missing values remain `unknown`/`None`.
5. The coordinator updates entities in Home Assistant.

## Lifecycle

- **Setup:** validate host and credentials, fetch initial data, read identity data and register/migrate the device and entities.
- **Reconfigure/Re-authenticate:** validate that the configured modem is the same serial-number identity.
- **DHCP discovery:** match a known MAC to an existing entry or offer a newly discovered H186.
- **Unload:** close the client session and optionally release the modem session.
- **Failure handling:** expired sessions trigger one re-login; repeated authentication failures advance to Home Assistant re-authentication.

## Identity and migrations

The modem serial number is the durable Home Assistant identity. The host/address is operational configuration and may change. Device and entity unique IDs are migrated without losing registry names, areas or history.

## Security boundaries

- Plain HTTP is the protocol used by the modem; the integration validates hosts and rejects paths, credentials and unsupported schemes.
- Every `SID`-bearing request disables redirects, except the explicitly tested logout path.
- Response sizes are capped.
- Diagnostics use an allow-list and redact host, credentials, SID and serial identifiers.
- The companion server binds to loopback by default and applies SSRF and rate-limit protections.

## Verification

The Python suite covers API, parser, identity, migration, redirects, limits and session behavior. The Node suite covers host validation and the companion UI build. CI runs Ruff, Python tests, Hassfest, HACS validation and Node lint/test/build.
