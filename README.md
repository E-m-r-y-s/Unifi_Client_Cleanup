# UniFi client cleanup for Home Assistant

Clean up the UniFi Network client list from Home Assistant. UniFi keeps every MAC address it has ever seen, and randomized "private" Wi-Fi addresses from phones, tablets and laptops make that list grow without end. This package finds clients that are no longer relevant and **forgets** them in UniFi (the same action as *Forget* in the UniFi app), on a schedule or at the press of a button. A dashboard card shows what will be removed before anything happens.

- **Two rules**, each with its own on/off switch and threshold:
  - **Not seen for more than X days**: stale clients that never came back.
  - **Seen for less than X seconds**: blips, such as clients that appeared once for a few seconds.
- **Protection switches**: never clean clients that have a fixed IP or an alias (name).
- **Preview first**: counts per rule, plus a device list showing hostname, MAC, IP, last seen, last access point or switch, Wi-Fi band and network.
- **Run now** button, **rescan** button and a **schedule** (time + days) set from the dashboard.
- **Last run** and **next run** sensors, plus a 7-day history graph.
- No custom integration needed: it's a plain Home Assistant package (YAML). The dashboard card uses Ultra Card.

![UniFi client cleanup dashboard card with example data](unifi_cleanup_dashboard_example.png)

*Example data. The "not seen for more than 180 days" rule is on and the seconds rule is off. Rows with the bin icon are forgotten at the next run; rows with a dash only match the rule that's off.*

---

## Contents

- [Files](#files)
- [Requirements](#requirements)
- [How it works](#how-it-works)
- [Installation](#installation)
- [First run (recommended)](#first-run-recommended)
- [Dashboard](#dashboard)
- [Reference](#reference)
- [Updating](#updating)
- [Troubleshooting](#troubleshooting)
- [Limitations](#limitations)
- [Security and privacy](#security-and-privacy)
- [Uninstalling](#uninstalling)

---

## Files

| File | What it is |
|---|---|
| `unifi_cleanup.yaml` | The Home Assistant package: helpers, API calls, scripts, sensors and the automation. Goes in `/config/packages/`. |
| `unifi_cleanup_dashboard_card.yaml` | The dashboard card (Ultra Card). Paste it into a dashboard. |
| `README.md` | This file. |
| `unifi_cleanup_dashboard_example.png` | Screenshot of the dashboard card with example data, used in this README. |

---

## Requirements

| Dependency | Version | Notes |
|---|---|---|
| **Home Assistant** | Tested on 2026.10 | Needs at least 2024.10, because it uses the `triggers:` / `conditions:` / `actions:` syntax introduced then; versions between 2024.10 and 2026.10 are untested. Works on every install type, including Container. |
| **UniFi OS console** running **UniFi Network** with API keys | UniFi Network 9.1 or newer (tested on a UDM Pro) | UDM, UDM Pro/SE, UDR, Cloud Gateway, Cloud Key Gen2+, or UniFi OS Server. The legacy self-hosted Network Application (no UniFi OS) is **not** supported: it has no API keys and uses different URLs. |
| **UniFi API key** | — | Created in UniFi Network by a super admin or owner. See [Installation, step 1](#1-create-a-unifi-api-key). |
| **Packages enabled** in Home Assistant | — | See [step 3](#3-enable-packages-once). |
| **Ultra Card** (dashboard only) | 3.14 or newer | By WJDDesigns. From the Marketplace (HA 2026.11+) or HACS (HA 2026.10 and older). Only needed for the dashboard card; the package works without it. |

Home Assistant must be able to reach the UniFi console over HTTPS (port 443 by default).

---

## How it works

```
 every hour at :05, at start-up, when a setting changes, on "Rescan", after a run
                                   │
                                   ▼
        script.unifi_cleanup_find_candidates  ──►  UniFi: stat/alluser (all known clients)
                                   │
                    filter: protections → rules → candidates
                                   │
                 ┌─────────────────┴──────────────────┐
                 ▼                                    ▼
      sensors (counts, device list)      script.unifi_cleanup_run
                                         (schedule or "Run cleanup now")
                                                      │
                                                      ▼
                                    UniFi: cmd/stamgr  forget-sta  (batches of 100)
```

### The rules

A client is forgotten when it matches **any rule that is switched on**.

| Rule | Matches a client when… | Use it for |
|---|---|---|
| **Not seen for more than X days** | its *last seen* time is more than X days ago | stale devices: old phones, visitors, rotated private addresses |
| **Seen for less than X seconds** | the time between its *first seen* and *last seen* is shorter than X seconds | blips: clients that showed up once for a few seconds |

UniFi's client history has no "connected time" counter, so the seconds rule measures the first-seen → last-seen window. For a blip, that's the same thing.

### What is never forgotten

| Client | Protected |
|---|---|
| Has a **fixed IP** | while **"Do not clean: fixed IP"** is on |
| Has an **alias** (name in UniFi) | while **"Do not clean: alias"** is on |
| Has a **note** in UniFi | always |
| Is **blocked** in UniFi | always |
| Was **seen in the last 24 hours** | always (`min_offline_hours`, see [Script settings](#script-settings)) |

Both "Do not clean" switches turn themselves **back on after every Home Assistant restart**, as a fail-safe. Forgetting a client in UniFi also deletes its fixed-IP reservation and alias, so these switches protect against losing them by accident. To have HA remember "off" instead, remove the `initial: true` lines from the package.

### When does it actually remove clients?

- **Scheduled:** at the run time, on the selected days, **only if** the automation is enabled **and** at least one rule is on.
- **Manual:** the "Run cleanup now" button on the card (asks for confirmation), or `script.unifi_cleanup_run`. A manual run also only removes clients for rules that are switched on.
- With both rules off, nothing is ever removed. The counts and the device list still work, so you can preview.

---

## Installation

### 1. Create a UniFi API key

1. Open the **UniFi Network** application on your console, preferably logged in **locally** as a super admin (for example `https://192.168.1.1`).
2. Go to **Settings → Control Plane → Integrations**.
3. Click **Create API Key** and give it a name, for example `Home Assistant cleanup`.
4. **Copy the key now.** UniFi shows it only once.

### 2. Add the key to `secrets.yaml`

In `/config/secrets.yaml` (the same folder as `configuration.yaml`):

```yaml
unifi_api_key: "paste-your-key-here"
```

The name must be exactly `unifi_api_key`, at the start of the line, with the key in quotes. Without this entry, Home Assistant refuses to load the configuration (`Secret unifi_api_key not defined`).

### 3. Enable packages (once)

If you don't use packages yet, add this to `configuration.yaml`:

```yaml
homeassistant:
  packages: !include_dir_named packages
```

and create the folder `/config/packages/`.

### 4. Install the package

1. Copy `unifi_cleanup.yaml` to `/config/packages/unifi_cleanup.yaml`.
   Check the file name: browsers sometimes save downloads as `unifi_cleanup (1).yaml`.
2. **Developer tools → YAML → Check configuration.** It must say the configuration is valid.
3. **Restart Home Assistant** (Settings → System → power icon → Restart Home Assistant).
   For later updates, Developer tools → YAML → "All YAML configuration" is enough.

### 5. Install Ultra Card (for the dashboard)

**Home Assistant 2026.11 and newer: Marketplace**

1. **Settings → Marketplace.** The first time, accept the Marketplace notice; until you do, nothing can be installed.
2. Search **Ultra Card** (by WJDDesigns) → open it → **Download**.
3. Reload the browser (`Ctrl+Shift+R` / `Cmd+Shift+R`).

If you installed Ultra Card through HACS before, it moves to the Marketplace automatically when you update to 2026.11.

**Home Assistant 2026.10 and older: HACS**

1. HACS must be installed: <https://hacs.xyz>
2. **HACS** → search **Ultra Card** (type: Dashboard) → open it → **Download**.
3. Restart Home Assistant, then reload the browser.

Both methods add the dashboard resource automatically. If your dashboard resources are managed in YAML (`lovelace: resources:`), add the resource yourself; the install dialog shows the exact line.

**Manual:** download **all** files from the latest release at <https://github.com/WJDDesigns/Ultra-Card/releases> into `/config/www/ultra-card/`. Then go to Settings → Dashboards → ⋮ → Resources → Add resource: `/local/ultra-card/ultra-card.js`, type *JavaScript module*.

### 6. Add the dashboard card

1. Open a dashboard → **Edit** → **Add card** → **Manual**.
2. Paste the whole content of `unifi_cleanup_dashboard_card.yaml` and save. The comment block at the top is dropped automatically.

### 7. Configure

On the card (or in Settings → Devices & services → Helpers):

1. **Connection** → enter the **UniFi IP-address**, for example `192.168.1.1` (add `:port` if your console doesn't use 443). `https://` and a trailing `/` are removed automatically.
2. **Cleanup rules** → set the **days** and **seconds** thresholds. On a fresh install they start at the minimum, **1 day** and **1 second**, so set them before you switch a rule on.
3. **Schedule** → set the **run time** (starts at 00:00) and **run on** days (starts at *Every day*).

The rule switches start **off**, so nothing is removed until you turn one on. The "Do not clean" switches start **on**.

> ⚠️ The automation ("Automatic cleanup") is **enabled after install** and will run at the run time as soon as a rule is on. If you only want manual runs, switch **Automatic cleanup** off in the Schedule section first.

### 8. Verify

On the card, within a few seconds of entering the address:

- The status line shows **API: OK**.
- The tiles show numbers (Clients, Ready for removal, …).
- **Devices matching the rules** shows a table, or "No devices match the rules right now."

If not, see [Troubleshooting](#troubleshooting).

---

## First run (recommended)

1. Leave both rule switches **off**. The tiles *Not seen (days)* and *Blips (seconds)* still count matches, and the device list shows them with **–** (not removed).
2. Start conservative, for example **not seen for more than 180 days** and **seen for less than 60 seconds**.
3. Open **Devices matching the rules** and check the list:
   - Devices **without ⓡ** use their real hardware MAC. If one is a device you want to keep, give it an **alias** in UniFi. With "Do not clean: alias" on, it's then protected.
   - Devices **with ⓡ** use a randomized private MAC, typically phones, tablets and laptops. These are usually what you want to clean.
4. Switch on the rule(s). The list now marks clients to be forgotten with **🗑**, and *Ready for removal* shows the total.
5. Press **Run cleanup now** and confirm. **Last run** shows how many were removed and the result.
6. When you're happy, set the schedule and switch **Automatic cleanup** on.

---

## Dashboard

See the [screenshot at the top](#unifi-client-cleanup-for-home-assistant) for what the card looks like.

**Always visible**

- Status line: controller address, API status, last scan and the next scheduled run.
- Tiles: *Clients*, *Ready for removal*, *Not seen (days)*, *Blips (seconds)*, *Protected*, *Seen < 24 h*, *Fixed IP*, *With alias*.
- *Last run* line, plus the **Run cleanup now** (with confirmation) and **Rescan** buttons.

**Folded sections** (tap to open)

| Section | Contents |
|---|---|
| Cleanup rules | Rule switches and their thresholds, plus a short explanation |
| Do not clean (protection) | Fixed IP and alias switches |
| Schedule | Automatic cleanup on/off, run time, run on, next run |
| Devices matching the rules | Table of every client that matches a rule (see below) |
| History (7 days) | Graph of clients, candidates and rule matches |
| Connection | UniFi IP-address field and API status |

**Device list columns:** 🗑 (forgotten at the next run) or – (matches a rule that is off) · Device (hostname or alias; vendor in italics when there's no hostname) · MAC (ⓡ = randomized) · IP · Last seen · Seen for (first → last seen) · Last connection (📶 access point · band · network, or 🔌 switch and port · network) · Rule.

Clients that will be removed are listed first, most recently seen at the top. The list stops at 50 rows (see `list_limit`); the header says when it's cut off.

Every tile is a separate Ultra Card *Info* module, so you can edit each one in Ultra Card's builder. The Info module shows at most 3 entities and its editor only edits the first one, which is why each tile has its own module.

---

## Reference

### Helpers (settings)

| Entity | Purpose | Range / default |
|---|---|---|
| `input_text.unifi_cleanup_setting_ip_address` | UniFi console address | empty after install |
| `input_boolean.unifi_cleanup_seen_rule` | "Not seen for" rule on/off | off |
| `input_number.unifi_cleanup_seen_less_than` | Not seen for more than … days | 1–1095, starts at 1 |
| `input_boolean.unifi_cleanup_connected_rule` | "Seen for less than … seconds" rule on/off | off |
| `input_number.unifi_cleanup_connected_less_than` | Seen for less than … seconds | 1–3600, starts at 1 |
| `input_boolean.unifi_cleanup_protect_fixed_ip` | Do not clean clients with a fixed IP | on (back on after every restart) |
| `input_boolean.unifi_cleanup_protect_alias` | Do not clean clients with an alias | on (back on after every restart) |
| `input_datetime.unifi_cleanup_run_time` | Scheduled run time | 00:00 |
| `input_select.unifi_cleanup_run_days` | Every day / Weekdays / Weekend / one weekday | Every day |

`input_boolean.unifi_cleanup_seen_rule` and `input_number.unifi_cleanup_seen_less_than` keep entity IDs from an early version, in which the rule meant something else. Their display names describe the current meaning.

### Sensors

| Entity | State | Useful attributes |
|---|---|---|
| `sensor.unifi_cleanup_candidates` | Clients forgotten at the next run (with the current switches) | `api_status`, `controller`, `last_scan`, `total_clients`, `protected_clients`, `recently_seen_clients`, `clients_with_fixed_ip`, `clients_with_alias`, `preview_macs` |
| `sensor.unifi_cleanup_total_clients` | All clients UniFi knows | `protected_clients`, `recently_seen_clients`, `clients_with_fixed_ip`, `clients_with_alias` |
| `sensor.unifi_cleanup_seen_rule_matches` | Clients not seen for more than X days (even if the rule is off) | `threshold_days`, `rule_enabled`, `preview_macs` |
| `sensor.unifi_cleanup_connected_rule_matches` | Clients seen for less than X seconds (even if the rule is off) | `threshold_seconds`, `rule_enabled`, `preview_macs` |
| `sensor.unifi_cleanup_candidate_list` | Clients matching any rule | `clients` (the device list), `total_matches`, `will_be_removed`, `shown`, `truncated` |
| `sensor.unifi_cleanup_last_run` | Time of the last run | `removed`, `result`, `triggered_by` (manual/schedule), `controller`, the rule and protection settings used |
| `sensor.unifi_cleanup_next_run` | Next scheduled run | `run_time`, `run_on`. *Unavailable* while the automation is off or no rule is on. |

The scan sensors update hourly at :05, at start-up, when a setting changes, on Rescan and after every run. While a scan fails, `sensor.unifi_cleanup_candidates` stays available with state *unknown* so that `api_status` still shows why.

### Scripts, automation, events

| Item | What it does |
|---|---|
| `script.unifi_cleanup_run` | Runs the cleanup now. Optional field `source: manual \| schedule`. |
| `script.unifi_cleanup_refresh` | Rescans (updates the sensors, forgets nothing). |
| `script.unifi_cleanup_find_candidates` | Internal: fetches clients from UniFi and applies the filter. Returns the result as a response. |
| `automation.unifi_cleanup_forget_junk_clients` | Runs `script.unifi_cleanup_run` at the run time on the selected days, if a rule is on. |
| `rest_command.unifi_cleanup_list_clients` | Internal: `POST /proxy/network/api/s/<site>/stat/alluser` |
| `rest_command.unifi_cleanup_forget_clients` | Internal: `POST /proxy/network/api/s/<site>/cmd/stamgr` with `forget-sta` |
| Event `unifi_cleanup_done` | Fired after every run, with `removed`, `result`, `triggered_by` and the settings used. Handy for notifications. |
| Event `unifi_cleanup_refresh` | Fire it to trigger a rescan. |

Example notification after each run:

```yaml
automation:
  - alias: "UniFi cleanup: notify"
    triggers:
      - trigger: event
        event_type: unifi_cleanup_done
    actions:
      - action: notify.notify
        data:
          message: >-
            UniFi cleanup ({{ trigger.event.data.triggered_by }}):
            {{ trigger.event.data.removed }} removed, {{ trigger.event.data.result }}
```

### Script settings

At the top of `script.unifi_cleanup_find_candidates` in the package:

| Variable | Default | Meaning |
|---|---|---|
| `site` | `default` | UniFi site name. Change it if you use another site. |
| `min_offline_hours` | `24` | Never touch clients seen more recently than this. |
| `history_hours` | `87600` (10 years) | How far back UniFi lists clients. |
| `list_limit` | `50` | Maximum rows in the device list. Home Assistant won't store attributes larger than 16 KB in its database; about 50 rows fit. |

The controller address comes from the helper, not from the package. The API key comes from `secrets.yaml`.

---

## Updating

1. Replace `/config/packages/unifi_cleanup.yaml` with the new version.
2. Developer tools → YAML → **All YAML configuration** (or restart Home Assistant).
3. If the card changed, open it → ⋮ → **Show code editor** and paste the new `unifi_cleanup_dashboard_card.yaml` over the old content.

Your settings (address, thresholds, switches, schedule) are kept.

---

## Troubleshooting

| Symptom | Cause / fix |
|---|---|
| `Secret unifi_api_key not defined` | Add `unifi_api_key: "…"` to `/config/secrets.yaml` (step 2). |
| API status **401** or **403** | The API key is wrong, revoked or lacks rights. Create a new one in UniFi Network → Settings → Control Plane → Integrations, logged in locally as a super admin, and update `secrets.yaml`. |
| API status **"no UniFi IP-address set"** | Fill in the UniFi IP-address in the Connection section. |
| API status **"no response from …"** | Home Assistant can't reach the console. Check the address and port, and that HTTPS to the console works from the Home Assistant host. |
| Device list says **"No scan data yet"** | The list sensor doesn't exist, which usually means an older package is still loaded. Check that the days setting is called *"not seen for more than (days)"*. If it isn't, the old file is still in `/config/packages/`: replace it and reload. |
| Numbers didn't change after an update | The package wasn't reloaded, or the new file was saved under another name (`unifi_cleanup (1).yaml`). |
| *Blips (seconds)* is always 0 | Either no client really matches, or an older package version is loaded that relied on a UniFi field that doesn't exist. Update the package. |
| Tile shows **"+1 more"** | You're using an older card where several entities share one Info module. Paste the current card. |
| Log warning: attributes of `sensor.unifi_cleanup_candidate_list` exceed 16384 bytes | Lower `list_limit`, or exclude the sensor from the recorder (see below). |
| Wrong site / no clients | Set `site` in the script if your UniFi site isn't `default`. |
| Self-hosted Network Application (no UniFi OS) | Not supported: no API keys and different URLs. |

Optional: keep the device list out of the history database:

```yaml
recorder:
  exclude:
    entities:
      - sensor.unifi_cleanup_candidate_list
```

Merge this into an existing `recorder:` section if you have one.

---

## Limitations

- **No connection time:** UniFi's client history has no connection-time field, so the seconds rule uses the first-seen → last-seen window.
- **No SSID name:** the client history only stores an ID for the Wi-Fi network. Looking up the name would mean fetching UniFi's Wi-Fi settings, which include the Wi-Fi passwords, and Home Assistant keeps fetched data in its script debug traces. The device list shows the network name (for example `Default` or `IoT`) instead.
- **Forgetting is final:** a forgotten client loses its alias, fixed-IP reservation, note and history in UniFi. If the device comes back, it appears as a new client.
- **Randomized MACs return:** phones with rotating private addresses keep creating new entries. Setting their private address to *Fixed* (iOS 18+) or using the device MAC (Android) for your home network reduces this.
- **One site, one console:** the package handles one UniFi site on one console.
- **Certificate check off:** `verify_ssl: false`, because UniFi consoles use a self-signed certificate by default.

---

## Security and privacy

- The **API key gives full control** over your UniFi Network application, not just client cleanup. Keep it in `secrets.yaml`, don't share it, and delete it in UniFi if you stop using this package.
- Home Assistant stores the last few **script traces**, which include the client list fetched from UniFi (MACs, hostnames, IPs). They're visible to Home Assistant admins and included in backups.
- No data leaves your network: Home Assistant talks directly to your console.

---

## Uninstalling

1. Delete `/config/packages/unifi_cleanup.yaml` and remove `unifi_api_key` from `secrets.yaml`.
2. Restart Home Assistant.
3. Remove the card from your dashboard.
4. Optional: in Settings → Devices & services → Entities, search `unifi_cleanup` and remove leftover entities (the template sensors are kept in the entity registry).
5. Delete the API key in UniFi Network → Settings → Control Plane → Integrations.
