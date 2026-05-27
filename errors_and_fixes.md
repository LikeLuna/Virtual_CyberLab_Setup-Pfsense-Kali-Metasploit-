# Errors and Fixes

This document tracks every notable issue encountered during the lab build, along with the root cause and the fix applied. This serves both as a personal reference and as a guide for anyone replicating this setup who hits the same walls.

---

## Error 1 — Ping from pfSense to Host Machine Fails

**When it occurred:** During connectivity verification in Step 6.

**Symptom:**
Attempting to ping the host machine's IP from pfSense returned no response, suggesting the host was unreachable.

**Root Cause:**
This is not a network misconfiguration. Windows blocks inbound ICMP (ping) requests by default through Windows Defender Firewall, even on a local network. The traffic is reaching the host but being silently dropped.

**Fix:**
No fix required for the lab to function. To confirm pfSense has internet access, ping `8.8.8.8` (Google's DNS) from the pfSense console instead — this bypasses the host entirely.

If you specifically need ICMP to the host to work, you can enable it in Windows Defender Firewall:
- Open Windows Defender Firewall with Advanced Security
- Inbound Rules > Enable `File and Printer Sharing (Echo Request - ICMPv4-In)`

---

## Error 2 — pfSense LAN IP Conflicting with Home Router Range

**When it occurred:** Initial pfSense LAN configuration.

**Symptom:**
pfSense's default LAN IP (`192.168.1.1`) conflicted with the home router, which also uses the `192.168.1.x` subnet. This caused routing confusion and made it difficult to distinguish lab traffic from home network traffic.

**Root Cause:**
Most consumer routers default to `192.168.0.x` or `192.168.1.x`. pfSense uses `192.168.1.1` by default for its LAN interface, which creates an overlap.

**Fix:**
Changed the pfSense LAN interface IP to `172.16.0.1/24`. This places the lab on a completely separate private subnet (`172.16.0.0/24`) with no overlap with the home network.

Steps taken:
1. pfSense console > Option `2` (Set interface(s) IP address)
2. Selected `LAN`
3. Set IP to `172.16.0.1`, subnet mask bits: `24`
4. Updated DHCP range to `172.16.0.100 – 172.16.0.200`
5. Rebooted pfSense to apply changes

---

## Error 3 — Internal VMs Not Receiving DHCP Addresses

**When it occurred:** After importing Kali and Metasploitable 2 and connecting them to `intnet`.

**Symptom:**
Kali and Metasploitable 2 were not receiving IP addresses from pfSense's DHCP server. Running `ip a` on Kali showed no IP on the network interface, or showed a self-assigned `169.254.x.x` APIPA address.

**Root Cause:**
Two potential causes were identified:

1. The VMs were not assigned to the same Internal Network name as pfSense. VirtualBox internal networks are matched by name — if pfSense Adapter 2 is set to `intnet` but a VM is set to `intnet2` or left blank, they are on different virtual switches.

2. pfSense's DHCP server on the LAN interface was not enabled after the IP address change.

**Fix:**
- Verified all three VMs (pfSense Adapter 2, Kali Adapter 1, Metasploitable 2 Adapter 1) were set to `Internal Network` with the name `intnet` — exact match, case-sensitive.
- Re-enabled DHCP on pfSense LAN: **Services > DHCP Server > LAN > Enable**, range set to `172.16.0.100 – 172.16.0.200`.
- Rebooted VMs; both received addresses in the `172.16.0.x` range.

---

## Error 4 — pfSense Firewall Blocking Internal Traffic

**When it occurred:** After confirming IPs were assigned, attempting to ping between Kali and Metasploitable 2 failed.

**Symptom:**
`ping 172.16.0.20` from Kali returned no response, even though both machines showed valid IPs in the `172.16.0.0/24` range.

**Root Cause:**
pfSense's default LAN rules allow outbound traffic from LAN to WAN, but custom rules had been applied that were too restrictive — inadvertently blocking intra-LAN traffic.

In pfSense, traffic between devices on the same LAN segment does not actually pass *through* the firewall (it is switched at Layer 2). However, if pfSense is the default gateway and routing is involved, firewall rules do apply.

**Fix:**
Added a permissive LAN rule to allow all traffic originating from the LAN subnet:

- **Firewall > Rules > LAN**
- Add rule: Action `Pass`, Interface `LAN`, Protocol `Any`, Source `LAN subnet`, Destination `Any`
- Saved and applied changes

This allowed internal machines to communicate freely while still letting pfSense log and monitor all traffic.

---

## Error 5 — Metasploitable 2 Web Interface Not Loading in Browser

**When it occurred:** Final connectivity check — browsing to `http://172.16.0.20` from Kali.

**Symptom:**
The browser returned a connection timeout or refused connection.

**Root Cause:**
Metasploitable 2 had not fully booted yet when the test was performed. Its services (Apache, etc.) take a moment to start.

**Fix:**
Waited approximately 60 seconds after the login prompt appeared before testing the web interface. Refreshing the browser then loaded the Metasploitable 2 page successfully.

---

## Notes for Future Reference

- Always verify Internal Network names are **exactly matching** across all VMs — this is the most common cause of connectivity failures in VirtualBox internal networking.
- pfSense firewall rules are applied **per interface**. Changes to LAN rules do not affect WAN rules and vice versa.
- When in doubt, use `netdiscover` on Kali rather than ping — it uses ARP rather than ICMP and is not affected by host firewalls blocking ping.