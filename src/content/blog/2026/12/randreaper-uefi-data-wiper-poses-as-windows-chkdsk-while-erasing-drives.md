---
title: "RandReaper UEFI data wiper poses as Windows CHKDSK while erasing drives"
description: "A Rust-based UEFI wiper named 'RandReaper' was deployed in a destructive attack against an Israeli company, designed to erase data on fixed and removable drives while disguising the activity as a legitimate Windows CHKDSK operation."
pubDate: 2026-12-16
draft: false
tags:
  - security
  - threat-intelligence
canonical: "https://zerodaydiary.com/blog/2026/12/randreaper-uefi-data-wiper-poses-as-windows-chkdsk-while-erasing-drives/"
---

## What happened
Recent reporting highlighted randreaper uefi data wiper poses as windows chkdsk while erasing drives. A Rust-based UEFI wiper named 'RandReaper' was deployed in a destructive attack against an Israeli company, designed to erase data on fixed and removable drives while disguising the activity as a legitimate Windows CHKDSK operation. The malware can target computers using either UEFI or legacy BIOS firmware, adapting its data-wiping techniques depending on the compromised system.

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
- [Primary source](https://www.bleepingcomputer.com/news/security/randreaper-uefi-data-wiper-poses-as-windows-chkdsk-while-erasing-drives/)
- Source profile: Reporting
