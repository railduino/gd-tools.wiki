# Best Practices

This page describes practical conventions and habits that have proven useful
when working with gd-tools in day-to-day operation.

The practices described here are not required and are not enforced by gd-tools.
They reflect how gd-tools is used by its author and are meant as guidance and
inspiration rather than strict rules.

You can adopt all, some, or none of them.

---

## General philosophy

gd-tools is designed to be explicit, predictable, and inspectable. The same
principles apply to the surrounding workflow.

Small, consistent habits reduce cognitive load, prevent mistakes, and make
infrastructure work calmer and more repeatable.

---

## Environment variables

Set the GD_TOOLS_BASE environment variable permanently in your shell profile.

This avoids ambiguity about the current working context and prevents accidental
execution of commands outside the intended directory structure.

Using a fixed, well-known base directory has proven more robust than relying on
relative paths or ad-hoc navigation.

---

## Shell setup

Use a shell environment that makes context visible.

Typical examples include:

- a prompt that shows the current directory clearly
- explicit directory changes instead of deep relative paths
- avoiding overly complex shell logic around gd-tools commands

gd-tools is designed to be used deliberately, not hidden behind layers of
automation.

---

## SSH and authentication

Use an ssh-agent for all interactions with production hosts.

Keeping SSH keys unlocked via an agent (for example using keychain or a
systemd user agent) avoids repeated passphrase prompts and reduces the risk of
workarounds such as temporary key copies or insecure key storage.

gd-tools assumes passwordless SSH access based on keys.

---

## Directory layout

Keep all managed servers under a single server root directory.

Each production host should have its own subdirectory with a clear and stable
name, typically matching its DNS name.

Avoid spreading host directories across different locations. A single, coherent
tree makes navigation, backup, and version control simpler.

---

## Version control discipline

Treat the server root directory as a version-controlled workspace.

Using a private Git repository for this directory has proven effective. It
provides history, traceability, and a clear record of intentional changes.

gd-tools deliberately keeps secrets in this repository. This is a conscious
design decision that trades distribution convenience for local clarity and
control.

Protect the repository accordingly.

---

## Command execution habits

Prefer explicit command execution over wrapper scripts.

Typing commands manually may seem slower, but it keeps intent visible and makes
side effects easier to reason about. This aligns well with gd-tools’ explicit
design.

Use dry-run modes where available and read the output before executing changes.

---

## Incremental work

Work in small steps.

Run setup, install, deploy, and maintenance commands separately and verify the
result of each step before continuing.

This makes failures easier to diagnose and avoids cascading errors.

---

## Minimalism over automation

Avoid building additional automation layers on top of gd-tools too early.

gd-tools already encodes a specific workflow. Adding wrappers or orchestration
around it often obscures intent rather than improving reliability.

When automation is needed, it should be introduced deliberately and sparingly.

---

## Personal conventions

Over time, you will develop your own conventions around gd-tools.

This may include:

- shell aliases for frequently used paths
- personal naming conventions for hosts
- notes or comments stored alongside configuration

This is expected and encouraged, as long as the underlying gd-tools workflow
remains explicit and understandable.

---

## Summary

gd-tools works best in a calm, deliberate operating environment.

Clear context, explicit commands, and small, intentional steps reduce errors and
make infrastructure management more predictable and sustainable over time.

These best practices are meant to support that mindset.
