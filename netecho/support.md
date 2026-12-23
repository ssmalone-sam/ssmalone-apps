---
redirect_from:
  - /netcheck/support.html
title: NetEcho support
---

# NetEcho support

New to NetEcho? The [user guide](guide/) explains each tool.

## Contact

To report a problem, ask a question or suggest a feature, email
[netcheck@ssmalone.net](mailto:netcheck@ssmalone.net?subject=NetEcho%20support).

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
