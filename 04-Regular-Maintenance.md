# Regular Maintenance

This page describes regular maintenance tasks when operating systems with
gd-tools.

Maintenance is not treated as a special case. It is an expected and routine
part of the lifecycle of every system managed with gd-tools.

---

## Maintenance as a normal operation

gd-tools assumes that systems are maintained continuously.

There is no distinction between “initial setup” and “later maintenance” in
terms of tooling or workflow. Maintenance follows the same principles as all
other changes:

- Changes are modeled on the development workstation
- Artifacts are generated from configuration
- Updates are applied through controlled deployment steps

This keeps maintenance predictable and reproducible.

---

## Typical maintenance activities

Regular maintenance tasks include, but are not limited to:

- Applying operating system updates
- Updating services and dependencies
- Renewing TLS certificates
- Rotating credentials and secrets
- Verifying backups and restore procedures
- Adjusting configuration to evolving requirements

None of these tasks require manual modification of production systems.

---

## How maintenance is performed

Maintenance always starts from the server root directory or a specific host
directory on the development workstation.

The typical pattern is:

1. Review the current configuration and state
2. Apply required changes to configuration or models
3. Regenerate artifacts if necessary
4. Deploy the changes to the production system
5. Verify the result

Running the same maintenance steps multiple times should be safe due to
idempotent command behavior.

---

## Avoiding configuration drift

Manual changes on production systems are explicitly discouraged.

Configuration drift introduces uncertainty and breaks reproducibility. If a
problem requires investigation on a production system, any resulting change
must be reflected back into the gd-tools configuration before being considered
complete.

The configuration model remains the single source of truth.

---

## Scheduling and cadence

gd-tools does not enforce a specific maintenance schedule.

Some tasks are performed frequently (for example updates or certificate
renewals), while others are triggered by events or policy decisions.

The important aspect is consistency: maintenance is expected, planned, and
repeatable — not reactive or exceptional.

---

## Failure handling during maintenance

Maintenance tasks may fail due to external factors such as network issues,
provider outages, or transient errors.

Because maintenance operations are idempotent, failed steps can usually be
re-run safely after the underlying issue is resolved.

Emergency fixes that bypass gd-tools are considered temporary measures and must
be reconciled with the configuration model afterward.

---

## Why this matters

Treating maintenance as a regular operation prevents systems from becoming
fragile or opaque over time.

By applying the same discipline to small changes as to major deployments,
gd-tools enables long-term operability and reduces the risk of unexpected
behavior during critical situations.
