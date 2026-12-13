# Metasploit-PsExec-Attack-and-Detection
# Metasploit PsExec: Attack and Detection

I scanned a Windows Domain Controller, used valid admin credentials to get a SYSTEM shell with Metasploit, then detected the attack in Splunk and built a real-time alert that fires on it.

## Overview

This walks the full purple team cycle on a Windows Domain Controller: recon with Nmap, access with Metasploit psexec, detection in Splunk using Sysmon, and a working alert that proves the detection fires. Run in a controlled environment on systems I own.

## Environment

- Windows Server 2022 Domain Controller (target)
- Kali Linux (attacker)
- Splunk with Sysmon forwarding from the server

## The attack

1. **Recon.** An Nmap scan of the server returned the ports that fingerprint a Domain Controller: Kerberos (88), LDAP (389), DNS (53), and SMB (445). That tells an attacker it is a high value box.
2. **Access.** Metasploit's psexec module authenticated over SMB with valid Administrator credentials and ran a payload. Windows Defender blocked the first attempt. With real-time protection off, the payload opened a Meterpreter session running as NT AUTHORITY\SYSTEM, full control of the DC.

MITRE ATT&CK: T1046 (Network Service Discovery), T1021.002 (SMB / Windows Admin Shares), T1569.002 (Service Execution), T1059.001 (PowerShell).

## The detection

Sysmon Event ID 1 (process creation) logged the payload with its full command line. The rule keys on PowerShell launched with a hidden window, which is how the payload hides and which normal use almost never does.

```
index=main source="WinEventLog:Microsoft-Windows-Sysmon/Operational" powershell "-w hidden"
```

This was saved as a real-time Splunk alert that triggers when results are greater than 0. It fired on the live attack when the exploit was re-run.

## Results

| Step | Tool | Result |
|------|------|--------|
| Recon | Nmap | Mapped the DC, open ports confirmed Kerberos, LDAP, DNS, SMB |
| Access | Metasploit psexec | SYSTEM shell on the DC (Defender blocked the first try) |
| Detection | Splunk, Sysmon Event ID 1 | Caught the hidden PowerShell payload |
| Alert | Splunk real-time | Fired on the live attack |

## Reducing the risk

The attack used valid admin credentials, so there is no single patch. You shrink the blast radius and detect the behavior:

- Limit who holds local and domain admin, and do not reuse admin passwords across hosts (LAPS).
- Restrict remote admin (SMB, WinRM, RDP) to dedicated jump hosts.
- Keep endpoint protection on. It blocked the first attempt here.
- Alert on hidden and service-launched PowerShell, which is the lateral movement fingerprint.

## The AI error (where AI got it wrong)

The first detection search used parsed fields (ParentImage, Image) and returned 0 results, which looked like the attack went undetected. The events were there the whole time; those fields were not extracted in this Splunk setup. Keying on the raw command line text fixed it. Lesson: a zero result search does not mean no attack. Confirm your fields parse before you trust a rule.

## Project structure

| File | What it shows |
|------|---------------|
| README.md | This overview |
| detections/psexec_hidden_powershell.spl | The Splunk rule that catches the payload |
| remediation/hardening.md | Steps to reduce the risk |
| screenshots/ | The attack and detection evidence |
