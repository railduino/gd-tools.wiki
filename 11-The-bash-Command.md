# The bash Command

This page documents the `bash` command.

The `bash` command generates a Bash completion script for the `gdt` command-line
interface.

It is intended to improve interactive usability on the development workstation.

---

## Purpose

The purpose of the `bash` command is to provide shell tab completion for `gdt`.

This includes:

- command names
- subcommands
- flags

The generated completion script reflects the currently available command set
and options.

---

## Execution context

The `bash` command is intended to be run on the development system.

It does not interact with production systems and does not require a host
directory.

---

## Output modes

The command supports two output modes.

By default, the completion script is written to standard output. This allows
inspection or manual installation.

With the `--save` flag, the script is written directly to the system-wide Bash
completion directory.

---

## Default behavior

Running the command without flags writes the completion script to stdout.

This is useful for previewing the script or redirecting it manually.

---

## Saving the completion script

When invoked with `--save`, the completion script is written to:

/etc/bash_completion.d

The file name is derived from the executable name of the `gdt` binary.

Writing to this directory typically requires root privileges.

---

## Template-based generation

The completion script is generated from an embedded template.

This ensures that the completion logic stays in sync with the CLI structure
without requiring manual updates.

---

## Notes

- The `bash` command affects only the local development system.
- No changes are made to production hosts.
- Existing completion scripts are overwritten when `--save` is used.

---

## Summary

The `bash` command provides Bash tab completion for `gdt`.

It is a convenience feature intended to support efficient and error-resistant
interactive use on the development workstation.
