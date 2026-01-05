# The install Command

This page documents the install command.

The install command marks the first intentional and controlled contact between
gd-tools and a production host.
Up to this point, all gd-tools operations run entirely on the development
system. The install step is the first command that actively modifies a
production server.

While `gdt setup` is executed exactly once per production host, and `gdt deploy`
is run whenever the host configuration is updated, `gdt install` is executed
whenever gd-tools itself is updated.
This typically happens when new functionality is added, bugs are fixed, or when
the communication channel between development and production needs to be
re-established.

---

## Purpose

The purpose of the install command is to prepare a production host so that it
can be managed safely and reproducibly by gd-tools.

Only a working SSH connection to the target host is required. All further setup
steps are performed automatically by the install process.

---

## Execution context

The install command is executed from within a host directory on the development
system.

At this stage, the host is known to gd-tools, but the production server itself
has not yet been prepared.

---

## Security model

The install process establishes a minimal, hardened management interface on the
production host.

Key characteristics:

- Access is restricted to a dedicated service
- Communication is authenticated using mutual TLS (mTLS)
- No interactive management is required after installation
- No configuration is edited manually on the production system

This creates a clear trust boundary between development and production.

---

## Example run

The following example shows the output of a typical install run for a host named `demo.example.com`.

```bash
user@system:~/gd-servers/demo.example.com$ gdt install
[run] ssh root@demo.example.com "install -o root -g root -m 0700 -d /etc/gd-tools"
[run] run 'rsync -avzq --chown=root:root --chmod=0600 CA/server.crt CA/server.key CA/ca.crt root@demo.example.com:/etc/gd-tools'
[run] run 'rsync -avzq --chown=root:root --chmod=0500 /usr/local/bin/gd-tools root@demo.example.com:/usr/local/bin/gd-tools'
[run] run 'rsync -avzq --chown=root:root --chmod=0644 gd-tools.service root@demo.example.com:/etc/systemd/system/gd-tools.service'
```

Below is a line-by-line explanation of the example above.

---

### Create the mTLS context

```bash
[run] ssh root@demo.example.com "install -o root -g root -m 0700 -d /etc/gd-tools"
```

This creates a dedicated directory on the production host to store the mTLS context.

---

### Copy the mTLS certificate files 

```bash
[run] run 'rsync -avzq --chown=root:root --chmod=0600 CA/server.crt CA/server.key CA/ca.crt root@demo.example.com:/etc/gd-tools'
```

This transfers the certificate authority and server credentials used for mutual TLS.
These files are installed with strict permissions.

```bash
root@demo:~# ls -l /etc/gd-tools/
total 12
-rw------- 1 root root 1099 Aug  7 06:05 ca.crt
-rw------- 1 root root 1119 Aug  7 06:05 server.crt
-rw------- 1 root root 1704 Aug  7 06:05 server.key
```

For an explanation of the mTLS communication model, refer to
[Communication between Development and Production](05-Communication-between-Development-and-Production)

---

### Copy the gd-tools agent binary

```bash
[run] run 'rsync -avzq --chown=root:root --chmod=0500 /usr/local/bin/gd-tools root@demo.example.com:/usr/local/bin/gd-tools'
```

Installs the gd-tools binary on the production host. This binary acts as the
remote execution endpoint (teh **agent**) and does not include the full development CLI.

The agent runs with root privileges, as it needs to control the entire host.
Even if the production system were compromised, the agent cannot be abused,
as it only executes commands received over authenticated mTLS connections.

---

### Copy the systemd runtime configuration

```bash
[run] run 'rsync -avzq --chown=root:root --chmod=0644 gd-tools.service root@demo.example.com:/etc/systemd/system/gd-tools.service'
```

Installs a systemd service definition for gd-tools.

---

### Final step: start the gd-tools agent

```bash
[run] ssh root@demo.example.com "systemctl daemon-reexec && systemctl daemon-reload && systemctl enable gd-tools && systemctl restart gd-tools"
```

Reloads systemd configuration, enables the gd-tools service, and starts it.

At this point, the production host is ready to be managed by gd-tools.
No host configuration is performed at this stage.
However, the host is now in a defined and ready state,
running the gd-tools agent with a matching mTLS endpoint.

---

## What install does not do

The install command intentionally does not:

- Deploy application services
- Modify runtime configuration beyond the gd-tools service
- Install optional infrastructure components
- Apply system-specific system tuning

These steps are handled later by the `deploy` and `account` commands.

---

## Summary

The install command establishes a secure, minimal, and reproducible management
interface on the production host.

It is the only step that requires direct SSH access and root privileges. All
subsequent operations are performed through gd-tools itself.
