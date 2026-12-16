---
name: kanz-minecraft-servers
description: >-
  Use when the user asks about their KANZ Hosting Minecraft servers or
  invoices: status, crashes, console, files, plugins, mods, modpacks, maps,
  worlds, players, backups, schedules or billing.
---

# KANZ Hosting Minecraft servers

1. Call `list_servers` first. Every other server tool needs a server id from it.
2. To find out why a server crashed or will not start, read `console_log` (and log files with `read_file`) before changing anything.
3. Before any change (power, installing or removing add-ons, editing files or properties, players, restoring a backup), say exactly what will happen and get the user's confirmation. Offer `create_backup` before big changes.
4. For plugins and mods use `search_addons` then `install_addon`. The panel picks the build for the server's platform. Restart with `power` afterwards when needed.
5. Long jobs (modpacks, maps, version changes) return a job. Check it with `job_status`.
6. `list_invoices` and `get_invoice` are read-only. To pay, give the user the payment link from the invoice. Never ask for or handle passwords or card details.
