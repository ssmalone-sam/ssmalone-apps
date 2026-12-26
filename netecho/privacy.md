---
redirect_from:
  - /netcheck/privacy.html
layout: netecho
title: NetEcho privacy policy
description: "What NetEcho sends, to whom, and what stays on your device."
---

# NetEcho privacy policy

Last updated: 23 December 2026

NetEcho (formerly NetCheck) is an iPhone and iPad app for testing networks. This policy explains what it does with information.

## Summary

- NetEcho doesn't collect personal information, and has no accounts.
- It has no analytics, advertising or tracking.
- The developer doesn't receive any information from the app.
- Your history of runs, favorites and settings stay on your device.
- If you run Speed Test with **M-Lab**, M-Lab publishes the test's results, including your public IP address.
  See [Speed Test with M-Lab](#speed-test-with-m-lab).

To do its job, NetEcho sends network requests to the hosts you test and to a few outside services, listed
below. Those services see your IP address and what you ask them, as with any connection on the internet.

## What NetEcho sends, and to whom

| Feature | Sent to | What they see |
| --- | --- | --- |
| Ping, Multi-Ping, Traceroute, Port Scan | The host or address you enter, and the routers on the way to it | Your IP address and the test traffic |
| Network Scan | Every address on the local network you're connected to (Wi-Fi or wired): a ping, and a connection attempt on ports 80, 443, 445 and 62078 | Devices on your network see your device's local address and the scan traffic. Nothing leaves your local network. |
| Device names in Network Scan | Devices on your local network, using Bonjour | NetEcho listens for the names and types devices announce, such as printers, speakers and Apple TVs. This stays on your local network. |
| Public IP on Home | [ipify](https://www.ipify.org) (api.ipify.org, and api6.ipify.org when your network has IPv6) | Your public IPv4 and IPv6 addresses. Asked when the app opens and when your connection changes. Turn it off in Settings > Privacy > Show Public IP. |
| DNS Lookup | Your device's DNS server, or Cloudflare (1.1.1.1), Google (8.8.8.8) or Quad9 (9.9.9.9) if you choose one | The name or address you look up |
| Names for addresses in Ping, Multi-Ping, Traceroute and Network Scan | Your device's DNS server | The addresses being looked up |
| Whois | IANA (whois.iana.org and data.iana.org), then the registry and registrar for the domain or address | The domain or address you look up |
| Speed Test with iperf3 Server | The iperf3 server you enter, such as a computer on your network | Your IP address and the test traffic |
| Speed Test with M-Lab | [Measurement Lab](https://www.measurementlab.net) (locate.measurementlab.net and the nearest M-Lab server) | Your public IP address, the test traffic and its measurements, and the app's name and version. **M-Lab publishes these as open data.** See below. |

Interfaces and the CIDR Calculator work entirely on your device and send nothing.

NetEcho doesn't control these services. Their own privacy policies apply to what they receive.

### Speed Test with M-Lab

When you choose M-Lab as Speed Test's server, the test runs against Measurement Lab (M-Lab), a free, open
service that measures internet performance for research. M-Lab keeps each test's results and **publishes them
as open data, including your public IP address and the date and time**, and keeps them indefinitely. M-Lab may
also work out roughly where you are from your IP address. Anyone can download this data. NetEcho tells you this
before your first M-Lab test, and sends M-Lab nothing else about you. M-Lab's
[privacy policy](https://www.measurementlab.net/privacy/) applies to this data.

To test speed without M-Lab, choose iperf3 Server and test against a computer of your own. To take M-Lab out of
Speed Test altogether, turn off Settings > Privacy > M-Lab Speed Tests.

### Wi-Fi Only

With Settings > Network > Wi-Fi Only turned on, NetEcho doesn't run its tools or look up your public IP over
cellular. Nothing is sent until you're connected to Wi-Fi or a wired network.

### Copying and exporting results

Copy Results, Share as Text and Export CSV put a tool's results on your clipboard or in the share sheet. They
go only where you choose to paste or send them, such as Mail, Files or Messages. NetEcho doesn't send them
anywhere itself.

## What stays on your device

| Information | Why | How to delete it |
| --- | --- | --- |
| History: each run's tool, target, settings, one-line result and time, up to 500 runs | So you can see past results and run them again | Swipe left on a run in History, or use Settings > History > Clear History. Deleting the app deletes it too. |
| Multi-Ping host list | So the list is there next time | Swipe left on a host in Multi-Ping |
| Favorites: the hosts and addresses you star in each tool, and Multi-Ping's saved host lists, up to 20 each | So you can run them again with one tap. Clearing History keeps them. | Remove from Favorites in each tool: tap the star or long press, or swipe left on a Multi-Ping list. Deleting the app deletes them too. |
| Settings: appearance, app icon, Wi-Fi Only, public IP lookup | To remember your choices | Deleting the app |

This information is stored in the app's own storage on your device. Like other app data, it's included in
your iPhone or iPad's backups if you back it up to iCloud or a computer.

## Permissions

NetEcho asks for access to your local network, so it can test devices on it, such as your router, and so
Network Scan can find the devices on it and their Bonjour names. You can change this in the iPhone or iPad's
Settings > Privacy & Security > Local Network.

NetEcho can't read the hardware (MAC) addresses of devices on your network: iOS doesn't allow apps to.

## Children

NetEcho doesn't collect information from anyone, including children.

## Changes

If this policy changes, the new version will be posted here with a new "Last updated" date.

## Contact

Questions about this policy: see [Support](support.html).
