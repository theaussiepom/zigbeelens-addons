# ZigbeeLens Home Assistant add-on

Read-only observability and diagnostics for Zigbee2MQTT networks.

Uses the published container image: `ghcr.io/theaussiepom/zigbeelens`

## Install

1. **Settings → Add-ons → Add-on store → ⋮ → Repositories**
2. Add: `https://github.com/theaussiepom/zigbeelens-addons`
3. Install **ZigbeeLens**, configure MQTT and networks, start the add-on
4. Open **ZigbeeLens** from the sidebar (Ingress on port 8377)

## Image tags

| Tag | When |
|-----|------|
| `edge` / `main` | Latest `main` branch build |
| `0.1.0` | Release tag (matches add-on version) |
| `latest` | Latest release |

For pre-release Docker testing, pull `ghcr.io/theaussiepom/zigbeelens:edge` directly. Add-on version `0.1.0` pulls `:0.1.0` when that GHCR tag exists.

## Safety

Read-only. No permit join, remove, reset, bind, unbind, OTA, or channel changes.

Documentation: https://github.com/theaussiepom/zigbeelens/blob/main/docs/addon-dev.md
