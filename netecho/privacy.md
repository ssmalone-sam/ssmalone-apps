---
redirect_from:
  - /netcheck/privacy.html
title: NetEcho privacy policy
---

# NetEcho privacy policy

Last updated: 20 December 2026

NetEcho (formerly NetCheck) is an iPhone app for testing networks. This policy explains what it does with information.

## Summary

- NetEcho doesn't collect personal information, and has no accounts.
- It has no analytics, advertising or tracking.
- The developer doesn't receive any information from the app.
- Your history of runs stays on your iPhone.

To do its job, NetEcho sends network requests to the hosts you test and to a few outside services, listed
below. Those services see your IP address and what you ask them, as with any connection on the internet.

## What NetEcho sends, and to whom

| Feature | Sent to | What they see |
| --- | --- | --- |
| Ping, Multi-Ping, Traceroute, Port Scan | The host or address you enter, and the routers on the way to it | Your IP address and the test traffic |
| Public IP on Home | [ipify](https://www.ipify.org) (api.ipify.org) | Your public IP address. Asked when the app opens and when your connection changes. Turn it off in Settings > Privacy > Show public IP. |
| DNS Lookup | Your iPhone's DNS server, or Cloudflare (1.1.1.1), Google (8.8.8.8) or Quad9 (9.9.9.9) if you choose one | The name or address you look up |
| Names for addresses in Ping, Multi-Ping and Traceroute | Your iPhone's DNS server | The addresses being looked up |
| Whois | IANA (whois.iana.org and data.iana.org), then the registry and registrar for the domain or address | The domain or address you look up |

NetEcho doesn't control these services. Their own privacy policies apply to what they receive.

## What stays on your iPhone

| Information | Why | How to delete it |
| --- | --- | --- |
| History: each run's tool, target, settings, one-line result and time, up to 500 runs | So you can see past results and run them again | Swipe left on a run in History, or use Settings > History > Clear History. Deleting the app deletes it too. |
| Multi-Ping host list | So the list is there next time | Swipe left on a host in Multi-Ping |
| Settings: appearance, app icon, public IP lookup | To remember your choices | Deleting the app |

This information is stored in the app's own storage on your iPhone. Like other app data, it's included in
your iPhone's backups if you back it up to iCloud or a computer.

## Permissions

NetEcho asks for access to your local network, so it can test devices on it, such as your router. You can
change this in the iPhone's Settings > Privacy & Security > Local Network.

## Children

NetEcho doesn't collect information from anyone, including children.

## Changes

If this policy changes, the new version will be posted here with a new "Last updated" date.

## Contact

Questions about this policy: see [Support](support.html).
