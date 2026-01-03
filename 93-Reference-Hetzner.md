# Reference Environment: Hetzner

This page describes the reference environment used by gd-tools.

A reference environment is not a hard requirement. It defines a concrete,
well-tested baseline that influences defaults, integrations, and assumptions
throughout the system.

For gd-tools, this reference environment is based on infrastructure provided by
Hetzner.

---

## Why a reference environment

gd-tools is intentionally opinionated.

Rather than abstracting all providers behind generic interfaces, gd-tools is
designed around a concrete operational setup that reflects real-world usage.
This reduces complexity, avoids leaky abstractions, and keeps the system
inspectable.

Hetzner is used as the primary reference environment because it provides a
consistent set of services that work well together for self-hosted
infrastructure.

---

## Compute: virtual servers

Production systems are assumed to run on virtual machines.

In the reference setup, these machines are provisioned as **Hetzner Cloud
servers**.

Characteristics of this model include:

- Full control over the operating system
- Direct access via SSH
- No dependency on proprietary guest agents
- Predictable networking and storage behavior

gd-tools does not assume autoscaling, ephemeral instances, or dynamic node
replacement.

---

## DNS management

DNS is treated as an integral part of system provisioning.

In the reference environment, DNS records are managed via the **Hetzner Cloud
DNS API**.

This allows gd-tools to:

- Create and update DNS records declaratively
- Integrate DNS changes into setup and deployment workflows
- Avoid manual DNS configuration steps

DNS management is modeled explicitly and versioned as part of the server state.

---

## Backups

Reliable off-site backups are a first-class concern.

In the reference environment, backups are stored on **Hetzner Storage Boxes**.

This setup provides:

- Independent storage outside the production server
- Simple, robust access via SSH
- Compatibility with established backup tools and workflows

Backup configuration is treated as part of the system model and is expected to
be reproducible.

---

## Networking assumptions

The reference environment assumes:

- Public IPv4 and IPv6 connectivity
- Direct inbound access to services
- No mandatory overlay or software-defined networking

Firewalling and access control are handled explicitly at the system level rather
than implicitly by the provider.

---

## What this does *not* imply

Using Hetzner as a reference environment does **not** mean that gd-tools:

- Only works on Hetzner infrastructure
- Requires proprietary Hetzner features
- Cannot be adapted to other providers

Other environments can be supported by replacing or extending provider-specific
components.

However, Hetzner remains the best-tested and most thoroughly documented setup.

---

## Adapting to other environments

When using a different provider, the following areas typically need attention:

- DNS APIs and authentication
- Backup storage endpoints
- Networking and firewall behavior
- Provisioning assumptions

gd-tools does not attempt to hide these differences behind a universal abstraction
layer. Instead, adaptations are expected to be explicit and intentional.

---

## Why this matters

By documenting a concrete reference environment, gd-tools avoids vague promises
of universality.

The result is a system that is predictable, inspectable, and grounded in actual
operational practice — while still leaving room for adaptation where required.
