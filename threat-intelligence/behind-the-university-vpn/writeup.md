# Behind the University VPN

**Category:** Threat Intelligence · **Points:** 300

**Provided:** The target organisation: University of London

**Goal:** Find the ASN associated with the VPN infrastructure

## Challenge Overview
We act as an OSINT threat intelligence analyst for the University of London, assessing its
externally exposed infrastructure. The task is to map the remote-access footprint that external
threat actors could discover, and give the Autonomous System Number (ASN) associated with the
VPN infrastructure.

Flag format: The flag is the Autonomous System Number with its AS prefix, in the form
flag{AS123}.
![The challenge page, with the question boxed in red.](figure-1.png)

*The challenge page, with the question boxed in red.*

## Analysing the Challenge
Key observations from the description:

• Target: the University of London.

• Focus: remote access, so a VPN hostname is the thing to look for.

• Path: domain, then subdomain, then IP address, then ASN.

Tools used: Pentest-Tools.com (subdomain finder), HackerTarget (ASN lookup).

## Methodology
I first found the university’s official website, london.ac.uk. I searched the domain on
pentest-tools.com to list its subdomains, then filtered for “vpn”. This led to vpn.london.ac.uk at
128.86.200.179.
![Subdomain results showing the VPN host and its IP address.](figure-2.png)

*Subdomain results showing the VPN host and its IP address.*

I then looked up the IP address on HackerTarget. It belongs to AS786 (JANET, Jisc Services
Limited), in the range 128.86.128.0/17.
![ASN lookup for the VPN IP address.](figure-3.png)

*ASN lookup for the VPN IP address.*

## Getting the Flag
Writing the number with the AS prefix gave the flag.

Flag:
flag{AS786}

## Takeaways
• Subdomain names reveal services: a host called vpn points straight to remote access.

• Public DNS and ASN data are enough to map this without touching the VPN itself.

• The ASN shows which network announces the address, which here is Jisc’s JANET network
rather than the university’s own name.
