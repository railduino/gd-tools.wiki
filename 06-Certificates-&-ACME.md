# Certificates & ACME

This page describes how TLS certificates for production hosts
are handled in gd-tools at a conceptual level.

It intentionally avoids command-level details and focuses on architecture,
responsibility boundaries, and operational consequences.

---

## What is ACME?

ACME stands for **Automatic Certificate Management Environment**.
It is a standardized protocol used to request, renew, and revoke TLS
certificates from a Certificate Authority (CA).

ACME defines *how* certificates are obtained. It does not define *where* or
*under which conditions* certificate requests should happen.

The most widely known ACME-based CA is **Let’s Encrypt**, which provides free and
automated TLS certificates and is commonly used in modern hosting environments.

gd-tools builds on **Let’s Encrypt** as its Certificate Authority and
uses the [Lego](https://github.com/go-acme/lego) ACME client library
for certificate issuance and renewal.

gd-tools uses DNS-01 challenges for certificate issuance.
Using DNS-based validation decouples certificate management from the runtime
state of production services and avoids dependencies on temporary HTTP
endpoints. This is particularly useful for hosts with multiple services, custom
routing, or restricted inbound access.

DNS-01 also allows certificates to be issued and renewed independently of the
availability of the production server itself.

---

## Certificate handling philosophy in gd-tools

gd-tools treats TLS certificates as **sensitive, generated artifacts**.

They are not considered runtime configuration and are never managed
interactively on production systems.

Instead, certificate handling follows a strict separation between
**development-time decisions** and **production-time usage**.

---

## Development system vs. production systems

### Development system

All interaction with ACME happens **only on the development system**.

This includes:

- Requesting new certificates
- Renewing existing certificates
- Deciding whether a certificate should exist
- Storing ACME account state and credentials

The development system is the **only component** that ever communicates with a
Certificate Authority.

---

### Production systems

Production systems:

- Never talk to a Certificate Authority
- Never perform ACME requests
- Never hold ACME credentials
- Only consume pre-generated certificate material

From the perspective of ACME, production systems are completely passive.

This reduces attack surface and eliminates the risk of accidental or repeated
certificate requests from production environments.

---

## Certificates as generated artifacts

Certificates are treated the same way as other generated artifacts in gd-tools:

- They are created intentionally
- They are stored locally as part of the modeled system state
- They are transferred explicitly to production systems
- They can be archived, restored, or removed in a controlled manner

At no point are certificates edited or regenerated ad-hoc on production systems.

---

## Operational consequences

This design has several practical consequences:

- ACME rate limits are easy to reason about and control
- Certificate behavior is deterministic and reproducible
- Production systems remain simple and predictable
- Certificate-related incidents are easier to diagnose and recover from

The cost of this approach is a small amount of additional discipline during
deployment, which is considered acceptable.

---

## Summary

gd-tools deliberately centralizes all ACME interaction on the development
system.

Production systems consume certificates as static artifacts and never interact
with Certificate Authorities directly.

This separation improves security, predictability, and long-term operability
and aligns certificate handling with the overall design philosophy of gd-tools.
