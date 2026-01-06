# Machines vs Services

> *Why gd-tools treats servers and public names as different things*

Over time, you learn that **names tend to outlive their original purpose**.
A server that started as “the wiki server” often ends up hosting much more than just a wiki.

gd-tools is built around this experience and therefore makes a clear distinction between machines and services.

This chapter explains that distinction.
It is optional reading, but helpful if you plan to grow, migrate, or operate multiple services over time.

---

## Machines

A machine is where software actually runs.

Typical properties of a machine:

- physical or virtual
- has an operating system
- has one primary network identity
- changes rarely
- is administered, backed up, and monitored as a whole

Examples:

- host00.company.com
- vm03.internal.example
- server42.dc1.example.net

A machine name is primarily an infrastructure identity.
It should remain stable even if the purpose of the machine changes.

Renaming a machine later is possible — but expensive and disruptive.

---

## Services

A service is how users reach functionality.

Typical properties of a service:

- publicly reachable
- has one or more DNS names
- may move between machines
- may be replaced or rebuilt
- often represents a single application

Examples:

- wiki.example.com
- cloud.example.org
- mail.example.net

A service name is a public identity.
Users, bookmarks, certificates, and integrations depend on it.

A service should be movable without changing its public name.

---

## A Common Starting Point

Many setups start like this — and that is completely fine:

wiki.example.com  ->  Server

The server exists because the wiki exists.
The names match. Everything is simple.

---

## What Usually Happens Later

Over time, requirements grow:

- another service is added
- resources are shared
- hardware is replaced
- the operating system is reinstalled
- services are migrated

Eventually, the picture looks more like this:

    host00.company.com
      ├─ wiki.example.com
      ├─ cloud.example.org
      └─ blog.example.ne

The machine is no longer “the wiki server”.
It is just a machine.

The services remain what users expect them to be.

---

## Why gd-tools Thinks This Way

gd-tools assumes that:

- machines change less often than services
- services should survive machine changes

This affects many design decisions:

- DNS records belong to services
- certificates belong to services
- backups are organized by machine
- multiple services may share one host
- reinstalling a machine should not require renaming services

This separation makes migrations and rebuilds predictable instead of painful.

---

## How This Appears in gd-tools

In practice:

- The system itself has a primary machine name
- CMS, Nextcloud, mail, etc. define services
- Aliases are intentional and encouraged
- A service name does not imply a dedicated server

You can still name a machine wiki.example.com.
gd-tools will not prevent that.

But if you separate machines and services, the tool aligns naturally with that model.

---

## When You Can Ignore This Chapter

If you:

- run a single service
- on a single server
- with no plans to grow

you can safely ignore this distinction.

It becomes valuable when systems evolve — not before.

---

## A Useful Mental Model

Machines are where software runs.
Services are how users find it.

Or, more pragmatically:

Renaming a DNS record is cheap.
Renaming a machine is not.

Keep this in mind, and many future decisions become easier.
