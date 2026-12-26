---
layout: netecho
title: Interfaces · NetEcho user guide
description: "Everything iOS shares about each connected network."
---

# Interfaces

## What it does

Interfaces shows everything iOS tells apps about each network your iPhone or iPad is connected to: Wi-Fi,
cellular, a wired adapter, a VPN or Personal Hotspot. It reads what the device already knows, sends nothing on
the network, and saves nothing to History.

## Switching networks

When the device is on more than one network, such as Wi-Fi with cellular data on, or a VPN, a switcher at the top
picks which one to show. The one in use comes first, marked **In Use**. With more than three, the switcher is a
menu. On iPad in landscape, the networks are listed in the middle column instead.

The page reads the networks again whenever the connection changes. Pull down to read them again yourself.

## Reading the results

**IPv4**

| Field | What it means |
| --- | --- |
| Address | This device's address on the network. |
| Subnet, Netmask | The network's range, as CIDR (such as `192.168.1.0/24`) and as a netmask. |
| Usable Hosts | How many addresses the network has for devices. |
| Broadcast | The address that reaches every device on the network. |
| Other End | For a VPN or other point-to-point link, the address at the far end. |
| Router | The gateway the network uses to reach other networks. |
| Public IP | The address the internet sees, for the network in use (if Settings > Privacy > Show Public IP is on). |

**IPv6** lists each IPv6 address with its prefix length and scope: **Global** addresses reach the internet,
**Unique local** ones (fd…) stay inside your network, and **Link-local** ones (fe80…) only reach the same link.
Then the IPv6 router and public IP.

**Interface**

| Field | What it means |
| --- | --- |
| Type, Interface | The kind of network and its BSD name, such as `en0` for Wi-Fi or `pdp_ip0` for cellular. |
| Status | In Use, or Connected but not the one iOS sends through. |
| MTU | The largest packet the interface sends, in bytes. Usually 1500 on Wi-Fi; lower on cellular and VPNs. |
| Technology | For cellular, the radio in use, such as 5G NSA or LTE. |
| Internet Over | Whether the network reaches the internet over IPv4, IPv6 or both. |
| Low Data Mode | On when Low Data Mode is turned on for this network in Settings. |
| Costly Data | Yes for cellular and hotspots, which iOS treats as costly. |

**DNS and Proxy** applies to every network: the DNS servers and search domains iOS is using (a VPN can set its
own), and the HTTP proxy, if one is set.

Tap a value to copy it, or to ping or trace an address. **Share Results** copies everything, or exports it as a
spreadsheet.

## Common problems

- **No Wi-Fi network name.** iOS only tells apps the Wi-Fi network's name if they can use your location, which
  NetEcho doesn't ask for. Settings > Wi-Fi shows it.
- **No MAC address.** iOS doesn't let apps read hardware addresses.
- **A VPN shows as more than one interface, or not at all.** iOS keeps some VPN-style interfaces for itself, and
  NetEcho only shows ones with an address. A VPN that's connected but not in use may show as Connected.
- **Values look out of date.** Pull down to read again.
