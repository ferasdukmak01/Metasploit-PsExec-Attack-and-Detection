# Hardening: reducing the risk of PsExec style attacks

This attack used valid Administrator credentials, not a software vulnerability. There is no single patch. The goal is to make the credentials harder to get, shrink what a stolen admin account can reach, and detect the behavior when it happens.

## Protect the credentials
- Limit who holds local and domain admin to the few who need it.
- Use LAPS so every machine has a unique local admin password. One stolen credential then unlocks one host, not the whole domain.
- Keep admin accounts off everyday workstations where they can be harvested.

## Shrink the blast radius
- Restrict remote admin (SMB, WinRM, RDP) to dedicated jump hosts, not any machine.
- Deny network logon for local accounts so a local admin password cannot be reused across the network.

## Detect the behavior
- Keep endpoint protection on. Defender blocked the first attempt in this exercise.
- Turn on PowerShell Script Block Logging and service creation auditing (Event ID 7045) for stronger telemetry.
- Alert on hidden and service-launched PowerShell, the detection rule in this repo.
