# Changelog

## 0.1.6

- Visitors can no longer pass their own `X-Forwarded-For`, `Forwarded` or
  `X-Real-IP` to Home Assistant or a service when `forward_client_ip` is
  off. With `trusted_proxies` covering the add-on network, Home Assistant
  believed them, so a visitor could dodge an IP ban or pose as a trusted
  network. The add-on now always proxies HTTP and drops these headers;
  Home Assistant still sees the add-on as the client.
  Extra services must therefore speak HTTP (all common ones do: Node-RED,
  Zigbee2MQTT, ESPHome, Grafana, ...).
- Adding or removing a service no longer takes your address offline until
  Let's Encrypt issues the new certificate: the previous one is served
  meanwhile.
- If the remembered relay never answers (10 attempts in a row since the
  add-on started), the add-on measures the regions again instead of
  retrying it forever.

## 0.1.5

- No changes to the add-on: this release updates the Porthole server.

## 0.1.4

- Registers with the dashboard's address on the usual HTTPS port
  (`https://app.<domain>`) instead of port 8443, which some networks block.
  Nothing to change on your side; the old address keeps working too.
- Diagnostics count Home Assistant answering on port 80 as reachable (it
  showed as a problem on installs that serve on port 80).
- Reports its certificate again after every reconnect, so a lost report no
  longer causes a false "someone obtained a certificate" warning.
- With `forward_client_ip`, services only see the visitor's real address;
  `X-Real-IP`, `Forwarded` and `X-Forwarded-For` sent by a visitor are dropped.
- Lower memory use per visitor, and no endless reconnecting when two relays
  redirect to each other.

## 0.1.3

- Works with Home Assistant installs that serve on port 80: when port 8123
  refuses, the add-on tries port 80 and keeps whichever answers.

## 0.1.2

- Drops the 32-bit ARM (armv7) build: Home Assistant no longer supports it.

## 0.1.1

- First release for porthole.pro (friends mode).

- The add-on now has a key of its own, registered directly with Porthole
  on first start (outbound HTTPS to `app.porthole.pro`), and signs its
  certificate reports with it. Certificate alerts and voice assistants trust
  only signed reports, so a misbehaving relay can no longer hide a
  certificate for your address or intercept voice commands. After
  reinstalling the add-on, allow its new key in the dashboard ("Add-on
  reinstalled?"). Voice assistants need this version.

- Security: extra services are published only with lockdown mode or a
  network allow-list, or when marked `public: true` (warned about in the log
  and with a notification). Unprotected services are no longer announced, so
  their addresses no longer appear in public certificate logs. New services
  are added at most once per 24 hours (each change needs a new certificate).
- Extra services: new option `services` publishes other web apps of your
  Home Assistant (Node-RED, Zigbee2MQTT, ESPHome, Frigate, Grafana, ...) at
  `<name>--<id>.<region>.porthole.pro` through the same tunnel and
  certificate. How many depends on your plan (free: none, Home: 2,
  Family: 10). Internal addresses never leave your home: only the names are
  sent to Porthole.
- Relays in several regions (`eu`, `us`): new option `region` (default
  `auto` picks the closest relay on first start and remembers it). The
  address now includes the region (`<id>.<region>.porthole.pro`),
  and the add-on follows the relay when a home is moved to another region.
  The notification, `/data/status.json` and `porthole-agent status` show the
  region.
- New option `forward_client_ip`: Home Assistant sees real visitor IP
  addresses (`X-Forwarded-For`), with WebSocket and streaming support.
- New options `target_tls` / `target_tls_verify` for Home Assistant
  installations that serve HTTPS locally.
- Home Assistant notification with your address, or what to fix when the
  relay refuses the add-on.
- `/data/status.json` and `porthole-agent status` for support.

## 0.1.0

- First release.
