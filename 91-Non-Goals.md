# Non-Goals

This page documents what gd-tools intentionally does *not* aim to be.

These non-goals are as important as the design goals themselves. They define the
boundaries of the system and clarify which expectations are intentionally not
met.

gd-tools is designed to solve a specific class of problems well. Problems
outside this scope are left to other tools or explicit extensions.

---

## Not a general-purpose automation framework

gd-tools is not intended to be a universal automation or orchestration framework.

It does not aim to replace tools like Ansible, Terraform, or generic
configuration management systems. It focuses on a narrower, well-defined
workflow centered around reproducible system provisioning and long-term
operation.

---

## Not a one-click deployment tool

gd-tools does not optimize for minimal initial effort.

It intentionally avoids "one-click" or "zero-configuration" deployments that
hide complexity behind defaults. Initial setup may require more explicit input,
but the resulting system is easier to understand, audit, and maintain.

---

## Not interactive by default

gd-tools avoids interactive prompts during normal operation.

Commands are designed to be scriptable and deterministic. Interactive behavior,
where present, is limited to explicit setup or initialization steps and is not
part of the regular workflow.

---

## Not driven by existing system state

gd-tools does not attempt to infer configuration from an existing production
system.

Production systems are not treated as sources of truth. State is modeled and
stored explicitly on the development workstation and then applied to production
targets.

Reverse-engineering or adopting unmanaged systems is intentionally out of scope.

---

## Not container-centric

gd-tools does not require containerization.

While containers may be used where appropriate, they are not a foundational
assumption. Services may run directly on the host system if this better serves
operability, clarity, or performance.

---

## Not a hosted service or SaaS

gd-tools is not a hosted platform.

There is no central service, control plane, or external dependency required to
use gd-tools. All logic runs locally on the development workstation and targets
systems you control.

---

## Not designed for multi-tenant environments

gd-tools is not optimized for large-scale, multi-tenant infrastructures.

It targets self-hosted environments where the operator has full control over
systems and configuration. Scaling across hundreds or thousands of independent
tenants is outside its intended scope.

---

## Not abstracting away operational responsibility

gd-tools does not attempt to eliminate operational responsibility.

Operators are expected to understand the systems they manage. gd-tools assists
with modeling, generation, and execution, but it does not replace operational
knowledge or decision-making.

---

## Why these non-goals matter

By explicitly stating these non-goals, gd-tools avoids gradual scope creep and
conflicting expectations.

Features that violate these boundaries are unlikely to be accepted, even if
they appear convenient in the short term.

The result is a system that remains coherent, inspectable, and maintainable
over time.
