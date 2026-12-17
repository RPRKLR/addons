# Porthole

Porthole gives your Home Assistant a stable `https://` address that works
from anywhere — no port forwarding, works behind CGNAT, and the encryption
ends inside your home: the Porthole relay only ever sees encrypted bytes.

## Setup

1. Create an account at https://porthole.pro and copy your token.
2. Paste it into the **Configuration** tab of this add-on and save.
3. Start the add-on. A notification titled **Porthole is connected** shows
   your address (the **Log** tab has it too, e.g.
   `tunnel up: https://k3j9x2m4q8w1.eu.porthole.pro`). If the relay refuses
   the add-on, the notification says why and how to fix it.
4. The first start requests a Let's Encrypt certificate; this takes up to a
   minute. After that, open the address in a browser or enter it as the
   external URL in the Home Assistant companion app.

## How it works

The add-on keeps one outbound QUIC (UDP 443) connection to the relay. When
you open your address, the relay looks only at the requested hostname and
forwards the still-encrypted connection through that tunnel. The add-on
holds the certificate and private key, decrypts the request locally and
hands it to Home Assistant.

### The add-on's key

On its first start the add-on creates a key of its own (`/data/agent_key.pk8`,
never leaves your Home Assistant) and registers it with Porthole directly
over HTTPS, not through the relay. It signs what it tells Porthole about its
certificates with that key, so that even a misbehaving relay (which sees
your token) cannot hide a certificate it obtained for your address from the
certificate alerts, or intercept voice commands. The dashboard shows
**Add-on key registered on …** for each home.

The first key wins. **After reinstalling the add-on** (or restoring a backup
without the add-on's data, or resetting it) it has a new key, which Porthole
refuses: the add-on shows a notification **Porthole needs your approval**
and waits. If you reinstalled it yourself, open the dashboard, find the home
and click **Add-on reinstalled?** → **Allow a new key**; for the next hour
the next key registered with the home's token is accepted, and the add-on
connects within a minute. Rotating the token works too (the first add-on to
register with the new token wins). If you did *not* reinstall anything,
don't allow it: rotate the token and contact support.

## Options

### Relay region (`region`)

Porthole runs relays in several regions (currently `eu` and `us`). With
`auto` (the default) the add-on measures, on its first start, how quickly it
can reach each region's relay, picks the closest and remembers the choice in
`/data/region.json`; the log shows the measurements. Your address contains
the region, e.g. `k3j9x2m4q8w1.us.porthole.pro`.

Once your home is assigned to a region, the relays send the add-on there
automatically (it then updates `/data/region.json`). To move a home to
another region, use the dashboard; your address changes. Setting `region` to
`eu` or `us` skips the measurement. `relay` (host:port) pins one specific
relay and is only meant for testing.

### Control plane URL (`app_url`)

Advanced; leave it empty. Where the add-on registers its key (see "The
add-on's key"), when it is not the built-in address. A port is allowed: a
small "friends mode" server serves it at `https://app.<its domain>`.

### Pass visitor IP addresses to Home Assistant (`forward_client_ip`)

Off by default: Home Assistant then sees every visitor as coming from the
add-on, so its login log and IP ban (`ip_ban_enabled`) act on the add-on's
address instead of the visitor's. Either way the add-on drops any
`X-Forwarded-For`, `X-Forwarded-Proto`, `X-Forwarded-Host`, `Forwarded` and
`X-Real-IP` a visitor sends, so a visitor cannot pose as another address
even when Home Assistant trusts the add-on as a proxy.

When on, the add-on adds the standard
`X-Forwarded-For` (visitor address), `X-Forwarded-Proto: https` and
`X-Forwarded-Host` headers. Home Assistant answers **400 Bad Request** to
forwarded headers from a proxy it does not trust, so **first** add this to
`configuration.yaml` and restart Home Assistant:

```yaml
http:
  use_x_forwarded_for: true
  trusted_proxies:
    - 172.30.33.0/24
```

`172.30.33.0/24` is the range the Supervisor assigns to add-ons; it is the
value Home Assistant's own NGINX add-on documents
([nginx_proxy DOCS](https://github.com/home-assistant/addons/blob/master/nginx_proxy/DOCS.md)).
`172.30.32.0/23` (the whole Supervisor network, which also contains Home
Assistant and the Supervisor) works as well. Keep any entries you already
have, e.g. for a reverse proxy on your LAN. Add-on addresses change between
restarts, so use the range, not a single address.

Then enable the option and restart the add-on. WebSockets (the frontend's
live updates) and camera streams work as before.

### Home Assistant uses HTTPS locally (`target_tls`)

Turn this on if your `configuration.yaml` has `http: ssl_certificate:`, so
that Home Assistant itself only speaks `https://`. Works with or without
`forward_client_ip`.

### Verify Home Assistant's local certificate (`target_tls_verify`)

Leave this off unless you know you need it. The add-on reaches Home
Assistant at `homeassistant:8123` (port 80 on newer installs; the add-on
finds out by itself) over the internal add-on network, and
local certificates are issued for your public name (e.g. DuckDNS) or are
self-signed, so verification would always fail. The connection is still
encrypted and never leaves the host. Only takes effect with `target_tls`.

## Extra services (`services`)

Besides Home Assistant, Porthole can publish other web apps running in your
home, each at its own address next to your main one:

```
https://nodered--k3j9x2m4q8w1.eu.porthole.pro
```

List them in the **Configuration** tab (YAML mode), then restart the
add-on:

```yaml
services:
  - name: nodered
    target: a0d7b954-nodered:1880
    tls: true
  - name: frigate
    target: ccab4aaf-frigate:8971
    tls: true
```

- `name`: 1-20 lowercase letters and digits (`assist` is reserved). It
  becomes the first part of the address.
- `target`: the service's internal `host:port`, as the add-on sees it on the
  Home Assistant network. Add-ons are reachable by their hostname, which is
  the add-on's slug with `_` replaced by `-` (shown on the add-on's **Info**
  page, e.g. `a0d7b954-nodered`). Anything else on your network works too
  (`192.168.1.20:3000`).
- `tls` (optional, default off): the service itself only answers `https://`.
  Its certificate is not checked (it never matches the internal name).
- `forward_client_ip` (optional, default off): add
  `X-Forwarded-For`/`-Proto`/`-Host`. Off: the service sees the add-on as
  the client. Either way, such headers sent by a visitor are dropped.
  Services must speak HTTP (WebSockets included).
- `public` (optional, default off): publish the service even though the
  home has neither lockdown mode nor an allow-list. **Read "Services and
  security" below first.**

**Services are only published when the home is protected**: with lockdown
mode on, or with a network allow-list (`allow_networks`). Without either,
a service is published only if it has `public: true`; otherwise the add-on
leaves it out and says why in its log.

Only the names are sent to Porthole; the internal addresses never leave your
home. After the restart the names appear in the dashboard under the home,
the add-on adds them to its certificate (this takes up to a minute), and
they are reachable. Your plan sets how many services each home may have
(free: none, Home: 2, Family and beta: 10); the first ones in the list
count, the rest are ignored (the dashboard shows the limit). Remove a service from the list and
restart to take its address down.

Every change to the list of services means a new certificate for your home,
and certificate authorities limit how many certificates a domain may get. So
**new services are added at most once every 24 hours** per home: if you add
another service within a day of the last addition, the dashboard shows it as
waiting and it goes live by itself at the time shown (while the add-on is
running). Removing a service always takes effect at once.

Common add-ons (hostnames and ports as their add-on configurations publish
them; ports marked *unverified* were not tested, check the add-on's own
documentation if one does not answer):

| Add-on | `target` | `tls` | Notes |
|---|---|---|---|
| Node-RED (community) | `a0d7b954-nodered:1880` | `true` | `ssl: true` is the add-on's default; turn `tls` off if you disabled it. The add-on maps its container port 80 to 1880 — if 1880 does not answer, try `a0d7b954-nodered:80` (*unverified*). Logs in with Home Assistant users. |
| Zigbee2MQTT | `45df7312-zigbee2mqtt:8099` | `false` | 8099 is the frontend (ingress) port (*unverified*). The frontend has **no login** unless you set `frontend: auth_token` in Zigbee2MQTT. |
| ESPHome | `5c53de3b-esphome:6052` | `false` | Dashboard port 6052 (*unverified*). No login of its own when used through ingress: set a username/password in the add-on options first. |
| Frigate | `ccab4aaf-frigate:8971` | `true` | 8971 is Frigate's authenticated port (0.14 and later). **Never** publish port 5000: it is unauthenticated. |
| Grafana (community) | `a0d7b954-grafana:80` | `true` | Container port 80, `ssl: true` by default (*unverified*). Use Grafana's own login. |

### Services and security

Porthole adds **no login of its own** to extra services: whoever knows the
address reaches the service's own login page, or the service itself if it
has none (Zigbee2MQTT and ESPHome by default, Frigate on port 5000). Every
published address is on your home's certificate, and all certificates are
listed in public Certificate Transparency logs (e.g. crt.sh), so the
addresses **will** be found, usually within minutes.

That is why the add-on publishes services only when one of these is true:

- **lockdown mode** is on: it applies to every address of the home,
  services included (no device certificate, no connection), or
- a **network allow-list** is set, which also applies to every address, or
- the service has **`public: true`**: it is then reachable by anyone on the
  internet. Only do this for a service with a strong login of its own. The
  add-on warns about every public service in its log at each start and with
  a Home Assistant notification.

A service that meets none of these is not announced to Porthole at all (no
address, nothing on the certificate); the add-on log says which service was
left out and why.

Visitors asking for an address of your home that is not in `services` are
disconnected.

## Voice assistants (Alexa, Google)

Available with the Family plan. Amazon and Google talk to Porthole's
servers, which pass each command through the relay to this add-on; the
add-on hands it to Home Assistant's own Alexa or Google Assistant
integration through the Supervisor. Porthole never gets a Home Assistant
password or token, and only Porthole's control plane, proving itself with a
certificate the add-on checks, can send voice commands; nobody else (the
relay included) can.

**1. Set up Home Assistant.** Add one or both to `configuration.yaml` and
restart Home Assistant:

```yaml
# Amazon Alexa (Smart Home)
alexa:
  smart_home:
    # Optional: choose what Alexa may see and control.
    filter:
      include_domains:
        - light
        - switch
        - climate

# Google Assistant
google_assistant:
  project_id: porthole-home   # any id; Porthole's action talks to it
  # Optional: choose what Google may see and control.
  exposed_domains:
    - light
    - switch
    - climate
```

Do not configure an Alexa skill or Google project of your own; Porthole's
skill and action do the account linking. If you use Home Assistant Cloud
for voice, keep using it or switch, but not both for the same assistant.

**2. Link the assistant** (the Porthole skill and action are awaiting
Amazon's and Google's certification; until then they are available to beta
testers only):

- **Alexa:** in the Alexa app, open **More → Skills & Games**, search for
  **Porthole**, tap **Enable**, sign in to Porthole, pick this home and
  allow. Then say "Alexa, discover devices".
- **Google:** in the Google Home app, tap **+ → Set up device → Works with
  Google**, search for **Porthole**, sign in, pick this home and allow.

Your Porthole dashboard (**Account → Voice assistants**) lists what is
linked; **Unlink** stops it at once. Once linked, the add-on checks that
Home Assistant's `alexa` or `google_assistant` integration is loaded and
shows a notification if neither is. Exposed devices are exactly what you
configure in Home Assistant. State changes are not pushed to the assistants
yet (they ask when you do).

## Permissions

- **Home Assistant API** (`homeassistant_api`): used for one thing only,
  posting the **Porthole is connected** notification (and the reason when the
  relay refuses the add-on) via `persistent_notification.create`, and, only
  once you link a voice assistant, forwarding its requests to
  `/api/alexa/smart_home` or `/api/google_assistant` and reading the list of
  loaded integrations (`/api/config`) to tell you if one is missing. The
  add-on does not read states or history through it.
- **`/share`** (read-write): only `/share/porthole`: lockdown device
  certificates in `devices/`, and `diagnostics.json` (see below).
- **AppArmor**: the add-on ships its own profile (`apparmor.txt`). Like most
  add-ons it runs as root inside its container, but the profile limits the
  agent to network access, reading its options, its own `/data` folder and
  `/share/porthole`; it cannot run other programs, mount filesystems or open
  raw sockets. Leave **Protection mode** on.

## Status for support

The add-on writes its current state to `/data/status.json` (state, address,
last error and since when). In the add-on's container, `porthole-agent
status` prints it and exits non-zero unless connected.

## Sending diagnostics (beta testers)

When something does not work, a diagnostics bundle tells us most of what we
would otherwise ask: add-on version, connection state and last error,
transport (QUIC or TCP fallback), relay region and how far each relay is,
whether the add-on can reach Home Assistant, a summary of your settings and
the last 200 lines of the add-on log (kept in `/data/log`, at most about
512 KB).

It **never contains** your token, private keys or lockdown import
passwords, and visitor IP addresses are replaced by a short hash (`ip-3f9a…`,
different in every bundle). Have a look before you send it: it is plain
JSON.

1. In the add-on's **Configuration** tab, turn on **Write diagnostics**
   (`write_diagnostics: true`) and save; the add-on restarts and, once it
   has tried to connect, writes `/share/porthole/diagnostics.json`. (It also
   writes this file by itself every time the relay refuses the add-on.)
2. Open the file with the **File editor** or **Samba share** add-on (folder
   `share/porthole`) and copy its contents.
3. In the Porthole dashboard, click **Report a problem** (on the home's card
   or under **Account**), describe what happened and paste the JSON into the
   **Diagnostics** box.
4. Turn **Write diagnostics** off again; the add-on does not clear it for
   you.

From a terminal with access to the add-on container, `porthole-agent
diagnostics` prints the same bundle.

## Troubleshooting

- **"relay rejected agent: unknown token"** — the token is wrong or was
  regenerated; copy it again from the dashboard.
- **"another agent connected with the same token"** — the same token is in
  use on a second Home Assistant; each home needs its own token.
- **"Porthole needs your approval"** / **"the control plane refused this
  add-on's identity key"** — the add-on was reinstalled or its data reset;
  see [The add-on's key](#the-add-ons-key).
- **"registering the add-on key: …"** — the add-on cannot reach
  `https://app.porthole.pro` (it needs outbound HTTPS once, on first
  start and after a token change); it retries by itself.
- **400: Bad Request after enabling `forward_client_ip`** — Home Assistant
  does not trust the add-on as a proxy; check `trusted_proxies` above and
  restart Home Assistant. The Home Assistant log names the rejected address.
- **No notification appears** — the add-on retries until Home Assistant has
  started; check the add-on log for "could not create Home Assistant
  notification".
- **Timeouts connecting to the relay** — the add-on falls back to TCP when
  UDP is blocked, so a timeout means outbound TCP port 443 is unreachable
  too (firewall or proxy), or the relay is down. Please contact support.

## Lockdown mode (recommended)

Your Porthole address is not secret: every HTTPS certificate is published in
public Certificate Transparency logs, and scanners read them. Home Assistant's
login page then gets probed like any other site on the internet.

Lockdown mode stops that before it starts. The add-on creates its own small
certificate authority and issues a certificate per device; any visitor
without one is refused during the TLS handshake and never reaches Home
Assistant.

1. In **Configuration**, turn on `lockdown` and list your devices in
   `lockdown_devices`, e.g. `peter-phone`, `laptop`.
2. Restart the add-on. For each device it writes `<name>.p12` (and a short
   `<name>.txt` with instructions) to `/share/porthole/devices`. Open them
   with the Samba share or File editor add-on. The **import password is in
   the add-on's Log tab**, not in the shared folder, so access to the share
   alone is not enough to use a certificate. It is repeated on every start
   until you delete the `.p12`.
3. Install the `.p12` on the device:
   - **Android:** Settings → Security → Encryption & credentials → Install a
     certificate → VPN & app user certificate. The Home Assistant app asks
     for it on first connect.
   - **iPhone/iPad:** AirDrop or mail it to yourself, install the profile in
     Settings → General → VPN & Device Management, then pick it in the Home
     Assistant app's server settings. Client certificates on iOS are new in
     the app; if the app misbehaves, report it and use the allow-list below
     meanwhile.
   - **Browsers:** import into the system or browser certificate store.
4. Delete the files from `/share` once installed.

To **revoke** a lost device, remove its name from `lockdown_devices` and
restart. Re-adding the name issues a new certificate.

Lockdown covers every address of the home, extra services included.

Let's Encrypt renewals keep working in lockdown mode: validation requests are
recognised and answered before the device check.

## Network allow-list

`allow_networks` limits who may connect by IP range, e.g. your mobile
carrier's ranges or your office: `192.0.2.0/24`, `2001:db8::/32`. Empty means
anyone (subject to lockdown, if on). It applies to extra services too.
