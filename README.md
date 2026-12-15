# ha-shared

Shared Home Assistant blueprints and dashboard copies for two homes:

| Site | Name | Home Assistant |
|------|------|----------------|
| AZ | MFOITS (Fountain Hills) | HA Green |
| HI | MFIITS (Puako) | HA Green |

This repo is the **source of truth for blueprints**. Each Home Assistant keeps a
local copy under `blueprints/automation/local/` that is refreshed from here.

## Layout

```
blueprints/automation/summitak/
  lighting_guard.yaml               Lighting Guard (dusk/dawn, daylight sweep, max on-time, occupancy, failsafes)
  zooz_smart_switch.yaml            Zooz Smart Switch Suite (ZEN71/72/76/77/32/35 config + paddle actions)
  zen32_scene_controller.yaml       ZEN32/ZEN35 scene controller: 5-button actions + LED tracking (fork of rwalker777)
  hvac_door_open_protection.yaml    HVAC door-open AC lockout (Ecobee) - HI only for now
  bath_fan_heatlamp.yaml            Bath exhaust fan + heat lamp: tap countdowns, heat lamp limit/interlock, LED colors, optional humidity
  fan_countdown.yaml                Fan shut-off countdown from a run-time slider, LED colors, switch auto-off backstop
  wall_timer_fan.yaml               Exhaust fan on a wall countdown timer + Shelly Wave relay: wall runs left to the timer, HA runs counted down, Shelly settings enforced, power/state check, fault alerts
  zooz_new_device_alert.yaml        Alert (phone + HA bell) when a Zooz ZEN device is added, with a button to apply the Suite
dashboards/
  az/lights-control.json            AZ "Lights" dashboard (storage-mode config)
  hi/lights-control.json            HI "Lights" dashboard (storage-mode config)
```

Each blueprint carries a `source_url` pointing at its file here, so Home Assistant
can pull updates with its built-in **Re-import blueprint** command.

## Updating a blueprint

1. Edit the file here (or ask Claude to) and bump the version in its description.
   Versioning convention: file names never carry a version or "fix" label (renaming
   a file means re-pointing every automation that uses it). The version lives in the
   blueprint's name (`... v1.3.1`) and in a `**Version:**` line, with a
   `**vX.Y.Z:**` changelog entry per release, newest first. Bump the patch number
   for fixes and wording, the minor number for new features or changed behavior.
2. Commit to `main`.
3. At **each** site: Settings -> Automations & Scenes -> Blueprints -> the blueprint's
   menu (three dots) -> **Re-import blueprint**. Every automation using it reloads
   with the new version; their own inputs are kept.

Claude can also push the new version to both sites directly through the HA-MCP
connections.

> The HA copies only gain `source_url` (and the Re-import option) the next time the
> blueprint is saved from this repo. Until then, updates are pushed by Claude.

## Dashboards

Dashboards are **site-specific** (entity IDs differ between AZ and HI), so they are
kept here as version-controlled copies rather than synced files. Change a dashboard
in Home Assistant or here, then keep the copy in step. To restore or roll back, the
JSON is applied with the HA-MCP `ha_config_set_dashboard` tool (full config).

Avoid the "Git pull" app for this repo: it replaces the whole `/config` folder,
and the two sites' configurations are not identical.

## Conventions

- On/off light loads are exposed as `light.*` entities via **Change device type of a
  switch** (`switch_as_x`); the original `switch.*` is hidden.
- Zooz switch breaker panel/circuit is recorded in each Smart Switch Suite automation,
  not in entity or device names.
- No-load (REM/NL) switch entities are kept off dashboards.
- **Zooz direct links (virtual 3-way):** Z-Wave associations between switches are
  recorded in each switch's Smart Switch Suite automation (v0.6.0+, "Direct links"),
  never set by hand in the Z-Wave JS panel. Each switch of a pair lists the other.
  The blueprint writes group 3 on ZEN72/77 and group 2 on ZEN71/76, never touches
  group 1 or parameter 7, and skips Long Range nodes (ID 256+). Home Assistant cannot
  read groups back, so removal goes through "Remove direct links to". Verify with
  Z-Wave JS panel > device > Groups > Refresh (force query). HA scene actions on a
  linked switch handle only what the link cannot (2x-5x taps, other lights).
- **Areas are physical rooms only.** Software-only devices and integrations get no area.
  Hub hardware (HA Green, ZWA-2, network gear) goes in the room it physically sits in.
- **`System` label** (grey, `mdi:server`, same at both sites) marks infrastructure:
  OS/Core/Supervisor/Host, Backup, apps, radio controllers, network gear,
  Marketplace/HACS items and software integrations (AI, TTS, MCP, HomeKit bridge).
- **Site labels** `Arizona` (orange) and `Hawaii` (indigo) exist at both sites.
- **Shared Ecobee account:** both Home Assistants see all nine Ecobee devices. Every
  Ecobee device is named with its site prefix (`AZ ...` / `HI ...`) identically at both
  sites and carries its site label. At each site, the other site's Ecobee devices are
  disabled and have no area.
- **Per-site cloud accounts:** iAqualink and Tesla (Teslemetry) are integrated only at
  the site they serve.
