---
title: How to fix VMware Workstation didn't start at boot on Ubuntu 26.10+
date: 2026-12-18
category: tech
tags:
  - tech
  - tutorial
slug: fix-vmware-service-ubuntu-2610
---
VMware Workstation service can't start at boot because Ubuntu 26.10 is using systemd v261.3, and the legacy `/etc/init.d` scripts is deprecated since v260, and VMware Workstation still rely on it  

Solution:  

Put the following systemd unit file in /etc/systemd/system/vmware.service

```
[Unit]
Description=VMware Workstation host virtualization and network systemd services
Before=multi-user.target
After=network.target
Wants=network.target

[Install]
WantedBy=multi-user.target

[Service]
Type=forking
RemainAfterExit=yes
GuessMainPID=no
IgnoreSIGPIPE=no
ExecStart=/etc/init.d/vmware start
ExecStop=/etc/init.d/vmware stop
```

Save, and run the following command so this service running and start at boot:

```
sudo systemctl enable --now vmware
```

Now try to reboot and now vmware service will started up too at boot

[This article is Licensed under CC-BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/legalcode.txt)