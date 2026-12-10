# Enterprise Cybersecurity Lab (Red vs Blue Team)

A hands-on penetration testing and incident detection lab simulating an attacker (Red Team) compromising a vulnerable target, and a defender (Blue Team) detecting and containing the attack — mapped to MITRE ATT&CK.

## Lab Topology
- **Kali Linux** (Attacker) — 192.168.56.130
- **Metasploitable2** (Vulnerable Target) — 192.168.56.129
- Network: VMware Host-only (VMnet1), isolated from internet

## Tools Used
Nmap, Metasploit Framework, Hydra, Wireshark, tcpdump, iptables, VS Code

## What This Lab Covers
1. **Reconnaissance** — Nmap scan identifying open ports/services (`recon/`)
2. **Exploitation** — Samba usermap_script exploit → direct root shell (`exploits/`)
3. **Credential Attacks** — Hydra SSH brute force, found default creds `msfadmin:msfadmin` (`exploits/`)
4. **Detection** — Wireshark packet capture of the brute force attack (`pcaps/`)
5. **Log Analysis & Containment** — auth.log review, iptables block of attacker IP (`reports/`)

## MITRE ATT&CK Mapping
See [reports/mitre_attack_mapping.md](reports/mitre_attack_mapping.md)

## Incident Response Report
See [reports/incident_response_report.md](reports/incident_response_report.md)

## Disclaimer
Performed entirely within an isolated virtual lab I own. Never run these tools against systems without explicit authorization.
## Screenshots
![Wireshark capture](pcaps/screenshots/Kali%20linux-2026-12-09-12-41-04.png)
![Network config](pcaps/screenshots/Kali%20linux-2026-12-09-12-41-58.png)