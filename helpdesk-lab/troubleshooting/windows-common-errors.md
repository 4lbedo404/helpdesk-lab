# Windows Common Errors — Causes & Fixes

Quick reference for the most frequent Windows errors encountered at the Help Desk.

---

## Login & Authentication Errors

### "The user name or password is incorrect"

**Possible causes:**
- Wrong password (most common)
- Caps Lock on
- Account locked out
- Keyboard layout mismatch (AZERTY vs QWERTY)
- Domain not reachable (laptop offline trying to log in with cached credentials fails if no cache)

**Diagnostic steps:**
```
1. Try logging in with local account to confirm domain connectivity
2. Check: ipconfig /all → is the machine on the network?
3. Check: ping dc01.company.local → is the DC reachable?
4. Check ADUC → is the account locked or disabled?
```

**Fix:** Reset password or unlock account. See [Password Reset runbook](../runbooks/password-reset.md).

---

### "Your account has been locked out"

**Cause:** Too many failed login attempts (threshold defined by GPO).

**Fix:** See [Account Lockout runbook](../runbooks/account-lockout.md).

---

### "The trust relationship between this workstation and the primary domain failed"

**Cause:** The machine's computer account in AD is out of sync. Happens after:
- VM snapshot restore
- Long offline period
- Reinstall without rejoining the domain

**Fix:**
```powershell
# Option 1: Reset from PowerShell (requires local admin)
Test-ComputerSecureChannel -Repair -Credential (Get-Credential)

# Option 2: Unjoin and rejoin the domain
# System Properties → Change → Workgroup (save), reboot
# System Properties → Change → Domain (rejoin), reboot
```

---

### "No logon servers available to service the logon request"

**Cause:** The machine can't reach any domain controller.

**Diagnostic:**
```cmd
ping dc01.company.local       # Can we reach the DC by name?
ping 192.168.1.10             # Can we reach it by IP?
nslookup dc01.company.local   # Is DNS resolving correctly?
nltest /dsgetdc:company.local # Which DC is the machine using?
```

**Likely fixes:**
- Network connectivity issue → use network troubleshooting runbook
- DNS misconfiguration → check that the machine's DNS points to the DC, not a public DNS
- DC is down → escalate to L2

---

## Network Errors

### "Windows was unable to connect to [Network Name]"

**Cause (Wi-Fi):** Wrong password, wrong security type, driver issue, or SSID not in range.

**Fix:**
1. Forget the network: Settings → Wi-Fi → Manage known networks → Forget
2. Reconnect entering the password again
3. If still failing: Device Manager → check Wi-Fi adapter → Update or rollback driver

---

### "Unidentified Network" / No internet access

**Cause:** IP address issue (APIPA), DNS failure, or gateway unreachable.

**Diagnostic:**
```cmd
ipconfig /all     → check for 169.254.x.x (APIPA = DHCP failed)
ping 8.8.8.8      → test internet routing (bypasses DNS)
nslookup google.com  → test DNS resolution
```

**Fix:** See [Network Connectivity runbook](../runbooks/network-connectivity.md).

---

## System & Performance Errors

### Blue Screen of Death (BSOD) — Common Stop Codes

| Stop Code | Common Cause | First Steps |
|---|---|---|
| `IRQL_NOT_LESS_OR_EQUAL` | Driver bug or bad RAM | Check recently installed drivers, run `sfc /scannow` |
| `MEMORY_MANAGEMENT` | RAM issue | Run Windows Memory Diagnostic (`mdsched.exe`) |
| `SYSTEM_THREAD_EXCEPTION_NOT_HANDLED` | Corrupt or incompatible driver | Boot to Safe Mode, check Device Manager |
| `CRITICAL_PROCESS_DIED` | Core Windows process crashed | Run `sfc /scannow`, check Event Viewer |
| `NTFS_FILE_SYSTEM` | Disk error | Run `chkdsk C: /f /r` |
| `PAGE_FAULT_IN_NONPAGED_AREA` | RAM or driver issue | Update drivers, run memory test |

**Diagnostic after any BSOD:**
```cmd
# Check mini dump files
windir\Minidump\

# Check event logs for critical errors
eventvwr.msc → Windows Logs → System → filter by Level: Critical
```

---

### "Windows Resource Protection found corrupt files but was unable to fix some of them"

**Cause:** `sfc /scannow` found corruption it couldn't repair.

**Fix:**
```cmd
# Step 1: Restore system image health
DISM /Online /Cleanup-Image /RestoreHealth

# Step 2: Run SFC again after DISM completes
sfc /scannow

# Step 3: Check SFC log for details
findstr /c:"[SR]" %windir%\Logs\CBS\CBS.log | more
```

---

### High CPU / Memory Usage

**Diagnostic:**
```
Task Manager (Ctrl+Shift+Esc) → Processes tab → sort by CPU or Memory
```

**Common culprits:**

| Process | Cause | Fix |
|---|---|---|
| `Windows Update (svchost.exe)` | Update running in background | Wait for update to complete |
| `Antivirus (MsMpEng.exe)` | Real-time scan | Schedule scans for off-hours |
| `WmiPrvSE.exe` | WMI query loop (often malware indicator) | Check scheduled tasks and startup items |
| `SearchIndexer.exe` | Windows Search rebuilding index | Temporarily disable indexing if urgent |

---

### Disk is Full (C: drive)

**Quick check:**
```cmd
# Show disk usage by folder (run as admin)
dir C:\ /s /a | find "bytes"

# More useful - check large folders:
# Settings → System → Storage → See what's taking space
```

**Common causes and fixes:**

| Cause | Fix |
|---|---|
| Windows Update files | `cleanmgr.exe` → check "Windows Update Cleanup" |
| Recycle Bin | Empty recycle bin |
| Temp files | `%temp%` → delete all files |
| Log files | Check `C:\Windows\Logs` and `C:\inetpub\logs` |
| User Downloads folder | Ask user to clean up |

---

## Office & Application Errors

### Outlook: "Cannot open your default email folders. The file [path].ost is not an OST file"

**Cause:** Corrupt OST cache file.

**Fix:**
1. Close Outlook
2. Navigate to: `%localappdata%\Microsoft\Outlook`
3. Rename the `.ost` file to `.ost.bak`
4. Reopen Outlook — it will recreate the OST by syncing from the server
5. If large mailbox: syncing may take time

---

### "Office application cannot be opened. Try again or repair the Office program"

**Fix:**
```
Control Panel → Programs → Programs and Features → Microsoft Office → Change → Quick Repair
```
If Quick Repair fails → try Online Repair (requires internet).

---

## Useful Commands Reference

```cmd
# System info
systeminfo                    # OS, RAM, domain info
msinfo32                      # Detailed system information GUI

# Disk
chkdsk C: /f                  # Check and fix disk errors (requires reboot)
sfc /scannow                  # System file integrity check
cleanmgr                      # Disk Cleanup

# Network
ipconfig /all                 # Full network config
ipconfig /flushdns            # Clear DNS cache
ipconfig /release && ipconfig /renew  # Renew DHCP lease
netstat -an                   # All active connections and listening ports
nslookup <hostname>           # DNS lookup

# Users and services
net user                      # List local users
net localgroup administrators # List local admins
services.msc                  # Services management GUI
tasklist                      # Running processes
taskkill /PID <pid> /F        # Kill a process by PID
```
