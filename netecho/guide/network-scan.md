---
layout: netecho
title: Network Scan · NetEcho user guide
description: "Find the devices on your Wi-Fi, with names and types."
---

# Network Scan

## What it does

Network Scan finds the devices on the Wi-Fi or wired network you're connected to: computers, phones, printers,
TVs and the router. It checks every address in your network's range.

Only scan networks you own or have permission to test.

## Running it

There's nothing to type: tap **Scan Network**. The top of the screen shows the network's range (such as
`192.168.1.0/24`, 254 addresses), this device's address and the router's.

NetEcho finds a device if it:

- announces itself with **Bonjour**, as Apple devices, printers and many TVs do, or
- answers a **ping**, or
- accepts or refuses a connection on port **80, 443, 445 or 62078**.

A device that does none of these, as some firewalls do, won't show.

### Large networks

On a network larger than usual (more than 254 addresses), NetEcho asks first, with an estimate of how long it
would take. You can scan all of it, with NetEcho kept open until it finishes, or just the 254 addresses around
this device.

## Options

| Option | Choices | Default | What it means |
| --- | --- | --- | --- |
| Wait per Address | 0.5, 1 or 2 s | 1 s | How long to wait for each address to answer. Longer finds slow devices but takes more time. |

## Reading the results

- Each device shows its address, its name and type when it announces them (such as an Apple TV called "Living
  Room", a printer or the router), how it was found, and its ping time.
- This iPhone or iPad is marked, and so is the router.
- Tap a device to copy its address, or to ping, port scan or trace it.

## Common problems

- **A device you know is there doesn't show.** It may be asleep, on another network such as guest Wi-Fi, or
  not answering any of the checks above. See
  [support](../support.html#network-scan-doesnt-find-a-device-i-know-is-there).
- **Only this device is found.** Allow NetEcho to use the local network. See
  [Local Network permission](./#local-network-permission). Some routers also keep Wi-Fi devices from seeing
  each other.
- **No MAC addresses.** iOS doesn't let apps read them. See
  [support](../support.html#why-doesnt-network-scan-show-mac-addresses).
- **On cellular.** Network Scan needs Wi-Fi or a wired connection: cellular is your carrier's network.
