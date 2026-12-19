---
title: GDM-UI-based LightDM Greeter
permalink: /greeter/
description: A GDM-style login screen (greeter) for LightDM on Linux. Installs as .deb or .rpm.
---

# GDM-UI-based LightDM Greeter

A GDM-style login screen (greeter) for LightDM on Linux: a large avatar, a welcome screen with a vertical clock that slides away, and a clean top panel. GDM's look without GDM's weight: one small GTK3 window written in Python.

![Welcome screen](https://raw.githubusercontent.com/MuhammadMuminulHasan/GDM-UI-based-LightDM-Greeter/main/screenshots/welcome.png)

![Login screen](https://raw.githubusercontent.com/MuhammadMuminulHasan/GDM-UI-based-LightDM-Greeter/main/screenshots/login.png)

![Settings](https://raw.githubusercontent.com/MuhammadMuminulHasan/GDM-UI-based-LightDM-Greeter/main/screenshots/settings.png)

## Features

- Welcome screen with items you place yourself: vertical clock, clock, weather, weekday, news, text boxes
- Text colours taken from your background picture, changing with it
- Settings program with a live preview that follows every change
- Per-user backgrounds and shuffled slideshows, blur on the password screen
- Loading animations after login, in a size you choose
- Top panel items arranged like the XFCE panel
- Falls back to lightdm-gtk-greeter if it ever fails to start

## Install

Download the package from the [Releases page](https://github.com/MuhammadMuminulHasan/GDM-UI-based-LightDM-Greeter/releases/latest).

Debian, Ubuntu, Linux Mint:

    sudo apt install ./GDM-UI-based-LightDM-Greeter.deb

Fedora:

    sudo dnf install ./GDM-UI-based-LightDM-Greeter.rpm

Then run `sudo gdm-ui-greeter-activate` and reboot.

Tested on Debian 13 with XFCE only.

## Links

- [Source code on GitHub](https://github.com/MuhammadMuminulHasan/GDM-UI-based-LightDM-Greeter)
- [Releases](https://github.com/MuhammadMuminulHasan/GDM-UI-based-LightDM-Greeter/releases)
- MIT license
