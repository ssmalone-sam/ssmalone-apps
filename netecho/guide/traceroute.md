---
layout: netecho
title: Traceroute · NetEcho user guide
description: "Follow the path to a host, one router at a time."
---

# Traceroute

<img src="images/iphone-traceroute.jpg" alt="Traceroute on iPhone" width="300">

## What it does

Traceroute shows the path to a host: each router (hop) your traffic passes through, and how long each one
takes to answer. Use it to see where a connection slows down or stops, such as in your home network, your
provider or further away.

## Options

| Option | Choices | Default | What it means |
| --- | --- | --- | --- |
| Max Hops | 15, 30 or 64 | 30 | How far to go before giving up. |
| Protocol | ICMP | ICMP | The only one iOS allows apps. |
| Probes per Hop | 1, 3 or 5 | 3 | How many times to time each hop. More probes give a fairer average. |
| Timeout | 1, 2 or 5 s | 2 s | How long to wait for each hop to answer. |

## Reading the results

- Each hop shows its address, its name when it has one, its average time and every probe's time.
- Colors: green under 20 ms, orange under 100 ms, red 100 ms or more.
- The summary says how many hops it took to reach the host and how long the trace ran.
- Tap a hop to copy it, or to ping or look it up.

Times usually rise along the path. A jump that carries on to every later hop shows where the delay starts. A
single slow hop whose later hops are fast is usually a router that's slow to answer traceroute, not a problem.

## Common problems

- **"No answer" for some hops.** Some routers don't answer traceroute. If later hops answer, the path is
  working. See [support](../support.html#traceroute-shows-no-answer-for-some-hops).
- **"Destination didn't answer".** The host may block these requests. The hops before it still show the way
  there.
