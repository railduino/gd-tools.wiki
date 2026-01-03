# Design Goals

This page describes the design goals that guide the development of gd-tools.

These goals are not marketing statements. They document intentional decisions
and trade-offs that shape how gd-tools works and why it behaves the way it does.

Understanding these goals helps to interpret the system correctly and avoids
misaligned expectations.

---

## Predictability over magic

gd-tools favors predictable behavior over implicit automation.

Actions should be understandable by reading configuration and code, not by
guessing hidden side effects. There are no implicit defaults that significantly
change behavior without being visible in configuration or documentation.

If something happens, it should be possible to explain *why* it happened.

---

## Explicit models over implicit state

gd-tools models systems explicitly.

Configuration, state, and relationships are represented in structured,
typed data rather than inferred from the environment or reconstructed from
existing system state.

This reduces ambiguity and makes the system easier to reason about, debug, and
reproduce.

---

## Generated artifacts, never hand-edited

All files deployed or managed by gd-tools are generated artifacts.

Manual edits to generated files are considered configuration drift and are not
part of the supported workflow. Changes must be made at the model or
configuration level and then regenerated.

This ensures that systems remain reproducible and that changes are intentional
and reviewable.

---

## Separation of development and production

gd-tools enforces a clear separation between development and production.

All planning, configuration, and generation happens on the development
workstation. Production systems are treated as execution targets, not as places
where decisions are made.

This separation reduces risk, improves reproducibility, and enables proper
version control and review of changes.

---

## Minimal moving parts

gd-tools aims to minimize the number of required components.

It avoids large frameworks, runtime dependencies, and layered abstractions where
possible. Each component should have a clear purpose and be replaceable without
affecting unrelated parts of the system.

Complexity is not eliminated, but it is made explicit and localized.

---

## Long-term operability over short-term convenience

gd-tools is designed for systems that are operated over years, not hours.

Decisions favor maintainability, clarity, and auditability over quick setup or
short-term convenience. Tasks that happen rarely but are critical (recovery,
migration, rebuild) are treated as first-class concerns.

The system should remain understandable even after long periods without active
changes.

---

## Opinionated by design

gd-tools is intentionally opinionated.

It encodes assumptions about workflows, environments, and operational practices
that are based on real-world usage. These opinions reduce configuration overhead
and ambiguity but may not fit every use case.

The goal is not universal applicability, but a coherent and well-defined system
that can be adapted where necessary.

---

## Scope of these goals

These design goals guide:

- Architectural decisions
- Command behavior
- Configuration modeling
- Documentation structure

They do not prescribe specific technologies or providers unless explicitly
documented elsewhere.

If a proposed change conflicts with these goals, the conflict should be
considered carefully rather than worked around implicitly.
