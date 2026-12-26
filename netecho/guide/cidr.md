---
layout: netecho
title: CIDR Calculator · NetEcho user guide
description: "Work out a subnet’s range, netmask and size, offline."
---

# CIDR Calculator

## What it does

The CIDR Calculator works out a subnet from an IPv4 address and prefix: its network address, broadcast address,
first and last usable hosts, netmask and size. It doesn't use the network, so it works offline.

## Using it

- Type an address with a prefix, such as `192.168.1.10/24`. A netmask works too, such as
  `192.168.1.10 255.255.255.0`. Without one, the Prefix setting is used (/24 to start).
- Change the **Prefix** to see how the subnet grows or shrinks.
- **Use My Network** fills in the network you're connected to.

## Reading the results

| Field | What it means |
| --- | --- |
| Network | The subnet's first address, which names it. |
| Broadcast | The last address, which reaches every device in the subnet. |
| First Host, Last Host | The range devices can use. |
| Netmask, Wildcard Mask, Binary Netmask | The prefix written in other ways. The wildcard mask is the netmask inverted, as some routers want. |
| Total Addresses, Usable Hosts | The subnet's size. Usable hosts leaves out the network and broadcast addresses. |
| Address Type | Private (RFC 1918), Public, Carrier-grade NAT, Link-local, Loopback, Multicast and so on. |

Tap a value to copy it. **CIDR Table** lists every prefix from /0 to /32 with its netmask and size.

The CIDR Calculator doesn't save to History, as it gives the same answer every time.
