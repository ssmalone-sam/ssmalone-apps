---
layout: netecho
title: Port Scan · NetEcho user guide
description: "Check which services a device offers."
---

# Port Scan

## What it does

Port Scan tries to connect to a device's ports to see which services it offers, such as a web server (80, 443),
SSH (22) or file sharing (445). Use it to check that a service is reachable, or that a device isn't offering more
than it should.

Only scan devices you own or have permission to test.

## Options

| Option | Choices | Default | What it means |
| --- | --- | --- | --- |
| Ports | Common, 1–1024, All 65535 or Custom | Common | Common is a list of well-known services, such as web and SSH. Custom takes ports and ranges you type, such as `22, 80, 8000-8100`. All takes a while. |
| Method | TCP connect | TCP connect | The only method iOS allows apps. |
| Timeout | 0.5, 1, 2 or 5 s | 1 s | How long to wait for each port to answer. |
| Parallel | 10, 25, 50 or 100 at once | 50 | How many ports to try at the same time. Fewer is gentler on small devices. |

## Reading the results

- **Open**: something accepted the connection. NetEcho names the usual service for that port.
- **Closed (refused)**: the device answered but nothing listens on that port.
- **Filtered**: no reply within the timeout, usually because a firewall drops the request.
- The summary counts open, filtered and closed ports, and how long the scan took. Use **Show** to list only
  some of them.
- Tap an open port to copy it as `host:port`.

## Common problems

- **Open ports on an address with nothing there.** You're probably on cellular, where carriers can answer for
  addresses that don't exist. NetEcho warns when this may have happened. See
  [support](../support.html#port-scan-shows-open-ports-on-an-address-with-nothing-there).
- **Everything is filtered.** The device or a firewall in between is dropping the requests, or the device is
  off. Try Ping first, and a longer timeout.
- **Can't reach a device at home.** Allow NetEcho to use the local network. See
  [Local Network permission](./#local-network-permission).
