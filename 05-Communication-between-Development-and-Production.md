# Communication between Development and Production

This page explains how gd-tools separates development and production, and how
both sides communicate in a controlled and secure manner.

Understanding this separation is essential before working with deployment
commands.

---

## Two distinct roles

gd-tools operates with a strict distinction between two environments:

- **Development workstation**
- **Production host**

Each environment has a clearly defined responsibility.

---

## Development workstation

The development workstation is where all configuration, modeling, and planning
takes place.

On the development workstation:

- Configuration files are created and modified
- Secrets and credentials are managed
- Artifacts are generated
- Deployment requests are prepared

Only the `gdt` binary is used on the development workstation.

The development workstation never executes production logic locally and never
directly modifies the production system.

---

## Production host

The production host is the system that runs the actual services.

On the production host:

- Services are installed and executed
- System packages are managed
- Configuration is applied
- State transitions are performed

Only the `gd-tools` binary is used on the production host.

The production host does not perform modeling or configuration decisions on its
own.

---

## Communication model

Communication between development and production is explicit and intentional.

The development workstation sends **requests** to the production host.
The production host executes those requests and returns **results**.

There is no implicit synchronization and no shared mutable state.

The production host never contacts the development workstation on its own.

---

## Mutual TLS (mTLS)

All communication between `gdt` (development) and `gd-tools` (production) is
secured using mutual TLS (mTLS).

For each production host, a **dedicated Certificate Authority (CA)** is created
on the development workstation.

This CA is used to:

- Issue certificates for secure communication
- Establish mutual trust between development and production
- Scope trust explicitly to a single host

The CA material is transferred securely to the production host during setup,
typically using SSH / SCP.

---

## Agent service on the production host

On the production host, `gd-tools` runs as a **system service** managed via
`systemctl`.

This agent:

- Listens for authenticated requests from the development workstation
- Executes requested operations locally
- Enforces the defined trust and permission boundaries

The agent does not accept unauthenticated connections and does not expose
management interfaces beyond the mTLS-secured channel.

---

## Minimal knowledge on the production host

A core design principle of gd-tools is that the production host has **minimal
knowledge** about the overall system configuration and external integrations.

The production host:

- Does not store API tokens for external providers
- Does not manage DNS credentials
- Does not perform certificate issuance logic
- Does not make infrastructure or modeling decisions

Its responsibility is limited to applying validated requests received from the
development workstation.

---

## External integrations on the development workstation

Operations that require sensitive credentials or broad permissions are handled
exclusively on the development workstation.

This includes, for example:

- DNS management via provider APIs
- ACME certificate issuance using DNS-01 challenges
- Interaction with cloud provider control planes
- Generation and handling of sensitive secrets

The resulting artifacts (such as certificates or configuration data) are then
transferred to the production host in a controlled and minimal form.

---

## Security implications

This approach significantly reduces the attack surface of the production host.

Even if a production system is compromised:

- External provider credentials are not exposed
- DNS zones cannot be modified
- Certificate issuance cannot be abused
- Control over other systems is not implied

Trust and authority remain anchored on the development workstation.

---

## Intentional asymmetry

The asymmetry between development and production is intentional.

The development workstation is trusted to *decide*.
The production host is trusted to *execute*.

This distinction keeps systems inspectable, limits blast radius, and makes
security properties easier to reason about over time.

---

## Why this matters

This separation provides several important guarantees:

- Production systems cannot be changed accidentally
- All changes are intentional and traceable
- Trust is explicit and scoped per host
- Development and production concerns do not leak into each other
- Re-running operations remains safe and predictable

Security and discipline are enforced by the communication model itself, not by
convention.

---

## Relation to the workflow

Setup and update commands prepare configuration and state on the development
workstation.

Deploy commands transmit this intent to the production host, where it is
validated and applied by the agent.

Understanding this boundary makes the deployment process easier to reason
about, debug, and operate securely.
