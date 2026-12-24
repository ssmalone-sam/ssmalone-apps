---
title: NetEcho user guide
---

# NetEcho user guide

NetEcho is a set of network tools for iPhone and iPad. This page covers the parts every tool shares. Each
tool has its own page:

| Tests: measure the network now | Lookups: facts about names and addresses |
| --- | --- |
| [Ping](ping.html): reachability and latency | [Interfaces](interfaces.html): every network interface |
| [Multi-Ping](multi-ping.html): monitor many hosts | [DNS Lookup](dns.html): query DNS records |
| [Traceroute](traceroute.html): map the network path | [Whois](whois.html): domain and IP ownership |
| [Port Scan](port-scan.html): find open ports | [CIDR Calculator](cidr.html): subnets and netmasks |
| [Network Scan](network-scan.html): find devices on this network | |
| [Speed Test](speed-test.html): download and upload speed | |

In the app, tap **?** at the top of any tool for a short summary of it, which works without an internet
connection, and a link to its page here.

## Home

<img src="images/iphone-home.jpg" alt="NetEcho's Home screen on iPhone" width="300">

Home (the **Tools** tab) shows your connection at the top:

- **Wi-Fi, Cellular or Wired**, and whether you're connected.
- **Local IP**: this device's address on the network.
- **Gateway**: your router's address.
- **Public IP**: the address the internet sees. NetEcho asks ipify.org for it; you can turn this off in
  Settings.
- **IPv4** and **IPv6** each have a row. Tap a row's arrow to show or hide its addresses, and tap an address
  to copy it.

Below that are the tools, as **Tests** and **Lookups**. Tap one to open it. On iPad, Home also shows your
**Favorite Hosts** (the hosts in Multi-Ping's list), to ping with one tap.

## Running a tool

1. Type a host name or IP address, such as `example.com` or `192.168.1.1`.
2. Change the **Options** if you like. Each tool's page explains them.
3. Tap **Start** (or **Look Up**, **Scan**, **Start Test**). Tests that run for a while change the button to
   **Stop**, with how far they've got.

A run stops if you leave its screen or switch to another app, as iOS would pause it anyway. While a tool runs,
the screen stays on.

Tap the **star** beside the host field to save it as a favorite for that tool. Favorites show under the field
for one-tap use, up to 20 per tool.

Many results can be tapped: a hop in Traceroute, a record in DNS Lookup or a device in Network Scan. You can
copy it, or run Ping, Traceroute, Port Scan or Whois on it.

## Sharing results

When a run finishes, tap the **Share** button at the top of the screen:

- **Copy Results**: copies the results as text.
- **Share as Text**: sends the text to Messages, Mail, Notes and other apps.
- **Export CSV**: a spreadsheet file, with one row per reply, hop, record, port or device.
- **Clear Results**: clears the screen. History keeps the run.

## History

The **History** tab keeps your last 500 runs, on this device only.

- Tap a run to run it again, with the same target and options.
- Swipe left on a run to delete it.
- Search by target, result or tool, or tap the filter button to show one tool's runs.
- Settings > History > **Clear History** deletes every run. Your favorites are kept.

## Settings

- **Appearance**: Theme (System, Light or Dark) and the App Icon.
- **Network > Wi-Fi Only**: the tools run only on Wi-Fi or a wired connection, never on cellular. A run stops
  if the connection moves to cellular.
- **Privacy > Show Public IP**: turn off to stop asking ipify.org for your public IP.
- **Privacy > M-Lab Speed Tests**: turn off to take M-Lab out of Speed Test, as M-Lab publishes each test's
  results with your IP address. Speed Test then only tests against iperf3 servers you run.
- **About**: the version, this guide, the [privacy policy](../privacy.html), [support](../support.html), and
  Outside Services, the services NetEcho uses.

## Local Network permission

The first time a tool reaches a device on your own network, iOS asks whether NetEcho may use the local
network. Allow it, or Ping, Traceroute, Port Scan and Network Scan can't reach devices at home or work. To
change it later: the iPhone or iPad's **Settings > Privacy & Security > Local Network > NetEcho**.

## iPad

On iPad, tools are in a sidebar, and in landscape a tool's options and results sit side by side. Ping,
Multi-Ping and Speed Test also show charts, which the iPhone doesn't have room for.

<img src="images/ipad-ping.jpg" alt="Ping on iPad, with its latency chart" width="600">

## Only test what you're allowed to

Port Scan and Network Scan connect to many ports and addresses. Only scan devices and networks you own or have
permission to test.

Questions not answered here? See [support](../support.html).
