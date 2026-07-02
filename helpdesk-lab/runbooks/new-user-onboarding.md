# Runbook: New User Onboarding

**Category:** User Management  
**Tier:** L1 / L2  
**Avg Resolution Time:** 20–30 minutes  
**Last Updated:** 2026

---

## When to Use This Runbook

Use when HR or a manager submits a request to:
- Create a new employee account
- Set up a new workstation
- Provision access for a new team member

> ⚠️ **Never create a user account without a formal request from HR or an authorized manager.**  
> Verbal requests are not sufficient. Require a ticket or written authorization.

---

## Information Required Before Starting

Collect all of the following before touching anything:

| Field | Example | Where It Comes From |
|---|---|---|
| Full name | Youssef El Amrani | HR request |
| Username format | y.elamrani | Company naming convention |
| Department | IT Support | HR request |
| Job title | Help Desk Technician | HR request |
| Manager | Fatima Bensaid | HR request |
| Start date | 2026-09-01 | HR request |
| OU placement | OU=IT,OU=Users,DC=company,DC=local | Internal IT policy |
| Security groups | GRP_IT_Support, GRP_VPN_Users | Manager request |
| Software needed | Office 365, Chrome, GLPI | Manager request |
| Ticket number | INC-2024-0892 | Ticketing system |

---

## Procedure

### Phase 1 — Create the Active Directory Account

**In ADUC:**

1. Navigate to the correct OU for the department
2. Right-click → **New → User**
3. Fill in:
   - First name, Last name
   - User logon name (e.g. `y.elamrani`)
4. Set a **temporary password** meeting complexity requirements
5. Check **"User must change password at next logon"**
6. Do NOT check "Account is disabled"
7. Click **Next → Finish**

**Add to security groups:**

Right-click the new user → **Add to a group**  
Add all groups from the request.

Verify via the **Member Of** tab in user Properties.

**PowerShell alternative:**
```powershell
New-ADUser `
  -Name "Youssef El Amrani" `
  -GivenName "Youssef" `
  -Surname "El Amrani" `
  -SamAccountName "y.elamrani" `
  -UserPrincipalName "y.elamrani@company.local" `
  -Path "OU=IT,OU=Users,DC=company,DC=local" `
  -AccountPassword (ConvertTo-SecureString "TempPass@2026" -AsPlainText -Force) `
  -ChangePasswordAtLogon $true `
  -Enabled $true

# Add to groups
Add-ADGroupMember -Identity "GRP_IT_Support" -Members "y.elamrani"
Add-ADGroupMember -Identity "GRP_VPN_Users" -Members "y.elamrani"
```

---

### Phase 2 — Set Up Email (if using Exchange / Microsoft 365)

**Microsoft 365 Admin Center:**
1. Log in to `admin.microsoft.com`
2. Users → Active Users → Add a user
3. Fill in name, username, domain
4. Assign a license (e.g. Microsoft 365 Business Standard)
5. Or, if using Azure AD Connect (hybrid): the M365 account will sync automatically from AD

**Verify:**
- User appears in Exchange → Recipients → Mailboxes
- Send a test email to the new address

---

### Phase 3 — Prepare the Workstation

**If assigning an existing machine:**

1. Verify the machine is joined to the domain: `System Properties → Computer Name → Domain`
2. If not joined, join it:
   - System Properties → Change → Domain → enter domain name → use domain admin credentials → reboot
3. Log in with a local admin or IT account
4. Update Windows: `Settings → Windows Update → Check for updates`
5. Install required software from the list in the request
6. Remove any previous user's personal files (get permission first)

**If setting up a new machine:**

1. Run Windows Setup, skip Microsoft account (use domain join instead)
2. Join the domain after setup
3. Apply relevant GPOs: `gpupdate /force`
4. Install standard software package

---

### Phase 4 — Test the New Account

Before handing over to the user:

1. Log in as the new user on the workstation
2. Verify forced password change prompt appears
3. Set a new password, confirm it meets policy
4. Verify mapped network drives appear (if GPO is set up)
5. Verify printer mapping (if applicable)
6. Verify email works
7. Verify VPN access (if applicable)
8. Verify access to required shared folders — not more, not less (least privilege)

---

### Phase 5 — Hand Over to User

Provide the user with:
- Their username
- Temporary password (verbally or via secure channel — never email in plaintext)
- IT support contact info
- Brief explanation: "You'll be prompted to change your password on first login"

---

### Phase 6 — Document and Close

Update the ticket with:
- AD account created: username, OU, groups assigned
- M365/email provisioned: license type
- Workstation assigned: hostname, serial number
- Software installed
- Handed over to user at: [date/time]
- Confirmed by: [user's confirmation]

---

## Common Issues

| Problem | Cause | Fix |
|---|---|---|
| GPOs not applying to new user | OU membership wrong | Move user to correct OU, `gpupdate /force` |
| Network drives not mapping | Wrong group membership | Add to the correct security group |
| Can't join domain | DNS wrong on workstation | Point DNS to domain controller IP |
| M365 license not available | All licenses assigned | Contact admin to purchase additional licenses |
| User can't log in on first attempt | Password complexity not met during setup | Reset from ADUC with stronger temp password |

---

## Security Checklist

Before considering this ticket complete:

- [ ] User created only with access they need (least privilege)
- [ ] No admin rights unless explicitly authorized
- [ ] Forced password change enabled
- [ ] Account verified in correct OU
- [ ] Ticket signed off by manager or HR contact
- [ ] Sensitive credentials not transmitted via unencrypted channels

---

## Related Runbooks

- [Password Reset](password-reset.md) — if user has issues with first login
- [Escalation Matrix](../escalation/escalation-matrix.md)
