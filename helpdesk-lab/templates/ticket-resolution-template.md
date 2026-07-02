# Ticket Resolution Template

Copy this template into GLPI / ServiceNow / Jira when closing a ticket.  
Good ticket notes protect you, help your teammates, and build your knowledge base.

---

## Standard Resolution Note

```
TICKET SUMMARY
--------------
Ticket ID     : [e.g. INC-2026-0492]
Date/Time     : [YYYY-MM-DD HH:MM]
Technician    : [Your name]
User          : [Name, Department]
Priority      : [Critical / High / Medium / Low]

ISSUE REPORTED
--------------
[One clear sentence: what did the user report?]
Example: "User reported inability to log into their Windows workstation after returning from leave."

ROOT CAUSE
----------
[What actually caused the issue?]
Example: "Account was locked out after 5 failed login attempts. User had an old password cached in 
a mapped network drive that kept sending bad credentials."

STEPS TAKEN
-----------
1. Verified user identity via manager confirmation (F. Bensaid, ext. 412)
2. Checked ADUC — confirmed account locked (4 bad password count)
3. Checked Event Viewer (ID 4740) on DC — lockout originated from WKSTN-047
4. Connected to WKSTN-047 — found mapped drive Z: with saved old credentials
5. Cleared stale credentials from Credential Manager
6. Unlocked account in ADUC
7. Reset password (user request) — forced change at next logon
8. Confirmed user logged in successfully and drive Z: reconnected correctly

RESOLUTION
----------
Account unlocked. Stale credentials removed from Credential Manager on WKSTN-047.
Password reset per user request. User confirmed normal access restored at 14:32.

PREVENTION NOTE
---------------
[Optional: what would prevent this from happening again?]
Example: "Advised user to update saved credentials in Credential Manager whenever they change 
their password. Consider adding a KB article about this pattern."

TIME SPENT    : 12 minutes
STATUS        : Resolved / Closed
```

---

## Blank Template (Copy This)

```
TICKET SUMMARY
--------------
Ticket ID     :
Date/Time     :
Technician    :
User          :
Priority      :

ISSUE REPORTED
--------------


ROOT CAUSE
----------


STEPS TAKEN
-----------
1.
2.
3.
4.

RESOLUTION
----------


PREVENTION NOTE
---------------


TIME SPENT    :
STATUS        :
```

---

## Template: Escalation Handoff Note

Use this when escalating a ticket to L2 or another team.

```
ESCALATION NOTE
---------------
Escalating to   : [L2 / Network Team / Security Team / App Team]
Escalated at    : [YYYY-MM-DD HH:MM]
Escalated by    : [Your name]
Reason          : [Why this exceeds L1 scope]

ISSUE SUMMARY
-------------
[One paragraph: what is the problem, who is affected, what is the business impact]

WHAT L1 HAS ALREADY TRIED
--------------------------
1. [Step + result]
2. [Step + result]
3. [Step + result]

CURRENT STATE
-------------
[Is the user still blocked? Is it partially resolved? What is the situation right now?]

NEXT STEP SUGGESTION
--------------------
[Optional: what you think L2 should try first, based on your investigation]

ATTACHMENTS
-----------
[ ] Screenshot of error
[ ] Event Viewer export
[ ] ipconfig /all output
[ ] Other: ________________
```

---

## Template: User Communication — Issue Acknowledged

Use when you've received the ticket and are working on it.

```
Subject: [Ticket #INC-XXXX] Your IT request — Acknowledged

Hello [Name],

Thank you for contacting IT Support.

I have received your ticket regarding [brief description of issue] and I am currently 
investigating. 

I will update you within [timeframe per SLA] with either a resolution or a status update.

Ticket reference: INC-XXXX
Priority: [High / Medium / Low]

Do not hesitate to contact me if the situation changes.

Best regards,
[Your name]
IT Support — Tier 1
```

---

## Template: User Communication — Issue Resolved

```
Subject: [Ticket #INC-XXXX] Resolved — [Brief description]

Hello [Name],

Your issue has been resolved.

Summary of what was done:
[2–3 sentences: what was the problem, what was done to fix it]

If you experience this issue again, or if the resolution did not fully fix the problem, 
please reply to this email or open a new ticket referencing INC-XXXX.

Thank you for your patience.

Best regards,
[Your name]
IT Support — Tier 1
```

---

## What Makes a Good Ticket Note

✅ **Do:**
- Write clearly enough that someone who was not on the call can understand what happened
- Include specific steps, not vague descriptions ("cleared credentials in Credential Manager on WKSTN-047" not "fixed the credential issue")
- Include the root cause, not just the fix
- Note the exact time the user confirmed resolution
- Document what you tried even if it didn't work

❌ **Do not:**
- Write "fixed" with no explanation
- Include the user's password in ticket notes
- Use abbreviations your teammates won't understand
- Leave the ticket in "In Progress" after resolution without closing it

---

*Good documentation is what separates a professional technician from someone just clicking through tickets.*
