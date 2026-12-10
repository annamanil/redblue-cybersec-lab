# Incident Response Report

## Incident 1: Samba usermap_script Exploitation
- **Source IP:** 192.168.56.130 (Kali attacker VM)
- **Target:** 192.168.56.129:139 (Samba)
- **Method:** Metasploit exploit/multi/samba/usermap_script
- **Result:** Direct root shell obtained
- **MITRE ATT&CK:** T1190 (Exploit Public-Facing Application)
- **Evidence:** exploits/samba_usermap_backdoor.log

## Incident 2: SSH Brute Force Attack (Hydra)
- **Source IP:** 192.168.56.130
- **Target:** 192.168.56.129:22 (SSH)
- **Attack window:** 2026-12-09 07:13:22 – 07:14:55
- **Method:** Hydra dictionary attack, targeted small wordlist (8 passwords), 4 parallel threads
- **Result:** Valid credentials found — msfadmin:msfadmin
- **MITRE ATT&CK:** T1110.001 (Brute Force: Password Guessing)
- **Evidence:** exploits/hydra_ssh_result.txt, pcaps/hydra_capture.pcap, reports/auth_log_evidence.txt

## Detection
- Wireshark packet capture showed repeated short-lived SSH connections from 192.168.56.130 to 192.168.56.129:22 within a 2-second window — consistent with automated brute-force activity.
- auth.log on the target confirmed matching `Failed password` entries across multiple parallel sshd processes, followed by `Accepted password`.

## Containment Actions Taken
- Blocked attacker IP via: `sudo iptables -A INPUT -s 192.168.56.130 -j DROP`
- Verified block: subsequent SSH connection attempts from 192.168.56.130 timed out.

## Recommendations
- Disable anonymous FTP access (vsftpd)
- Patch/replace outdated Samba (3.0.20) — vulnerable to usermap_script
- Enforce strong, unique SSH credentials (default msfadmin:msfadmin is trivially guessable)
- Implement fail2ban or similar rate-limiting for SSH to slow brute-force attempts