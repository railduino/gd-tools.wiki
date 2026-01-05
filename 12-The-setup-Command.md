# The setup Command

This page describes the `gdt setup` command.

Before going into details, it is useful to place `gdt setup` in the overall
gd-tools workflow.

Some commands are typically executed only once on a development workstation,
such as `gdt basics` and `gdt bash`. They establish a global baseline and local
convenience features.

The `gdt setup` command is usually executed once per production host. It creates
the initial host model and directory structure but does not yet modify the
production system. Setup is a modeling step.

Subsequent changes and updates are then applied incrementally using commands
such as `gdt deploy` and `gdt account`, which will be run repeatedly over the
lifetime of a host.

---

## Purpose

The `gdt setup` command introduces a new host to gd-tools.

It establishes:

- A new host directory
- Initial configuration and metadata
- Provider-specific assumptions
- Baseline infrastructure parameters

After setup, the host is known to gd-tools and can be deployed and maintained
using the regular workflow.

---

## Usage

    gdt setup [options] <host> <domain>

Where:

- `<host>` is the local identifier for the production server  
- `<domain>` is the primary domain associated with that server

Both values are used to derive directory names, configuration defaults, and
service identifiers.

---

## Execution context

The `gdt setup` command is executed from the **server root directory**.
It creates a new subdirectory for the specified host.

The setup command is intended to be executed only once per host to create the
initial configuration and directory structure.
If changes to the configuration created by setup are required at a later point,
use the `gdt update` command instead.

---

## Options

### `--verbose`

Enable extended diagnostic output.

This option is intended for debugging and development and may produce
implementation-specific information.

---

### `--dry`

Display planned actions without executing them.

Dry-run mode is supported wherever possible and allows inspection of generated
artifacts and decisions before committing to a setup.

---

### `--hetzner-volume <size>`

Provision and model a Hetzner Cloud Volume for `/var/gd-tools`.

This option records the intent to attach and use a dedicated volume for
persistent data. The actual creation and attachment happen during deployment.

This option is specific to the Hetzner reference environment.

---

### `--raid-device <device>`

Configure a RAID device (for example `/dev/md0`) as the backing storage for
`/var/gd-tools`.

This option is intended for environments where local RAID is preferred over
cloud-managed volumes.

---

### `--swap-size <size>`

Define the desired swap size for the production server.

Example values:

    4G
    8G

A value of `0` disables swap configuration.

---

### `--dmarc <level>`

Set the default DMARC policy for mail domains associated with this host.

Supported values include:

- `relaxed`
- `strict`
- `medium` (default)

The chosen level is used as a baseline and can be refined later.

---

### `--company <name>`

Specify a human-readable company or organization name.

This value is used in generated service configuration, for example in webmail
or support pages.

---

### `--help-url <url>`

Specify a support or help URL for this server.

This URL may be exposed in generated services or user-facing pages.

---

## DNS management

DNS management is handled entirely on the development system.

gd-tools integrates the Hetzner Cloud API and the IONOS DNS API to manage DNS
records as part of the modeled configuration. All DNS-related decisions and API
interactions happen during development.

API credentials are stored only on the development system and are never
transferred to or required on production hosts.

---

### `--hetzner-dns <token>`

Configure DNS management using the Hetzner Cloud DNS API.

---

### `--ionos-dns <token>`

Configure DNS management using the IONOS DNS API.

---

## What setup does *not* do

The setup command intentionally does not:

- Modify the production server
- Apply configuration remotely
- Start or restart services
- Perform deployment actions

All changes to the production system happen during the deploy phase.

---

## Relation to other commands

- **[Setup](12-The-setup-Command)** (this page) initializes the host model  
- **[Deploy](13-The-deploy-Command)** applies the model to production  
- **[Regular Maintenance](04-Regular-Maintenance)** evolves and maintains the model over time
