---
title: How to fix VMware Workstation 25H2/26H2/26H2U1 Linux guest typing delay
date: 2026-12-18
category: tech
tags:
  - tech
  - tutorial
slug: fix-vmware-26h2-typing-delay
---
Quite simple, add this line to your VM `.vmx` file

```
mks.svgaThread.forcePolling = "TRUE"
mks.svgaThread.pollUS = "500"
```

Then save your modification and reboot your VM

Source: https://community.broadcom.com/vmware-cloud-foundation/discussion/linux-kde-host-kde-guest-keystroke-lag-delay

[This article is Licensed under CC-BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/legalcode.txt)