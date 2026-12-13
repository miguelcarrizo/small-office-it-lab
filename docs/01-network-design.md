# 01 · Network design and hardware proposal

**Goal:** equip a new 6-room office for Xipiron's Games with workstations, a printer and a wired + wireless network, within a fixed budget per device.

← [Back to README](../README.md)

---

## 1. Requirements

| Item | Requirement |
|---|---|
| Desktops (×11) | Office work (browser, office suite, email). Budget **≤ 550 €** each. |
| Laptops (×5) | Multimedia and light editing, **Ethernet and Wi-Fi**. Budget **≤ 450 €** each. |
| Printer | Shared by the whole office. |
| Network | Router for Internet access, switch for the wired desktops, Wi-Fi for laptops. |
| Site constraint | Office in an industrial estate: **high electromagnetic interference (EMI)**. |

## 2. Hardware choices and why

### Desktop (537.50 € — 12.50 € under budget)

| Component | Choice | Reason |
|---|---|---|
| CPU | AMD Ryzen 5 3400G (4C/8T, Radeon Vega 11) | Enough for office work; integrated graphics saves the cost of a GPU. |
| Motherboard | ASUS PRIME A520M-K | Compatible with the CPU; 2 DDR4 slots for dual channel; M.2 slot; HDMI and Ethernet. |
| RAM | 16 GB (2 × 8 GB) Silicon Power DDR4 | Two modules for dual channel; comfortable multitasking. |
| Storage | Kingston NV3 1 TB M.2 SSD | Much faster than an HDD; 1 TB avoids storage becoming a limit. |
| Monitor | Alurin 23.8" IPS, 1920×1080, 120 Hz | Size and resolution suited to documents and spreadsheets; IPS viewing angles. |
| Keyboard / mouse | Basic models | Budget goes to parts that affect performance; easy to upgrade later. |

### Laptop (399.99 € — 50.01 € under budget)

AMDEVPRO 16: Intel Core i5-8300H (4C/8T, 45 W), 16 GB RAM in 2 slots (upgradeable), 512 GB M.2 SSD, Intel UHD 630, 16" 1920×1080, **Gigabit RJ45 + Wi-Fi 5**, USB-C, HDMI 2.0, Windows 11 Pro.
Integrated graphics are enough for the stated use (multimedia and light editing, not gaming or professional editing).

### Network and printing

| Device | Choice | Reason |
|---|---|---|
| Printer | Brother HL-L2445DW (mono laser) | Ethernet for the switch, automatic duplex, 32 ppm, 250-sheet tray. |
| Router | TP-Link Archer AX23 | Wi-Fi 6 (AX1800) for the laptops, 1 WAN + 4 LAN Gigabit ports, WPA3. |
| Switch | TP-Link TL-SG1024 | 24 Gigabit ports for 11 desktops + printer + uplink with room to grow; unmanaged plug-and-play. |

## 3. Budget

| Equipment | Qty | Unit price | Total |
|---|---:|---:|---:|
| Desktop | 11 | 537.50 € | 5,912.50 € |
| Laptop | 5 | 399.99 € | 1,999.95 € |
| Laser printer | 1 | 139.00 € | 139.00 € |
| Router | 1 | 61.98 € | 61.98 € |
| Switch | 1 | 90.99 € | 90.99 € |
| **Total** | | | **8,204.42 €** |

Savings against the per-device budget: 137.50 € on desktops and 250.05 € on laptops. That covered the printer, which had no budget line of its own.
Cabling is not included.

## 4. Physical topology

Star topology: every desktop is cabled through the walls to a **24-port switch in the HR room**, the most central room. The router and the printer sit in Reception, at the centre of the floor plan. Laptops connect over Wi-Fi.

![Physical topology](../assets/design/physical-topology.png)

## 5. Logical topology and IP plan

One flat network, `192.168.1.0/24`, static addresses grouped by device type:

| Range | Devices |
|---|---|
| `192.168.1.1` | Router / default gateway |
| `192.168.1.10` – `.20` | PC-01 … PC-11 (desktops) |
| `192.168.1.21` – `.25` | PORT-01 … PORT-05 (laptops) |
| `192.168.1.26` | Network printer |

![Logical topology](../assets/design/logical-topology.png)

## 6. Cabling under EMI

The office is in an industrial estate with machinery and electrical installations nearby, so I chose **shielded twisted pair (STP), Cat 6**. The shielding reduces the noise induced on the conductors, which keeps links stable where unshielded cable (UTP) would pick up interference.

## 7. Review notes (added for this repository)

Re-reading my original proposal, I found these issues:

- **Price mismatch.** The printer is quoted at 141.99 € in the text and 139.00 € in the budget table. With 141.99 € the total would be 8,207.41 €.
- **RAM type to double-check.** The laptop listing says "16 GB DDR3", but the i5-8300H supports DDR4 (and LPDDR3). The spec should be confirmed with the manufacturer before ordering.
- **Static addressing for everything** works, but DHCP with reservations would be easier to maintain, and leaving the laptops on DHCP would make more sense.
- **Single flat network.** A guest Wi-Fi network separated from the office network would be a sensible next step.

## Tools used

Dia (topology diagrams), Canva (catalogue sheets for the client), Microsoft Word. As noted in my original submission, ChatGPT was used to format the budget table from my own figures.
