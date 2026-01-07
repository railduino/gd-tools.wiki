# Your first production server

This page describes the initial preparation for managing your first production
server with gd-tools.

Before any setup or deployment commands are executed, gd-tools assumes a common
root directory that holds all server-specific configuration and state.

---

## The server root directory

All servers managed by gd-tools live under a single directory on your
development workstation.

This directory is referred to as the *server root directory*.
It has to be created manually, gd-tools does not create it for you.

You are free to choose its location. A common choice is:

    /home/gd-servers

or, on macOS:

    ~/gd-servers

The exact path is not important. What matters is that this directory forms the
top-level context for all gd-tools server operations.

To make this context explicit and to prevent accidental execution in the wrong
location, the environment variable `GD_TOOLS_BASE` must be set to this directory.

gd-tools uses this variable as a safety guard. Commands that operate across
multiple servers verify that `GD_TOOLS_BASE` is defined and that the current
working directory is located within this base path before proceeding.

---

## Hosts and directory structure

Each production server is represented by its own subdirectory within the server
root directory.

These subdirectories are referred to as *hosts*.

A typical layout looks like this:

    /home/gd-servers/
      ├─ host-a/
      ├─ host-b/
      └─ host-c/

Most `gdt` commands are executed **from within a specific host directory** and
operate on exactly one production server at a time.

Some commands, however, are designed to operate across hosts or initialize new
hosts and are therefore executed from the **server root directory** itself.

The required working directory depends on the command and is documented where
relevant.

---

## Why a single root directory

The server root directory serves several purposes:

- It groups all managed production servers in one place
- It provides a stable context for gd-tools commands
- It defines the scope for host-specific and cross-host operations
- It contains all declarative configuration, generated artifacts, and secrets

By explicitly separating the root directory from individual host directories,
gd-tools avoids implicit global state while still allowing coordinated
operations.

---

## Backup and version control

The server root directory **must be backed up**.

It contains:

- Declarative configuration
- Generated artifacts
- **Secrets and credentials required for provisioning and deployment**
- Host-specific state required for reproducible systems

For this reason, the server root directory **must be stored in a private
repository**.

A common and recommended approach is to use a **private Git repository**, for
example on GitHub. This provides:

- Version history of configuration and secret changes
- Reviewability of modifications
- An off-site backup independent of the production servers

Access to this repository must be strictly limited, as it represents the
authoritative source of truth for your infrastructure.

---

## Creating the server root directory

Create the directory on your development workstation:

    mkdir -p /home/gd-servers
    cd /home/gd-servers

From this point on, this directory becomes the root context for managing
production servers with gd-tools.

To make this context explicit and to prevent accidental execution in the wrong
location, the environment variable `GD_TOOLS_BASE` must be set to this path,
ideally in your shell profile.

Once the base directory is in place, you should initialize the global gd-tools
baseline configuration using the **[gdt basics](10-The-basics-Command)** command.
This defines shared defaults such as organisation details, contact information,
and regional settings that apply across all managed servers.

---

## The `downloads.json` file and its lifecycle

gd-tools uses a downloads catalog file named `downloads.json` in the server root directory.
At bootstrap time, `gdt basics` creates a default if the file does not exist yet.
After that, `downloads.json` becomes a host-local artifact.

System software is managed through the operating system’s package manager or vendor repositories.
Application software, however, is often distributed as archives that must be downloaded, verified, and unpacked manually.
And `downloads.json` exists to handle this difference.
It defines the exact sources and checksums for application-level software
and provides a reproducible update mechanism independent of the OS package lifecycle.

Important:
- `downloads.json` is allowed to evolve over time per host
- changes are not applied to all production hosts automatically by updating gdt
- to keep deployments reproducible, applying a changed `downloads.json` requires an explicit action

To import a curated `downloads.json` into the current host directory, run:

    gdt update --downloads

This makes the change explicit and keeps the host idempotent:
- the host keeps its current downloads.json until you explicitly update it
- upgrading gdt itself never changes pinned software versions

---

## Setting up your first host

With the server root directory in place and filled, you can now initialize
your first production server.

This is done using the **[gdt setup](11-The-setup-Command)** command.

The setup process creates a new host subdirectory and populates it with the
initial configuration and structure. It does not modify the production server
yet.

Before running `gdt setup`, it is important to understand that gd-tools makes a
number of deliberate assumptions about the role and baseline capabilities of a
production server.

At its core, a gd-tools managed host is expected to be a general-purpose web and
mail server. This includes a classic LAMP-style web stack, complemented by a
mail subsystem (Postfix, Dovecot, and a webmail frontend) and a backup strategy
based on Borg.

These components are not optional add-ons but form the foundational service
layer that gd-tools builds upon. The setup process assumes that this baseline
is desired and models the server accordingly.

The exact scope, configuration, and integration of these components are defined
in more detail during `gdt setup` and in the corresponding command
documentation.

---

## Important notes

- Most `gdt` commands are executed from within a host directory
- Some commands are intentionally executed from the server root directory
- Always verify the expected working directory before running a command
- Keep the entire server root directory under regular, secure backup

The server root directory is the authoritative source of truth for all managed
production servers.

---

## Next steps

- Continue with **[The setup Command](11-The-setup-Command)** to initialize a host definition
- Proceed to **[Workflow](03-Typical-Workflow)** to see how setup, install, and deploy fit together
- Learn about **[Core Concepts](90-Core-Concepts)** to understand how gd-tools models state
