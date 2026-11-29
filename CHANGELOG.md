# Changelog

## v0.4.0 — 2026-11-29

First release of this fork of vmakeev/hass_tplink_easy_smart (v0.3.2.2).

**Fixed**
- Read-only requests retry once (after 200 ms) when the switch drops the HTTP connection, including while reading the response; device-changing requests are never retried.
- Login retries once when the switch drops the connection, and a dropped connection is no longer reported as wrong credentials.
- A failed port or PoE poll keeps the last known states and marks the refresh as failed, instead of emptying the port states.

**Changed**
- Removed the deprecated `CONN_CLASS_LOCAL_POLL` / `CONNECTION_CLASS` from the config flow (Home Assistant warns it will be removed in 2027.5).

**Added**
- `sensor.<name>_ports_up`: the number of ports that currently have a link.

Tests: connection-recovery and coordinator-disconnect suites run in GitHub Actions.
