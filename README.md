<!-- credits:start -->
> **Credits & license.** Port and maintenance by [JackStar6677-1](https://github.com/JackStar6677-1) and [DrakesCraft Labs](https://github.com/SlimefunNewHorizons). Original authors: [TechnicallyCoded](https://github.com/TechnicallyCoded) (upstream [TechnicallyCoded/Inventory-Rollback-Plus](https://github.com/TechnicallyCoded/Inventory-Rollback-Plus)), [TechnicallyCoded](https://github.com/TechnicallyCoded), [danjono](https://github.com/danjono), [Aurelien30000](https://github.com/Aurelien30000), [dblitt](https://github.com/dblitt), [vLuckyyy](https://github.com/vLuckyyy), [ItsDApples](https://github.com/ItsDApples), [EpicPlayerA10](https://github.com/EpicPlayerA10), [Nononitas](https://github.com/Nononitas), [khjxiaogu](https://github.com/khjxiaogu), [radiant-ai](https://github.com/radiant-ai), [yL3oft](https://github.com/yL3oft), ${project.organization.name} (plugin.yml). Upstream license: **license text of the upstream (see LICENSE)** (see [LICENSE](LICENSE)). Details: [docs/UPSTREAM_ATTRIBUTION.md](docs/UPSTREAM_ATTRIBUTION.md) · Policy: [Rights & Attribution](https://github.com/SlimefunNewHorizons/.github/blob/main/RIGHTS_AND_ATTRIBUTION.md). Independent community project, not affiliated with or endorsed by the original authors or the official Slimefun team.
>
> **Créditos y licencia.** Port y mantenimiento por [JackStar6677-1](https://github.com/JackStar6677-1) y [DrakesCraft Labs](https://github.com/SlimefunNewHorizons). Autores originales: [TechnicallyCoded](https://github.com/TechnicallyCoded) (upstream [TechnicallyCoded/Inventory-Rollback-Plus](https://github.com/TechnicallyCoded/Inventory-Rollback-Plus)), [TechnicallyCoded](https://github.com/TechnicallyCoded), [danjono](https://github.com/danjono), [Aurelien30000](https://github.com/Aurelien30000), [dblitt](https://github.com/dblitt), [vLuckyyy](https://github.com/vLuckyyy), [ItsDApples](https://github.com/ItsDApples), [EpicPlayerA10](https://github.com/EpicPlayerA10), [Nononitas](https://github.com/Nononitas), [khjxiaogu](https://github.com/khjxiaogu), [radiant-ai](https://github.com/radiant-ai), [yL3oft](https://github.com/yL3oft), ${project.organization.name} (plugin.yml). Licencia original: **license text of the upstream (see LICENSE)**. Detalle en [docs/UPSTREAM_ATTRIBUTION.md](docs/UPSTREAM_ATTRIBUTION.md).
<!-- credits:end -->

> **Branches / Ramas.** `main`: Paper/Purpur 1.21.11 (Java 21). `port-26x`: Paper/Purpur 26.x (production: Purpur 26.2, Java 25). If another section of this README says otherwise, this note prevails. / Si otra seccion de este README dice otra cosa, prevalece esta nota.

<p align="center">
  <img src="assets/inventoryrollbackplus-drake-banner.png" alt="InventoryRollbackPlus Drake banner" width="100%">
</p>

<p align="center">
  <img src="assets/inventoryrollbackplus-drake-icon.png" alt="InventoryRollbackPlus Drake icon" width="160">
</p>

# InventoryRollbackPlus Drake

InventoryRollbackPlus Drake is the DrakesCraft-maintained fork of
[InventoryRollbackPlus](https://github.com/TechnicallyCoded/Inventory-Rollback-Plus). It preserves
the upstream inventory-backup and restoration workflow while adding hard separation between
DrakesCraft game modalities.

> This repository is not the original InventoryRollbackPlus project. It contains DrakesCraft-specific
> modifications maintained by [DrakesCraft Labs](https://github.com/SlimefunNewHorizons). See
> [Credits and upstream](#credits-and-upstream) for the original authors and project links.

## What this fork changes

The Drake fork currently adds:

- Modality-aware backups for Survival, Laboratory, Classic, SkyBlock and OneBlock.
- A restore flow organized as `player -> modality -> event type -> backup`.
- Filtering that prevents staff from accidentally restoring a backup from another modality.
- Protection for full-inventory restores and recovery-shulker extraction across modality groups.
- A dedicated `inventoryrollbackplus.restore.cross-group` permission for exceptional recoveries.
- A forced source-inventory snapshot before every world transition.
- A configurable five-second safety window for cross-modality travel.
- Movement cancellation during that safety window, leaving the live inventory and teleport untouched.
- Compatibility fallbacks for old backups whose modality was not stored explicitly.
- Regression coverage for modality classification, filtering and cross-group restore rules.

These changes are real server-side behavior, not documentation-only conventions. The enforcement is
implemented in the restore GUI, item extraction paths, inventory restoration and world-transition
listeners.

## Upstream features retained

InventoryRollbackPlus creates snapshots when a player joins, quits, dies, changes world or when a
staff member requests a force backup. A snapshot can contain:

- Main inventory and armor
- Ender chest
- Location
- Health and hunger
- Experience

The upstream project also provides tab completion, one-click inventory restoration, configurable
retention limits, YAML/MySQL storage support and an interactive recovery GUI.

## DrakesCraft restore workflow

Run:

```text
/irp restore <player>
```

The interface first asks for a modality. The next menu shows Death, Join, Quit, World Change and
Force Save categories, each filtered to the chosen modality. A backup from a different modality is
blocked by default even if it is reached through an older menu or direct interaction path.

Cross-group restoration should be reserved for trusted senior staff:

```text
inventoryrollbackplus.restore.cross-group
```

Do not grant `inventoryrollbackplus.*` to ordinary staff. Prefer the smallest set of permissions
required for their role.

## Commands

| Command | Purpose |
| --- | --- |
| `/irp restore <player>` | Open the modality-aware backup browser (numbered list when run from the console). |
| `/irp restore <player> <list\|latest\|#\|Xm> [--ender] [--force]` | Console/RCON restore without a GUI. Requires `inventoryrollbackplus.restore`. |
| `/irp restore pending` / `cancel-pending <player>` | Inspect or drop queued offline restores. |
| `/irp forcebackup <player>` | Create a manual player backup. |
| `/irp enable` | Enable backup processing. |
| `/irp disable` | Disable backup processing. |
| `/irp reload` | Reload the plugin configuration. |
| `/irp version` | Show build and attribution information. |

The aliases `/ir`, `/inventoryrollback` and `/inventoryrollbackplus` remain available for upstream
compatibility.

## Permissions

### Staff permissions

| Permission | Default | Purpose |
| --- | --- | --- |
| `inventoryrollbackplus.viewbackups` | OP | Browse backups without restoring them. Read-only in the GUI **and** in the console command: it cannot restore, queue an offline restore or cancel one. |
| `inventoryrollbackplus.restore` | OP | Restore inventory data from the recovery GUI or the CLI. Required for every mutating action. |
| `inventoryrollbackplus.restore.teleport` | OP | Teleport to a saved backup location. |
| `inventoryrollbackplus.restore.cross-group` | `false` | Bypass modality isolation for an exceptional recovery. Also required to use the `--force` flag. |
| `inventoryrollbackplus.forcebackup` | OP | Create a manual backup. |
| `inventoryrollbackplus.enable` | OP | Enable backup processing. |
| `inventoryrollbackplus.disable` | OP | Disable backup processing. |
| `inventoryrollbackplus.reload` | OP | Reload configuration. |
| `inventoryrollbackplus.adminalerts` | OP | Receive administrative backup alerts. |

### Player/event permissions

| Permission | Default | Purpose |
| --- | --- | --- |
| `inventoryrollbackplus.deathsave` | Everyone | Save a snapshot on death. |
| `inventoryrollbackplus.joinsave` | Everyone | Save a snapshot on join. |
| `inventoryrollbackplus.leavesave` | Everyone | Save a snapshot on quit. |
| `inventoryrollbackplus.worldchangesave` | Everyone | Save a snapshot on world change. |
| `inventoryrollbackplus.help` | Everyone | View command help. |
| `inventoryrollbackplus.version` | Everyone | View version information. |

## Building

Requirements:

- Java 21
- Maven 3.9+

Build and run the test suite with:

```bash
mvn clean verify
```

The compiled plugin is written to `target/`. Never reload InventoryRollbackPlus with PlugMan on a
production server; stage the JAR and activate it through a controlled restart.

## Credits and upstream

InventoryRollbackPlus Drake exists because of the work of the original projects and their authors:

- **danjono** — original author of
  [InventoryRollback](https://www.spigotmc.org/resources/inventory-rollback.48074/), the foundation of
  the recovery system and the `me.danjono.inventoryrollback` code retained in this project.
- **TechnicallyCoded** — author and maintainer of
  [InventoryRollbackPlus](https://github.com/TechnicallyCoded/Inventory-Rollback-Plus), which extended
  the original plugin and is the direct upstream of this fork.
- **InventoryRollbackPlus contributors** — contributors to the upstream implementation and its
  compatibility work.
- **DrakesCraft Labs / Jack** — modality isolation, transition safeguards, Drake-specific recovery
  workflow, regression tests, maintenance and branding in this fork.

Upstream release page: [InventoryRollbackPlus on Modrinth](https://modrinth.com/plugin/inventoryrollbackplus).
Issues specific to this fork should be reported to the DrakesCraft Labs repository rather than to the
upstream author unless they can be reproduced on an unmodified upstream build.

---

## 📄 License & Upstream Attribution

This project is a sovereign fork maintained by [**JackStar6677-1**](https://github.com/JackStar6677-1) under [**DrakesCraft Labs**](https://github.com/SlimefunNewHorizons).

- **Original Project:** Created by the upstream authors and the open-source community.
- **DrakesCraft Optimizations:** Modernized for Paper/Purpur 1.21.11+, Java 21, high concurrency, asynchronous safety, and exploit/duplication prevention.
- **Season 2 (`port-26x` branch):** built with Java 25 against Paper 26.2 and booted on the Paper 26.2-133 staging server (2026-10-11): the plugin enables, its self-tests pass (5/5) and the console commands `help`, `version`, `forcebackup all`, `reload` and `restore <player> list` work. No in-game restore with a real player has been tested on 26.2 yet, and production (Dallas) still runs the 1.21.11 build from `main`.
- **License:** Distributed under the original **GNU General Public License v3.0 (GPLv3)** (or original upstream license). See the [LICENSE](LICENSE) file for complete terms.
