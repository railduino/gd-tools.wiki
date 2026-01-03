# Core Concepts

This page introduces the core concepts used throughout gd-tools.

These concepts form a shared vocabulary. They are referenced implicitly in
commands, configuration, and documentation. Understanding them helps to reason
about system behavior and workflows, but they are not required to get started.

---

## Development workstation and production systems

gd-tools enforces a strict separation between development and production.

The **development workstation** is where gd-tools is installed and executed.
All configuration, modeling, and generation happens there.

**Production systems** are treated as execution targets. They receive generated
artifacts and commands, but they are not used as sources of truth.

This separation is intentional and central to reproducibility and safety.

---

## Server root directory

The *server root directory* is a directory on the development workstation that
contains all managed production servers.

It defines the top-level working context for gd-tools and is the authoritative
source of truth for infrastructure state.

Typical examples are:

    /home/gd-servers
    ~/gd-servers

The exact location is not important. Consistency is.

---

## Hosts

Each production server is represented by a subdirectory within the server root
directory.

Such a subdirectory is called a *host*.

A host directory contains all configuration, generated artifacts, and state
required to provision and operate exactly one production system.

Most `gdt` commands operate within a host directory and apply only to that
specific server.

---

## Working directory context

gd-tools commands derive context from the current working directory.

- Commands executed from a **host directory** typically operate on a single
  production server.
- Commands executed from the **server root directory** may create, list, or
  coordinate multiple hosts.

This explicit context avoids global flags and implicit targeting.

---

## Declarative configuration

gd-tools uses declarative configuration.

Instead of issuing imperative commands that describe *how* to change a system,
configuration describes *what* the desired system state should be.

From this configuration, gd-tools generates all required artifacts and actions.

Declarative configuration is stored on the development workstation and versioned
along with the server root directory.

---

## Generated artifacts

All files managed or deployed by gd-tools are **generated artifacts**.

Examples include configuration files, service definitions, and supporting data
files.

Generated artifacts are not edited manually. Manual changes are considered
configuration drift and will be overwritten by subsequent runs.

The source of truth is always the declarative configuration from which artifacts
are generated.

---

## Idempotency

gd-tools commands are designed to be idempotent.

Running the same command multiple times with unchanged configuration should
result in the same system state.

Idempotency allows commands to be re-run safely and simplifies recovery,
debugging, and automation.

---

## Secrets and sensitive data

Secrets and credentials are treated as first-class data.

They are stored within the server root directory and are therefore part of the
authoritative infrastructure state.

For this reason, the server root directory must be protected and stored in a
private repository. Public publication is explicitly unsupported.

---

## Why these concepts matter

These concepts define how gd-tools is structured and why it behaves the way it
does.

They are intentionally simple, but they impose discipline. That discipline is
what enables reproducibility, clarity, and long-term operability.

When in doubt, refer back to these concepts rather than relying on implicit
behavior or assumptions.
