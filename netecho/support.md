---
redirect_from:
  - /netcheck/support.html
title: NetEcho support
---

# NetEcho support

## Contact

To report a problem, ask a question or suggest a feature, email
[netcheck@ssmalone.net](mailto:netcheck@ssmalone.net?subject=NetEcho%20support).

If you have a GitHub account, you can also
[open an issue on GitHub](https://github.com/ssmalone-sam/ssmalone-apps/issues/new?title=NetEcho:%20).
Issues are public.

Please include your iPhone model, iOS version, NetEcho version (Settings > About) and what you were
testing. Don't include passwords or other private details.

## Common questions

### Port Scan shows open ports on an address with nothing there

You're probably on cellular. Mobile carriers can answer connections on behalf of addresses that don't exist,
so ports look open when they aren't. NetEcho shows a warning when this may have happened. To scan devices
on your local network, connect to its Wi-Fi.

### Ping, Traceroute or Port Scan can't reach a device on my network

NetEcho needs permission to use your local network. Turn it on in the iPhone's Settings > Privacy &
Security > Local Network > NetEcho.

### Ping says the host didn't reply, but the website works

Many servers and firewalls block ping. A host can be working normally and still not answer it.

### Traceroute shows "No answer" for some hops

Some routers don't reply to traceroute, or reply slowly. If later hops answer, the path is working.

### What happens to my history?

It stays on your iPhone. You can delete single runs or clear it all. See the
[privacy policy](privacy.html) for details.

### Only scan devices you're allowed to

Port Scan connects to each port on a device. Only scan devices you own or have permission to test.
