---
redirect_from:
  - /netcheck/support.html
layout: netecho
title: NetEcho support
description: "Contact NetEcho support, and answers to common questions."
---

# NetEcho support

New to NetEcho? The [user guide](guide/) explains each tool.

## Contact

To report a problem, ask a question or suggest a feature, email
[netecho@ssmalone.net](mailto:netecho@ssmalone.net?subject=NetEcho%20support).

If you have a GitHub account, you can also
[open an issue on GitHub](https://github.com/ssmalone-sam/ssmalone-apps/issues/new?title=NetEcho:%20).
Issues are public.

Please include your iPhone or iPad model, iOS version, NetEcho version (Settings > About) and what you were
testing. Don't include passwords or other private details.

## Common questions

### Port Scan shows open ports on an address with nothing there

You're probably on cellular. Mobile carriers can answer connections on behalf of addresses that don't exist,
so ports look open when they aren't. NetEcho shows a warning when this may have happened. To scan devices
on your local network, connect to its Wi-Fi.

### Ping, Traceroute, Port Scan or Network Scan can't reach a device on my network

NetEcho needs permission to use your local network. Turn it on in the iPhone or iPad's Settings > Privacy &
Security > Local Network > NetEcho.

### Network Scan doesn't find a device I know is there

Network Scan finds a device if it answers a ping, accepts a connection on one of a few common ports, or
announces itself with Bonjour. Some devices do none of these: a computer with its firewall on, a phone that's
asleep, or a device on a different network, such as a guest Wi-Fi. Some routers also keep devices on Wi-Fi
from seeing each other. Try again with the device awake, or with a longer wait per address.

On a network larger than usual (more than 254 addresses), NetEcho asks before scanning, as it can take a long
time.

### Why doesn't Network Scan show MAC addresses?

iOS doesn't let apps read the hardware (MAC) addresses of other devices. NetEcho shows the names and types
devices announce with Bonjour instead, such as an Apple TV called "Living Room".

### The tools won't run, and Home says Wi-Fi is disconnected

Wi-Fi Only is on, and you're on cellular. Connect to Wi-Fi, or turn it off in Settings > Network > Wi-Fi Only
to use the tools over cellular.

### How do I save or send results?

When a run finishes, tap the Share button at the top of the screen for Copy Results, Share as Text or Export
CSV. Export CSV makes a spreadsheet file, one row per reply, hop, record, port or device.

### Speed Test is slower than another speed test

Speed tests vary with the server, the time of day and what else is using the network. With **M-Lab**, NetEcho
tests your internet connection against the nearest M-Lab server on one connection, so it can read a little lower
than tests that use several connections. With **iperf3 Server**, it tests only your own network, such as your
Wi-Fi, against a computer you run iperf3 on, so it doesn't measure your internet connection at all. Try again a
few times, close to the router. The [Speed Test guide](guide/speed-test.html) explains both.

### Speed Test can't connect to my iperf3 server

Check that `iperf3 -s` is running on the computer, the address and port (5201 unless you changed it) are right,
and the computer's firewall allows the port. NetEcho also needs permission to use your local network (see
above). An iperf3 server runs one test at a time, so wait if another test is running.

### Does M-Lab publish my IP address?

Yes. M-Lab publishes each test's results as open data, including your public IP address and the date and time.
NetEcho tells you before your first M-Lab test. To avoid it, test against an iperf3 server of your own, or turn
off Settings > Privacy > M-Lab Speed Tests. See the [privacy policy](privacy.html#speed-test-with-m-lab).

### Ping says the host didn't reply, but the website works

Many servers and firewalls block ping. A host can be working normally and still not answer it.

### Traceroute shows "No answer" for some hops

Some routers don't reply to traceroute, or reply slowly. If later hops answer, the path is working.

### What happens to my history and favorites?

They stay on your device. History keeps your last 500 runs; you can search it, delete single runs or clear
it all. Clearing History keeps your favorites. See the [privacy policy](privacy.html) for details.

### Only scan devices you're allowed to

Port Scan connects to each port on a device, and Network Scan tries every address on your network. Only scan
devices and networks you own or have permission to test.
