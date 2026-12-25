---
title: "Google finds year-old Anacron backdoor affecting Debian, Ubuntu, Kali Linux"
description: "Google security researchers discovered a backdoor planted a year ago in Debian's Anacron packages that could let threat actors with limited access to a Linux system elevate their privileges to root."
pubDate: 2026-12-25
draft: false
tags:
  - security
  - vulnerabilities
  - threat-intelligence
canonical: "https://zerodaydiary.com/blog/2026/12/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/"
---

## What happened
Recent reporting highlighted google finds year-old anacron backdoor affecting debian, ubuntu, kali linux. Google security researchers discovered a backdoor planted a year ago in Debian's Anacron packages that could let threat actors with limited access to a Linux system elevate their privileges to root. The backdoor, tracked as CVE-2026-159651, affects Anacron versions 2.3-46 through 2.3-53, which were distributed through Debian's unstable, testing, and experimental branches.

## Why it matters
This matters because it has practical implications for defensive prioritisation, exposure management, or incident response rather than sitting as abstract security commentary. It also helps frame how defenders should think about attacker adaptation and recurring tradecraft rather than single incidents in isolation.

## Assessment
The strongest signal here is the tradecraft pattern and what it says about attacker adaptation, not just the single campaign or disclosure. In practice, that means operators should read this as a broader signal over noise item rather than a narrow one-off.

## Recommended actions
- Review whether the issue, advisory, or attack pattern is relevant to your environment, suppliers, or exposed systems
- Patch, harden, or validate logging and monitoring coverage where applicable
- Map the observed activity to existing detections and threat-hunting hypotheses instead of tracking it only as narrative reporting
- Monitor follow-on reporting or primary-source updates for scope expansion, implementation guidance, or stronger enforcement signals

## Further reading
- [Primary source](https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/)
- Source profile: Reporting
