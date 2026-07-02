# Runbook: Active Directory Password Reset

**Category:** Access Management  
**Tier:** L1  
**Avg Resolution Time:** 3–5 minutes  
**Last Updated:** 2026

---

## When to Use This Runbook

Use this procedure when a user:
- Cannot log in and believes their password is incorrect
- Has forgotten their password
- Receives a "password expired" message
- Is locked out AND their password needs resetting (see also: [Account Lockout](account-lockout.md))

---

## Prerequisites

- Access to **Active Directory Users and Computers (ADUC)** with appropriate permissions
- Verified identity of the requesting user (see Identity Verification below)
- A ticket number open in the ticketing system (GLPI or equivalent)

---

## Identity Verification

Before resetting any password, verify the user's identity. Never reset a password based on an email or message alone.

**Verification methods (use at least one):**
- Manager confirmation (call or email the user's direct manager)
- Employee ID or staff number
- Answer to a pre-registered security question
- In-person request with ID badge

> ⚠️ **Security note:** Social engineering attacks often impersonate employees to trigger password resets. When in doubt, escalate to your supervisor rather than proceeding.

---

## Procedure

### Step 1 — Open ADUC and locate the user

```
Start → Windows Administrative Tools → Active Directory Users and Computers
```

Or via Run: `dsa.msc`

Navigate to the correct OU, or use **Find** (Ctrl+F) to search by:
- Display name
- Username (sAMAccountName)
- Email address

### Step 2 — Check account status before resetting

Right-click the user → **Properties** → **Account** tab.

Check for:
- `Account is locked out` checkbox — if checked, see [Account Lockout](account-lockout.md) first
- `Account is disabled` — if disabled, this is a different issue; do not re-enable without authorization
- Password expiry settings — note whether the account uses a custom policy

### Step 3 — Reset the password

Right-click the user → **Reset Password**

In the dialog:
1. Enter a **temporary password** that meets your organization's complexity requirements
   - Minimum 8 characters (or per policy)
   - Mix of uppercase, lowercase, number, special character
   - Example format: `Temp@2026` (do NOT reuse this exact example in production)
2. Confirm the temporary password
3. ✅ Check **"User must change password at next logon"**
4. If the account was also locked: ✅ check **"Unlock the user's account"**
5. Click **OK**

### Step 4 — Communicate the temporary password securely

**Do:**
- Call the user directly and give the password verbally
- Use an encrypted internal messaging system if available

**Do not:**
- Send the password by unencrypted email
- Leave the password in a voicemail
- Write it in the ticket notes visible to all agents

### Step 5 — Confirm successful login

Ask the user to:
1. Log in with the temporary password
2. Change it immediately when prompted
3. Confirm they can access their usual resources

Stay on the call/chat until they confirm success.

### Step 6 — Document and close the ticket

Use the [Ticket Resolution Template](../templates/ticket-resolution-template.md).

Required fields:
- User's name and department
- Verification method used
- Time of reset
- Whether account was also unlocked
- Confirmation of successful login

---

## Common Issues During This Procedure

| Problem | Likely Cause | Fix |
|---|---|---|
| "The password does not meet requirements" | Complexity policy not met | Check fine-grained password policy for this OU |
| Reset succeeds but user still can't log in | Account is disabled or locked at workstation | Check account status again; check local workstation cache |
| User can log in but gets "must change password" loop | Password reset flag + expired password conflict | Reset again with a stronger temp password |
| User reports same issue next day | Password shared, phishing, or malware | Escalate to L2/security team |

---

## Escalation Criteria

Escalate to L2 or Security if:
- The same account is reset more than twice in one week
- The user reports they did not request a password reset (possible account compromise)
- The account belongs to an administrator or privileged user
- You suspect social engineering

See [Escalation Matrix](../escalation/escalation-matrix.md) for contacts and SLA.

---

## PowerShell Alternative (for admins with PS access)

```powershell
# Reset password and force change at next logon
Set-ADAccountPassword -Identity "jdoe" -Reset -NewPassword (ConvertTo-SecureString "Temp@2026" -AsPlainText -Force)
Set-ADUser -Identity "jdoe" -ChangePasswordAtLogon $true

# Unlock the account if needed
Unlock-ADAccount -Identity "jdoe"

# Verify status
Get-ADUser -Identity "jdoe" -Properties LockedOut, PasswordExpired, PasswordLastSet
```

---

## Related Runbooks

- [Account Lockout](account-lockout.md) — if the account is locked in addition to the password issue
- [New User Onboarding](new-user-onboarding.md) — if the user is new and has never logged in
