# Software Choices and Rationale

This page explains the software stack gd-tools is built around and the reasoning
behind these choices.

The goal is not to argue that these components are universally superior, but to
make the design boundaries of gd-tools explicit.

gd-tools is intentionally opinionated.

---

## General approach

gd-tools targets long-lived, self-hosted systems operated by a small number of
administrators.

The software stack is chosen to favor:

- stability over novelty
- explicit configuration over magic
- broad ecosystem support
- long-term operability

Once a stack is chosen, gd-tools builds on it consistently.

---

## 1. Base system

### 1.1 Linux distribution

gd-tools targets Debian-based systems, primarily Ubuntu.

Reasons include:

- predictable release cycles
- long-term security support
- conservative defaults
- wide availability of packages
- extensive real-world operational experience

Distributions such as SUSE or Red Hat are not targeted. Supporting them would
require different assumptions around tooling, configuration layout, and system
management.

---

### 1.2 Web server: Apache

gd-tools uses Apache as its primary web server.

Apache was chosen because:

- it is widely deployed and well understood
- configuration is explicit and file-based
- module behavior is predictable
- integration with PHP is mature and stable
- long-term compatibility is a priority

Last but not least, Apache is the reference implementation for
many applications, and is therefore well documented and tested.

nginx is deliberately not used. While powerful, its configuration model and
runtime behavior do not align as well with gd-tools focus on inspectability and
incremental change.

---

### 1.3 Database: MySQL / MariaDB

gd-tools uses MySQL-compatible databases (typically MariaDB).

Reasons include:

- broad ecosystem support
- strong tooling around backup and recovery
- wide application compatibility
- simple operational model for small to medium installations

PostgreSQL is not targeted. While technically excellent, it would introduce a
parallel operational model without clear benefits for the intended use cases.

---

### 1.4 PHP runtime

gd-tools relies on PHP as an application runtime.

This is a pragmatic decision driven by the target application set, including:

- WordPress
- Nextcloud
- MediaWiki
- Roundcube
- and similar web applications

PHP remains a dominant runtime in this space, and gd-tools embraces this reality
rather than abstracting around it.

---

## 2. Email stack

### 2.1 Mail transfer agent: Postfix

Postfix is used as the mail transfer agent.

It was chosen because:

- it has a clean and explicit configuration model
- it is actively maintained
- it is widely deployed
- it integrates well with modern mail setups

sendmail is not used due to its historical complexity and opaque configuration.

---

### 2.2 Mail delivery: Dovecot

Dovecot is used for IMAP and mail storage.

Reasons include:

- clear separation of concerns
- strong security record
- good integration with Postfix
- support for modern authentication and storage models

---

## 3. Backup strategy

gd-tools uses Borg for backups.

Borg was chosen because:

- it provides deduplication and encryption by design
- backups are verifiable and inspectable
- restores are straightforward and reliable
- it scales well from small to medium installations

The backup model is designed around explicit repositories rather than opaque
managed services.

Last but not least, a cost-effective and well-integrated backup target is
available via **Hetzner Storage Box**. It provides a simple and reliable foundation
for Borg repositories and fits well into the overall gd-tools model of explicit,
self-managed infrastructure.
The combination of Borg and a Storage Box offers predictable costs, full data
control, and a clear operational model without relying on opaque managed backup
services.

---

## 4. Integrated applications

gd-tools integrates a small, curated set of applications.

These integrations exist because they are:

- commonly used in self-hosted environments
- operationally well understood
- compatible with the chosen base stack

gd-tools is not designed to be a generic application framework. The intention
is to keep the core focused, inspectable, and maintainable over time.

That said, gd-tools explicitly welcomes extensions and new integrations.

If you have a well-defined use case, a clear operational model, and an
application that fits the existing design principles, contributions are
encouraged. Extensions that align with the gd-tools philosophy may be
suitable for inclusion upstream.

Forking the project is always an option, but contributions that can be shared
and maintained collaboratively are preferred whenever possible.

---

## Design boundary

The software choices described here define the design boundary of gd-tools.

Changing individual components may be technically possible, but it is outside
the scope of the project’s goals.

gd-tools favors a coherent, well-understood stack over configurability for its
own sake.

---

## Summary

gd-tools is built around a deliberate and conservative software stack.

These choices enable clarity, predictability, and long-term operability at the
cost of reduced flexibility.

This trade-off is intentional.
