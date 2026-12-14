# API and Protocol Reference

[English](API.md) · [Deutsch](API.de.md)

## Scope

This document describes the integration-facing Home Assistant interfaces and the read-only modem protocol. It complements `ARCHITECTURE.md`.

## Home Assistant interfaces

| Interface | Purpose |
|---|---|
| Config flow | Add a modem, validate the serial identity and create the config entry |
| DHCP discovery | Match the H186 MAC prefix `DCF8B9*` or offer a new modem |
| Reconfigure flow | Replace address/credentials without losing entity history |
| Re-authentication flow | Recover from repeated authentication failures |
| Options flow | Set polling interval and optional session release |
| Diagnostics | Export redacted device and protocol diagnostics |
| Refresh button | Trigger an immediate coordinator update |

## Modem HTTP protocol

| Step | Method | Path | Authentication |
|---|---|---|---|
| Login page | `GET` | `/` | None |
| Login challenge | `GET` | `/function_module/login_module/login_page/logintoken_lua.lua` | Referer |
| Login submit | `POST` | `/` | Form fields; response sets `SID` |
| Session priming | `GET` | `/getpage.lua?pid=1002&nextpage=Internet_AdminInternetStatus_DSL_t.lp` | `SID` |
| DSL data | `GET` | `/common_page/internet_dsl_interface_lua.lua?_=<epoch-ms>` | `SID` |
| Logout | `POST` | `/` | `SID`; optional best-effort form logout |

### Login payload

The login uses:

```text
Username=<username>
Password=<sha256(password + numeric challenge)>
action=login
```

Do not add `_sessionTOKEN` to the login form. It is not part of the successful login protocol and can cause the firmware to issue an unauthorized SID.

The page's `_sessionTmpToken` JavaScript variable is validated as a protocol marker. It is not submitted as `_sessionTOKEN`.

### Session and redirect rules

- Requests carrying `SID` use redirect-disabled HTTP calls for protocol endpoints.
- The client and companion server share a serialized modem operation lock where applicable.
- Re-login occurs after session timeout detection.
- Rejected login sessions are released before an authentication error is raised.
- Logout is optional after polling and on integration shutdown.

## Companion dashboard API

The companion server binds to `127.0.0.1` by default. It exposes same-origin JSON routes:

| Method | Route | Purpose |
|---|---|---|
| `GET` | `/api/config` | Non-secret default host and username |
| `POST` | `/api/modem/stats` | Simulated or real modem telemetry |
| `POST` | `/api/modem/test-protocol` | Protocol inspection result |
| `GET` | `/api/hacs/files` | Repository file index |
| `GET` | `/api/download/release-zip` | Current GitHub release ZIP |
| `GET` | `/api/brand/*` | Brand asset proxy |

These routes are local tooling APIs, not Home Assistant public APIs.

## Data model

DSL values are exposed through typed `ZteH186Data` fields and normalized where necessary:

- Sync and attainable rates: Mbit/s
- SNR and attenuation: dB
- Power: dBm
- Interleave delay: ms
- INP: symbols
- Showtime: seconds
- CRC/FEC: counters
- Missing values: `None`/`unknown`

## Limits and errors

- Login and status page: 512 KiB
- Login challenge: 4 KiB
- DSL XML: 256 KiB
- Modem request timeout: 15 seconds
- Integration update timeout: 30 seconds
- Invalid hosts, unsupported schemes, paths and credentials are rejected before network access.
