# The `basics` Command

This page documents the `gdt basics` command.

The purpose of `gdt basics` is to create or update the global gd-tools baseline
configuration stored in the gd-tools base directory.

It is typically one of the first commands you run after creating your
server root directory and setting `GD_TOOLS_BASE`. In most cases,
it will be executed only once.

---

## Purpose

`gdt basics` manages a small set of global defaults that are reused across hosts and
services. These values are not host-specific.

Typical examples include:

- Company / organisation name (used for UI text and service branding)
- Sysadmin contact email (used for support references)
- Help URL (for user-facing systems such as webmail)
- Timezone, language, and region defaults
- A DNS TTL default used by gd-tools when generating DNS-related data

---

## Execution context

The `gdt basics` command must be executed from within the gd-tools base directory
context.

It requires `GD_TOOLS_BASE` to be set and will refuse to run outside this base
path.

---

## State file

`gdt basics` reads and writes a JSON file in the base directory named `basics.json`

If the file does not exist yet, gd-tools generates sensible defaults based on
local system information.

---

## Default values

When `basics.json` does not exist, the command initializes values as follows:

- Company: a built-in default ("My Company")
- Sysadmin: derived from the local system, based on Git credentials, if available
- Help URL: defaults to `mailto:<sysadmin>`
- Timezone: derived from the local system (the development machine)
- Language / Region: also derived from the local system
- DNS TTL (time-to-live): `defaults to 3600 (one hour)

These defaults are meant to provide a usable baseline without requiring any
parameters.

---

## Options

The command accepts the following options. Each option overwrites the value in
`basics.json` when provided.

--company
  Name of your organisation.

--sysadmin
  System administrator email address.

--help-url
  Support URL, e.g. a website or mailto link, used in user-facing contexts.

--timezone
  Timezone, e.g. Europe/Berlin.

--language
  Language code, e.g. de.

--region
  Region code, e.g. DE.

--reg-ttl
  Regular DNS TTL (in seconds), used as default cache time.

The command also supports the global flags:

--verbose
--dry

---

## Typical usage

Initialize `basics.json` with defaults (creates the file if missing):

gdt basics

Set or update individual fields:

```bash
gdt basics --company "Example Ltd" --sysadmin "admin@example.com"
gdt basics --timezone "Europe/Berlin" --language "de" --region "DE"
gdt basics --help-url "https://help.example.com"
gdt basics --reg-ttl 3600
```

---

## Notes

- `gdt basics` does not touch production systems.
- `gdt basics` does not create hosts or modify host directories.
- `gdt basics` only manages the global baseline file in the gd-tools base directory.

---

## Summary

The `gdt basics` command defines global defaults for gd-tools in a single JSON file
inside the gd-tools base directory.

It is safe to run repeatedly and serves as the foundation for consistent and
reproducible configuration across multiple hosts.
