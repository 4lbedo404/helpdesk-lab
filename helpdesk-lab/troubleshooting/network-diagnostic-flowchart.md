# Network Diagnostic Flowchart

Visual decision tree for diagnosing network connectivity issues.  
Rendered automatically by GitHub — paste the Mermaid code into any compatible editor to view.

---

## Flowchart

```mermaid
flowchart TD
    A([User reports: no internet / network issue]) --> B{Multiple users\naffected?}

    B -->|Yes| C[Major incident\nEscalate to L2/Network team immediately]
    B -->|No - single user| D[Check physical layer]

    D --> E{Link light on\nNIC and switch?}
    E -->|No| F[Check cable\nTry different port\nReplace cable if needed]
    F --> E
    E -->|Yes| G[Run: ipconfig /all]

    G --> H{IP address\nrange?}
    H -->|169.254.x.x APIPA| I[DHCP failure\nRun: ipconfig /release then /renew]
    I --> J{Got valid IP?}
    J -->|No| K[DHCP server unreachable\nEscalate to L2]
    J -->|Yes| L[Ping default gateway]

    H -->|Valid company IP| L

    L --> M{Gateway\npings?}
    M -->|No| N[Check: correct gateway configured?\nCheck: physical path to gateway\nEscalate if needed]
    M -->|Yes| O[Ping 8.8.8.8]

    O --> P{8.8.8.8\nping works?}
    P -->|No| Q[Internet routing blocked\nCheck: firewall rules\nCheck: proxy settings\nEscalate if needed]
    P -->|Yes| R[Test DNS\nnslookup google.com]

    R --> S{DNS\nresolves?}
    S -->|No| T[DNS failure\nRun: ipconfig /flushdns\nSet DNS to 8.8.8.8 temporarily\nCheck DNS server status]
    S -->|Yes| U{Specific app\nor all apps?}

    U -->|All apps fail| V[Check proxy settings\nCheck Windows Firewall\nEscalate to L2]
    U -->|Specific app only| W[App-level issue\nCheck app config\nCheck firewall port rules\nContact app vendor]

    T --> X{Issue\nresolved?}
    X -->|Yes| Z([Document and close ticket])
    X -->|No| K

    V --> Z
    W --> Z
    C --> Z

    style A fill:#1a2235,color:#e2e8f0,stroke:#3b82f6
    style Z fill:#1a2235,color:#00e5b0,stroke:#00e5b0
    style C fill:#2d1515,color:#f87171,stroke:#ef4444
    style K fill:#2d1515,color:#f87171,stroke:#ef4444
```

---

## Quick Reference: What Each Test Tells You

| Test | Command | Success means | Failure means |
|---|---|---|---|
| Physical | Check link lights | L1 is OK | Cable/NIC/switch port issue |
| IP Config | `ipconfig /all` | Has valid IP | DHCP failure if 169.254.x.x |
| Gateway | `ping <gateway IP>` | L3 local routing is OK | Local routing or physical issue |
| Internet | `ping 8.8.8.8` | ISP/WAN routing is OK | Firewall or ISP issue |
| DNS name | `nslookup google.com` | DNS is working | DNS server down or misconfigured |
| Port test | `Test-NetConnection -Port 443` | Specific service reachable | Firewall blocking that port |

---

## Notes for Reading This Flowchart

- Always start from the **top** and work down — never skip steps
- If you jump straight to Step 5 and it works, you've missed the actual root cause
- "Escalate to L2" means the fix requires access or skills beyond L1 scope — do not delay escalation
- Always document which steps you ran and what the output was before escalating

---

*For the step-by-step procedure version of this flowchart, see [Network Connectivity Runbook](../runbooks/network-connectivity.md).*
