# Small Office IT Lab — Xipiron's Games

Hands-on IT support lab built during my first year of **ASIR** (Network and Computer Systems Administration) at UOC.
One fictional company, three pieces of work: designing its network, managing its user accounts on **Ubuntu** and **Windows 11**, and configuring and troubleshooting connectivity between virtual machines.

> Everything here was done by me on my own virtual machines. The tasks come from my coursework; the write-up, the troubleshooting tickets and the review notes are new for this repository. Course materials are not included. The screenshots are from my lab, so the UI is in Spanish.

---

## The scenario

**Xipiron's Games** is a small video-game studio (fictional) moving into a new office:

| Area | Equipment |
|---|---|
| Reception | 1 desktop, network printer, router |
| HR & Administration | 2 desktops, 1 laptop, central switch |
| Creative | 3 desktops, 1 laptop |
| Actors | 3 desktops, 1 laptop |
| Sound | 2 desktops, 1 laptop |
| Meeting room | 1 laptop |

**Total:** 11 desktops, 5 laptops, 1 printer, 1 router, 1 switch, on one `192.168.1.0/24` network.

## What this lab shows

| Skill | Where |
|---|---|
| Hardware selection against requirements and budget | [01 · Network design](docs/01-network-design.md) |
| Physical and logical topology, IP addressing plan, cabling choice | [01 · Network design](docs/01-network-design.md) |
| User and group lifecycle on Linux (`useradd`, `usermod`, `chage`, account lock) | [02 · User accounts](docs/02-user-account-lifecycle.md) |
| User and group lifecycle on Windows with PowerShell (`*-LocalUser`, `*-LocalGroup*`) | [02 · User accounts](docs/02-user-account-lifecycle.md) |
| Windows Registry policies (logon notice, locked display settings) | [02 · User accounts](docs/02-user-account-lifecycle.md) |
| Static IPv4, gateway and DNS on Ubuntu and Windows, VirtualBox bridged networking | [03 · Network configuration](docs/03-network-configuration.md) |
| Connectivity testing and **diagnosing a one-way ping failure** | [TKT-001](troubleshooting/TKT-001-ping-blocked-by-windows-firewall.md) |
| Process monitoring and control on Linux and Windows | [04 · Process management](docs/04-process-management.md) |
| Writing guidance for non-technical users | [05 · End-user guide](docs/05-end-user-guide-laptop-performance.md) |

## Highlight: a real incident, worked like a ticket

While testing connectivity, `ping` from Windows 1 to Windows 2 failed with 100 % loss, but the opposite direction worked.
A path that works one way rules out cabling, addressing and routing, which points at the destination host filtering traffic.
The inbound **ICMPv4 Echo Request** rule was disabled in Windows Defender Firewall on Windows 2. I enabled it, re-tested both directions, and documented it.
→ [Full ticket](troubleshooting/TKT-001-ping-blocked-by-windows-firewall.md)

All tickets: [troubleshooting/](troubleshooting/README.md)

## Lab environment

```mermaid
flowchart LR
    subgraph HOST["Windows 11 host · VirtualBox"]
        NIC["Physical NIC<br/>Realtek 2.5GbE"]
        U1["Ubuntu 1<br/>192.168.1.6"]
        U2["Ubuntu 2<br/>192.168.1.8"]
        W1["Windows 1<br/>192.168.1.9"]
        W2["Windows 2<br/>192.168.1.11"]
    end
    GW["Gateway 192.168.1.1"]
    DNS["DNS 8.8.8.8"]
    U1 & U2 & W1 & W2 --- NIC
    NIC --- GW --- DNS
```

| Component | Detail |
|---|---|
| Hypervisor | Oracle VirtualBox on a Windows 11 host |
| Linux VMs | Ubuntu Desktop (GNOME) |
| Windows VMs | Windows 11 (build 10.0.26200) |
| Network mode | Bridged adapter (Ubuntu VMs verified in screenshots), unique MAC per VM |
| Addressing | Static IPv4, mask `/24`, gateway `192.168.1.1`, DNS `8.8.8.8` |

## Repository structure

```
small-office-it-lab/
├── README.md
├── docs/
│   ├── 01-network-design.md
│   ├── 02-user-account-lifecycle.md
│   ├── 03-network-configuration.md
│   ├── 04-process-management.md
│   └── 05-end-user-guide-laptop-performance.md
├── troubleshooting/
│   ├── README.md
│   ├── TKT-001-ping-blocked-by-windows-firewall.md
│   ├── TKT-002-new-localuser-parameter-errors.md
│   └── TKT-003-invalid-login-shell.md
└── assets/          screenshots and diagrams
```

## What I would do differently

Looking back at the lab with a support mindset:

- **DHCP with reservations instead of all-static addressing.** 18 hand-typed addresses are 18 chances for a typo or a conflict.
- **Isolate the lab.** Bridged mode put the VMs on my real home network. An *Internal Network* or *NAT Network* would avoid clashing with real devices on `192.168.1.0/24`.
- **Keep the plan and the lab consistent.** The lab used `192.168.1.11` for Windows 2, which my own IP plan reserves for PC-02.
- **Never type passwords on the command line.** `ConvertTo-SecureString "…" -AsPlainText` leaves the password in the PowerShell history. `Read-Host -AsSecureString` avoids that.
- **Script repetitive admin work.** Creating 15 accounts by hand is where typos come from (see [TKT-003](troubleshooting/TKT-003-invalid-login-shell.md)).
- **Capture the failure, not only the fix.** For TKT-001 I only kept screenshots of the successful tests.

## About me

I'm Miguel Carrizo, a first-year ASIR student looking for my first role in **IT Support / Help Desk**.
More projects on my [GitHub profile](https://github.com/miguelcarrizo) · [LinkedIn](https://www.linkedin.com/in/miguel-carrizo-it/)
