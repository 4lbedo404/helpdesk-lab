# Runbook: Network Connectivity Troubleshooting

**Category:** Network  
**Tier:** L1 / L2  
**Avg Resolution Time:** 10–20 minutes  
**Last Updated:** 2026

---

## When to Use This Runbook

Use this when a user reports:
- "The internet doesn't work"
- "I can't reach the shared drive / intranet / email"
- "Pages load slowly or time out"
- "I can access some sites but not others"

> **First question to ask the user:** "Is this affecting only you, or other people around you too?"  
> If multiple users are affected → likely infrastructure issue → escalate immediately.  
> If only one user → follow this runbook.

---

## The Golden Rule: Work Layer by Layer

Always troubleshoot from **Layer 1 (Physical) up to Layer 7 (Application)**.  
Do not jump to Layer 7 fixes when Layer 3 is the problem.

```
Layer 7 — Application   (browser, app, DNS names)
Layer 4 — Transport     (TCP/UDP, ports, firewall)
Layer 3 — Network       (IP address, routing, gateway)
Layer 2 — Data Link     (switch, MAC address, VLAN)
Layer 1 — Physical      (cable, NIC, Wi-Fi signal)
```

---

## Step-by-Step Diagnostic

### Layer 1 — Physical

**On-site (in person):**
- Is the Ethernet cable plugged in at both ends?
- Is there a link light on the NIC and the switch port?
- If Wi-Fi: signal strength? Try moving closer to the AP.
- Try a different cable or a different switch port.

**Remotely:**
- Ask the user: "Do you see a network icon in the system tray? Does it show a red X or yellow triangle?"
- Red X = no physical/data link connection
- Yellow triangle = connected but no internet (IP or DNS issue)

---

### Layer 3 — IP Address

Run on the affected machine:

```cmd
ipconfig /all
```

**What to check:**

| Field | Expected | Problem if... |
|---|---|---|
| IP Address | 192.168.x.x or 10.x.x.x (company range) | 169.254.x.x = APIPA, DHCP failed |
| Subnet Mask | /24 typically = 255.255.255.0 | Wrong mask = routing broken |
| Default Gateway | Should be set | Blank = can't reach outside subnet |
| DNS Servers | Company DNS or 8.8.8.8 | Blank or wrong = name resolution fails |

**If the IP is 169.254.x.x (APIPA):**
```cmd
ipconfig /release
ipconfig /renew
```
If it still gets APIPA → DHCP server is unreachable → check physical connection, check DHCP server.

**Test gateway reachability:**
```cmd
ping 192.168.1.1    (replace with your actual gateway IP)
```
- If ping succeeds → Layer 3 is OK, go to next step
- If ping fails → routing or physical issue between PC and gateway

---

### Layer 3/4 — Internet Reachability

**Test by IP (bypasses DNS):**
```cmd
ping 8.8.8.8
```
- Succeeds → internet routing is working, DNS may be the issue
- Fails → internet routing is broken (ISP, firewall, gateway issue)

**Test with tracert:**
```cmd
tracert 8.8.8.8
```
- Shows where the path breaks — each hop is a router
- Timeouts at the first hop = local gateway issue
- Timeouts further out = ISP or upstream issue

---

### Layer 7 — DNS Resolution

If `ping 8.8.8.8` works but the user "can't browse":

```cmd
nslookup google.com
nslookup google.com 8.8.8.8
```

- First command uses the configured DNS server
- Second command bypasses it and uses Google DNS directly
- If first fails but second works → your DNS server is the problem

**Fix DNS cache:**
```cmd
ipconfig /flushdns
```

**If DNS server is unreachable:**
- Temporarily set DNS to 8.8.8.8 to restore function
- Then investigate why the internal DNS server is down

---

### Layer 4 — Firewall / Port Blocks

If the user can ping destinations but specific apps or sites fail:

```cmd
netstat -an
```
Look for connections in ESTABLISHED or TIME_WAIT state to the destination.

Test if a specific port is open:
```cmd
telnet smtp.example.com 25
```
(If Telnet is disabled: use `Test-NetConnection` in PowerShell)

```powershell
Test-NetConnection -ComputerName google.com -Port 443
```

If the port test fails → Windows Firewall or network firewall is blocking the traffic.

---

## Common Scenarios and Quick Fixes

| Symptom | Most Likely Cause | Fix |
|---|---|---|
| 169.254.x.x IP | DHCP failure | `ipconfig /release && ipconfig /renew` |
| Can ping IP, not hostname | DNS failure | `ipconfig /flushdns`, check DNS server |
| Can ping gateway, not internet | ISP/firewall issue | Check proxy settings, escalate |
| Some sites work, others don't | DNS, proxy, or firewall filtering | Check proxy settings in browser |
| Slow connection only | Bandwidth, duplex mismatch, Wi-Fi interference | Check NIC duplex settings, Wi-Fi channel |
| VPN connected, no access | Split tunnel config, DNS leak | Disconnect/reconnect VPN, check VPN DNS |

---

## Proxy Settings Check

Many corporate environments use a web proxy. If the user's proxy settings are wrong:

**Windows Settings:**
```
Settings → Network & Internet → Proxy
```

**Internet Explorer / Edge legacy:**
```
Internet Options → Connections → LAN Settings
```

**Command line:**
```cmd
netsh winhttp show proxy
```

---

## Escalation Criteria

Escalate to L2 / Network team if:
- Multiple users are affected
- Gateway or DHCP server is unreachable
- Tracert shows the path breaks at the first router (infrastructure issue)
- VPN issues that persist after disconnect/reconnect
- Suspected firewall rule change needed

---

## Related Runbooks

- [Escalation Matrix](../escalation/escalation-matrix.md)
