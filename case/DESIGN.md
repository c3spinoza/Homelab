# Homelab Design Doc

## Overview

A home server and NAS built from mostly salvaged hardware, running Debian 13 with Cockpit for management and Tailscale for remote access. See `README.md` for the hardware list.

## Case

The storage enclosure is 3D printed. The case design lives in `Case/` (FreeCAD source `Case.FCStd`, with backups `Case.20260809-204900.FCBak` and the `Case.20260809-204900/` folder).

### Printed Parts and Sources

| Part | File | Source |
|------|------|--------|
| 4-bay 3.5" HDD cage | `Case/HDD Cage 4 Bay - Open Back.stl` | [Printables: 4 Bay 3.5" HDD Cage](https://www.printables.com/model/775680-4-bay-35-hdd-cage) |
| 3.5" HDD caddy | `Case/HDD Caddy.stl` | [Printables: 3.5" Generic HDD Caddy](https://www.printables.com/model/40826-35-generic-hdd-caddy) |

The HDD cage and caddies are third-party designs downloaded from Printables. The files in `Case/` are the STL exports used for printing; any modifications made in FreeCAD are reflected in `Case.FCStd`.

## Open Items

- Confirm the caddy STL is the exact model downloaded from the link above, or note any modifications.
- Add print settings (material, layer height, infill, supports) used for each part.
- Record the license of each Printables model and confirm it permits personal use and any modifications.
