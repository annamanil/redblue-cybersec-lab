# 🛡️ Enterprise Cybersecurity Lab (Red vs Blue Team)

![Status](https://img.shields.io/badge/Status-Complete-brightgreen)
![Platform](https://img.shields.io/badge/Platform-Kali%20Linux-red?logo=kalilinux&logoColor=white)
![Tools](https://img.shields.io/badge/Tools-Metasploit%20%7C%20Nmap%20%7C%20Hydra%20%7C%20Wireshark-blue)
![MITRE](https://img.shields.io/badge/Mapped%20to-MITRE%20ATT%26CK-orange)
![License](https://img.shields.io/badge/License-MIT-yellow)

A hands-on penetration testing and incident detection lab simulating an attacker (Red Team) compromising a vulnerable target, and a defender (Blue Team) detecting and containing the attack — fully mapped to MITRE ATT&CK.

## 🗺️ Lab Topology
- 🖥️ **Kali Linux** (Attacker) — `192.168.56.130`
- 🎯 **Metasploitable2** (Vulnerable Target) — `192.168.56.129`
- 🔒 Network: VMware Host-only (VMnet1), fully isolated from internet

## 🧰 Tools Used
Nmap • Metasploit Framework • Hydra • Wireshark • tcpdump • iptables • VS Code

## 📋 What This Lab Covers

| Phase | Activity | Evidence |
|---|---|---|
| 🔎 Reconnaissance | Nmap scan — open ports, services, OS detection | [`recon/`](recon/) |
| 💥 Exploitation | Samba usermap_script exploit → direct root shell | [`exploits/`](exploits/) |
| 🔑 Credential Attacks | Hydra SSH brute force — found default creds `msfadmin:msfadmin` | [`exploits/`](exploits/) |
| 👁️ Detection | Wireshark packet capture of the brute-force attack | [`pcaps/`](pcaps/) |
| 🧯 Log Analysis & Containment | auth.log review, iptables block of attacker IP | [`reports/`](reports/) |

## 🎯 MITRE ATT&CK Mapping
See [`reports/mitre_attack_mapping.md`](reports/mitre_attack_mapping.md)

## 📝 Incident Response Report
See [`reports/incident_response_report.md`](reports/incident_response_report.md)

## 📸 Screenshots
![Wireshark capture](pcaps/screenshots/Kali%20linux-2026-12-09-12-41-04.png)
![Network config](pcaps/screenshots/Kali%20linux-2026-12-09-12-41-58.png)

## ⚠️ Disclaimer
Performed entirely within an isolated virtual lab I own. Never run these tools against systems without explicit authorization.