# Welcome to the gd-tools documentation.

This wiki is the primary source of documentation for **gd-tools** — a pragmatic
Go toolchain for building, provisioning, and operating self-hosted
infrastructure.

If you are new to gd-tools, this is where to begin.

---

## Why the name “gd-tools”?

The name **gd-tools** is short for *Go Deployment Tools* — as you probably
guessed.

The abbreviation is intentional. gd-tools is meant to be concise, direct, and
practical, much like the toolchain itself. It does not try to brand a grand
framework or a platform, but a focused set of tools built in Go for deploying
and operating systems in a controlled way.

As a practical side effect, the command name `gdt` is currently unused on a
standard Ubuntu system. This makes it short, unambiguous, and easy to type —
without colliding with existing system tools.

If the name feels slightly understated, that is by design.

---

## Start here

➡️ **[Installation & Bootstrap](01-Installation-&-Bootstrap)**  
Install gd-tools on your development workstation and understand the basic
bootstrap model.

---

## For a deep insight into the rationale behind gd-tools check out

After installation, the following pages provide the conceptual foundation:

- **Design Goals**  
  The guiding principles behind gd-tools and the trade-offs it makes.

- **Non-Goals**  
  What gd-tools explicitly does *not* try to solve.

- **Core Concepts**  
  Key ideas such as Dev vs Prod, generated artifacts, and idempotency.

- **Workflow**  
  The typical lifecycle from setup to deployment and updates.

---

## Reference environment

gd-tools is opinionated and optimized around a well-defined reference setup:

- **Reference Environment: Hetzner**  
  Assumptions and integrations based on Hetzner Cloud, DNS API, and Storage Box
  backups.

Other environments can be supported, but Hetzner serves as the primary baseline.

---

## About this documentation

This wiki is intended to be:

- Explicit rather than exhaustive
- Conceptual rather than procedural
- Stable over time

Details that change frequently are kept out of the documentation where possible.
The focus is on explaining *why* things work the way they do, not just *how*.

---

## Scope

This documentation covers:

- Architecture and design decisions
- Concepts and workflows
- Supported environments and assumptions

It does not aim to be a step-by-step tutorial for every possible setup.

---

If something feels unclear or incomplete, that usually means the documentation
needs improvement — not that you missed something.
