# Campus Network Design (Cisco Packet Tracer)

A 3-site enterprise network: HQ with 5 VLANs (4 user + management), two branch offices, multi-area OSPF with a redundant WAN triangle, DHCP, ACL-based segmentation, NAT/PAT to a simulated ISP, and hardened switches (port security, SSH only).

Built to practise the full CCNA-level stack in one connected design instead of isolated labs.

## Topology

```
                      Internet (ISP, loopback 8.8.8.8)
                             |
                        Gi0/1|
   VLAN 10/20/30/40/99   +---------+
   PCs--[SW-HQ]---Gi0/0--|  R1-HQ  |
                         +----+----+
                  Se0/0/0 /       \ Se0/0/1
                         /         \
              +---------+           +---------+
              |  R2-B1  |-----------|  R3-B2  |
              +----+----+ Se0/0/1   +----+----+
                   |     Se0/0/1         |
               [SW-B1]--PC           [SW-B2]--PC
```

## IP plan

| Network | Subnet | Gateway | Notes |
|---|---|---|---|
| VLAN 10 IT | 192.168.10.0/24 | .1 (R1) | DHCP |
| VLAN 20 HR | 192.168.20.0/24 | .1 (R1) | DHCP, protected from Sales |
| VLAN 30 Sales | 192.168.30.0/24 | .1 (R1) | DHCP |
| VLAN 40 Guest | 192.168.40.0/24 | .1 (R1) | DHCP, internet only |
| VLAN 99 Mgmt | 192.168.99.0/24 | .1 (R1) | SW-HQ = .2 |
| Branch 1 LAN | 172.16.1.0/24 | .1 (R2) | DHCP, SW-B1 = .2 |
| Branch 2 LAN | 172.16.2.0/24 | .1 (R3) | DHCP, SW-B2 = .2 |
| R1 - R2 | 10.0.12.0/30 | R1 .1 / R2 .2 | serial, R1 = DCE |
| R1 - R3 | 10.0.13.0/30 | R1 .1 / R3 .2 | serial, R1 = DCE |
| R2 - R3 | 10.0.23.0/30 | R2 .1 / R3 .2 | serial, R2 = DCE |
| R1 - ISP | 203.0.113.0/30 | R1 .2 / ISP .1 | NAT outside |

## Design

- **VLANs + inter-VLAN routing:** router-on-a-stick on R1 (`Gi0/0.10/.20/.30/.40/.99`), trunk to SW-HQ.
- **OSPF (multi-area):** WAN triangle and HQ VLANs in Area 0, Branch 1 LAN in Area 1, Branch 2 LAN in Area 2. R2 and R3 are ABRs, so HQ sees branch LANs as `O IA` routes. Passive interfaces on all LAN-facing ports. R1 originates the default route.
- **Redundancy:** the R2-R3 link means any single WAN link can fail and OSPF reroutes.
- **DHCP:** R1 serves VLANs 10-40, R2/R3 serve their own branch LANs.
- **ACLs:** `GUEST-IN` blocks Guest from all internal ranges (internet still allowed); `SALES-IN` blocks Sales from HR.
- **NAT/PAT:** overload on R1's ISP interface for HQ and both branches.
- **Switch hardening:** port security (sticky MAC, max 1, shutdown), PortFast + BPDU guard on access ports, unused ports shut down, SSHv2 only, no Telnet.

## Files

| File | What |
|---|---|
| `campus-network.pkt` | Packet Tracer file |
| `configs/` | Running configs for every device |
| `screenshots/` | Test evidence |

## Build notes (Packet Tracer)

1. Devices: 4x Cisco 2911 (R1, R2, R3, ISP), 2x 2960 for branches, 1x 2960 for HQ, PCs.
2. R1, R2, R3: power off, add an **HWIC-2T** module (gives `Se0/0/0`, `Se0/0/1`), power on.
3. Cabling:
   - R1 Gi0/0 - SW-HQ Gi0/1 (trunk), R1 Gi0/1 - ISP Gi0/0
   - R1 Se0/0/0 - R2 Se0/0/0, R1 Se0/0/1 - R3 Se0/0/0, R2 Se0/0/1 - R3 Se0/0/1
   - R2 Gi0/0 - SW-B1 Gi0/1, R3 Gi0/0 - SW-B2 Gi0/1
   - HQ PCs on SW-HQ Fa0/1 (IT), Fa0/2 (HR), Fa0/3 (Sales), Fa0/4 (Guest)
4. Paste the configs from `configs/`. If a `clock rate` is rejected, that end is DCE-less, so move the command to the other side.
5. Set every PC to DHCP.

## Test plan

| # | Test | Expected result |
|---|---|---|
| 1 | Each PC gets an IP by DHCP | Correct subnet per VLAN |
| 2 | `ping` IT to HR | Success |
| 3 | `ping` Sales to HR | Blocked |
| 4 | Guest to IT/HR/Sales | Blocked |
| 5 | Guest to `8.8.8.8` | Success |
| 6 | `show ip ospf neighbor` on R1 | 2 neighbors, FULL |
| 7 | `show ip route ospf` on R1 | `O IA` routes for 172.16.1.0 and 172.16.2.0 |
| 8 | HQ PC to Branch 1 and Branch 2 PCs | Success |
| 9 | Any PC to `8.8.8.8`, then `show ip nat translations` | Success, entries on R1 |
| 10 | Shut `Se0/0/0` on R1, ping HQ to Branch 1 | Still works via R3, `tracert` shows new path |
| 11 | `ssh -l admin 192.168.99.2` from PC-IT | Login works, `telnet` refused |
| 12 | Plug a different PC into SW-HQ Fa0/1 | Port goes err-disabled |

## Key takeaways

- **Multi-area OSPF:** keeping each branch LAN in its own area limits what each router has to track. ABRs (R2, R3) hand HQ the branch networks as `O IA` routes, and passive interfaces on LAN-facing ports stop OSPF hellos going where no router exists.
- **Redundancy:** a hub-and-spoke WAN fails if a spoke link fails. Adding the R2-R3 link makes a triangle, so OSPF recalculates and traffic reroutes when any one link is lost.
- **ACL design:** extended ACLs work best close to the source, applied inbound on the VLAN subinterface. Order matters, so the Guest ACL permits DHCP and its own subnet first, and only then denies internal ranges. Otherwise guests could not get an address or reach their own gateway.
- **NAT:** every interface that receives traffic to be translated needs `ip nat inside`, including the serial links carrying branch traffic, not just the HQ VLANs.
- **Layer 2 security:** port security with sticky MAC, BPDU guard on edge ports and shutting unused ports together make it hard to plug in a rogue device.
- **Next steps:** add HSRP for gateway redundancy and an IPsec site-to-site VPN between branches.

## Tools

Cisco Packet Tracer, Cisco IOS CLI.
