# Lab Setup Guide

This document walks through the complete process of building the home cybersecurity lab from scratch using VirtualBox. Follow each section in order, as later steps depend on earlier ones.

---

## Prerequisites

Before starting, ensure you have:

- A host machine with at least **16 GB RAM** and **100 GB free disk space** (recommended)
- **VirtualBox** installed — [Download here](https://www.virtualbox.org/wiki/Downloads)
- **VirtualBox Extension Pack** installed (same download page, required for certain USB and network features)
- A stable internet connection for the initial downloads

---

## Step 1 — Download All Required ISOs and Images

| Component | Download Link | Notes |
|---|---|---|
| pfSense (CE) | [https://www.pfsense.org/download/](https://www.pfsense.org/download/) | Select AMD64, DVD Image (ISO) |
| Kali Linux | [https://www.kali.org/get-kali/#kali-virtual-machines](https://www.kali.org/get-kali/#kali-virtual-machines) | Download the VirtualBox image (.ova) for easiest import |
| Metasploitable 2 | [https://sourceforge.net/projects/metasploitable/](https://sourceforge.net/projects/metasploitable/) | Download the .zip, extract to get the .vmdk disk |

---

## Step 2 — Understand the Network Design

Before touching VirtualBox settings, it is worth understanding the two-interface model that makes this lab work.

### The Two-Interface Concept

pfSense acts as a **gatekeeper** between two distinct network zones:

NOTE: REFER TO ARCHITECTURE diagram for ease

```
[ Internet ]
     |
  [ WAN Interface — Adapter 1 ]    <-- Bridged to host, faces the outside
  [        pfSense             ]
  [ LAN Interface — Adapter 2 ]    <-- Internal only, faces the lab machines
     |
  [ Internal Network: 172.16.0.0/24 ]
     |
  [ Kali ]   [ Metasploitable 2 ]
```

**Why two interfaces?**
A firewall only functions as a gatekeeper if it sits *between* two separate networks. Without the WAN/LAN separation, traffic cannot be inspected or filtered — it would just flow freely. The two-adapter setup enforces this boundary inside VirtualBox.

### Adapter Types Explained

**Adapter 1 — Bridged Adapter (WAN side)**
A Bridged Adapter connects the VM directly to the host's physical network interface. The VM appears as its own device on your local network and can access the internet. This is used for pfSense's WAN interface so it can reach the outside world.

> **Important:** Do NOT use Bridged mode for Kali or Metasploitable. Bridging a vulnerable machine (like Metasploitable 2) directly to your home network would expose it to every device on that network — a significant security risk.

**Adapter 2 — Internal Network (LAN side)**
An Internal Network in VirtualBox creates a completely isolated virtual switch. Only VMs explicitly assigned to the same named internal network can communicate on it. There is no connection to the host or the internet unless routed through pfSense. This is the network all lab machines live on.

---

## Step 3 — Set Up pfSense

### 3.1 Create the pfSense VM

1. In VirtualBox, click **New**
2. Name: `pfSense-Firewall`, Type: `BSD`, Version: `FreeBSD (64-bit)`
3. RAM: `1024 MB` (minimum), `2048 MB` recommended
4. Create a new virtual disk: `20 GB`, VDI, dynamically allocated
5. Attach the pfSense ISO to the optical drive under **Settings > Storage**

### 3.2 Configure Network Adapters

Under **Settings > Network** for the pfSense VM:

- **Adapter 1:** Enable — Attached to: `Bridged Adapter` — select your host's active NIC
- **Adapter 2:** Enable — Attached to: `Internal Network` — Name: `intnet` — Promiscuous Mode: `Allow All`

> **Promiscuous Mode** allows the adapter to receive all packets on the virtual network, not just those addressed to it. This is important for pfSense to inspect all traffic passing through the internal segment.

### 3.3 Install pfSense

1. Start the VM and boot from the ISO
2. Accept the copyright notice and select **Install pfSense**
3. Choose default keymap, Auto (ZFS) or UFS partitioning — UFS is fine for a lab
4. Complete the installation and reboot (remove ISO after reboot)

### 3.4 Assign Interfaces

On first boot, pfSense will prompt for interface assignment:

- **WAN** → assign to `em0` (Adapter 1, the bridged adapter)
- **LAN** → assign to `em1` (Adapter 2, the internal network)

### 3.5 Set the LAN IP Address

By default pfSense assigns `192.168.1.1` as the LAN gateway. For this lab the LAN was changed to `172.16.0.1/24` to keep it clearly distinct from typical home router ranges.

From the pfSense console menu:
1. Select option `2` — Set interface(s) IP address
2. Choose `LAN`
3. Enter `172.16.0.1`, subnet bits `24`
4. Enable DHCP on LAN: start `172.16.0.100`, end `172.16.0.200`

> For the specific steps taken and issues encountered during this configuration, see `errors_and_fixes.md`.

---

## Step 4 — Set Up Kali Linux

### 4.1 Import the VM

1. In VirtualBox: **File > Import Appliance**
2. Select the downloaded Kali `.ova` file and import with default settings

### 4.2 Configure Network Adapter

Under **Settings > Network** for the Kali VM:

- **Adapter 1:** Enable — Attached to: `Internal Network` — Name: `intnet`

Kali connects **only** to the internal network. It has no direct internet access; all outbound traffic routes through pfSense.

### 4.3 Verify IP Assignment

Boot Kali and open a terminal:

```bash
ip a
```

Kali should receive an IP in the `172.16.0.0/24` range from pfSense's DHCP server (e.g. `172.16.0.10`). If it does not, see `errors_and_fixes.md`.

---

## Step 5 — Set Up Metasploitable 2

### 5.1 Create the VM

Metasploitable 2 ships as a `.vmdk` virtual disk, not an ISO. In VirtualBox:

1. Click **New**
2. Name: `Metasploitable2`, Type: `Linux`, Version: `Ubuntu (64-bit)`
3. RAM: `512 MB` is sufficient
4. When prompted for storage, select **Use an existing virtual hard disk file** and point to the extracted `.vmdk`

### 5.2 Configure Network Adapter

Under **Settings > Network**:

- **Adapter 1:** Enable — Attached to: `Internal Network` — Name: `intnet`

Same as Kali — internal network only, isolated from the internet.

### 5.3 Verify IP Assignment

Boot Metasploitable 2. Login with default credentials (`msfadmin` / `msfadmin`) and run:

```bash
ifconfig
```

It should receive an IP in the `172.16.0.0/24` range (e.g. `172.16.0.20`).

---

## Step 6 — Confirm Connectivity

With all three VMs running, verify the network is functioning correctly.

### 6.1 Check pfSense Internet Access

From the pfSense console, select option `7` (Ping host) and ping:

```
8.8.8.8
```

A successful response confirms pfSense's WAN interface has internet access.

> Pinging the host machine from pfSense may fail on Windows hosts — this is expected. Windows blocks ICMP (ping) by default via its firewall. This does **not** indicate a problem with the setup.

### 6.2 Check Kali to Metasploitable 2 Connectivity

From a Kali terminal, ping Metasploitable 2:

```bash
ping 172.16.0.20
```

A successful response confirms both machines are on the same internal network and can communicate.

### 6.3 Advanced Discovery with netdiscover

A more thorough method than ping is to use `netdiscover` on Kali, which performs ARP scanning to find all active hosts on the subnet:

```bash
sudo netdiscover -r 172.16.0.0/24
```

This will surface all live hosts — pfSense, Metasploitable 2, and any other active VMs. You should see at least two entries: the pfSense gateway (`172.16.0.1`) and Metasploitable 2.

### 6.4 Confirm Metasploitable 2 Web Services

Metasploitable 2 runs a web server by default. From the Kali browser, navigate to:

```
http://172.16.0.20
```

The Metasploitable 2 web interface loading in the browser is the final confirmation that the network is fully operational and both machines are communicating as expected.

---

## Summary

At this point the lab is fully operational:

- pfSense is routing and firewalling between WAN and LAN
- Kali and Metasploitable 2 are isolated on the internal `172.16.0.0/24` network
- All machines can communicate internally
- No lab machine is directly reachable from the internet

The environment is ready for penetration testing exercises, reconnaissance practice, and further expansion.