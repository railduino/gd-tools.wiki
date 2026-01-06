# Filesystem Layout

This chapter describes how gd-tools uses the filesystem on a target system.

The layout is intentionally strict and minimal.
Its purpose is to make systems predictable, rebuildable, and easy to back up.

This is optional reading, but highly recommended if you operate or migrate systems.

---

## Guiding Principles

gd-tools follows a few simple rules:

- configuration is minimal and reproducible
- binaries are few and explicit
- runtime data and user data are clearly separated
- backups contain only what cannot be regenerated

If a file does not need to be backed up, it should not be stored as data.

---

## /etc — System Configuration (Minimal)

gd-tools deliberately keeps `/etc` to a minimum.

First, the **mTLS-related material** is stored here:

- CA certificate
- server certificate
- server private key

Location:

`/etc/gd-tools/`

Apart from that, the only artifact that gd-tools itself creates, is:

`/etc/systemd/system/gd-tools.service`

This is required for the gd-tools agent to run and survive system reboots.

Reasoning:
- `/etc` is traditionally hand-edited
- gd-tools configuration is generated, not maintained manually
- limiting `/etc` reduces configuration drift

---

## /usr/local/bin — Executables (Very Small Surface)

gd-tools installs some binaries and scripts into `/usr/local/bin`:

- gd-tools (the agent, must be present)
- occ-'instance' (one `php occ` command per Nextcloud instance)
- wp-'instance' (one `php wp-cli `aommand per WordPress instance)
- bb.'task' (some BorgBackup commands mainly for backup control)

Guarantee:
- `gdt install` ensures all required binaries are present
- no runtime-generated executables appear later

This keeps the system PATH clean and auditable.

---

## /var/gd-tools — All Runtime Artefacts

All remaining artefacts managed by gd-tools live under a single root:

/var/gd-tools/

This directory is designed to grow over time.

It may be:
- located on the root filesystem
- mounted from a separate volume
- expanded later (e.g. Hetzner volume + resize2fs)

gd-tools treats `/var/gd-tools` as its operational universe.

---

## /var/gd-tools/logs — Centralized Logs

All log files of all managed services are written here:

/var/gd-tools/logs/

This includes:
- web applications
- PHP-FPM pools
- CMS instances
- auxiliary services

Properties:
- no logs outside this tree
- no logs in application directories
- easy to aggregate or forward later

This enables centralized log handling without guessing paths.

---

## /var/gd-tools/data — Persistent Data (Backups)

This directory contains **all data that must be backed up**:

/var/gd-tools/data/

Examples:
- CMS uploads
- MediaWiki files
- databases (logical dumps or SQLite files)
- certificates generated at runtime
- service-specific state

Definition:
- if it lives here, it is part of the backup
- if it does not live here, it can be regenerated

This rule is strict by design.

---

## What Is Not Backed Up

The following are intentionally excluded from backups:

- binaries
- generated configuration
- temporary files
- caches
- logs

All of these are reproducible via:
- gdt install
- gdt deploy
- gd-tools agent execution

---

## Why This Matters

This layout allows you to:

- rebuild a system from scratch
- restore only `/var/gd-tools/data`
- regenerate everything else automatically
- migrate between hosts without filesystem archaeology

It also makes storage decisions explicit:
- grow `/var/gd-tools`
- keep the rest small and static

---

## Summary

- /etc is minimal and reserved for mTLS
- /usr/local/bin contains only gd-tools binaries
- /var/gd-tools is the single operational root
- logs and data are clearly separated
- backups are unambiguous

This filesystem layout is a foundation for predictable operations.
