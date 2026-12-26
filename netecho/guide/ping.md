---
layout: netecho
title: Ping · NetEcho user guide
description: "See if a host answers, how fast and how steadily."
---

# Ping

<img src="images/iphone-ping.jpg" alt="Ping on iPhone" width="300">

## What it does

Ping sends small echo requests to a host and times each reply. It tells you whether the host can be reached,
how long a round trip takes (latency), how much that varies (jitter) and how many requests got no reply (loss).

## Options

| Option | Choices | Default | What it means |
| --- | --- | --- | --- |
| Count | 4, 10, 20, 50, 100 or Continuous (∞) | 10 | How many pings to send. Continuous runs until you tap Stop. |
| Interval | 0.2, 0.5, 1, 2 or 5 s | 1 s | Time between pings. |
| Timeout | 1, 2, 5 or 10 s | 2 s | How long to wait for each reply before counting it as lost. |
| Size | 16, 56, 120, 504, 1016 or 1472 bytes | 56 | Data in each request. 56 is the usual size; 1472 is the most that fits in one Ethernet frame, useful for finding problems with large packets. |

## Reading the results

- **Min, Avg, Max**: the fastest, average and slowest replies, in milliseconds (ms).
- **Jitter**: how much the time changes from one reply to the next. Low jitter matters for calls and games.
- **Loss**: the share of pings that got no reply.
- **Replies**: each ping, with its number (Seq), time and TTL. Tap **Timeouts** to show only the lost ones.
- If you entered an IP address, NetEcho also shows the name registered for it, when there is one.

On iPad, a chart shows the time of each reply as it arrives.

Rough guide: under 20 ms is excellent on a local network, under 50 ms is good across the internet, and over
150 ms starts to feel slow. Any loss on a wired or local connection is worth looking into.

## Common problems

- **The host didn't reply, but the website works.** Many servers and firewalls block ping. See
  [support](../support.html#ping-says-the-host-didnt-reply-but-the-website-works).
- **Can't reach a device at home.** Allow NetEcho to use the local network. See
  [Local Network permission](./#local-network-permission).
- **The tools won't run.** Wi-Fi Only is on and you're on cellular. See [Settings](./#settings).
