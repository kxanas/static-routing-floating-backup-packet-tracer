# static-routing-floating-backup-packet-tracer
Cisco Packet Tracer lab: two offices connected by static routing with a floating static backup route through a third router (AD 5).
# Static Routing with Floating Static Backup Route (Cisco Packet Tracer)

## Overview
This project connects two office networks using **static routing**. The main route is a direct serial link between the two office routers. If that link fails, a **floating static route** with a higher administrative distance (AD 5) takes over and sends traffic through a third router. No dynamic routing protocol is used.

## Topology
![Network Topology](STATICROUTE.png)

## Network Design

| Section | Colour | Details |
|---------|--------|---------|
| Office 1 (LAN 1) | Yellow | Router3(2), Switch S1, PC0 on 192.168.10.0/24 |
| Office 2 (LAN 2) | Orange | Router0, Switch S2, PC1 on 192.168.20.0/24 |
| Backup router | Green | Router3, which connects to both office routers |

- **Main route:** Router3(2) and Router0 are connected directly over 30.0.0.0/30.
- **Backup route:** Router3(2) to Router3 (10.0.0.0/30), then Router3 to Router0 (20.0.0.0/30).
- The backup route is only used if the direct link goes down.

## IP Addressing

| Link or LAN | Network | Addresses |
|-------------|---------|-----------|
| LAN 1 | 192.168.10.0/24 | Router3(2) Fa0/0 = 192.168.10.254 |
| LAN 2 | 192.168.20.0/24 | Router0 Fa0/0 = 192.168.20.254 |
| Main link | 30.0.0.0/30 | Router0 Se1/0 = 30.0.0.1, Router3(2) Se1/1 = 30.0.0.2 |
| Backup link 1 | 10.0.0.0/30 | Router3 Se1/0 = 10.0.0.1, Router3(2) Se1/0 = 10.0.0.2 |
| Backup link 2 | 20.0.0.0/30 | Router0 Se1/1 = 20.0.0.1, Router3 Se1/1 = 20.0.0.2 |

PC0 and PC1 use their router's Fa0/0 address as the default gateway.

## Static Routes

| Router | Destination | Next hop | AD | Purpose |
|--------|-------------|----------|----|---------|
| Router3(2) | 192.168.20.0/24 | 30.0.0.1 | 1 | Main |
| Router3(2) | 192.168.20.0/24 | 10.0.0.1 | 5 | Floating backup |
| Router0 | 192.168.10.0/24 | 30.0.0.2 | 1 | Main |
| Router0 | 192.168.10.0/24 | 20.0.0.2 | 5 | Floating backup |
| Router3 | 192.168.10.0/24 | 10.0.0.2 | 1 | Transit for backup |
| Router3 | 192.168.20.0/24 | 20.0.0.1 | 5 | Transit for backup |

## Technologies Used
- Static routing
- Floating static routes (administrative distance)
- Serial point-to-point links
- IP addressing and subnetting
- Cisco 2811 routers and 2960 switches

## Objectives
- Configure static routes between two remote LANs
- Add a floating static backup route with a higher AD
- Verify that the backup route stays hidden while the main link is up
- Test failover by shutting down the main link
- Confirm connectivity before and after failover

## Verification
- `show ip route` on Router3(2) shows `S 192.168.20.0/24 [1/0] via 30.0.0.1` while the main link is up
- Ping from PC0 to PC1 succeeds
- `tracert` from PC0 shows the direct path
- **Failover test:** shut down Se1/1 on Router3(2), run `show ip route`, and the route changes to `S 192.168.20.0/24 [5/0] via 10.0.0.1`
- Ping and `tracert` again, which now go through Router3
- Run `no shutdown` and confirm the main path returns

## Sample Configuration
```
! Router3(2)
ip route 192.168.20.0 255.255.255.0 30.0.0.1
ip route 192.168.20.0 255.255.255.0 10.0.0.1 5

! Router0
ip route 192.168.10.0 255.255.255.0 30.0.0.2
ip route 192.168.10.0 255.255.255.0 20.0.0.2 5

! Router3 (backup transit)
ip route 192.168.10.0 255.255.255.0 10.0.0.2
ip route 192.168.20.0 255.255.255.0 20.0.0.1 5
```

## How to Open
Download the `.pkt` file (or the zip) and open it in Cisco Packet Tracer.

## Result
PC0 and PC1 communicate over the direct link. When the direct link fails, the floating static routes activate and traffic continues through Router3 without any manual change.
