# Home Cybersecurity Lab — pfSense + Kali Linux + Metasploitable 2

## Overview

This project documents the design and setup of a personal home cybersecurity lab built entirely on VirtualBox. The lab simulates a realistic enterprise-style network environment where an attacker machine, a vulnerable target, and monitoring infrastructure coexist on an isolated internal network — fully separated from the internet by a pfSense firewall.

The primary goal is to create a **safe, self-contained sandbox** for practising offensive security techniques, understanding network behaviour, and developing skills in threat detection and incident analysis — without any risk to external systems or the host network.

---

## What Is This Lab?

At its core, this lab is a virtual network with the following components:

| Role | Machine | IP Address |
|---|---|---|
| Firewall / Gateway | pfSense | WAN: 203.0.113.50 / LAN: 172.16.0.1 |
| Attacker | Kali Linux | 172.16.0.10 |
| Vulnerable Target | Metasploitable 2 | 172.16.0.20 |

All internal machines are on a private `172.16.0.0/24` subnet. This subnet is **isolated from the internet** — traffic can only enter or leave through pfSense, which acts as the gatekeeper.

---

## Why Build This?

- **Hands-on learning** — Reading about exploits is useful; actually running them in a controlled environment is transformative.
- **Safe environment** — No live systems are at risk. Everything is virtualized and isolated.
- **Real-world simulation** — The pfSense firewall mirrors how production networks are structured, with a clear WAN/LAN boundary.
- **Documentation habit** — Tracking setup steps, errors, and lessons learned builds professional discipline alongside technical skill.

---

## Lab Architecture Summary

```
[ Internet / WAN ]
        |
  [ pfSense Firewall ]   <-- Controls all inbound/outbound traffic
        |
  [ Internal LAN: 172.16.0.0/24 ]
        |
  +-----------+-----------------+
  |           |                 |
[Kali]  [Metasploitable 2]  (expandable)
```

Devices on the internal network can communicate freely with each other. No traffic crosses the WAN boundary unless explicitly permitted by pfSense firewall rules.

---

## Repository Structure

```
/
├── README.md                  <- You are here
├── setup.md                   <- Step-by-step build guide
├── errors_and_fixes.md        <- Issues encountered and how they were resolved
├── key_takeaways.md           <- Lessons learned and reflections
└── network_architecture.md    <- Deep dive into the network design and IP layout
```

---

## Skills Practised

- Network segmentation and firewall configuration (pfSense)
- Virtual network design (VirtualBox internal networking)
- Host discovery and reconnaissance (netdiscover)
- Attacker/target communication verification
- SIEM and monitoring concepts (planned expansion)

---

> **Note:** This lab is strictly for educational purposes in a controlled, offline environment. All techniques practised here are legal within the scope of this isolated network.