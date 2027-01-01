---
layout: netecho
title: Speed Test · NetEcho user guide
description: "Time your internet connection, or your own network."
---

# Speed Test

<img src="images/iphone-speed-test.jpg" alt="Speed Test on iPhone" width="300">

## What it does

Speed Test measures download and upload speed, and how much ping rises while data is moving (lag under load).
Pick the **Server** at the top:

- **M-Lab** tests your **internet connection** against the nearest server of
  [Measurement Lab](https://www.measurementlab.net), a free, open service. Nothing to set up.
- **iperf3 Server** tests your **own network**, such as your Wi-Fi, against a computer you run iperf3 on. Use
  it to see how fast your network is, apart from your internet connection.

## M-Lab

Choose **M-Lab** and tap **Start Test**. NetEcho finds the nearest M-Lab server, pings it, then tests download
and upload for ten seconds each.

Before your first M-Lab test, NetEcho explains that **M-Lab publishes each test's results as open data,
including your public IP address** and the date and time, kept indefinitely. See
[M-Lab's privacy policy](https://www.measurementlab.net/privacy/). NetEcho sends nothing else about you. If you'd
rather not, use iperf3 Server instead, or turn off **Settings > Privacy > M-Lab Speed Tests** to take M-Lab out
of Speed Test altogether.

The only option is **Test**: Both, Download or Upload. M-Lab asks people to run no more than 40 tests a day.

## Setting up an iperf3 server

1. Install iperf3 on a computer: on a Mac with Homebrew, `brew install iperf3`; on Linux, your package manager's
   `iperf3`; on Windows, a build from [iperf.fr](https://iperf.fr/iperf-download.php).
2. Run `iperf3 -s`. It listens on port 5201.
3. In NetEcho, choose **iperf3 Server**, enter the computer's IP address (or name) and tap **Start Test**.

For the most accurate result, connect the server to the router with a cable, so the test measures only your
iPhone or iPad's Wi-Fi.

## iperf3 options

For iperf3 Server, the options are:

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
- **Retransmits** (iperf3 only, when the server reports them): data sent again because it was lost. A few are
  normal; many suggest a weak signal or a busy network.
- **Details**: the server, the number of streams, the length and the data moved. For M-Lab, **Server** shows
  where the server is and **Host** its full name, such as `mlab3-dfw03.mlab-oti.measurement-lab.org`. Touch and
  hold **Host** to copy the name.
  A note underneath says how the location was found. When M-Lab doesn't give the server's city, NetEcho estimates it
  from the airport code in the server's name, such as `ind` for Indianapolis, so it's only approximate.

## Common problems

- **M-Lab: "No server free" or "Couldn't reach M-Lab".** Check that you're connected to the internet, and try
  again in a few minutes.

- **Can't connect.** Check that `iperf3 -s` is running, the address and port are right, and the computer's
  firewall allows port 5201. Allow NetEcho to use the local network. See
  [Local Network permission](./#local-network-permission).
- **"Busy with another test".** An iperf3 server runs one test at a time. Wait a moment and try again.
- **On cellular.** NetEcho warns first: a speed test sends and receives a lot of data, which counts toward your
  plan.
