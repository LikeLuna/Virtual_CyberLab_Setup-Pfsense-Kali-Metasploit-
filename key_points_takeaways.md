# Key Takeaways

This document captures the most important lessons, observations, and concepts reinforced during the lab build. It is written as a reference to revisit before building future labs or explaining this setup to others.

---

## 1. A Firewall Is Only Useful When It Sits Between Two Networks

The most fundamental concept this lab reinforced: a firewall has no value if everything is on the same network. pfSense only becomes a real gatekeeper once it has two distinct interfaces — one facing the outside world (WAN) and one facing the internal lab (LAN). The entire point of the two-adapter VirtualBox setup is to enforce this separation in software.

This mirrors how production networks work. A company's firewall sits at the boundary between the internet and the internal corporate network, not inside it.

---

## 2. Network Isolation Is a Security Posture, Not Just a Lab Convenience

Placing Metasploitable 2 on an isolated internal network is not just tidy — it is essential. Metasploitable 2 is intentionally riddled with vulnerabilities. If it were bridged directly to a home network, any device on that network could interact with it. Isolation via the `intnet` adapter and pfSense means those vulnerabilities are contained.

This is the same logic behind network segmentation in enterprise environments: you limit blast radius by isolating sensitive or high-risk systems.

---

## 3. Bridged vs Internal Adapter — Know Which to Use and When

| Adapter Type | Use Case | Risk |
|---|---|---|
| Bridged | When a VM needs real internet access (e.g. pfSense WAN) | Exposes VM to local network |
| Internal Network | When VMs should only talk to each other | No internet, fully isolated |
| NAT | When a VM needs internet but should not be reachable | Less control, no inter-VM comms by default |

Using the wrong adapter type is the single fastest way to break either connectivity or isolation. This lab uses Bridged exclusively for pfSense's WAN side and Internal Network for everything else.

---

## 4. Subnet Choice Matters More Than It Seems

Defaulting to `192.168.1.x` inside the lab when the home router also uses `192.168.1.x` caused immediate routing ambiguity. The fix — moving to `172.16.0.0/24` — resolved it entirely, but it highlighted that subnet planning is something to do *before* building, not after.

For future labs, choose a subnet that is clearly distinct from:
- The host machine's home network
- Any other lab ranges that might be added later

Private ranges available: `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`

---

## 5. ICMP Failures Are Not Always Network Failures

Ping is a useful first check, but its absence does not prove the network is broken. Windows blocks ICMP by default. pfSense pinging `8.8.8.8` is a more reliable WAN connectivity test, and `netdiscover` (ARP-based) is a more reliable internal host discovery tool than ping.

The lesson: use protocol-appropriate tools. Firewalls and host security policies affect ICMP heavily. ARP is much harder to accidentally block on a local subnet.

---

## 6. netdiscover Is a More Honest Recon Tool Than Ping in a Lab

```bash
sudo netdiscover -r 172.16.0.0/24
```

This tool builds a picture of the live network by sending ARP requests — which every device on the subnet must respond to in order to function. It surfaces hosts that might not respond to ping, reveals MAC addresses and NIC vendors, and provides a fuller view of the network than simple ICMP.

In a real engagement, this would be one of the first passive/active recon steps on a local network.

---

## 7. Documentation During the Build Is Worth More Than Documentation After

Every error in `errors_and_fixes.md` was easier to document while the context was fresh — what was being attempted, what failed, and exactly what fixed it. Trying to reconstruct that after the fact is significantly harder.

For any future lab or project: keep a running notes file open alongside the work. Even rough notes are easier to clean up than trying to remember an error three days later.

---

## 8. The Lab Is an Evolving System, Not a Finished Product

This initial setup — pfSense, Kali, and Metasploitable 2 — is a foundation. Logical next expansions include:

- Adding a **Windows victim workstation** and **Domain Controller** to practice Active Directory attacks
- Deploying **Wazuh** as a SIEM to monitor and alert on lab activity
- Adding **intentional firewall rules** and testing whether pfSense correctly allows or blocks specific traffic
- Practising specific attack chains: enumeration → exploitation → post-exploitation → detection

Each addition increases the realism and learning value of the environment.