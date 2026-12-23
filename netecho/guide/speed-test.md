---
title: Speed Test · NetEcho user guide
---

# Speed Test

[User guide](./) › Speed Test

<img src="images/iphone-speed-test.jpg" alt="Speed Test on iPhone" width="300">

## What it does

Speed Test measures download and upload speed against an **iperf3 server** you run, such as a computer or NAS
on your network. Testing against your own server shows how fast your Wi-Fi or local network is, apart from
your internet connection. It also measures how much ping rises while data is moving (lag under load).

## Setting up an iperf3 server

1. Install iperf3 on a computer: on a Mac with Homebrew, `brew install iperf3`; on Linux, your package manager's
   `iperf3`; on Windows, a build from [iperf.fr](https://iperf.fr/iperf-download.php).
2. Run `iperf3 -s`. It listens on port 5201.
3. In NetEcho, enter the computer's IP address (or name) and tap **Start Test**.

For the most accurate result, connect the server to the router with a cable, so the test measures only your
iPhone or iPad's Wi-Fi.

## Options

| Option | Choices | Default | What it means |
| --- | --- | --- | --- |
| Host and Port | the server's address, port | port 5201 | Change the port if you started iperf3 with `-p`. |
| Direction | Both, Download or Upload | Both | Both tests download, then upload. Download is from the server to this device. |
| Length | 5, 10, 20 or 30 s each | 10 s | How long each direction runs. Longer is steadier. |
| Streams | 1, 2, 4 or 8 connections | 1 | More connections can fill a fast link. |

## Reading the results

- **Download** and **Upload**: the average speed in megabits per second (Mbps).
- **Each Second**: the speed every second, as a list (and a chart on iPad).
- **Idle Ping** and **Under Load**: ping to the server before and during the test, with jitter. If ping rises
  a lot while data is moving, NetEcho warns that video calls and games may stutter when someone else is
  downloading or uploading.
- **Retransmits**: data sent again because it was lost. A few are normal; many suggest a weak signal or a busy
  network.

## Common problems

- **Can't connect.** Check that `iperf3 -s` is running, the address and port are right, and the computer's
  firewall allows port 5201. Allow NetEcho to use the local network. See
  [Local Network permission](./#local-network-permission).
- **"Busy with another test".** An iperf3 server runs one test at a time. Wait a moment and try again.
- **On cellular.** NetEcho warns first: a speed test sends and receives a lot of data, which counts toward your
  plan.
