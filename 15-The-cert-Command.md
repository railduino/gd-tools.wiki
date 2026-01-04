# Cert

This page documents the `cert` command in gd-tools.

The `cert` command manages certificate files only.
It never issues certificates, never renews certificates,
and never interacts with ACME providers.

All ACME-related decisions are made elsewhere in the gd-tools workflow.

---

## Scope

The `cert` command is responsible for:

- inspecting existing certificate files
- managing certificate directories on disk
- archiving and restoring certificate material
- cleaning up obsolete certificate archives
- synchronizing certificates to production systems

All operations are filesystem-based.

---

## Execution context

Most `cert` subcommands are host-local.
They must be executed from within a host directory,
identified by the presence of a config.json file.

The `list` subcommand is an exception and may also be executed
from the gd-tools base directory to scan multiple hosts.

---

## Safety model

The `cert` command follows a defensive safety model:

- no ACME interaction
- no implicit renewals
- no automatic deletion of active certificates
- destructive operations require explicit intent
- reversible operations are preferred over hard deletion

This ensures predictable and recoverable certificate handling.

---

## cert list

`gdt cert list`

Lists certificates found below the current directory.

When run from the base directory, all hosts are scanned.
When run from a host directory, only that host is scanned.

This command is read-only.

---

## cert archive

`gdt cert archive <domain>`

Moves the active certificate directory for a domain
into an archive location:

acme-certs-archive/<domain>-<timestamp>/

This operation is host-local, reversible, and does not interact with ACME.

---

## cert restore

`gdt cert restore <domain>`

Restores the latest archived certificate for a domain
back into the active certificate directory.

Restore is refused if an active certificate directory
already exists.

---

## cert cleanup

`gdt cert cleanup`

Removes obsolete certificate archives.

By default, cleanup only shows what would be removed.
Actual deletion requires the explicit --force flag.

Active certificates are never affected.

---

## cert sync

`gdt cert sync`

Synchronizes active certificates from the host directory
to the production system.

This command uses rsync and always applies --delete.

Certificates are synchronized to:

/var/gd-tools/data/certs

---

## What this command does not do

The `cert` command does not:

- issue certificates
- renew certificates
- decide certificate policy
- modify production services
- communicate with Certificate Authorities

All certificate issuance and renewal decisions
belong to the deploy phase.

---

## Summary

The `cert` command provides explicit, reversible,
filesystem-level management of certificate material.

It is designed to be safe, predictable,
and suitable for long-term operation.
