# Help Desk Documentation Hub

> Operational runbooks, troubleshooting guides, and escalation procedures for L1/L2 IT Support.  
> Built from hands-on lab practice — Windows Server 2019, Active Directory, GLPI, Ubuntu Server.

---

## About This Project

This repository documents the procedures I use in my home lab to simulate real Help Desk environments. Every runbook here has been tested on actual VMs — not copied from a textbook.

**Lab environment:**
- Windows Server 2019 (AD DS, DHCP, DNS, GPO)
- Windows 10 (domain-joined client)
- Ubuntu Server 22.04 (GLPI ticketing, Samba, SSH)
- VirtualBox + isolated internal network

---

## Repository Structure

```
helpdesk-lab/
├── runbooks/
│   ├── password-reset.md           # AD password reset procedure
│   ├── account-lockout.md          # Account lockout diagnosis & resolution
│   ├── network-connectivity.md     # Layer-by-layer connectivity troubleshooting
│   └── new-user-onboarding.md      # Full new employee setup checklist
├── checklists/
│   └── daily-helpdesk-checklist.md # L1 technician daily shift checklist
├── troubleshooting/
│   ├── windows-common-errors.md    # Common Windows errors with causes & fixes
│   └── network-diagnostic-flowchart.md  # Visual troubleshooting flowchart
├── escalation/
│   └── escalation-matrix.md        # When and how to escalate tickets
└── templates/
    └── ticket-resolution-template.md   # Standard ticket documentation format
```

---

## Runbooks

| Runbook | Description | Avg Resolution Time |
|---|---|---|
| [Password Reset](runbooks/password-reset.md) | Reset AD user password, handle forced-change scenarios | 3–5 min |
| [Account Lockout](runbooks/account-lockout.md) | Identify lockout source, unlock, prevent recurrence | 5–10 min |
| [Network Connectivity](runbooks/network-connectivity.md) | OSI-layer diagnostic from Layer 1 to Layer 7 | 10–20 min |
| [New User Onboarding](runbooks/new-user-onboarding.md) | Create AD account, assign groups, configure workstation | 20–30 min |

---

## Skills Demonstrated

- **Active Directory** — user management, GPO, OU structure, domain join
- **Windows troubleshooting** — Event Viewer, services, registry, CMD/PowerShell
- **Networking** — TCP/IP, DNS, DHCP, VLAN concepts, OSI model
- **Linux** — SSH, permissions, Samba, systemctl, UFW
- **Ticketing** — GLPI configuration, ticket lifecycle, SLA management, ITIL basics
- **Documentation** — clear technical writing in English and French

---

## Certifications & Training

- TryHackMe SOC Level 1 (in progress) — [Profile](https://tryhackme.com/p/friziabdellatif)
- DTS Infrastructure Digitale — Option Cybersécurité, OFPPT Fès (2024–2026)
- Internship: IT Support @ Ajiw, Fès (2026)

---

*All procedures tested in an isolated VirtualBox lab environment.*
