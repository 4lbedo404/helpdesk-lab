# Daily Help Desk Checklist — L1 Technician

**Use this checklist at the start and end of every shift.**  
It keeps the queue clean, ensures SLAs are respected, and makes handoffs to the next shift smooth.

---

## Start of Shift

### 1. Review the ticket queue (first 15 minutes)

- [ ] Open the ticketing system (GLPI / ServiceNow / Jira)
- [ ] Check tickets assigned to you — read every status note
- [ ] Check the unassigned queue — pick up anything within your scope
- [ ] Check for SLA breaches — any ticket near or past its response deadline gets priority
- [ ] Note any overnight tickets that came in — users may not know their ticket exists

### 2. Check for known issues

- [ ] Check the internal IT bulletin board or Teams/Slack IT channel for known outages
- [ ] Check Microsoft 365 Service Health Dashboard (if your org uses M365): `admin.microsoft.com → Health`
- [ ] If there's a known major incident, prepare a status message to send users who call about it

### 3. Check systems

- [ ] Verify domain controllers are reachable: `ping dc01.company.local`
- [ ] Verify DHCP server is running
- [ ] Check event logs on the DC for any overnight errors (Event Viewer → Windows Logs → System)
- [ ] If monitoring dashboards exist (Nagios, PRTG, Zabbix): review alert summary

---

## During Shift

### Ticket handling rules

- [ ] Acknowledge every new ticket within the SLA response time (typically 15–30 min for Critical, 2–4h for Normal)
- [ ] Add a status note to every ticket you touch — even if "investigating, no resolution yet"
- [ ] Never leave a ticket with no update for more than 2 hours during your shift
- [ ] If you're stuck on a ticket for more than 30 minutes, consult the escalation matrix
- [ ] Always document what you tried, even when it didn't work — this helps the next technician

### Communication rules

- [ ] Respond to users within SLA timeframes
- [ ] If a fix will take longer than expected, proactively update the user — don't wait for them to follow up
- [ ] Use professional language in all ticket notes (they may be read by managers or auditors)
- [ ] Never promise a fix time you're not sure you can meet

---

## End of Shift

### Ticket handoff

- [ ] All tickets assigned to you have a current status note
- [ ] Any in-progress tickets have a "next step" note so the next technician knows what to do
- [ ] Any tickets waiting on the user have a "waiting for user response" status
- [ ] Escalated tickets are confirmed received by L2 / the receiving technician

### Documentation

- [ ] All resolved tickets are fully documented with root cause and resolution steps
- [ ] Any new issue patterns you noticed today are logged (e.g. "3 users reported slow VPN today — may be related")
- [ ] If you created or modified any configuration today, document what changed and why

### System check

- [ ] Review ticket queue one final time before leaving
- [ ] Confirm no critical tickets are sitting unacknowledged
- [ ] Check for any scheduled maintenance or change windows tonight that the next shift needs to know about

---

## Weekly Tasks (do on Monday or as assigned)

- [ ] Review any recurring tickets from last week — is there a pattern that needs a permanent fix?
- [ ] Check if any AD accounts have been inactive for 90+ days (report to manager)
- [ ] Verify all pending new-user onboarding tickets are on track
- [ ] Check printer queues for stuck jobs
- [ ] Verify backup jobs completed successfully over the weekend (if in scope)

---

## Reference: Ticket Priority Definitions

| Priority | Description | Response SLA | Resolution SLA |
|---|---|---|---|
| **Critical** | Complete outage, many users affected, business stopped | 15 min | 2 hours |
| **High** | One user or service fully down, work blocked | 30 min | 4 hours |
| **Medium** | Partial issue, workaround exists | 2 hours | 8 hours |
| **Low** | Minor issue, not blocking work | 4 hours | 2 business days |
| **Request** | New access, software, hardware request | 4 hours | Per agreed timeline |

---

*This checklist is based on ITIL incident management principles and adapted for a Tier 1 Help Desk environment.*
