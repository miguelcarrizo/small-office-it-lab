# TKT-001 · One-way ping failure between two Windows 11 hosts

| Field | Value |
|---|---|
| Category | Network / Host firewall |
| Priority | Medium (blocked the connectivity test; no user impact in the lab) |
| Status | ✅ Resolved |

← [Troubleshooting log](README.md)

## Summary

`ping` from Windows 1 to Windows 2 timed out (100 % loss), while `ping` from Windows 2 to Windows 1 worked. Cause: the inbound ICMPv4 Echo Request rule was disabled in Windows Defender Firewall on Windows 2.

## Environment

- Windows 1: `192.168.1.9/24`, Windows 2: `192.168.1.11/24`, gateway `192.168.1.1`
- Both Windows 11 VMs in VirtualBox, on the same subnet
- Static IPv4 configured by hand and checked with `ipconfig` on both machines

## Symptoms

- From Windows 1, `ping 192.168.1.11` returned *"Tiempo de espera agotado para esta solicitud"* (Request timed out) for every packet: **100 % loss**.
- From Windows 2, `ping 192.168.1.9`: 4 sent, 4 received, 0 % loss.

## Diagnosis

| # | Check | Result | What it ruled out |
|---|---|---|---|
| 1 | `ipconfig` on both hosts | IP, mask and gateway as planned | Wrong addressing / different subnets |
| 2 | Ping in the **reverse** direction (W2 → W1) | Works, 0 % loss | Cabling, virtual adapter, switching, routing: the path exists and carries traffic both ways (an echo reply travels W1 → W2) |
| 3 | Only the requests **arriving at Windows 2** fail | — | Points at Windows 2 dropping inbound ICMP |
| 4 | Windows 2 → `wf.msc` → Inbound Rules | *File and Printer Sharing (Echo Request – ICMPv4-In)* **disabled** | Confirmed root cause |

The key step was #2. If the reverse ping works, the problem is not "the network": it is a filter on the host that doesn't answer.

## Root cause

Windows Defender Firewall on Windows 2 had the inbound ICMPv4 Echo Request rule disabled (Windows 11 ships with it disabled), so it silently dropped incoming pings. Windows 1 answered pings, so on that machine the rule had to be enabled, which explains why only one direction failed.

## Resolution

On Windows 2: *Windows Defender Firewall with Advanced Security* (`wf.msc`) → Inbound Rules → enabled **File and Printer Sharing (Echo Request – ICMPv4-In)**.

Equivalent from PowerShell (reference, not used in the lab):

```powershell
Get-NetFirewallRule -DisplayGroup "*Printer*" | Where-Object DisplayName -like "*ICMPv4*" |
    Format-Table DisplayName, Profile, Enabled
Enable-NetFirewallRule -Name "FPS-ICMP4-ERQ-In"
```

## Verification

Ping repeated in both directions: 4/4 received, 0 % loss.

![Windows 1 to Windows 2 after the fix](../assets/network/ping-win1-to-win2.png)

## Prevention / notes

- **A failing ping doesn't mean the host is down.** Many hosts block ICMP on purpose. When ICMP is blocked, test a port the service really uses (`Test-NetConnection 192.168.1.11 -Port 445`, for example).
- **Only open what is needed, where it is needed.** Enabling the rule for the *Private* profile only, and only within the local subnet, is tighter than enabling it everywhere.
- **Evidence:** I didn't keep a screenshot of the failing state at the time. Next time: capture the failure first.
