# AD Attack Path Assessment

Active Directory attack path assessment across retired HTB machines,
simulating real-world attack paths from initial foothold to Domain Admin.
Each assessment includes enumeration, exploitation, MITRE ATT&CK mapping,
and remediation guidance.

> Performed against retired HackTheBox machines in an authorized lab
> environment for educational purposes.

## Summary

| | |
|---|---|
| **Environment** | Retired HTB machines: Forest, [Active, Monteverde, Support] |
| **Starting point** | Unauthenticated network access |
| **Outcome** | Domain Admin / full domain compromise on each target |
| **Techniques covered** | AS-REP Roasting, Kerberoasting, ACL abuse, DCSync, [RBCD/ADCS] |

## Machines

| Machine | Difficulty | Key techniques | Write-up |
|---|---|---|---|
| Forest | Easy | AS-REP Roasting, Account Operators abuse, DCSync | [writeups/01-forest.md](writeups/01-forest.md) |
| Active | Easy | GPP password extraction, Kerberoasting | [writeups/02-active.md](writeups/02-active.md) |
| Monteverde | Medium | Azure AD Connect credential extraction | [writeups/03-monteverde.md](writeups/03-monteverde.md) |
| Support | Easy/Medium | Resource-Based Constrained Delegation (RBCD) | [writeups/04-support.md](writeups/04-support.md) |

*(Remove a row until that write-up is actually finished and committed.)*

## Methodology

Each write-up follows the same structure:

1. **Enumeration** — host discovery, service enumeration, AD object enumeration
2. **Foothold** — initial credential access or exploitation
3. **Privilege escalation** — the path to Domain Admin
4. **MITRE ATT&CK mapping** — each step tagged with its technique ID
5. **Root cause and remediation** — what misconfiguration enabled the attack, and how to fix it

## Repository structure

```
ad-attack-path/
├── writeups/          # Per-machine assessment write-ups
├── screenshots/        # Evidence, organized by machine, redacted
├── report/             # Consolidated assessment report (PDF)
├── attack-mapping.md   # Full ATT&CK technique matrix across all machines
└── remediation.md      # Prioritized remediation list across all findings
```

## Tools used

Nmap, Impacket, BloodHound, NetExec, Evil-WinRM, Hashcat, PowerView, rpcclient, enum4linux

## Key takeaway

Across these environments, the recurring theme is **indirect privilege
escalation through group membership and ACL misconfigurations** rather than
software vulnerabilities — the kind of attack path real AD environments are
most exposed to.

## Disclaimer

All testing was performed against retired, publicly available HackTheBox
machines in an isolated lab environment. No production systems were tested.
No flags, credentials, or sensitive data are included in this repository.
