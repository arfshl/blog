---
title: How to change window transparency level on ptyxis terminal emulator
date: 2026-12-20
category: tech
tags:
  - tech
  - tutorial
slug: change-window-transparency-level-ptyxis
---
1. Open your ptyxis
2. Run this command to change transparency and also unlock transparency slider settings on  Preferences &gt; Appearance

```
gsettings set org.gnome.Ptyxis.Profile:/org/gnome/Ptyxis/Profiles/$(gsettings get org.gnome.Ptyxis default-profile-uuid | tr -d "'")/ opacity <value>
```

![](/media/change-window-transparency-level-ptyxis/img1.png)

The  number is between 0 and 1 (0.01 - 0.99). 0 is fully transparent and 1 is solid  
  
Sources: [https://discussion.fedoraproject.org/t/use-dconf-to-set-transparency-for-ptyxis/135003](https://discussion.fedoraproject.org/t/use-dconf-to-set-transparency-for-ptyxis/135003)

[This article is Licensed under CC-BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/legalcode.txt)