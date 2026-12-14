# ZTE H186 Integration: Reference Specification

[English](REFERENCE_SPEC.md) | [Deutsch](REFERENCE_SPEC.de.md)

> **Scope and status.** This is the long-form historical reference specification for the Home Assistant
> custom integration `custom_components/zte_h186` (domain `zte_h186`). For the current architecture and
> API, use [`ARCHITECTURE.md`](ARCHITECTURE.md) and [`API.md`](API.md). Historical version and issue
> statements below have not been independently rerun for every later commit.
> Every technical statement is traced to a source named in section 17. Statements that the
> sources do not back are marked **(unbelegt)** (not evidenced) or as a **Lücke** (gap).
> The repository's `docs/HomeAssistant.md` describes an older, partly different setup; where
> it contradicts the code, the code wins and the contradiction is listed as finding F-07.
>
> **Privacy.** No credentials, passwords, session IDs, serial numbers, MAC addresses or
> addresses of real devices appear in this document. Examples use placeholders such as
> `<modem-address>`, `<serial>`, `<sid>`, `<token>`.

## 1. Executive Summary

| Topic | Content |
|---|---|
| **Purpose** | Read-only telemetry of a ZTE H186 VDSL2/ADSL2+ DSL modem (line rates, SNR margin, attenuation, power, profile, modulation, CRC/FEC counters, showtime) into Home Assistant through the modem's **local web interface**. No cloud, no MQTT. Source: `README.md`, `manifest.json`. |
| **Supported devices** | ZTE H186 (README says "H186A", the manifest and code say model `H186`). Other ZTE DSL modems with the same `getpage.lua` / `internet_dsl_interface_lua.lua` endpoints are "likely" but **not verified** (README, Supported Devices). Provider firmware, bonding and multiple DSL instances: **(unbelegt)**. |
| **Supported firmware** | **Lücke.** No firmware version is named in the code. The integration reads the firmware strings at runtime (`SoftwareVer`, `BootVer`, `ModelFirmwareVer`, `HardwareVer`, see section 3.6), but no tested firmware matrix exists. The only verified statement is that device information was read from a real H186 on 2026-11-20 (`docs/IDENTITY.md`). |
| **Home Assistant** | Minimum `2025.8.0` (`hacs.json`). Dependencies: Home Assistant's bundled `aiohttp` and `yarl`; `requirements` in the manifest is empty (`manifest.json`, `requirements.txt`). |
| **Functions** | Config flow (user, DHCP discovery, reconfigure, re-authentication), options flow (poll interval 15-600 s, release session after each update), 27 sensors, 2 binary sensors, 1 refresh button, diagnostics, four languages (en, de, fr, es). |
| **Behaviour** | Read-only. One coordinator, one poll per interval (default 60 s). Devices and entities are identified by the modem's **serial number**, not by its address (`docs/IDENTITY.md`). |
| **Maturity** | Home Assistant **Gold** (`manifest.json` `quality_scale: gold`, `quality_scale.yaml`). Current release metadata and changelog live in `CHANGELOG.md`; open GitHub issues and pull requests must be checked from GitHub at review time. |
| **Overall grade** | **B-** (section 12). |

## 2. Architecture

### 2.1 Components and modules

| Module (`custom_components/zte_h186/`; line counts = non-blank lines) | Layer | Responsibility |
|---|---|---|
| `api.py` (603 lines) | Protocol / transport | HTTP client for the web UI: login handshake, session handling, device info, DSL data, logout; XML parser; value table `DSL_FIELDS`; host validation `validate_host`; size limits. |
| `identity.py` (63) | Domain rules | Serial-number identity, generated vs. user-chosen titles, same-host comparison. |
| `const.py` (73) | Constants | Domain, config keys, defaults, poll limits, DSL status enum, `DSL_RAW_KEYS` allow-list for diagnostics. |
| `coordinator.py` (115) | Application | `DataUpdateCoordinator`; maps client errors to HA exceptions; counts refused logins; optional session release. |
| `__init__.py` (219) | Lifecycle | Setup, unload, migration (`async_migrate_entry`), identity check, registry migration, logout on stop. |
| `config_flow.py` (307) | UI | Config, DHCP, reconfigure, reauth flows; options flow. |
| `entity.py` (44) | Entity base | `ZteH186Entity`: unique-ID prefix, device info, `CoordinatorEntity` base. |
| `sensor.py` (299) | Platform | 27 sensor descriptions; DSL status normalisation `_normalize_dsl_status`. |
| `binary_sensor.py` (63) | Platform | `dsl_link`, `line_noise_warning`. |
| `button.py` (30) | Platform | `refresh_stats` (immediate coordinator refresh). |
| `diagnostics.py` (76) | Support | Redacted diagnostics download. |
| `strings.json`, `translations/{en,de,es,fr}.json`, `icons.json` | UI text | Translations for config/options flows, entities, exceptions. |
| `quality_scale.yaml`, `manifest.json`, `brand/` | Metadata | HA quality scale self-assessment, manifest, brand images. |

Repository components outside the integration: `zte_h186_stats.py` (command-line client,
26 parameters, JSON output; referenced by `tests/test_zte_h186_all_parameters.py`),
`server.ts` / `src/` (Node companion dashboard with SSRF-checked proxy, not part of the
Home Assistant integration; see CHANGELOG "Unreleased"), `scripts/` (`check_versions.py`
version consistency check, `anonymize_capture.py` capture anonymiser), `store-age-secret.sh`
(age-encrypted secrets helper described in `docs/SECURITY.md`).

### 2.2 Layers

```mermaid
flowchart TB
    UI["UI: config_flow.py, strings and translations"] --> LIFE["Lifecycle: __init__.py"]
    LIFE --> COORD["coordinator.py: DataUpdateCoordinator"]
    COORD --> API["api.py: ZteH186ApiClient"]
    API --> HTTP["aiohttp session, cookie jar unsafe=True"]
    HTTP --> MODEM["ZTE H186 web interface (plain HTTP)"]
    COORD --> PLAT["sensor.py, binary_sensor.py, button.py"]
    PLAT --> ENT["entity.py: ZteH186Entity"]
    ENT --> REG["HA entity and device registry"]
    ID["identity.py"] --> LIFE
    ID --> ENT
    ID --> UI
    CONST["const.py"] --> API
    CONST --> COORD
    DIAG["diagnostics.py"] --> COORD
```

Dependency direction: platforms and flows depend on the coordinator and the client; the
client depends on nothing of Home Assistant except the `aiohttp` session it receives or
creates. Exception: `binary_sensor.py` imports the private helper `_normalize_dsl_status`
from `sensor.py` (finding F-10).

### 2.3 Data flow

1. The coordinator calls `ZteH186ApiClient.async_get_dsl_stats()` every `scan_interval` seconds.
2. The client makes sure a session exists (login handshake if not), requests the DSL XML, and parses it into `ZteH186Data`. Missing values stay `None`.
3. The coordinator stores `ZteH186Data` and notifies all entities.
4. Sensors map fields to native values through `value_fn`; binary sensors through `is_on_fn`.
5. Diagnostics read `coordinator.data`, `coordinator.device_info` and the entry with redaction.

### 2.4 Sequence diagrams

**Setup of a config entry (happy path, with identity check):**

```mermaid
sequenceDiagram
    participant HA as Home Assistant
    participant I as __init__.py
    participant C as ZteH186ApiClient
    participant M as Modem
    HA->>I: async_setup_entry
    I->>I: migrate host based unique IDs
    I->>C: create client (no session given)
    I->>C: async_get_dsl_stats (first refresh)
    C->>M: login handshake (4 requests)
    C->>M: DSL data request
    M-->>C: XML with DSL values
    I->>C: async_get_device_info
    C->>M: status page, then device info XML
    M-->>C: serial number, MAC, versions
    I->>I: compare serial with stored one, migrate registries and entry
    I->>HA: forward platforms sensor, binary_sensor, button
```

**Poll with an expired session (re-login once):**

```mermaid
sequenceDiagram
    participant Co as Coordinator
    participant C as ZteH186ApiClient
    participant M as Modem
    Co->>C: async_get_dsl_stats
    C->>M: GET DSL data with cached SID
    M-->>C: SessionTimeout or non 200
    C->>C: drop SID, login again
    C->>M: login handshake
    C->>M: GET DSL data again
    alt answer is valid
        M-->>C: XML values
        C-->>Co: ZteH186Data
    else still SessionTimeout
        C-->>Co: ZteH186AuthError
        Co-->>Co: UpdateFailed or ConfigEntryAuthFailed (see 3.8)
    end
```

**Login handshake (internal, under the client lock):**

```mermaid
sequenceDiagram
    participant C as Client
    participant M as Modem
    C->>M: GET / (login page, follows redirects)
    M-->>C: HTML with session token variable
    C->>C: decode hex token, validate only
    C->>M: GET logintoken_lua.lua
    M-->>C: numeric login token
    C->>C: hash = SHA-256(password + token)
    C->>M: POST / with Username, Password, action=login, no redirects
    M-->>C: Set-Cookie SID (also when rejected)
    C->>M: GET status page DSL with SID, no redirects
    alt page contains the DSL endpoint reference
        M-->>C: 200 primed page
        C->>C: authenticated
    else
        C-->>C: ZteH186AuthError
    end
```

**Release of the session (option `release_session` or shutdown):**

```mermaid
sequenceDiagram
    participant Co as Coordinator or __init__
    participant C as Client
    participant M as Modem
    Co->>C: async_logout (best effort)
    C->>M: POST / with IF_LogOff=1 and the SID cookie
    M-->>C: any answer
    C->>C: drop SID, mark not authenticated
    Note over C,M: failure is logged at debug level and ignored
```

### 2.5 Design decisions

| # | Decision | Reason / evidence | Source |
|---|---|---|---|
| D-1 | Identity = modem serial number; address is only data. | Address changes with DHCP; entry, entity and device IDs must survive. | `docs/IDENTITY.md` rules 1-5 |
| D-2 | One coordinator, one request per poll in steady state. | Low load on a small embedded device. | `coordinator.py`, `README.md` Data Updates |
| D-3 | Tolerant parser: missing values are `None`, never `0`. | Line in training/down omits metrics by design. | `api.py` `parse_dsl_values`, CHANGELOG 1.3.0 |
| D-4 | Client owns its `aiohttp.ClientSession` with `CookieJar(unsafe=True, quote_cookie=False)`. | Cookies from IP addresses are rejected by default cookie policy. | `api.py` `_get_session`, CHANGELOG 1.0.1 |
| D-5 | Explicit `SID` header on authenticated requests; `allow_redirects=False` on E4-E7. The logout POST (E8) is an exception (F-14). | Cookies must not be forwarded to a redirect target (CHANGELOG 1.7.1). | `api.py`, `tests/test_redirect_safety.py` |
| D-6 | Logout after use is optional (`release_session`, default off). | Modem allows one admin session; always-on logout costs about six requests per poll. | `const.py`, `README.md` Options |
| D-7 | Re-auth only after two refused logins in a row while running. | A busy admin session is the usual cause of a single refusal. | `coordinator.py` `AUTH_FAILURES_BEFORE_REAUTH` |
| D-8 | Diagnostics use an allow-list of DSL keys. | Other keys may contain identifying data. | `const.py` `DSL_RAW_KEYS`, `diagnostics.py` |
| D-9 | Strict size limits on answers (512 KiB pages, 4 KiB token, 256 KiB XML). | Protects memory against a non-modem answer. | `api.py` constants |
| D-10 | Read-only. No configuration write request exists in the client. | By design. | `README.md` Known Limitations, `api.py` |

### 2.6 Dependencies

| Dependency | Type | Version source | Note |
|---|---|---|---|
| Home Assistant core | Runtime | `hacs.json` minimum `2025.8.0` | Provides `aiohttp`, `yarl`, `voluptuous`. |
| `aiohttp` | Runtime (bundled) | `requirements.txt` `aiohttp>=3.14.5` | Not listed in `manifest.json` `requirements`. |
| `pytest-homeassistant-custom-component`, `pytest-cov` | Test | `requirements_test.txt` (unpinned) | Pulls the matching HA version. |
| `ruff==0.17.6`, `mypy` | Lint/type | `requirements_test.txt` | Ruff pinned on purpose. |
| Node 22 toolchain, Vite, Vitest, Node server `server.ts` | Companion only | `package.json`, `package-lock.json`, `validate.yml` | Not part of the integration. |
| `dependabot` | Maintenance | `.github/dependabot.yml`, commits "build(deps)" | Updates pip, npm and GitHub Actions. |

## 3. API Documentation

### 3.0 Conventions

- **Base URL:** `http://<host>` (plain HTTP). The host is validated by `validate_host` (IPv4, IPv6 in brackets, or host name, optional port, optional `http://` or `https://`; no path, query, or credentials). A `https://` base is accepted by validation and `_format_base_url`; the modem itself is documented as HTTP only (`SECURITY.md`).
- **Authentication:** cookie `SID` issued by the login `POST /`. The login POST (E3) sends only `Cookie: _TESTCOOKIESUPPORT=1`; every later authenticated request (E4-E8) sends `Cookie: SID=<sid>; _TESTCOOKIESUPPORT=1`.
- **Cache-busting parameter** `_=<epoch-ms>` on the two XML endpoints.
- **Timeouts:** 15 s total per request (`timeout` argument, default; applies to the client-owned session, which the integration always uses), 5 s for logout (`asyncio.timeout(5)`), 5 s for the model probe (`asyncio.timeout(5)`, see E1); the coordinator wraps the whole update in 30 s (`asyncio.timeout(30)`).
- **Serialisation:** one `asyncio.Lock` per client; all modem calls, including logout (E8), run one at a time.
- **Redirects:** every request of E4-E7 that carries `SID` uses `allow_redirects=False`. Login-page and token GETs (E1, E2) follow redirects (see F-05). The logout POST (E8) also carries `SID` but does not set `allow_redirects=False`; aiohttp follows redirects for POST by default (F-14).

### 3.1 E1: Login page (probe and login step 1)

| Item | Value |
|---|---|
| Purpose | Read the login page. Used in login step 1 (validate that the token variable exists) and by `async_probe_model` (no login) to read the `<title>`. |
| Auth | None. |
| Method and path | `GET /` |
| Request | No body. Login step 1 follows redirects; the probe uses `allow_redirects=False` and the Home Assistant shared session passed in by the config flow (`config_flow.py` 213), not the client's own session. |
| Response | HTML. Must contain `_sessionTmpToken = '<hex escapes>'` (JavaScript variable). Probe: `<title>` with HTML character references, for example model name. |
| Parameters | None. |
| Success | HTTP 200. |
| Errors | Non-200 in login: `ZteH186ConnectionError`. Connection or timeout in login: `ZteH186ConnectionError` (`api.py` 423-426). Missing token variable: `ZteH186ProtocolError`. Probe: any error gives `None` (device not an H186). Response over 512 KiB: `ZteH186ProtocolError`. |
| Retry | None at request level. The poll is retried at the next interval; setup by Home Assistant's `ConfigEntryNotReady` backoff. |
| Session | Creates no session. |

### 3.2 E2: Login token

| Item | Value |
|---|---|
| Purpose | Fetch the numeric challenge for the password hash. |
| Auth | None (Referer = login page). |
| Method and path | `GET /function_module/login_module/login_page/logintoken_lua.lua` |
| Request | Header `Referer: <base>/`. |
| Response | Body containing the decimal token. The client takes the first run of digits (`re.search(r"(\d+)")`). Max 4 KiB. |
| Errors | Non-200: `ZteH186ConnectionError` ("Login token endpoint returned HTTP ..."), so no wrong hash is sent (test `test_token_endpoint.py`). No digits: `ZteH186ProtocolError`. Connection or timeout: `ZteH186ConnectionError` ("Failed to fetch login token", `api.py` 441-442). |
| Retry | None. |
| Session | Cookies set by the modem go into the shared jar. |

### 3.3 E3: Login submit

| Item | Value |
|---|---|
| Purpose | Authenticate; receive `SID`. |
| Auth | None. |
| Method and path | `POST /` (form data). |
| Request body | `Username=<user>`, `Password=<hash>`, `action=login`. Hash = lower-case hex SHA-256 of `password + token` (UTF-8). **No** `_sessionTOKEN` field (CHANGELOG 1.3.0: adding it yields an unauthorised SID). |
| Request headers | `Referer: <base>/`, `Content-Type: application/x-www-form-urlencoded`, `Cookie: _TESTCOOKIESUPPORT=1`. |
| Redirects | Disabled (`allow_redirects=False`). |
| Response | `Set-Cookie: SID=<sid>; ...`. The client takes the first `SID` from the raw `Set-Cookie` headers, falls back to `resp.cookies`, then to the cookie jar. |
| Errors | No SID: `ZteH186AuthError` ("no SID session cookie received"). Connection or timeout: `ZteH186ConnectionError`. |
| Retry | None inside the handshake. |
| Session | Clears `_sid` at the start (`api.py` 415). Stores the SID from the response (479-480) before the authorisation check in step 4, so the SID of a rejected login stays stored and is not logged off (F-11, issue #41, PR #44). `_is_authenticated` is set only after step 4. |

### 3.4 E4: DSL status page (priming, login step 4)

| Item | Value |
|---|---|
| Purpose | Put the session into the state the modem expects before data is requested (`docs/PROTOCOL.md`: "required"). |
| Auth | `SID`. |
| Method and path | `GET /getpage.lua?pid=1002&nextpage=Internet_AdminInternetStatus_DSL_t.lp` |
| Request headers | `Referer: <base>/`, `Cookie: SID=<sid>; _TESTCOOKIESUPPORT=1`, `allow_redirects=False`. |
| Response | HTML that references `internet_dsl_interface_lua.lua`. |
| Success test | HTTP 200 **and** the reference is present. Otherwise `ZteH186AuthError` ("did not authorize the session"). |
| Errors | Connection or timeout: `ZteH186ConnectionError`. |
| Retry | None. |

### 3.5 E5: Status page for device information (priming)

| Item | Value |
|---|---|
| Purpose | Second page the modem needs before it answers the device-information request (`docs/IDENTITY.md`). |
| Auth | `SID`. |
| Method and path | `GET /getpage.lua?pid=1002&nextpage=ManagDiag_StatusManag_t.lp` |
| Request | `Cookie: SID=<sid>; _TESTCOOKIESUPPORT=1`, `allow_redirects=False`. The body is read and discarded (max 512 KiB). Its status code is not checked. |
| Errors | Connection or timeout: `ZteH186ConnectionError`. |

### 3.6 E6: Device information

| Item | Value |
|---|---|
| Purpose | Identity of the modem: serial number, MAC address, model, hardware/software/boot/DSL firmware versions. |
| Auth | `SID`. |
| Method and path | `GET /common_page/ManagReg_lua.lua?_=<epoch-ms>` (after E5) |
| Request headers | `X-Requested-With: XMLHttpRequest`, `Accept: application/xml, text/xml, */*; q=0.01`, `Referer: <base>/getpage.lua?...ManagDiag...`, `Cookie: SID=<sid>; _TESTCOOKIESUPPORT=1`, `allow_redirects=False`. |
| Response | XML `<ajax_response_xml_root>` with name-value pairs (format in section 3.9). Keys used: `SerialNumber`, `MACAddress`, `ModelName`, `HardwareVer`, `SoftwareVer`, `BootVer`, `ModelFirmwareVer`, `IF_ERRORSTR`. `systemTime` is listed in `docs/IDENTITY.md` but not read. |
| Success | HTTP 200, no `SessionTimeout`, `IF_ERRORSTR` empty or `SUCC`, serial matches `^[A-Za-z0-9]{6,32}$`. |
| Parameters | None. |
| Errors | `SessionTimeout` or non-200: treated as expired session (one re-login). If the repeat fails the same way: `ZteH186ProtocolError` ("did not return its device information", `api.py` 558-559). Modem error text: `ZteH186ProtocolError`. Serial missing or malformed: `ZteH186ProtocolError`. Connection or timeout: `ZteH186ConnectionError` (`api.py` 603-605). Max 256 KiB. |
| Retry | One re-login and one repeat of E5 and E6 inside `async_get_device_info`. |
| Session | Used once per setup by `__init__._async_ensure_identity` (`__init__.py` 91). A `ZteH186Error` there keeps the stored serial and setup continues (only a warning if none is stored; `__init__.py` 92-104). A serial that differs from the stored one raises `ConfigEntryError` `wrong_modem`. Also in the config flow validation (`config_flow.py` 109-118), mapping in section 3.8. |

### 3.7 E7: DSL line data (the poll)

| Item | Value |
|---|---|
| Purpose | All line metrics in one answer. |
| Auth | `SID`. |
| Method and path | `GET /common_page/internet_dsl_interface_lua.lua?_=<epoch-ms>` |
| Request headers | `X-Requested-With: XMLHttpRequest`, `Accept: application/xml, text/xml, */*; q=0.01`, `Referer: <base>/getpage.lua?...Internet_AdminInternetStatus_DSL_t.lp`, `Cookie: SID=<sid>; _TESTCOOKIESUPPORT=1`, `allow_redirects=False`. |
| Response | XML as in 3.9. Values are listed in the table in section 5.2. |
| Success | HTTP 200, no `SessionTimeout`, `IF_ERRORSTR` empty or `SUCC`, at least one DSL value present (`Status` or a known key). |
| Parameters | None beyond the cache-busting `_`. |
| Errors | Connection or timeout while requesting: `ZteH186ConnectionError` (`api.py` 671-674). Errors of the re-login itself (`ZteH186AuthError`, `ZteH186ConnectionError`) pass through unchanged. Non-200 or `SessionTimeout`: re-login, then one retry. Retry non-200: `ZteH186ProtocolError` ("after re-login"). Retry still `SessionTimeout`: `ZteH186AuthError`. Modem error text: `ZteH186ProtocolError`. No DSL value at all: `ZteH186ProtocolError`. Status `Up` with required values missing: warning once per distinct set, values `None`. |
| Retry | One re-login and one repeat per call. No back-off. The next poll starts again. |
| Session | Re-login when `_sid` is missing or after expiry. |

### 3.8 Error mapping to Home Assistant

| Client exception | Coordinator behaviour (`coordinator.py`) | Entity effect | Repair / reauth |
|---|---|---|---|
| `ZteH186AuthError` during setup (first refresh, no data yet) | `ConfigEntryAuthFailed` | Setup stops, reauth flow starts. | Reauth flow. |
| `ZteH186AuthError` while running, 1st refusal | `UpdateFailed` ("auth_retry") | Entities unavailable until next poll. | None. |
| `ZteH186AuthError` while running, 2nd refusal in a row | `ConfigEntryAuthFailed` ("auth_failed") | Reauth flow. | Reauth flow. |
| `ZteH186ConnectionError` | `UpdateFailed` ("cannot_connect") | Unavailable. | None. |
| `TimeoutError` (30 s) | `UpdateFailed` ("update_timeout") | Unavailable. | None. |
| `ZteH186ProtocolError` | `UpdateFailed` ("protocol_error"); session released when `release_session` is on. | Unavailable. | None. |
| `ZteH186Error` in the identity read during setup (`__init__.py` 92-104) | No error; a warning only if no serial number is stored | Setup continues | None. |
| `ConfigEntryError` `wrong_modem` or `duplicate_modem` (`__init__.py` 108-123) | Setup fails; client is closed (`__init__.py` 62-64) | Entry not loaded | Message only (translation key). |

Auth refusals (`ZteH186AuthError`) release nothing in any branch of `coordinator.py` 79-95; the timeout and connection branches do not release the session either. Only protocol errors and successful polls release it, when `release_session` is on (F-11).

Config-flow validation (`config_flow.py` 109-118, not part of the coordinator): `ZteH186AuthError` → `invalid_auth`; `ZteH186ConnectionError` → `cannot_connect`; any other `ZteH186Error` (for example `ZteH186ProtocolError`) → `cannot_connect`, with a logged warning; any other exception → `unknown`, with a logged traceback.

Setup: a failed first refresh with `UpdateFailed` makes Home Assistant retry setup later (`ConfigEntryNotReady`, standard behaviour of `async_config_entry_first_refresh`; this is HA's behaviour, not verified in code tests).

### 3.9 XML answer format

The example is illustrative (invented values and parameter names), not a capture:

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

- Every element with non-empty text becomes `name -> text` (element tag without namespace).
- Each `Instance` contributes `ParaName -> ParaValue` pairs.
- Later duplicates overwrite earlier ones silently (F-12).
- Parsing: regex for the root element with `DOTALL`, then `xml.etree.ElementTree`. Invalid syntax is `ZteH186ProtocolError`.
- The parser is `xml.etree.ElementTree`; the code keeps no structure beyond the flat dictionary. How DTD-defined entities are handled is not tested in the repository **(unbelegt)**. Test fixtures are synthetic (`tests/fixtures/*.xml`).

### 3.10 E8: Logout (session release)

| Item | Value |
|---|---|
| Purpose | Free the modem's single admin session (web UI logout request). |
| Auth | `SID` (sent if present). |
| Method and path | `POST /` |
| Request body | `IF_LogOff=1`, `IF_LanguageSwitch=` (form data). |
| Request headers | `Cookie: SID=<sid>; _TESTCOOKIESUPPORT=1`, `Referer: <base>/`. |
| Response | Body is read and ignored (max 512 KiB). Status is not checked. |
| Timeout | 5 s. |
| Redirects | Not disabled (aiohttp default for POST). Exception to the SID rule in section 3.0 (F-14). |
| Errors | Timeout, client error, protocol error: logged at debug level, never raised. |
| Retry | None. |
| Session | Always clears `_sid` and `_is_authenticated`, even if the request fails. Skipped if no session or SID exists. |
| Evidence | Implemented and tested with a fake session (`tests/test_api_identity.py`). Effect on the real modem: **(unbelegt)** in the repository, although `IDENTITY.md` and CHANGELOG 1.5.0 describe the intended effect. |

### 3.11 Session-handling summary

| Aspect | Behaviour |
|---|---|
| Creation | Lazily on first use. Client creates a session only if none is injected (`_custom_session=False`). The integration does not inject Home Assistant's shared session (`inject-websession` is `todo`). The exception is the config-flow model probe, which uses it (`config_flow.py` 213). |
| Lifetime | Login on first call, then cached in `_sid`. Re-login on `SessionTimeout`, non-200, or after logout. |
| Logout | On unload (`__init__.py` 251-257), on Home Assistant stop (58-60), after failed setup (62-64), before a config-flow validation that touches a running entry (`config_flow.py` 95-97), and after each successful update or protocol error when `release_session` is on (`coordinator.py` 112-122). |
| Concurrency | One lock per client; dialogs use their own client, but they first log out running entries. |
| Storage | SID only in memory (`_sid`) and in the aiohttp cookie jar. Debug log prints the first four characters (F-03). |

## 4. Reverse-Engineering Findings

Confidence levels: **Hoch** = confirmed on a real modem (documented observation, a fixed bug, or a real-hardware note) **and** covered by code and tests. **Mittel** = implemented and tested only with synthetic fixtures or documented without a device record. **Niedrig** = documented or assumed, not verified in the repository.

| ID | Finding | Confidence | Evidence |
|---|---|---|---|
| RE-01 | The login page stores a session token as a JavaScript variable with `\xNN` hex escapes. | Hoch | Code `_decode_session_token`; `tests/test_api.py` cases; `docs/PROTOCOL.md`. |
| RE-02 | The decoded page token is **not** sent during login. Adding it makes the firmware hand out an unauthorised SID. | Hoch | Code comment in `_async_login_internal`; CHANGELOG 1.3.0 "Login was completely broken" (fix). |
| RE-03 | Login = `SHA-256(password + numeric token)`, hex-encoded, field `Password`. | Hoch | Code; CHANGELOG 1.3.0 ("matches the modem's own web form"). |
| RE-04 | The login token comes from `logintoken_lua.lua` as a decimal string. | Hoch | Code; error test for HTTP error in token endpoint. |
| RE-05 | A SID is set even for rejected credentials. The real test is whether the status page then contains the DSL endpoint reference. | Hoch | Code comment in `_async_login_internal`; test `test_unauthorized_session_raises_auth_error` (`test_api.py`); CHANGELOG 1.3.0 and 1.7.1. |
| RE-06 | The DSL data request is only answered after the DSL status page was requested in the same session. | Hoch | `docs/PROTOCOL.md` "required"; `fake_modem` test helper. |
| RE-07 | The device information is only answered after the status page `ManagDiag_StatusManag` was requested. | Hoch | `docs/IDENTITY.md` ("Verified on a real H186 on 2026-11-20"). |
| RE-08 | A wrong or unauthorised session answers with the string `SessionTimeout` and HTTP 404 or similar. | Hoch | CHANGELOG 1.3.0; code checks; `session_timeout.xml` (synthetic). |
| RE-09 | The modem allows one admin session at a time; an unlogged session blocks the next login for minutes. | Mittel | `docs/IDENTITY.md` ("for some minutes"), CHANGELOG 1.5.0, README Known Limitations. No timing measurement in the repository. |
| RE-10 | Logout is `POST /` with `IF_LogOff=1` and `IF_LanguageSwitch`. | Mittel | Code and fake tests; the endpoint is taken from the web UI's logout link (`docs/IDENTITY.md`). Effect not measured in repo. |
| RE-11 | The modem may need the cookie `_TESTCOOKIESUPPORT=1` during login. | Mittel | Code comment "Some ZTE firmware builds require"; no firmware matrix. |
| RE-12 | DSL values: rates in kbit/s (divisor 1000 to Mbit/s), noise margin and attenuation and power and INP in tenths (divisor 10). | Mittel | `DSL_FIELDS` and `conftest.py` (values described as "from real hardware"); synthetic fixtures. |
| RE-13 | Showtime (`Showtime_start`) is in seconds, data path and encapsulation are text. | Niedrig | Field reference in `docs/HomeAssistant.md` ("follows the Bash template ... no general firmware guarantee"). |
| RE-14 | INP and interleave delay units (symbols and ms) and error counter direction (up/down) are **(unbelegt)**. | Niedrig | `docs/HomeAssistant.md` requires independent confirmation on the device. |
| RE-15 | The modem's `<title>` on the login page carries the model name, with HTML character references. | Mittel | `_decode_references` and probe tests; `manifest` DHCP discovery depends on it. |
| RE-16 | The modem uses a fixed vendor MAC prefix that DHCP discovery can match. | Mittel | `manifest.json` `dhcp` entry; `docs/IDENTITY.md` says MAC agrees with network on real device. |
| RE-17 | The DSL answer has `Status` values such as `Up`, `Down`, `Training`-like values, `Show Time`, `Connected`. | Mittel | `_normalize_dsl_status` mapping and CHANGELOG 1.7.1; no complete list of firmware states. |
| RE-18 | Modem locks the admin account after repeated failed logins (`DisplayLockTime`). | Niedrig | README Known Limitations only; no code path or capture. |
| RE-19 | Captures from real devices must be anonymised before they become fixtures. | Hoch | `scripts/anonymize_capture.py`, `docs/PROTOCOL.md`, tests `test_anonymize_capture.py`. |

## 5. Device Model

### 5.1 Identity and device registry

| Field | Source | Stored in |
|---|---|---|
| Config entry unique ID | `SerialNumber` (E6) | `entry.unique_id` |
| Title | `ZTE H186 (<serial>)` (generated); a user title is kept | `entry.title` |
| Device identifier | `(zte_h186, <serial>)` | Device registry |
| Device name | `ZTE H186` | Device registry |
| Manufacturer | `ZTE` | Device registry |
| Model | `ModelName`, fallback `H186` | Device registry |
| Serial number | Stored serial, shown in device registry | Device registry, `entry.data["serial_number"]` |
| Hardware / software version | `HardwareVer` / `SoftwareVer` | Device registry (only when known) |
| MAC address | `MACAddress`, normalised to `aa:bb:cc:dd:ee:ff` | `entry.data["mac_address"]` (not in the device connections) |
| Configuration URL | Modem base URL | Device registry |

Entity unique IDs are `<serial>_<key>`. Earlier unique IDs were `<host>_<key>` (versions 1.0 to 1.2.x) and `<entry id>_<key>` (versions 1.3.0 to 1.4.1). Both are migrated (`__init__._async_migrate_host_to_entry_id`, `_async_migrate_registries`; CHANGELOG 1.3.0 and 1.5.0).

### 5.2 Entity mapping (27 sensors, 2 binary sensors, 1 button)

Units and classes as in `sensor.py`. "Diag" = `EntityCategory.DIAGNOSTIC`. Default names from `strings.json` (en).

| Key (entity) | Modem key | Unit / class | Category | Notes |
|---|---|---|---|---|
| `downstream_sync` | `Downstream_current_rate` /1000 | Mbit/s, DATA_RATE, MEASUREMENT | main | Required when Up. |
| `upstream_sync` | `Upstream_current_rate` /1000 | Mbit/s, DATA_RATE | main | Required when Up. |
| `downstream_max` | `Downstream_max_rate` /1000 | Mbit/s, DATA_RATE | main | Attainable rate. |
| `upstream_max` | `Upstream_max_rate` /1000 | Mbit/s, DATA_RATE | main | Attainable rate. |
| `downstream_capacity_ratio` | computed sync / max | % | Diag | `None` if sync or max missing. |
| `downstream_snr` | `Downstream_noise_margin` /10 | dB, SIGNAL_STRENGTH | main | Required when Up. |
| `upstream_snr` | `Upstream_noise_margin` /10 | dB, SIGNAL_STRENGTH | main | Required when Up. |
| `downstream_attenuation` | `Downstream_attenuation` /10 | dB | main | Required when Up. |
| `upstream_attenuation` | `Upstream_attenuation` /10 | dB | main | Required when Up. |
| `downstream_power` | `Downstream_power` /10 | dBm | Diag | Optional. |
| `upstream_power` | `Upstream_power` /10 | dBm | Diag | Optional. |
| `profile` | `CurrentProfile` | text | main | Required when Up. |
| `modulation` | `Module_type` | text | main | Required when Up. |
| `dsl_status` | `Status` | ENUM: connected, disconnected, initializing, idle, no_signal, disabled | main | Normalised; raw value only in diagnostics. |
| `data_path` | `Data_path` | text | Diag | Optional. |
| `link_encapsulation` | `tLinkEncapsulationUsed` | text | Diag | Optional. |
| `showtime` | `Showtime_start` | s, DURATION | Diag | Not a total counter (CHANGELOG 1.3.0). |
| `downstream_interleave_depth` | `DownInterleavedepth` | integer | Diag | Optional. |
| `upstream_interleave_depth` | `UpInterleaveDepth` | integer | Diag | Optional. |
| `downstream_interleave_delay` | `DownInterleaveDelay` | ms, DURATION | Diag | Optional. Unit (RE-14). |
| `upstream_interleave_delay` | `UpInterleaveDelay` | ms, DURATION | Diag | Optional. Unit (RE-14). |
| `downstream_inp` | `DownstreamInp` /10 | symbols | Diag | Unit (RE-14). |
| `upstream_inp` | `UpstreamInp` /10 | symbols | Diag | Unit (RE-14). |
| `downstream_crc` | `DownCrc_errors` | count, TOTAL_INCREASING | Diag | Reset semantics unbelegt (F-08). |
| `upstream_crc` | `UpCrc_errors` | count, TOTAL_INCREASING | Diag | Reset semantics unbelegt (F-08). |
| `downstream_fec` | `Fec_errors` | count, TOTAL_INCREASING | Diag | Corrected errors. |
| `upstream_fec` | `Atuc_fec_errors` | count, TOTAL_INCREASING | Diag | Corrected errors. |
| `dsl_link` (binary) | `Status` and `Downstream_current_rate` | CONNECTIVITY; on when status is connected and sync > 0 | main | |
| `line_noise_warning` (binary) | SNR of both directions | PROBLEM, Diag; on when either SNR < 6.0 dB; `None` if one is missing | Diag | Threshold hard-coded. |
| `refresh_stats` (button) | none | triggers `async_request_refresh` | Diag | `PARALLEL_UPDATES = 1`. |

The README says "27 sensors". The count in `sensor.py` agrees.

### 5.3 DSL status normalisation

Raw value lower-cased, spaces, dashes and underscores removed, then:
`up`, `connected`, `showtime` map to `connected`; `down`, `disconnected` to `disconnected`; `idle`, `disabled`, `nosignal` to `no_signal`. Tokens containing `init`, `train`, `handshake`, `establish` or `config` map to `initializing`. Everything else maps to `disconnected`. `None` stays `None`.

### 5.4 Known constraints

- Metrics appear only in Showtime. Down or training lines omit most fields (`README` Known Limitations).
- Only one admin session. Parallel browser logins can break the integration until the next poll (`README`, `SECURITY.md`).
- Read-only by design. No write endpoint is implemented.
- Plain HTTP only (no TLS). HTTPS is accepted in the address string but the modem is documented as HTTP only.
- Address change is tolerated by identity design (D-1) but the modem must still be reachable at the stored address until reconfigured or discovered by DHCP.
- The config flow default host is a private-range address (see code `STEP_USER_DATA_SCHEMA`); it is only a suggestion.

### 5.5 Firmware specifics

| Topic | Known facts | Status |
|---|---|---|
| Session model | One admin session; SID needs status-page priming; device info needs a second status page. | Verified on device (RE-06, RE-07). |
| Login quirks | No `_sessionTOKEN` field; `_TESTCOOKIESUPPORT=1` cookie. | Verified on device (RE-02); cookie necessity Mittel (RE-11). |
| Partial answers | A line that reports Up may omit values; warning names them. | Code and tests (`test_fixtures.py`, `test_parser.py`). Real example **(unbelegt)**. |
| Firmware version coverage | Only "H186" model title and versions read at runtime. | Lücke: no matrix of tested firmware versions. |
| Hardware wiring | The root `docs/HomeAssistant.md` and `README` describe a two-port cabling scheme (WAN and LAN) with management DHCP off. | Setup advice, not verified by the repository (see the note in `docs/HomeAssistant.md`). |

## 6. Home Assistant Compliance

Assessment scale: **Erfüllt** (met and evidenced in code or tests), **Teilweise** (partly met), **Offen** (not met), **Befreit** (declared exempt in `quality_scale.yaml`). Rule names follow `quality_scale.yaml`.

| Area | Rule / requirement | Declared | Assessment | Evidence |
|---|---|---|---|---|
| Config flow | config-flow, test-before-configure, unique-config-entry | done | Erfüllt | `config_flow.py`: validates login and DSL data and device info before creating; unique ID = serial. |
| Config flow | config-flow-test-coverage | done | Erfüllt (not run) | `tests/test_config_flow.py` (9 test functions). |
| Reconfigure | reconfiguration-flow | done | Erfüllt | `async_step_reconfigure`; keeps identity; refuses other modem (`wrong_device`). |
| Reauth | reauthentication-flow | done | Erfüllt | `async_step_reauth_confirm`; two-refusal rule. |
| Options | Options flow with reload | done | Erfüllt | `OptionsFlowWithReload`; range 15-600 s. |
| Discovery | discovery, discovery-update-info | done | Erfüllt | DHCP by MAC prefix; known modem gets new address; page title check before offer. |
| Repairs | repair-issues | exempt | Befreit (argued) | Credential re-entry handled by reauth. README roadmap lists a repair notice as an idea. |
| Unique IDs | entity-unique-id, has-entity-name | done | Erfüllt | `<serial>_<key>`, `_attr_has_entity_name = True`. |
| Device registry | devices | done | Erfüllt, see F-01 | `entity.py` sets the optional fields as dict items; issue #39. |
| Coordinator | appropriate-polling, common-modules | done | Erfüllt | `DataUpdateCoordinator`, 60 s default, 15-600 s range. |
| Runtime data | runtime-data | done | Erfüllt | `ConfigEntry[ZteH186DataUpdateCoordinator]`, `entry.runtime_data`. |
| Exceptions | exception-translations, action-exceptions | done/exempt | Erfüllt | Translated `UpdateFailed` and `ConfigEntryAuthFailed` messages in four languages. |
| Unavailable | entity-unavailable, log-when-unavailable | done | Erfüllt | `CoordinatorEntity`; warnings are reduced to one per change. |
| Unload | config-entry-unloading | done | Erfüllt | `async_unload_entry` closes the client (logout). |
| Parallel updates | parallel-updates | done | Erfüllt | `PARALLEL_UPDATES` in every platform. |
| Diagnostics | diagnostics | done | Erfüllt | Redacted; allow-list (section 7.4). |
| Translations | entity-translations, icon-translations | done | Erfüllt | `strings.json`, `icons.json`, four language files. Parity of the language files not checked in this review. |
| Categories | entity-category, entity-device-class | done | Erfüllt | Diag categories; device classes for rates, SNR, power, duration. |
| Disabled by default | entity-disabled-by-default | exempt | Befreit (argued) | Verbose metrics are in Diag category instead. |
| Async | async-dependency | done | Erfüllt | aiohttp only, no blocking I/O in client. |
| Session injection | inject-websession | todo | Offen | Client owns its session (`_custom_session` logic). |
| Typing | strict-typing | todo | Teilweise | `mypy` strict in CI for `custom_components`; no `py.typed` marker (`quality_scale.yaml`). |
| Tests | test-coverage, test-before-setup | done | Teilweise | 156 test definitions; CI gate 90 %; not run in this review (section 9). |
| Dependency | dependency-transparency | done | Erfüllt | No third-party requirements. |
| Manifest | manifest.json keys, categories | done | Erfüllt | `quality_scale: gold`, `iot_class: local_polling`, `integration_type: device`, `codeowners`, `issue_tracker`. |
| Hassfest/HACS | CI jobs | - | (unbelegt) | `.github/workflows/validate.yml` runs HACS and hassfest; results not checked in this review. |

Overall HA compliance grade: **B** (section 12). The Gold claim is a self-assessment. The
open items F-01 (issue #39) and F-02 (issue #40) directly affect it.

## 7. Security

### 7.1 Credentials

| Topic | Current state | Source |
|---|---|---|
| Storage | Username, password, host, serial and MAC in the config entry (`.storage`). Plain text in HA storage and in backups. | `SECURITY.md` threat model; `__init__.py`. |
| Password in forms | Masked `TextSelector` (`PASSWORD`) in user, reconfigure, reauth. | `config_flow.py`; test `test_password_fields_are_masked`. |
| Password on the wire | Never sent in clear. Only `SHA-256(password + token)`. Token is single use per login (assumed, **unbelegt**). | `api.py`. |
| Password in logs | Not logged. Exception texts do not contain the password. | Code review. |
| Password in diagnostics | Redacted (`CONF_PASSWORD`). | `diagnostics.py` `TO_REDACT`. |
| Rotation | Reauth flow accepts a new password; old password not verified against a history. | `config_flow.py`. |
| Hashing | Password handled as a string in memory; Python offers no guaranteed erasure (**(unbelegt)** as a threat). | Code. |

### 7.2 Session

- `SID` kept in memory and in the cookie jar only (`_sid`, `CookieJar`). Not written to storage.
- Sent only to the configured modem (`allow_redirects=False` on the SID requests E4-E7, test `test_redirect_safety.py`; the logout POST E8 does not set it, F-14).
- Logged out when unloading, on stop, after failed setup, and optionally after each poll (`release_session`).
- Debug log line includes the first four characters of the SID followed by `***` (F-03).
- A login whose POST response carries a SID but is not authorised leaves that SID stored and not logged off (issue #41). Whether the modem keeps that session occupied is **(unbelegt)** on the device.

### 7.3 Transport

- Plain HTTP. Anyone on the LAN who can see the traffic can read data and take over the session (`SECURITY.md` "No encryption").
- Address validation refuses other schemes, paths, query strings, credentials in the address, and malformed host names (`validate_host`, `test_limits.py`, `test_host_scheme.py`).
- Responses are size-limited (D-9).

### 7.4 Logging and diagnostics

| Item | Behaviour |
|---|---|
| Debug/info messages | Contain the base URL in some connection-error texts (`Unable to reach modem at <base>`). These texts reach the Home Assistant log, where the redaction of diagnostics does not apply (F-04). |
| Warning on missing values | Names the missing modem keys, no address. |
| Diagnostics | Redacts host, serial, MAC, title, unique ID, password, username; scrubs address, URL and MAC patterns from the last exception; shows only the `DSL_RAW_KEYS` allow-list; lists other keys by name only. Tested by `test_diagnostics_whole_output_has_no_identifiers`. |
| Companion script | `docs/SECURITY.md` tells users to keep the `secrets/` files out of git and to use `store-age-secret.sh`. Those secrets are for the CLI, not for the integration. |

### 7.5 Privacy of repository content

- Test data is synthetic (`tests/fixtures/*.xml`, `conftest.py`); `scripts/anonymize_capture.py` processes real captures before sharing.
- **F-06:** Open point: the public CHANGELOG (entry 1.5.1, `CHANGELOG.md` and `CHANGELOG.de.md`) contains a public device identifier in an example title. Decision pending; the value is not repeated here.
- **F-09:** `metadata.json` describes a different application (`ZTE H186 DSL Statistics & Monitor`, capability `MAJOR_CAPABILITY_SERVER_SIDE_GEMINI_API`). It looks like an artefact of a generator and is not used by the integration.

### 7.6 Secret storage summary

| Secret | Where it may live | Where it must not live |
|---|---|---|
| Modem password | HA config entry (integration), age-encrypted file (CLI) | Git, issues, logs, diagnostics |
| SID | Process memory and cookie jar | Logs (beyond debug prefix), files, diagnostics |
| Serial, MAC | HA config entry and registries | Public repository examples, issues |
| age private identity | `~/.config/age/keys.txt` (outside repo) | Repository, issues |

### 7.7 Security findings

| ID | Finding | Severity | Status |
|---|---|---|---|
| F-03 | First four SID characters logged at debug level. | Niedrig | Open. |
| F-04 | Connection-error messages with the base URL reach the HA log. | Niedrig | Open. |
| F-05 | Login page and token GETs follow redirects (no `allow_redirects=False`), while SID-carrying requests do not. | Mittel | Open. Risk assessed as low because no SID is sent at that step, but cookies from the shared jar are sent (**Auswirkung unbelegt**). |
| F-06 | Public device identifier in an example title of the CHANGELOG (entry 1.5.1, EN and DE). | Mittel | Open; decision pending. |
| F-11 | Unauthorised session is kept without logout (issue #41). | Mittel | Open, see section 13. |
| F-13 | Plain HTTP, one session, credentials in HA storage (threat model). | Hoch (inherent) | Documented in `SECURITY.md`; not fixable in the integration. |
| F-14 | Logout POST (E8) carries the SID but follows redirects (no `allow_redirects=False`, `api.py` 341-348). Contradicts D-5 and L-4. | Mittel | Open. Redirect targets and effect **(unbelegt)**. |

## 8. Performance

| Aspect | Value / behaviour | Source |
|---|---|---|
| Poll interval | 60 s default; 15 s minimum; 600 s maximum (options flow enforces range; `scan_interval` from data is not validated, **Lücke**). | `const.py`, `config_flow.py`. |
| Requests per poll, steady state | 1 (DSL data) when the session is valid. | `api.py`, `README.md`. |
| Requests per poll with session expiry | 1 failed + 4 login + 1 retry = 6. | Section 3.7. |
| Requests per poll with `release_session` | About 6 (login 4, data 1, logout 1), as documented. Measured value **(unbelegt)**. | `README.md`, `strings.json`. |
| Setup requests | Login (4), DSL (1), device info (2 plus login if needed), validation in config flow repeats the same. | Sections 3.3-3.6. |
| Button | Triggers an immediate refresh; HA debounces refresh requests. | `button.py`. |
| Timeouts | 15 s per request, 30 s per update, 5 s logout, 5 s probe. | Section 3.0. |
| Memory | Answers capped at 512 KiB / 4 KiB / 256 KiB before parsing. | `api.py`. |
| Concurrency | One lock per client, no parallel modem calls. | `api.py`. |
| Load risk | Frequent polls with `release_session` raise login counts; the modem's lockout (RE-18, unbelegt) can be triggered by repeated wrong passwords. | `README.md` Known Limitations. |
| Measurements | **Lücke:** no timing or load measurement is in the repository. | - |

## 9. Test Analysis

### 9.1 Inventory

| Area | Files | Test definitions (grep for `def test_`, 156 matches in total) | Notes |
|---|---|---|---|
| API client | `test_api.py` (473 lines, unittest style, 19), `test_api_identity.py` (16), `test_token_endpoint.py` (1), `test_host_scheme.py` (1), `test_limits.py` (8), `test_redirect_safety.py` (2), `test_session_timeout_retry.py` (1) | 48 | Uses `fake_http.py` and synthetic XML. |
| Parser and fixtures | `test_parser.py` (8), `test_fixtures.py` (10), `test_zte_h186_all_parameters.py` (2) | 20 | Fixtures in `tests/fixtures/`. |
| Identity and migration | `test_identity.py` (512 lines) | 32 | Largest test file. |
| Config and options flows | `test_config_flow.py` | 9 | Mocked client. |
| Platforms | `test_sensor.py` (3), `test_binary_sensor.py` (5), `test_button.py` (3) | 11 | |
| Lifecycle | `test_init.py` (7), `test_release_session.py` (6), `test_secret_config.py` (5) | 18 | |
| Diagnostics | `test_diagnostics.py` | 2 | Checks no identifier leaks. |
| Tooling | `test_anonymize_capture.py` (6), `test_check_versions.py` (3), `test_release_docs.py` (7) | 16 | |
| Companion | `src/server/validateHost.test.ts` (Vitest) | (unbelegt, count) | Not part of the HA integration. |

### 9.2 Coverage and CI

- CI runs `pytest tests --cov=custom_components/zte_h186 --cov-fail-under=90` (`validate.yml`). The threshold is a gate. The achieved value is **(unbelegt)** in this review.
- `mypy custom_components` in strict mode (`pyproject.toml`).
- Ruff lint and format for `custom_components tests scripts`.
- Coverage of the HA test suite: `quality_scale.yaml` claims full test coverage of setup, platforms and flows; no measured figure is in the repository.

### 9.3 What this review could not do

- Run the test suite: `homeassistant` is not installed in the review environment, and `requirements_test.txt` notes that Home Assistant does not run natively on Windows (`fcntl`). **Lücke**, not a finding about the code.
- Verify the coverage percentage.

### 9.4 Known state of the test suite

Issue #40 reports 56 failing tests (176 passing) on branch `qa/categories-172`, with plain assertion failures in identity, init, release-session and sensor tests. The issue states that the failures are identical with and without the `DeviceInfo` change. Whether `main` is affected is **(unbelegt)**; the issue asks for a run on `main`. PR #43 and PR #44 report 232 passed and 0 failed on `origin/main`; these are the PR authors' statements and were not reproduced in this review.

### 9.5 Mocking

- `conftest.py` patches `ZteH186ApiClient` with `autospec=True` at the integration level and the config flow level (`mock_client`).
- `fake_http.py` builds a fake `aiohttp` session with `MagicMock`; it answers by URL substring and returns fixed bodies. It does not model cookies, redirects, timeouts or chunking beyond `iter_chunked`.
- Effect: the session logic is tested against a scripted sequence, not against modem behaviour. Real firmware differences are therefore only covered by fixtures that were anonymised by hand.

### 9.6 Gaps

- Issue #41 asks for a test that expects a logout request after an unauthorised login. Whether an assertion on the logout request exists in the test bodies is **(unbelegt)**; the test name list does not show one.
- Issue #39 asks for a unit test of the optional device fields; none is listed by name.
- No end-to-end test with a real or recorded modem.
- No test of `scan_interval` values written directly to `data`.

### 9.7 Estimated test maturity

Estimated level **3 of 5** (structured unit and integration tests with mocks, CI gate, fixtures; no recorded device tests, failing suite reported, no measured coverage in review). Estimate, not a measurement.

## 10. Lessons Learned

Sources: commit subjects on `origin/main`, CHANGELOG, issues.

| # | Lesson | Evidence |
|---|---|---|
| L-1 | Adding a field "to be safe" broke the login completely. Match the vendor's own web form exactly. | Fix in 1.3.0 (`_sessionTOKEN`), CHANGELOG 1.3.0. |
| L-2 | An unlogged admin session blocks the next login. Logout belongs to the lifecycle, not only to unload. | 1.5.0 "The integration logs off from the modem"; `docs/IDENTITY.md`. |
| L-3 | Keep the identity out of the address. Address and title were the wrong keys. | `docs/IDENTITY.md`, 1.5.0. |
| L-4 | Redirects can leak cookies. Disable them on SID requests. | 1.7.1 security fix, `test_redirect_safety.py`; the logout POST (E8) is not covered yet (F-14). |
| L-5 | An error page is not a challenge. Validate the answer before hashing it. | 1.7.1 "A failing login-token endpoint", `test_token_endpoint.py`. |
| L-6 | Missing values must be `None`, never `0`. | 1.3.0 "Missing line metrics report unknown instead of 0". |
| L-7 | Diagnostics must be allow-listed, not deny-listed. | 1.6.0 fix, `DSL_RAW_KEYS`. |
| L-8 | Downgrades leave half-migrated registries. Migrations must be idempotent and run at every setup. | 1.5.x `_async_migrate_registries` and tests `test_identity.py`. |
| L-9 | HA deprecations appear in the log of users, not in CI. | Issue #39 (DeviceInfo), 1.4.1 (`async_get_device`). |
| L-10 | A test gate is only meaningful when the suite is green on the release branch. | Issue #40. |
| L-11 | Documentation drifts. Several pages describe features that no longer exist. | F-07, F-08, F-09. |
| L-12 | Synthetic fixtures need an anonymiser that is checked by eye. | `scripts/anonymize_capture.py`, `docs/PROTOCOL.md`. |

## 11. Maintainer Knowledge

### 11.1 Pitfalls

1. **Do not change the login payload.** Only `Username`, `Password`, `action` are sent (RE-02).
2. **Keep the priming requests.** Removing the DSL status page or the device-info status page breaks the next request (RE-06, RE-07).
3. **Do not treat `SessionTimeout` as a data value.** It is checked on every answer.
4. **Respect the single session.** Any new code path that logs in must log out (issue #41, `release_session`).
5. **Never compare a serial number with an address.** Use `identity.py` helpers.
6. **The config flow default host is only a suggestion.** Tests use a private-range address; keep real addresses out of tests and fixtures.
7. **`binary_sensor.py` depends on a private function of `sensor.py`.** Changing `_normalize_dsl_status` affects both platforms (F-10).
8. **Options flow and config entry data both hold `scan_interval`.** The coordinator reads options first, then data.
9. **`CONFIG_ENTRY_MINOR_VERSION` = 2** is checked in `__init__`; a new migration must bump it and keep `async_migrate_entry` returning `entry.version <= 1`.
10. **Diagnostics `TO_REDACT` and `DSL_RAW_KEYS` are security-relevant.** Test `test_diagnostics_whole_output_has_no_identifiers` guards them.

### 11.2 Debugging paths

| Symptom | First checks | Code path |
|---|---|---|
| Setup: "Invalid username or password" | Password, lockout (RE-18), other browser session. | `_async_login_internal` step 4 → `ZteH186AuthError`. |
| Setup: "Failed to connect" | Address, route, port 80. | `ZteH186ConnectionError` in any step. |
| Entities unavailable | Coordinator log (`protocol_error`, `auth_retry`, `update_timeout`). | `coordinator._async_update_data`. |
| Repeated reauth | Two refusals in a row; check modem session state. | `AUTH_FAILURES_BEFORE_REAUTH`. |
| "Another modem" message | Serial mismatch at saved address. | `__init__._async_ensure_identity`. |
| Duplicate entities after a downgrade | Clash handling. | `_async_migrate_registries`. |
| Missing values warning | Modem omitted keys while Up; names given in the message. | `async_get_dsl_stats`, `parse_dsl_values`. |
| Device info missing | Device info request, `SessionTimeout`. | `async_get_device_info`, test `test_api_identity.py`. |
| Diagnostics show nothing | Coordinator data is `None` (no successful poll yet). | `diagnostics.py`. |

Debug logging: `custom_components.zte_h186` at debug level shows login steps, session-expiry messages and logout failures. Reproduce with `scripts/anonymize_capture.py` before sharing any capture.

### 11.3 Technical debt

| ID | Item | Impact |
|---|---|---|
| TD-1 | `api.py` is 603 lines with protocol, parsing, validation and I/O. | Harder review and reuse. |
| TD-2 | Cross-module private import (`binary_sensor` → `sensor._normalize_dsl_status`). | Coupling. |
| TD-3 | `docs/HomeAssistant.md` (root) describes a removed command-line package and a function that is not in the repository. | Misleading maintenance. |
| TD-4 | Test files in mixed styles (unittest classes in `test_api.py`, pytest elsewhere). | Lint exceptions in `pyproject.toml`. |
| TD-5 | The integration creates its own HTTP session (`inject-websession` todo). | Platinum blocker. |
| TD-6 | `metadata.json` is an unrelated artefact. | Confusion. |
| TD-7 | Companion dashboard (`server.ts`, Node) is in the same repository and build. | Scope mixing. |
| TD-8 | Only 2 languages are complete in docs root; fr and es translations are older (`docs/fr/*`, `docs/es/*` are shorter than the en versions). | Doc parity. |

## 12. Quality Rating by Category

Scale: A (very good) to E (insufficient). Based on the evidence in section 17.

| Category | Grade | Justification |
|---|---|---|
| Architecture and modularity | **B** | Clear layers and flows; `api.py` too large; one private cross-import. |
| Protocol implementation | **B** | Handshake matches observed firmware behaviour; token regex is loose; unauthenticated GETs follow redirects. |
| Error handling and resilience | **B+** | Typed errors, translated exceptions, one re-login, clear reauth rules; no back-off. |
| Identity and migration | **A-** | Serial number identity, idempotent migrations, many tests; complex rules. |
| Security | **C+** | Good credential masking, diagnostics allow-list and redirect fix; plain HTTP and one session are inherent; debug SID prefix; issue #41 open. |
| Privacy and logging | **B-** | Diagnostics redacted; base URL in HA log messages; example serial to check. |
| Performance | **A-** | One request per poll in steady state; size limits; lock. No measurements. |
| Home Assistant compliance | **B** | Broad coverage; Gold self-declared; #39 open; inject-websession and strict typing not done. |
| Tests | **C+** | Many tests and a CI gate; #40 reports failures; not run here; heavy mocking. |
| Documentation | **C** | Good README, IDENTITY and SECURITY; root `docs/HomeAssistant.md` stale; translations uneven; metadata artefact. |
| CI, release and supply chain | **B** | Pinned workflows, least privilege, CodeQL, Dependabot, version check; HACS and hassfest results not reviewed. |
| Maintainability | **B** | Typed, linted (Ruff, mypy strict); clear constants; `api.py` size and naming mixes. |
| **Overall** | **B-** | Solid, documented engineering with a clear identity model; open bugs (#41, #39, #40) and stale documentation keep it below a B. |

## 13. Gap Analysis

| # | Area | Target (Gold / own rule) | Current state | Gap | Priority | Source |
|---|---|---|---|---|---|---|
| G-1 | Bug | Unauthorised session is logged out | Kept, next login discards SID without logout | Session blocking risk | P1 | Issue #41, PR #44, `api.py` 479-529 |
| G-2 | HA deprecation | Dataclass device info | Dict items for `serial_number`, `hw_version`, `sw_version` on `main` | Deprecation warning in users' logs | P1 | Issue #39, PR #43, `entity.py` 46-51 |
| G-3 | Tests | Green suite on release branch | 56 failures reported on `qa/categories-172`; PR #43 and PR #44 report 232 passed, 0 failed on `origin/main` (authors' statement, not reproduced) | Release gate not trustworthy | P1 | Issue #40 |
| G-4 | Docs | Docs match code | Root `docs/HomeAssistant.md` describes removed package, secrets.yaml, `local_source_address()`, "no logout endpoint" | Wrong operating instructions | P1 | Section 16, F-07 |
| G-5 | Privacy | No serials in public text | Public device identifier in a CHANGELOG example (open point) | Possible data exposure | P2 | F-06 |
| G-6 | Logging | No SID fragment in logs | Four characters at debug level | Minor secret exposure | P2 | F-03 |
| G-7 | Logging | No address in HA log | Base URL in some error messages | Minor privacy | P2 | F-04 |
| G-8 | Parser | Anchored token parse | `\d+` first match | Fragile against firmware change | P2 | `api.py` 444-447 |
| G-9 | Statistics | Counter semantics known | CRC/FEC `TOTAL_INCREASING` without verified reset behaviour | Wrong long-term statistics on resync | P2 | F-08 |
| G-10 | Architecture | No private cross-imports | `binary_sensor` imports `sensor._normalize_dsl_status` | Coupling | P3 | F-10 |
| G-11 | Platinum | Injected web session | Client owns session | Platinum blocked | P3 | `quality_scale.yaml` |
| G-12 | Typing | `py.typed`, strict list | Not present | Platinum blocked | P3 | `quality_scale.yaml` |
| G-13 | Repair | Repair notice for unreachable modem | Not implemented (roadmap idea) | User-visible hint missing | P3 | README Roadmap |
| G-14 | Languages | Four languages (repo rule 03) | Spec in en and de only (task scope); fr and es docs shorter | Doc parity | P3 | `instructions/03_four_languages_i18n_rules.md` |
| G-15 | Firmware | Matrix of tested firmware versions | None | Unknown compatibility | P2 | Section 5.5 |
| G-16 | Measurement | Coverage and load figures | None in repo | Unknown quality facts | P3 | Section 8, 9 |
| G-17 | Artefacts | No unrelated metadata | `metadata.json` describes another app | Confusion | P3 | F-09 |
| G-18 | Dependencies | Version pins for runtime | `requirements.txt` lower bound only; tests unpinned except ruff | Reproducibility | P3 | `requirements_test.txt` |

## 14. Auditor Report

### 14.1 Summary

The integration is well engineered for a device with an undocumented web protocol. Its strongest points are the identity model, migration logic, error mapping, size limits and redaction of diagnostics. Its weakest points are the open bugs in session handling (#41), a Home Assistant deprecation (#39), an unreliable test gate (#40), and documentation that describes a previous product. The Gold claim is credible for the rules that are testable in code, but it has not been verified with hassfest or the HA test suite in this review.

### 14.2 Prioritised recommendations

| Priority | Action | Closes | Effort |
|---|---|---|---|
| P1 | Log off after a rejected login before raising the authorisation error; add the test that expects a logout request. | G-1, issue #41, PR #44 | Small |
| P1 | Merge the DeviceInfo fix (dataclass fields, PR #43) and add the test for optional fields. | G-2, issue #39 | Small |
| P1 | Run the test suite on `main` on Linux or WSL; bisect the 56 failures; fix or document each. | G-3, issue #40 | Medium |
| P1 | Rewrite or remove the root `docs/HomeAssistant.md` and link to this specification and `README.md`. | G-4, F-07 | Small |
| P2 | Remove the SID prefix from the debug log line. | G-6, F-03 | Trivial |
| P2 | Decide on the public device identifier in the CHANGELOG (EN and DE) and replace it with a placeholder if needed. | G-5, F-06 | Trivial |
| P2 | Anchor the login token regex (`^\s*\d+\s*$`) and add a test for a token with extra text. | G-8 | Small |
| P2 | Remove the host from warnings that reach the HA log, or keep only the modem name. | G-7, F-04 | Small |
| P2 | Decide CRC/FEC state class: keep `TOTAL_INCREASING` with a note, or use `TOTAL` after a verified reset test. | G-9, F-08 | Small |
| P2 | Record a firmware matrix (model title, versions, observed states) in `docs/`. | G-15 | Medium |
| P3 | Move `_normalize_dsl_status` to a shared module. | G-10, F-10 | Small |
| P3 | Inject the Home Assistant web session, add `py.typed`. | G-11, G-12 | Medium |
| P3 | Remove or move `metadata.json`. | G-17, F-09 | Trivial |
| P3 | Add fr and es documents or mark them as older versions. | G-14 | Medium |

### 14.3 Roadmap

| Phase | Scope | Exit criterion |
|---|---|---|
| 1. Stabilise (next release) | P1 items: #41, #39, green suite, documentation correction. | `pytest` green with coverage gate on `main`; no open P1 issue. |
| 2. Harden | P2 items: logging hygiene, parser anchoring, counter semantics, firmware matrix, measured coverage. | Security findings F-03, F-04, F-06 closed; firmware matrix published. |
| 3. Platinum readiness | P3 items: injected session, `py.typed`, shared helpers, repair notice (roadmap idea), language parity. | Quality scale file has no `todo` entries. |

## 15. Open Issues as Findings

| ID | Issue | Status | Finding in this specification |
|---|---|---|---|
| F-01 | #39 DeviceInfo: optional fields set as dict items | **Open** (bug). On `origin/main`, `entity.py` still sets `device_info["serial_number"]`, `["hw_version"]`, `["sw_version"]`. Fix: PR #43 (branch `fix/deviceinfo-keyword-args`, open). | Devices section 5.1; compliance table. |
| F-02 | #40 Test suite on `qa/categories-172`: 56 failures | **Open** (bug). Not reproduced in this review (no Home Assistant test environment). Whether `main` is affected is **(unbelegt)**; PR #43 and PR #44 report 232 passed, 0 failed on `origin/main` (authors' statement, not reproduced). | Section 9.4. |
| F-05 | (not an issue) Unauthenticated GETs follow redirects | Open, observation from code (section 3.0). | Section 7.7. |
| F-11 | #41 Unauthorised session is never logged off after a failed login | **Open** (bug, P1; fix in PR #44, open). Code confirmed on `main`: SID stored before the authorisation check (`api.py` 479-480); unauthorised session raises without logout (525-529); next login clears SID without logout (415). | Sections 3.3, 7.2, 13 G-1. |

Other findings with IDs F-03, F-04, F-06 to F-10, F-12 to F-14 are listed in sections 7.7, 7.5, 5.2, 4, 11.3 and 3.10.

Finding index (short):

| ID | Title | Section |
|---|---|---|
| F-03 | SID prefix in debug log | 7.7 |
| F-04 | Base URL in warning and error messages reaching HA log | 7.7 |
| F-06 | Serial-like title in CHANGELOG | 7.5 |
| F-07 | Root `docs/HomeAssistant.md` describes a non-existing product and contradicts the code (see table below) | 16 |
| F-08 | CRC/FEC `state_class` TOTAL_INCREASING vs. the docs' statement that reset semantics are unknown | 5.2 |
| F-09 | `metadata.json` belongs to another application | 7.5 |
| F-10 | Private cross-module import | 2.2 |
| F-12 | Later duplicate XML keys overwrite earlier ones without warning | 3.9 |
| F-13 | Plain HTTP, single admin session, plain-text credentials in HA storage | 7.7 |
| F-14 | Logout POST without redirect guard | 3.10, 7.7 |

## 16. Documentation Contradictions

| Statement in repository | Where | Contradicting evidence | Verdict |
|---|---|---|---|
| Paraphrase: no verified logout endpoint is implemented; parallel browser logins must be checked separately. | `docs/HomeAssistant.md` line ~355 | `api.py` `_async_logout_internal` sends the logout request; `IDENTITY.md` documents it. | Outdated. |
| Credentials are kept in `/config/secrets.yaml` (installation section, legacy YAML path) | `docs/HomeAssistant.md` | `config_flow.py` stores them in the config entry; no `secrets.yaml` reader exists in the integration. | Outdated for the integration. |
| `zte-h186-package.yaml` and `zte-h186-stats.py` as package files | `docs/HomeAssistant.md`, `docs/en|de|fr|es/HomeAssistant.md` | Not in `git ls-files`; the repository has `zte_h186_stats.py`. | Not present. |
| `local_source_address()` with a fixed network check | `docs/HomeAssistant.md` section "Netzfreigabe" | Function not present in the repository. | Not present. |
| "CRC/FEC receive no state_class without verified reset semantics" | `docs/HomeAssistant.md` | `sensor.py` sets `TOTAL_INCREASING` for CRC and FEC | Contradiction (F-08). |
| "The 26 fields correspond to the Bash template" and 26 sensors | `docs/HomeAssistant.md` | Integration has 27 sensors (`README.md`, `sensor.py`) | Outdated for the integration. |
| "Authentic 5-step handshake" | `README.md` Security section | Code implements 4 numbered steps plus priming in `_async_login_internal`; `docs/PROTOCOL.md` lists 5 items. | Wording; not wrong, but inconsistent. |
| Hardware model "H186A" | `README.md` Supported Devices | Manifest and code use `H186`. | Naming inconsistency. |

## 17. Sources

| Ref | Source | Used for |
|---|---|---|
| S-1 | `custom_components/zte_h186/*.py` (origin/main f97a6d0) | Sections 2, 3, 5, 7, 8 |
| S-2 | `custom_components/zte_h186/strings.json`, `quality_scale.yaml`, `manifest.json` | Sections 5, 6 |
| S-3 | `tests/*.py`, `tests/fixtures/*.xml` | Sections 3, 9 |
| S-4 | `git log` (90 commits on `origin/main`; tags `v1.0.0` to `v1.7.2`) | Sections 10, 14 |
| S-5 | `CHANGELOG.md` | Sections 4, 10 |
| S-6 | `README.md`, `SECURITY.md`, `docs/SECURITY.md`, `docs/PROTOCOL.md`, `docs/IDENTITY.md`, `docs/README.md`, `docs/en/*` | Sections 1, 3, 4, 5, 7 |
| S-7 | `docs/HomeAssistant.md` (root) | Section 16 |
| S-8 | GitHub issues #39, #40, #41 (read-only, `gh issue list`/`view`) | Sections 13, 15 |
| S-9 | `.github/workflows/validate.yml`, `pyproject.toml`, `requirements*.txt`, `hacs.json`, `metadata.json` | Sections 2.6, 6, 9 |
| S-10 | `instructions/*.md` | Section 13 G-14 |

## 18. Unbelegt and Lücken (not evidenced)

- Firmware versions supported and tested: **Lücke**.
- Test suite result on `main`, coverage percentage, and runtime: **(unbelegt)** in this review; Home Assistant not installed.
- Hassfest and HACS workflow results: **(unbelegt)**.
- Effect of the logout request on the real modem (RE-10): **(unbelegt)** beyond the documented intent.
- Timing of the single-session blocking (RE-09): **(unbelegt)**.
- Units of INP, interleave delay, error counter direction (RE-14): **(unbelegt)**.
- Account lockout mechanism and threshold (RE-18): **(unbelegt)**.
- Public device identifier in the CHANGELOG (F-06): open point, decision pending.
- Effect of plain-redirect GETs on cookie forwarding (F-05): **(unbelegt)**.
- Behaviour of `scan_interval` values written directly to `data`: **Lücke**.
- Performance and load figures: **Lücke**.
- Home Assistant `ConfigEntryNotReady` retry on first refresh: taken from HA's standard behaviour, not verified in the repository.
- Other ZTE models: **(unbelegt)**; README states "likely".
