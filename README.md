# DHCP-wireless-router-config
A Cisco Packet Tracer lab where a wireless router hands out IP addresses by DHCP to four PCs, and I check that the PCs can reach each other. The screenshots are numbered **01 to 10** in the order I did the lab.
# Packet Tracer: DHCP Wireless Router Lab

A Cisco Packet Tracer lab where a wireless router hands out IP addresses by DHCP to four PCs, and I check that the PCs can reach each other. The screenshots are numbered **01 to 10** in the order I did the lab (2 Dec 2026).

## The network

```
Wireless Router (192.168.1.1) -- Cluster (ISP cloud) -- ciscolearn.nat.com
        |-- PC0
        |-- PC1
        |-- PC2
        '-- PC3
```

| Setting | Value |
|---|---|
| Network | 192.168.1.0/24 (mask 255.255.255.0) |
| Router / default gateway | 192.168.1.1 |
| DHCP pool | starts at 192.168.1.100, 50 users (.100 to .149) |
| DNS server given to PCs | 209.165.200.226 |

## Screenshots

### Before and after

| # | File | What it shows |
|---|---|---|
| 01 | `01-topology-before-1-pc.png` | Starting topology: router, cluster, server and PC0 |
| 02 | `02-pc0-ip-config-before-dhcp.png` | PC0 on Static with no address |
| 03 | `03-pc0-ip-config-after-dhcp-192-168-1-100.png` | PC0 on DHCP: got 192.168.1.100, "DHCP request successful" |

### Router DHCP setup

| # | File | What it shows |
|---|---|---|
| 04 | `04-router-setup-dhcp-pool-100-149.png` | Router setup page at `http://192.168.1.1`: DHCP enabled, start .100, 50 users |

### All four PCs

| # | File | What it shows |
|---|---|---|
| 05 | `05-topology-after-4-pcs.png` | Topology with PC0 to PC3 connected |
| 06 | `06-pc1-ip-config-dhcp-192-168-1-101.png` | PC1 got 192.168.1.101 |
| 07 | `07-pc2-ip-config-dhcp-192-168-1-102.png` | PC2 got 192.168.1.102 |
| 08 | `08-pc3-ip-config-dhcp-192-168-1-103.png` | PC3 got 192.168.1.103 |

### Checking it works

| # | File | What it shows |
|---|---|---|
| 09 | `09-pc0-ipconfig-all-192-168-1-100.png` | `ipconfig /all` on PC0: address, gateway, DHCP server 192.168.1.1, DNS |
| 10 | `10-pc0-pings-101-100-102-103.png` | PC0 pings the other PCs: 4 sent, 4 received, 0% loss each |

I mistyped a few commands (`ipconfig all/`, `xit`, and an address with no `ping`). Packet Tracer answered "Invalid Command" and I retyped them correctly.

## What I learned

- DHCP gave each PC an address, mask, gateway and DNS server without me typing any of them.
- The router's DHCP pool decides which addresses get handed out. Mine starts at .100, so the PCs got .100 to .103.
- `ipconfig /all` shows the DHCP server, which confirms where the address came from.
- Ping replies from all three other PCs show the LAN works.

## Skills practised

DHCP on a wireless router, router web setup page, reading IP configuration and `ipconfig /all`, testing connectivity with ping.
