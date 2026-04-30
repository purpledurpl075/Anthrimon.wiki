# About Anthrimon

## What is Anthrimon?

Anthrimon is a free, open-source network monitoring and orchestration platform
built for network engineers, NOC teams, and managed service providers.

It was born out of frustration with the current open-source monitoring landscape.
Tools like LibreNMS and Zabbix are battle-tested but show their age — dated
interfaces, SNMP-only collection, no real flow analysis, no routing visibility,
and absolutely no path toward managing the network, only watching it.

Anthrimon is being built to change that. The goal is a single self-hosted
platform that does everything from device discovery to automated remediation,
with a modern interface that doesn't feel like 2009.

---

## The Problem

Most open-source network monitoring tools were designed in an era where SNMP
polling every 5 minutes was state of the art. Networks have changed. Modern
devices support streaming telemetry via gNMI, pushing high-resolution data in
real time. Traffic volumes mean you need flow analysis — sFlow, IPFIX, NetFlow —
to understand what is actually on the wire. BGP and IGP routing changes happen
in seconds and need to be visible immediately, not on the next polling cycle.

Beyond monitoring, network teams are still SSHing into devices manually to make
changes, backing up configs with scripts cobbled together years ago, and
discovering outages from user complaints rather than automated detection.

No single open-source tool solves this end to end. Anthrimon is an attempt to
build that tool.

---

## The Vision

**Phase 1** — A monitoring platform that is genuinely better than LibreNMS.
Faster, cleaner, with real-time data and a dashboard that makes sense to a
network engineer at 3am during an incident.

**Phase 2** — Full visibility into traffic flows and routing. See exactly what
is on the wire, where it is going, and how your IGP and EGP are behaving.
Topology maps that update automatically as the network changes.

**Phase 3** — Multi-tenancy for MSPs. Config backup and diff so you always
know what changed and when. Smarter alerting that correlates events and tells
you the root cause, not just a list of symptoms.

**Phase 4** — Orchestration. Push config changes with an approval workflow and
automatic rollback. Provision new devices from templates. Let the platform fix
known problems automatically so your team focuses on the ones that matter.

---

## Why Self-Hosted?

Network monitoring data is sensitive. Flow records show every connection your
network makes. Device configs contain credentials and topology details you do
not want in someone else's cloud. Anthrimon is designed to run entirely on
infrastructure you control, with no external dependencies for core functionality.

It is also free. Not free-tier-with-paywalled-features free. GPL v3 free.
The entire codebase is open, auditable, and forkable.

---

## Design Principles

**No Docker required.** Anthrimon installs as native Ubuntu packages and systemd
services. A customer with a fresh Ubuntu 22.04 server runs one command and has
a working platform in under 15 minutes. No container runtime, no orchestration
knowledge, no abstraction layers between you and your data.

**Collectors are dumb.** The collection layer — gNMI, SNMP, sFlow, BMP — does
one job: get data from devices and get it into the platform reliably. All
intelligence, correlation, and analysis happens centrally. This keeps collectors
lightweight enough to run on a small machine at a branch office.

**Vendor normalisation at the edge.** Every vendor does things slightly
differently. Cisco IOS-XR and Arista EOS have different gNMI paths for the same
data. FortiGate does not support gNMI at all. Anthrimon handles all of that in
the collector layer so everything above it sees a consistent data model.

**Scale when you need to.** Kafka, Keycloak, and Flink are not in Phase 1.
They are real technologies that solve real problems at scale, and they add real
complexity. Anthrimon is designed so you can run it on a single server for
hundreds of devices, and add the scale-out components later when you actually
need them.

**The installer is the product.** If it is painful to get running, nobody uses
it. The install experience is treated as a first-class deliverable, not an
afterthought.

---

## Who Is Building This?

Anthrimon is being built by a network engineer, for network engineers.
The developer runs an EVE-NG lab with real instances of every supported vendor —
Cisco IOS/IOS-XE/IOS-XR/NX-OS, Juniper JunOS, Arista EOS, Aruba-CX, and
FortiOS. Every feature is tested against real device images before it ships,
not mocked data.

---

## Supported Vendors

Cisco IOS · Cisco IOS-XE · Cisco IOS-XR · Cisco NX-OS ·
Juniper JunOS · Arista EOS · Aruba-CX · FortiOS / FortiGate

---