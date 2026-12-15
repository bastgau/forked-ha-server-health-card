# Fork: monitoring any server

This fork of [KroFR/ha-server-health-card](https://github.com/KroFR/ha-server-health-card) lets the card monitor **any server known to Home Assistant** (System Bridge, Glances, Proxmox, SNMP, …), not only the Home Assistant host.

Without the options below, the card behaves exactly like the original.

## Maintenance

All fork logic is grouped in one block at the end of `dist/ha-server-health-card.js` (`FORK_METHODS`). The original code only calls it through one-line hooks tagged `// FORK:`, so upstream updates merge with minimal conflicts:

```sh
git fetch upstream
git merge upstream/main   # then resolve the few "// FORK:" lines if needed
grep -n "// FORK" dist/ha-server-health-card.js
```

## Options

| Option | Type | Description |
|---|---|---|
| `auto_discovery` | boolean (default `true`) | `false`: only the configured `*_entity` overrides are used. Home Assistant–only sections (Home Assistant, Database, Containers & Apps, Backups) and health checks are disabled. Anything not provided is not displayed (tiles and sections). |
| `icon` | string | Header icon (default `mdi:home-assistant`). |
| `storage_entities` | list | Volumes shown in the Storage section. Each item is either an entity id (percentage sensor) or `{ entity, name, used_entity, free_entity, size }`. `size` is the fixed volume size (`452G` as printed by `df -h`, `452 GiB` or `476 GB`): used and free space are computed from the percentage when the integration only reports a percentage (e.g. System Bridge). Also usable with `auto_discovery: true` to replace the System Monitor disks. |
| `updates_devices` | list of device ids | Every `update.*` entity of these devices is shown, grouped by device. Dynamic: new entities (e.g. a new image detected by Cup) appear automatically. |
| `updates_entities` | list of entity ids | Additional `update.*` entities. |
| `updates_platforms` | list of integrations | Only keep `update.*` entities of these integrations (e.g. `[marketplace, hassio]` for a Home Assistant–only card). The Core update binary sensor is always kept. |
| `show_host` | boolean (default `true`) | `false`: hide the host group of the System section (System Monitor CPU, memory, disk, IPv4, uptime). The section summary then shows Home Assistant Core CPU and memory, and host CPU/memory/disk health checks are disabled. |
| `storage_key` | string | Identifier under which folded sections and the health panel state are saved. By default it is derived from the configured entities (`cpu_entity`, `memory_entity`, `core_cpu_entity`, …), so several cards on the same view no longer share their folded sections. Set it when two cards use the same entities. |
| `temperature_entity` | entity id | Temperature tile with a 24 h graph, next to CPU and memory. |
| `load_average_entities` | list of 1–3 entity ids | One 24 h graph tile per load average (1, 5 and 15 min). |
| `fan_entity` | entity id | Fan tile (`switch`, `fan` or rpm sensor); non-numeric states use Home Assistant's translation. |
| `reboot_required_entity` | entity id | Pending-reboot sensor (e.g. System Bridge `binary_sensor.*_pending_reboot`). `on` → health warning "Reboot required". |
| `network_kilobytes` | boolean | Convert overridden network sensors (Mbit/s, MB/s, bit/s…) to KB/s, like discovered System Monitor interfaces. |
| `availability_entity` | entity id | Server status (`online`/`on` = up; `offline`, `off`, `unavailable`… = down). Down → health is critical ("Server availability"). Without it, the server is considered down when every configured `cpu_entity`/`memory_entity` is unavailable. While down, every section is hidden and only the unfolded alert is shown; the card comes back by itself. |

### Updates

| `auto_discovery` | `updates_devices` / `updates_entities` | Updates section |
|---|---|---|
| `true` | empty | Original behaviour (all Home Assistant updates) |
| `true` | set | Filtered, grouped by device; Core/OS health alerts disabled |
| `false` | empty | Hidden, no update health check |
| `false` | set | Filtered, grouped by device |

Device ids are shown in Home Assistant under *Settings → Devices*, in the device page URL.

## Example: System Bridge + Cup

```yaml
type: custom:ha-server-health-card
title: GMKtec
subtitle: Debian 13
icon: mdi:server
auto_discovery: false
cpu_entity: sensor.informatique_gmktec_load
memory_entity: sensor.informatique_gmktec_memory_usage
disk_entity: sensor.informatique_gmktec_space_used
uptime_entity: sensor.informatique_gmktec_boot_time
temperature_entity: sensor.informatique_gmktec_cpu_temperature
load_average_entities:
  - sensor.informatique_gmktec_load_average_1_min
  - sensor.informatique_gmktec_load_average_5_min
  - sensor.informatique_gmktec_load_average_15_min
network_in_entity: sensor.informatique_gmktec_network_download_rate
network_out_entity: sensor.informatique_gmktec_network_upload_rate
storage_entities:
  - entity: sensor.informatique_gmktec_space_used
    name: /
  - entity: sensor.informatique_gmktec_swap_usage
    name: Swap
updates_devices:
  - 83126d597025da3b29cfce55cb3a7712   # System Bridge (agent)
  # - <Cup device id>                  # Docker images
```

The fork options are YAML only for now (the visual editor keeps them untouched).
