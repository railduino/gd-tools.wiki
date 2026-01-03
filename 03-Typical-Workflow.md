# Typical Workflow

This page describes the typical workflow when managing systems with gd-tools.

The workflow is intentionally linear and repeatable. While individual steps may
be revisited, the overall structure remains stable across systems and over time.

---

## Overview

A typical gd-tools workflow consists of the following phases:

1. Setup
2. Deploy
3. Operate
4. Maintain
5. Evolve

Not every phase is active at all times, but all systems follow this lifecycle.

---

## 1. Setup

The workflow starts on the development workstation.

During the setup phase, a new production server is introduced to gd-tools. This
includes:

- Creating a new host directory
- Defining initial configuration
- Modeling services, domains, users, and resources
- Recording required secrets and credentials

The setup phase establishes the *desired model* of the system. No changes are
applied to the production server yet.

This phase is typically performed using the `gdt setup` command and related
subcommands.

---

## 2. Deploy

Deployment applies the modeled system state to the production server.

During this phase, gd-tools:

- Generates all required artifacts
- Transfers files to the production system
- Applies configuration changes
- Activates or updates services

Deployments are designed to be repeatable and idempotent. Running a deployment
multiple times with unchanged configuration should result in the same system
state.

The production server is treated as a target, not as a source of truth.

---

## 3. Operate

Once deployed, the system enters the operational phase.

During normal operation:

- Services run continuously on the production server
- Monitoring, logging, and backups are active
- No manual configuration changes are performed on the server

Operational stability relies on the fact that the deployed system reflects the
modeled configuration exactly.

If changes are required, they are made on the development workstation and then
deployed again.

---

## 4. Maintain

Maintenance is a regular and expected part of the lifecycle.

Typical maintenance tasks include:

- Applying security updates
- Renewing certificates
- Rotating secrets
- Verifying backups
- Adjusting configuration for changed requirements

Maintenance follows the same pattern as initial deployment: changes are modeled
first and then applied through controlled deployment steps.

There is no separate “maintenance mode” in gd-tools.

---

## 5. Evolve

Over time, systems evolve.

New services are added, existing services are modified, and obsolete components
are removed. Infrastructure changes, migrations, and restructuring are handled
within the same workflow.

Because configuration and state are versioned, evolution remains traceable and
reversible.

Rebuilding or migrating a system is treated as a normal operation, not an
exception.

---

## Iteration and repetition

The workflow is intentionally cyclic.

After the initial setup, most work consists of repeating the same steps with
incremental changes:

- Modify configuration
- Generate artifacts
- Deploy
- Observe and maintain

This repetition is a feature, not a limitation. It keeps the system predictable
and reduces operational risk.

---

## What this workflow avoids

The gd-tools workflow intentionally avoids:

- Ad-hoc changes on production systems
- One-off fixes without corresponding configuration changes
- Implicit state changes that cannot be reproduced
- Divergence between intended and actual system state

All meaningful changes pass through the same workflow, regardless of size.

---

## Relation to other documentation

This page provides the high-level structure.

Detailed behavior is described in the following sections:

- **Setup** for initializing and modeling systems
- **Deploy** for applying changes to production
- **Regular Maintenance** for ongoing operations
- **Core Concepts** for terminology and underlying principles

Understanding the workflow helps to place these topics in context.
