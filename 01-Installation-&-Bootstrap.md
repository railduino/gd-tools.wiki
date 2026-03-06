# Installation & Bootstrap

This page describes how to install gd-tools on a target system and how the
initial bootstrap works.

In this context, the *target system* refers to your **development workstation**,
not the production servers. gd-tools is installed and operated from the
development environment, while production systems are provisioned and managed
remotely.

gd-tools is distributed as prebuilt, static binaries. No runtime dependencies,
package managers, or language toolchains are required on the target system.

---

## Supported platforms

gd-tools provides binaries for the following platforms:

- Linux (amd64, arm64)
- macOS (amd64, arm64)

Other Unix-like systems may work but are not officially supported.

---

## Download and installation

All releases are published on GitHub:

https://github.com/railduino/gd-tools/releases

Please set the `VER` environment variable in the examples below to the **latest
released version**, as noted in the *Releases* sidebar of the GitHub repository.

Choose the archive matching your operating system and CPU architecture.

### Example: Linux (amd64)

    VER=v0.10.0
    FILE=gd-tools_${VER#v}_linux_amd64.tar.gz

    curl -L -O "https://github.com/railduino/gd-tools/releases/download/$VER/$FILE"
    tar -xzf "$FILE"

    sudo install -m 0755 gdt gd-tools gd-occ gd-wp-cli /usr/local/bin/

### Example: Linux (arm64)

    VER=v0.10.0
    FILE=gd-tools_${VER#v}_linux_arm64.tar.gz

    curl -L -O "https://github.com/railduino/gd-tools/releases/download/$VER/$FILE"
    tar -xzf "$FILE"

    sudo install -m 0755 gdt gd-tools gd-occ gd-wp-cli /usr/local/bin/

### Example: macOS (Apple Silicon)

    VER=v0.10.0
    FILE=gd-tools_${VER#v}_darwin_arm64.tar.gz

    curl -L -O "https://github.com/railduino/gd-tools/releases/download/$VER/$FILE"
    tar -xzf "$FILE"

    sudo install -m 0755 gdt gd-tools gd-occ gd-wp-cli /usr/local/bin/

---

## Verify installation

After installation, the binaries should be available in your PATH:

    which gd-tools gdt gd-occ gd-wp-cli

Basic sanity checks:

    gdt --help

---

## The bootstrap model

The installed binaries are only the entry point.

gd-tools does not rely on preinstalled configuration, templates, or runtime
state. Instead, the system bootstraps itself from declarative configuration and
generated artifacts.

Key properties of the bootstrap process:

- No manual editing of deployed files
- No mutable configuration drift
- No implicit state on the target system
- All changes are reproducible and reviewable

Once installed, gd-tools derives all further system state from its configuration
model and regenerates artifacts as needed.

---

## Updates

Updating gd-tools follows the same process as installation:

1. Download a newer release archive
2. Replace the binaries in `/usr/local/bin`
3. Run the updated tools

No migration steps are required for the binaries themselves. Compatibility and
state handling are managed at the configuration and artifact level.

---

## Environment variable: `GD_TOOLS_BASE`

After manually creating the server root directory, the environment variable
`GD_TOOLS_BASE` must be set to point to this directory.

This variable defines the authoritative base path for all gd-tools operations
and is used as a safety mechanism to avoid accidental execution in the wrong
location.

Example:

    export GD_TOOLS_BASE=/home/gd-servers

It is recommended to set this variable permanently, for example in your shell
profile.

gd-tools commands that operate on multiple hosts or initialize new hosts verify
that `GD_TOOLS_BASE` is set and points to a valid directory before proceeding.

---

## Command-level safety checks

In addition to the global base directory check, host-specific commands apply
their own safeguards.

Commands that operate on a single production server require the presence of a
host-specific configuration file (currently `config.json`) in the current
working directory.

This ensures that:

- Host-specific commands are executed from the correct directory
- Accidental execution in unrelated paths is prevented
- Each command has an explicit and verifiable context

Together, the `GD_TOOLS_BASE` environment variable and host-level configuration
checks form the basic safety model for gd-tools execution.

---

## Next steps

Continue with **[Your first production server](02-Your-first-production-server)**  
to prepare the directory structure and working context for managing real
production hosts with gd-tools.

---

## Deeper insights

The following topics provide additional background and conceptual depth:

- **[Workflow](03-Typical-Workflow)**  
  How setup, deploy, and update fit together over time.

- **[Design Goals](90-Design-Goals)**  
  The guiding principles and trade-offs behind gd-tools.

- **[Core Concepts](92-Core-Concepts)**  
  Dev vs Prod, generated artifacts, idempotency, and state modeling.
