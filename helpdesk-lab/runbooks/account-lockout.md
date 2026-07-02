# Runbook: Account Lockout — Diagnosis & Resolution

**Category:** Access Management  
**Tier:** L1 / L2  
**Avg Resolution Time:** 5–10 minutes  
**Last Updated:** 2026

---

## When to Use This Runbook

Use this procedure when a user receives:
- "Your account has been locked out" on the Windows login screen
- "The referenced account is currently locked out" error
- Cannot log in despite using the correct password

---

## Quick Resolution (No Investigation Needed)

If this is the user's first lockout and there is no security concern:

1. Open ADUC → locate user → right-click → **Reset Password**
2. In the dialog, check **"Unlock the user's account"**
3. Optionally reset the password if the user is unsure what they were typing
4. Confirm the user can log in
5. Document in the ticket

If the user has been locked out more than once this week, or if you suspect something unusual — **do not just unlock**. Follow the full investigation procedure below.

---

## Full Investigation Procedure

### Step 1 — Identify the lockout source

The lockout was triggered by repeated failed attempts. You need to find **where** the bad attempts came from.

**Option A — Event Viewer on the Domain Controller**

On the DC, open Event Viewer:
```
Windows Logs → Security
```

Filter for **Event ID 4740** (An account was locked out). Double-click the event to see:
- `Account Name` — the locked account
- `Caller Computer Name` — the machine that triggered the lockout

**Option B — Microsoft Account Lockout and Management Tools**

Download `LockoutStatus.exe` (free Microsoft tool). Run it against the username to see which DC processed the lockout and the bad password count.

**Option C — Splunk (if available)**

```spl
index=windows EventCode=4740 Account_Name="jdoe"
| table _time, Caller_Computer_Name, DC_Name
| sort -_time
```

### Step 2 — Identify the root cause

Once you know the source machine, investigate why it was sending bad credentials.

**Common causes:**

| Cause | Signs | Fix |
|---|---|---|
| Cached credentials on old session | Lockout happens immediately on login | Clear cached creds → Control Panel → Credential Manager |
| Mapped network drive with saved password | Lockout happens on reboot or reconnect | Update saved password in Credential Manager |
| Mobile device with old password | Lockout from mobile sync | Update password on the mobile device |
| Scheduled task running as that user | Lockout at regular intervals | Update the task credentials in Task Scheduler |
| Service running as that user | Lockout on service restart | Update the service account password in Services.msc |
| Multiple RDP sessions open | Lockout from background session | End all RDP sessions, clear cached credentials |

### Step 3 — Fix the root cause

Don't just unlock the account — fix the cause or it will lock again in minutes.

**For cached credentials:**
```
Control Panel → Credential Manager → Windows Credentials
```
Remove or update any entries for the user's domain or resources.

**For a mapped drive:**
```
net use * /delete
```
Then re-map with updated credentials.

**For a scheduled task:**
```
Task Scheduler → find the task → Properties → Change User or Group → re-enter password
```

**For a service:**
```
services.msc → find the service → Properties → Log On tab → update password
```

### Step 4 — Unlock the account

Only after fixing the root cause:

ADUC → right-click user → **Reset Password** → check **"Unlock the user's account"**

Or PowerShell:
```powershell
Unlock-ADAccount -Identity "jdoe"

# Verify
Get-ADUser -Identity "jdoe" -Properties LockedOut | Select-Object Name, LockedOut
```

### Step 5 — Verify and monitor

1. Ask the user to log in
2. Wait 5 minutes — if the account locks again, the root cause is not fully fixed
3. Check Event ID 4740 again if it re-locks

---

## Account Lockout Policy Reference

To check your domain's lockout policy:

```
Group Policy Management → Default Domain Policy → Computer Configuration
→ Windows Settings → Security Settings → Account Policies → Account Lockout Policy
```

Standard policy values (may differ in your environment):
- **Account lockout threshold:** 5 invalid attempts
- **Account lockout duration:** 30 minutes
- **Reset account lockout counter after:** 30 minutes

---

## Escalation Criteria

Escalate to L2 or Security team if:
- Account locks again within minutes of unlocking (active attack or script running)
- The locked account is a privileged or admin account
- Event ID 4625 shows lockout attempts from an external or unexpected IP
- The user reports they were not the one trying to log in (possible credential compromise)

---

## Related Runbooks

- [Password Reset](password-reset.md) — if the user also needs a new password
- [Escalation Matrix](../escalation/escalation-matrix.md)
