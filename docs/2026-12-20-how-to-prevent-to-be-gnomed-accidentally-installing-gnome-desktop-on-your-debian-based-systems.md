---
title: >-
  How to prevent to be gnomed (accidentally installing gnome desktop) on your
  debian-based systems
date: 2026-12-20
category: tech
tags:
  - tech
  - tutorial
slug: prevent-to-be-gnomed
---
Linux user, more specificallly Linux Mint user can be accidentally [r/gotgnomed](https://www.reddit.com/r/gotgnomed) - jokes for accidentally installing gnome desktop, usually when they want to [install ProtonVPN](https://protonvpn.com/support/linux-vpn-setup) because of the `gnome-shell-extension-appindicator` and `gnome-shell-extension-prefs` package on `How to enable the system tray icon (optional)` section of said instruction, meanwhile this is isn't required on any desktop environment other than GNOME itself. also Linux Mint 27 will have a feature to prevent this

If you don't use Linux Mint, here's how you pin down `gnome` and `gdm` package so you didn't accidentally install it while keeping GNOME apps and utilites available to be installed

### Debian-based Systems
1. Open Terminal
2. Add `apt` preferences to pin down `gnome` and `gdm` with:

```
sudo nano /etc/apt/preferences.d/nognome.pref
```

3. Copy-paste this configuration, then save it

```
Package: gnome gnome-core gnome-session gnome-shell gdm3 ubuntu-desktop
Pin: release *
Pin-Priority: -10
```

4. Test your config with:

```
sudo apt install --simulate gnome-shell-extension-appindicator gnome-shell-extension-prefs
```

5. If you want to undo your setup just delete `apt` preferences that pin down `gnome` and `gdm`

```
sudo rm /etc/apt/preferences.d/nognome.pref
```

### Fedora
1. Open DNF Config file:

```
sudo nano /etc/dnf/dnf.conf
```

2. Under the `[main]` section, add the following line to prevent gnome and gdm to be installed, and then save it:
```
excludepkgs=gdm gdm-* gnome-shell gnome-shell-* gnome-session*
```

3. Test your config with:

```
sudo dnf install gdm gnome-shell --assumeno
```

4. To undo your setup, delete that line from your DNF config file with this command:

```
sudo sed -i '/^excludepkgs=gdm gdm-\* gnome-shell gnome-shell-\* gnome-session\*$/d' /etc/dnf/dnf.conf
```

### OpenSUSE

1. Block gnome gnome-session and gdm with `zypper addlock`

```
sudo zypper addlock 'gdm' 'gdm-*' 'gnome-shell' 'gnome-shell-*' 'gnome-session*'
sudo zypper addlock -t pattern 'gdm-*' 'gnome-shell-*' 'gnome-session*'
```

2. Test your config with:

```
sudo zypper install --dry-run gdm gnome-shell
```

3. To undo your setup run this command:

```
sudo zypper removelock 'gdm' 'gdm-*' 'gnome-shell' 'gnome-shell-*' 'gnome-session*'
sudo zypper removelock -t pattern 'gdm-*' 'gnome-shell-*' 'gnome-session*'
```

I hope after following this guide you don't need to post your desktop screenshot again to [r/gotgnomed](https://www.reddit.com/r/gotgnomed)

[This article is Licensed under CC-BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/legalcode.txt)