---
layout: netecho
title: DNS Lookup · NetEcho user guide
description: "Read a domain’s records, or find an address’s name."
---

# DNS Lookup

<img src="images/iphone-dns-lookup.jpg" alt="DNS Lookup on iPhone" width="300">

## What it does

DNS Lookup asks a DNS server for a domain's records: the addresses it points to, its mail servers, its name
servers and more. Enter an IP address instead to find the name registered for it (a PTR record).

## Options

| Option | Choices | Default | What it means |
| --- | --- | --- | --- |
| Record Type | All, or one type A, AAAA, CNAME, MX, NS, TXT, SOA, CAA or SRV | All | All asks for the common types: A, AAAA, CNAME, MX, NS, TXT, SOA and CAA. |
| Resolver | System, Cloudflare (1.1.1.1), Google (8.8.8.8), Quad9 (9.9.9.9) or Custom | System | The DNS server to ask. System uses this device's DNS. Custom asks any server by its IP address. |

Comparing resolvers is a quick way to see whether a problem is with your network's DNS: if Cloudflare answers
and System doesn't, the problem is your router or provider.

## Reading the results

- Records are grouped by type. Each shows its value and **TTL**: how many seconds servers may keep it before
  asking again.
- **A** and **AAAA**: IPv4 and IPv6 addresses. **CNAME**: another name this one points to. **MX**: mail
  servers, with their priority. **NS**: the domain's name servers. **TXT**: text, often for email security and
  site verification. **SOA**: the zone's main server and settings. **CAA**: which certificate authorities may
  issue certificates for the domain. **SRV**: the server and port for a service.
- Tap a record to copy it, or to ping or trace a host in it.

## Common problems

- **No records.** Check the spelling, or try another resolver. A domain can have no records of a given type.
- **Custom server doesn't answer.** Check the IP address, and that the server allows queries from your network.
