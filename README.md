# Local Network Reconnaissance with Nmap

**Discovering live hosts and exposed TCP services on a /24 network with a SYN scan, then turning the results into a short risk assessment.**

![Kali](https://img.shields.io/badge/Kali_Linux-VM-557C94?style=flat-square&logo=kalilinux&logoColor=white)
![Nmap](https://img.shields.io/badge/Nmap-SYN_scan-0E83CD?style=flat-square)
![MITRE](https://img.shields.io/badge/MITRE-T1046-E20000?style=flat-square)

---

## Objective

Map which devices on the local network are reachable and which TCP services they expose, the first step of any vulnerability assessment ([MITRE T1046, Network Service Discovery](https://attack.mitre.org/techniques/T1046/)).

## Environment

| | |
|---|---|
| Scanner | Kali Linux VM, interface `eth0` |
| Scanner IP | 192.168.12.128 |
| Scope | 192.168.12.0/24 |
| Tool | Nmap (TCP SYN scan) |

## Method

**1. Find the local address and subnet**

```bash
ip a
# inet 192.168.12.128/24 → scope = 192.168.12.0/24
```

**2. Run a TCP SYN ("half-open") scan across the subnet**

```bash
sudo nmap -sS 192.168.12.0/24
```

A SYN scan sends a SYN, reads the reply (SYN/ACK = open, RST = closed, nothing = filtered) and never completes the handshake, so it is fast and less likely to be logged by the application.

**3. Save the results**

```bash
sudo nmap -sS 192.168.12.0/24 -oN scan-results.txt
```

## Results

| Host | Open ports | Service | Assessment |
|---|---|---|---|
| 192.168.12.1 | 80/tcp | HTTP | Web interface, probably the router's admin page. Should be HTTPS-only and not reachable from untrusted segments |
| 192.168.12.2 | 53/tcp (filtered) | DNS | Firewall in front of DNS; expected behaviour |
| 192.168.12.254 | none (all filtered) | — | Host present but fully firewalled |
| 192.168.12.128 | none (all closed) | — | Scanner itself; exposes no services, a good baseline |

## Risk and recommendations

1. **Router admin on plain HTTP (192.168.12.1)** is the main finding: credentials would travel unencrypted. Enforce HTTPS, change default credentials, restrict admin access to a management VLAN.
2. Disable any service that is not needed; every open port is attack surface.
3. Keep default-deny firewall rules, as already seen on .2 and .254.
4. Re-scan regularly and compare results (`ndiff`) to catch new services.

## Next steps

- Version detection (`-sV`) and default scripts (`-sC`) on the open port
- Capture the scan in Wireshark to see SYN, SYN/ACK and RST packets on the wire
- Detect this same scan with a SIEM: see my [Home SOC Lab](https://github.com/rajul97/home-soc-lab)

---

**[Rajul Gupta](https://github.com/rajul97)** · Cyber Security Internship task, August 2025
