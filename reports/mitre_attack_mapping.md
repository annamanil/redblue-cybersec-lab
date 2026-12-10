# MITRE ATT&CK Mapping

| Phase | Action | MITRE Technique | Evidence File |
|---|---|---|---|
| Reconnaissance | Nmap scan (ports, services, OS) | T1595 – Active Scanning | recon/nmap_full.txt |
| Initial Access / Exploitation | Samba usermap_script exploit | T1190 – Exploit Public-Facing Application | exploits/samba_usermap_backdoor.log |
| Credential Access | Hydra SSH brute force | T1110.001 – Brute Force: Password Guessing | exploits/hydra_ssh_result.txt |
| Detection | Wireshark packet capture | N/A (Blue Team detection) | pcaps/hydra_capture.pcap, pcaps/screenshots/ |
| Detection | auth.log review | N/A (Blue Team detection) | reports/auth_log_evidence.txt |
| Containment | iptables DROP rule on attacker IP | N/A (Blue Team response) | reports/incident_response_report.md |