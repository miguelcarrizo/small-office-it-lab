# 03 · Network configuration and connectivity testing

**Goal:** put two Ubuntu VMs and two Windows 11 VMs on the same network with static IPv4 settings, and prove they can reach each other in both directions.

← [Back to README](../README.md)

---

## 1. VirtualBox adapters

The Ubuntu VMs use a **bridged adapter** on the host's physical NIC (Realtek 2.5GbE). With a bridged adapter each VM appears on the physical network as its own device, so the VMs can talk to each other directly.
Because the second machine is a clone, I checked that the **MAC addresses are different**. Duplicate MACs on one network segment cause erratic connectivity.

![VirtualBox bridged adapter](../assets/network/virtualbox-bridged-adapter.png)

## 2. Addressing

| Host | IPv4 | Mask | Gateway | DNS |
|---|---|---|---|---|
| Ubuntu 1 | 192.168.1.6 | 255.255.255.0 | 192.168.1.1 | 8.8.8.8 |
| Ubuntu 2 | 192.168.1.8 | 255.255.255.0 | 192.168.1.1 | 8.8.8.8 |
| Windows 1 | 192.168.1.9 | 255.255.255.0 | 192.168.1.1 | 8.8.8.8 |
| Windows 2 | 192.168.1.11 | 255.255.255.0 | 192.168.1.1 | 8.8.8.8 |

**Ubuntu:** in GNOME Settings → Network → Wired → IPv4, method *Manual* (NetworkManager). Verified with `ip addr` / `ip -4 addr show enp0s3` and `ip route` (default route via `192.168.1.1`).

![Ubuntu static IPv4](../assets/network/ubuntu1-static-ipv4.png)

**Windows:** in the *Internet Protocol Version 4 (TCP/IPv4)* properties of the adapter. Verified with `ipconfig`.

**About `8.8.8.8`:** it is Google's public DNS resolver. DNS translates names such as `www.google.com` into IP addresses. Without a working DNS server, the machines could reach IPs but not names.

## 3. Connectivity matrix

| From → To | Command | Result |
|---|---|---|
| Ubuntu 1 → Ubuntu 2 | `ping -c 4 192.168.1.8` | 4/4 received, 0 % loss, avg 1.74 ms |
| Ubuntu 2 → Ubuntu 1 | `ping -c 4 192.168.1.6` | 4/4 received, 0 % loss |
| Windows 1 → Windows 2 | `ping 192.168.1.11` | **First 100 % loss**, then 4/4 after the fix ([TKT-001](../troubleshooting/TKT-001-ping-blocked-by-windows-firewall.md)) |
| Windows 2 → Windows 1 | `ping 192.168.1.9` | 4/4 received, 0 % loss, < 1 ms |

![Ubuntu 1 to Ubuntu 2](../assets/network/ping-ubuntu1-to-ubuntu2.png)
![Windows 1 to Windows 2 after the fix](../assets/network/ping-win1-to-win2.png)
![Windows 2 to Windows 1](../assets/network/ping-win2-to-win1.png)

## 4. Command-line equivalents (reference)

In the lab I used the graphical tools. These are the equivalent commands I would use to script or document the same configuration. They were **not** part of the original lab:

```bash
# Ubuntu (NetworkManager)
nmcli connection modify "Wired connection 1" ipv4.method manual \
  ipv4.addresses 192.168.1.6/24 ipv4.gateway 192.168.1.1 ipv4.dns 8.8.8.8
nmcli connection up "Wired connection 1"
```

```powershell
# Windows (run as administrator)
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 192.168.1.9 -PrefixLength 24 -DefaultGateway 192.168.1.1
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 8.8.8.8
```

## 5. What I would change

- **Isolation:** bridged mode places the lab on my home LAN, which also uses `192.168.1.0/24`. A VirtualBox *Internal Network* or *NAT Network* would avoid conflicts with real devices and with the home router's DHCP pool.
- **Test in layers:** next time I'll check the address (`ipconfig` / `ip addr`), then the gateway, then the other host, then a name (`nslookup`), in that order, and record each result. That shows which layer fails, not just *that* something fails.
