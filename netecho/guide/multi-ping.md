---
layout: netecho
title: Multi-Ping · NetEcho user guide
description: "Watch up to 20 hosts at once: up, slow or down."
---

# Multi-Ping

## What it does

Multi-Ping pings up to 20 hosts at once and keeps going until you stop it, showing each one as up, slow or
down. Use it to watch your router, a few servers and a website side by side, or to see which device drops off
the network.

## Building the list

- Type a host and tap **Add**. The list is saved, so it's there next time.
- Swipe left on a host to remove it, or use **Remove All** to start a new list.
- **Lists** saves the current hosts as a named favorite list, such as "Home Network", and switches between your
  lists. Favorite lists are kept when History is cleared.
- On iPad, the hosts in your list show on Home as Favorite Hosts.

## Options

| Option | Choices | Default | What it means |
| --- | --- | --- | --- |
| Interval | 0.5, 1, 2, 5 or 10 s | 1 s | Time between pings to each host. |
| Timeout | 1, 2 or 5 s | 2 s | How long to wait for a reply before marking the host down. |
| Slow Above | 50, 100, 150, 250 or 500 ms | 150 ms | Replies slower than this mark the host as slow. |

## Reading the results

- Each host shows its status (green up, orange slow, red down), its last and average time, and its loss.
- **Sort** orders the hosts by Status (problems first), As Added, or Latency.
- The time at the top shows how long monitoring has been running.
- Tap a host to open it in Ping on its own.
- On iPad, each host also has a small chart of its last 20 replies.

## Common problems

- **A host shows down but works in a browser.** It may block ping. See
  [support](../support.html#ping-says-the-host-didnt-reply-but-the-website-works).
- **Local devices show down.** Allow NetEcho to use the local network. See
  [Local Network permission](./#local-network-permission).
- **Monitoring stopped.** Monitoring stops when you leave Multi-Ping or switch to another app, as iOS would
  pause it, and when Wi-Fi Only is on and the connection moves to cellular.
