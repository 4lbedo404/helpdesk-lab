# Escalation Matrix

When to escalate, who to escalate to, and how to hand off properly.

---

## The Rule on Escalation

> **Escalate early, not late.**  
> It is never a failure to escalate. It is a failure to sit on a ticket you can't resolve while the SLA clock ticks.  
> If you've been stuck for 30 minutes with no clear path forward — escalate.

---

## When to Escalate to L2 (Technical Escalation)

Escalate when the issue requires:

| Scenario | Reason |
|---|---|
| Server-side changes (AD, DNS, DHCP, GPO at domain level) | Requires elevated privileges |
| Network infrastructure changes (switch, firewall, router config) | Beyond L1 scope |
| The same user has the same issue 3+ times | Root cause analysis needed |
| A workstation needs reimaging | Requires L2 tools/access |
| VPN configuration or server-side VPN issues | Requires network team |
| Exchange/email server configuration issues | Server access required |
| Database or application server errors | Application team scope |
| Security incidents (suspected malware, unauthorized access, account compromise) | Security team required |
| Any issue affecting 3+ users simultaneously | Potential major incident |

---

## When to Escalate to Security Team (Security Escalation)

Escalate **immediately and directly** to the security team when:

- A user reports they did NOT request a password reset that was performed
- An account is being locked out repeatedly with no clear cause (possible brute force)
- A user received an email that appears to be phishing and clicked a link
- A machine is exhibiting unusual behavior (unexpected processes, high outbound traffic, files encrypted)
- A user reports being asked to install software by someone claiming to be IT (social engineering)
- Any BSOD or crash on a server (not just a workstation)
- You see Event ID 4624 logons at unusual hours on an admin account

**Do not wait.** Security incidents degrade faster the longer you wait.

---

## Escalation by Issue Type

| Issue Type | First Escalation | Second Escalation |
|---|---|---|
| Password / account | L1 handles → L2 if unusual pattern | Security team if suspected compromise |
| Network - single user | L1 handles → L2 if infrastructure needed | Network team |
| Network - multiple users | Immediately to L2/Network team | Management if business impact |
| Email issues | L1 basic → L2 for server-side | Exchange admin |
| Security incident | Immediately to Security team | Management + CISO |
| Hardware failure - workstation | L2 for repair/replacement | Vendor (warranty) |
| Server down | Immediately to L2 and management | Vendor support |
| Software / application | L1 basic → L2 → Application team | Vendor support |

---

## How to Write a Good Escalation Note

A bad escalation note: *"User can't connect to the internet, please help."*

A good escalation note follows this format:

```
TICKET: [ticket number]
USER: [name, department, contact]
ISSUE: [one clear sentence describing the problem]

WHAT I HAVE ALREADY TRIED:
- [Step 1 and result]
- [Step 2 and result]
- [Step 3 and result]

CURRENT STATE: [what is the situation right now]
IMPACT: [is the user blocked? how many users? business impact?]
URGENCY: [does this need to be fixed in the next hour, or is it lower priority?]

RELEVANT LOGS/SCREENSHOTS: [attached or link to ticket]
```

Never escalate without documenting what you already tried. L2 will just repeat your steps if you don't.

---

## Escalation Response Times (Internal SLA)

| Priority | L1 → L2 Escalation SLA | L2 → L3 Escalation SLA |
|---|---|---|
| Critical | Immediately (call, not just ticket) | 30 minutes |
| High | Within 30 minutes of receiving | 2 hours |
| Medium | Within 2 hours | Next business day |
| Low | When L1 determines it's beyond scope | Next business day |

---

## Escalating a Security Incident — Step by Step

1. **Do not power off the machine** (preserves forensic evidence unless actively encrypting data)
2. **Disconnect it from the network** (unplug Ethernet or disable Wi-Fi — isolate it)
3. **Call the security team directly** — do not just create a ticket
4. **Do not attempt to "fix" it yourself** — evidence preservation is more important than uptime
5. **Document the exact time you noticed the issue** and what the user reported
6. **Preserve logs** — take screenshots of anything unusual before it disappears

---

## De-escalation

If you receive an escalated ticket and resolve it at your level:
- Document the full resolution
- Update the original ticket
- Notify the person who escalated
- Consider writing a knowledge base article if it was a new issue

---

*See also: [Daily Checklist](../checklists/daily-helpdesk-checklist.md) for SLA monitoring during shift.*
