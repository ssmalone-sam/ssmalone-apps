---
layout: netecho
title: Whois · NetEcho user guide
description: "See who a domain or IP address is registered to."
---

# Whois

## What it does

Whois tells you who registered a domain or who holds an IP address: the registrar, the dates it was created
and expires, its status and its name servers. For an IP address it shows the network and organization it
belongs to.

## Options

| Option | Choices | Default | What it means |
| --- | --- | --- | --- |
| Whois server | Automatic, or a server you choose | Automatic | Automatic starts at IANA, which names the registry in charge. |
| Follow referrals | On or off | On | Referrals lead from the registry to the registrar, which usually has more detail. |

For domain endings that have no Whois server, such as .dev and .app, NetEcho uses RDAP, the web-based
replacement for Whois.

## Reading the results

- **Summary** picks out the useful fields: registrar, created, updated and expiry dates, status and name
  servers. The expiry date also says how long until it expires.
- **Raw Response** shows the full reply. Use **Find in Text** to search it, and **Copy Raw** to copy it.
- If there's no summary, the raw response still has everything the server sent.

Many registrars hide the owner's name and contact details for privacy, so these are often redacted.

## Common problems

- **No summary.** Some servers reply in a layout NetEcho doesn't recognize. Read the raw response.
- **The lookup fails.** Some Whois servers limit how often you can ask. Wait a minute and try again.
