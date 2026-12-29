---
title: "Sailhand: A Native Touch Screen for Klipper with Happy Hare, AFC, Tool Changers and Spoolman"
date: 2026-11-17T19:00:00+01:00
lastmod: 2026-12-29
description: My open-source touch screen app for Klipper printers. What it does, what is cool about it, and how to install it on a Raspberry Pi or a BTT CB1, or run it on Android, Linux and Windows.
draft: false
tags:
  - 3d printer
  - klipper
  - moonraker
  - touchscreen
  - filaments
  - linux
  - rust
categories:
  - maker
  - developer
---

I have been working on a touch screen for my printers for a while now, and it has reached the point where I want you to try it. It is called Sailhand, it is open source, and it is a small native app for the display on your Klipper printer.

I started it because I wanted one screen that handles everyday printing and also knows about the multi-material and tool changer setups I run. Sailhand runs on the printer host (a Raspberry Pi, a BTT CB1/CB2 and similar), starts fullscreen at boot and talks to [Klipper](https://www.klipper3d.org/) through [Moonraker](https://moonraker.readthedocs.io/). It is written in Rust with [Slint](https://slint.dev/), so there is no browser and no desktop environment involved. The same app also runs natively on Android, so a phone or tablet works as a printer display as well. There is a [Sailhand website](https://blog.freakydu.de/sailhand/) with the full documentation, too.

> **Update (December 2026):** Sailhand keeps moving fast. New since the last update of this post are guided calibration for almost everything on the printer, one page for macros, setup and console, all heads of a tool changer at a glance, and filament that moves live on the screen with Happy Hare 4.3. The latest addition is a live picture of your print, drawn from the G-code. The picture, the new print page around it and the recent files are still in the pre-releases (update channel `beta`) and come with the next stable release, 0.11.0. The screenshots already show them.

![Sailhand print page with the live picture of the print and the Happy Hare gates](images/print.png)

> **Caution:** Sailhand is a personal project. I do not expect it to harm your printer, but you use it at your own risk: it comes without warranty or liability, as far as the law allows (see the GPL). It moves motors, heats and restarts services, so keep an eye on the printer while you try it.

## What you can use it for

For everyday printing it covers what you would expect from a printer touch screen, and a bit more.

### Printing and files

- Watch your print grow in a live picture, drawn from the G-code in your filament colors, with the time left, the end time and the filament it still needs.
- Pick one of your recent files right on the print page when nothing is printing, or browse all files with thumbnails. The list shows how the last print of each file ended (completed, cancelled or failed) and when.
- Prepare a file before you start it: the print page then shows the whole part, the estimates, and which filament each tool would print with.
- Start, pause and cancel a print, pause at a layer, and exclude objects on a bed map with the outlines from your slicer.
- See the M117 display message on the print page. If the print pauses and the nozzle is too cold to extrude, the pause banner tells you and offers to heat it.
- After a cancelled or failed print, the summary tells you how far it got.

![Prepared file with the picture of the part and the filament check](images/print-prepared.png)

![File browser with thumbnails and the outcome of the last print](images/files.png)

![Exclude objects on the bed map](images/objects-map.png)

### Motion and calibration

- Jog X, Y and Z with selectable steps or a live joystick pad, type in a position, home, turn the motors off, and run QGL or Z tilt.
- Tune a running print: Z offset babysteps, speed and flow, and in an expert tab pressure advance, velocity and acceleration limits, square corner velocity, minimum cruise ratio and firmware retraction.
- Calibrate step by step under Actions → Setup. Sailhand offers only what your printer has the hardware for: a check of endstops, steppers and probe, PID tuning, extruder rotation distance, Z height with the paper test, probe offset, eddy probe, load cell, bed screws, gantry leveling, bed mesh, input shaper and more.
- See each result next to the configured value before you save it, and look at your bed mesh as a colored map. The [calibration guide](https://blog.freakydu.de/sailhand/docs/calibration.html) suggests a good order for a new printer.

![Motion page for jogging and homing](images/move.png)

![Setup page with the paper test for the Z height](images/calibrate.png)

![Bed mesh as a colored map](images/bed-mesh.png)

### Temperatures, fans and lights

- Control heaters with presets, and see each heater's limits (`max_temp`, target, minimum extrude temperature) on a small scale below it.
- Watch the temperature history of the last 20 minutes. Heaters and sensors come straight from Klipper, so an eddy probe's temperature sensor shows up as well.
- Control the part fan and generic fans, and see heater and controller fans with their rpm. A fan at 0 rpm turns red.
- Switch the main light and every LED, play `led_effect` effects, control WLED and set the display brightness.

![Thermal page with heaters and presets](images/temperature.png)

### Console, macros and system

- Run your macros, with forms for their parameters, and use the console with history and live answers. Both are on the Actions page, next to Setup.
- Find all faults, errors and notices in one place. A tap on a message leads to where it is dealt with.
- Restart Klipper, the firmware or Moonraker, reboot or shut down the host, and switch power devices.
- Update Sailhand and everything else through Moonraker's update manager, one by one or all at once. A tap on an entry shows what is coming, such as release notes or commits.
- Manage Wi-Fi. All network adapters are listed, and Wi-Fi is set up per adapter.
- Export the logs or create a bug report with private data removed.

![System page with machine controls](images/system.png)

## What is cool about it

The part I care about most is multi-material and multi-tool support. ERCF, Tradrack, Box Turtle, StealthChanger and more all end up on one Changer page:

- [Happy Hare](https://github.com/moggieuk/Happy-Hare) (a current v4), also with several units: gates, bypass, the filament path, the sync-feedback buffer, FlowGuard, the tool map with EndlessSpool and a Service tab. With Happy Hare 4.3 or newer you see the filament move from the gate to the nozzle.
- [AFC](https://github.com/AFCProject/AFC-Klipper-Add-On) lanes, the load path and the tool map. Quiet mode and the virtual bypass have their own switches, and lane to hub, bowden and TD-1 can be calibrated.
- Tool changers through [klipper-toolchanger](https://github.com/viesturz/klipper-toolchanger) and [klipper-toolchanger-easy](https://github.com/jwellman80/klipper-toolchanger-easy), also with a multi-material unit on a head: all heads with spool and temperature, select, pick up and drop, initialize and recover.
- [Spoolman](https://github.com/Donkie/Spoolman): the spool in use, a spool picker with weighing, and hints before a print when the file and the filament differ (material, weight, nozzle size). It never blocks a print, it only tells you. Sailhand also compares the printer's copy of the spool data with Spoolman.

![Happy Hare gates](images/mmu.png)

![AFC lanes of a Box Turtle](images/afc-lanes.png)

![Tool changer heads](images/toolchanger-heads.png)

![Spool picker with Spoolman](images/spool-picker.png)

![Hints before a print](images/spool-hints.png)

A few more things I like:

- **It shows only what your printer has.** No Happy Hare, no Happy Hare page. It also points out things that look unusual, without forbidding them.
- **Several printers in one app.** Sailhand finds printers on your network, and you can add others by address and switch between them. A running print just continues when you switch. HTTPS to Moonraker works too, including self-signed certificates.
- **Your color.** Pick an accent color from presets or any hue you like. Sailhand warns you when it gets too close to a warning color.
- **Native and light.** It starts fullscreen at boot via cage, a small Wayland kiosk, and needs no browser. The display can be rotated, picture and touch together. Displays that only offer a framebuffer, such as small SPI screens, work too.
- **Updates like Mainsail and Fluidd.** On the printer, new versions show up in Moonraker's update manager.
- **No cloud, no telemetry.** Sailhand talks to the Moonraker of your printer. It asks GitHub only for the notes of an update when you open them and, on Android and Windows, once a day for a new version, which you can turn off.
- **Native Android app.** Sailhand also runs as a real native app on Android phones and tablets, not as a web page. Put an old tablet next to the printer and use it as a touch screen, or control the printer from your phone. It talks to the same Moonraker, so you need no extra setup on the printer.
- **Desktop too.** You can also run it as a window on a Linux or Windows desktop.
- **Open source.** It is licensed under GPL-3.0-or-later, and use is free for everyone.

## Requirements

### Hardware

- A printer host such as a Raspberry Pi or a BTT CB1/CB2 (aarch64, armv7 or x86_64).
- A display, ideally 5" at 800x480 with touch. Other sizes are scaled. I use a BTT HDMI5 and the Raspberry Pi Touch Display (7"); mouse and keyboard work as well.

### Software

- Klipper with Moonraker, as set up by KIAUH, MainsailOS and similar.
- A host with Debian 12, Raspberry Pi OS Bookworm or Ubuntu 22.04 (or newer), or Armbian based on one of them. The installer checks the rest.
- For the app: Android 7.0 or newer on a 64-bit ARM device, or a Linux or Windows PC.

## Install

### On the printer host

Run this on the printer host, as the user that runs Klipper and Moonraker:

```bash
curl -fsSLO https://github.com/freakydude/sailhand/releases/latest/download/get-sailhand.sh
bash get-sailhand.sh -m http://127.0.0.1:7125
```

The script picks the build for your system, installs the few packages it needs and sets up a service. Sailhand then starts on the display at every boot, and new versions show up in the update list of Mainsail, Fluidd and Sailhand itself. With `-r 90`, `-r 180` or `-r 270` the installer rotates the display, and with `-c beta` you get the pre-releases instead of the stable releases. There are also [`.deb` and Arch packages](https://blog.freakydu.de/sailhand/docs/packages.html), if you prefer those.

### On Android, Linux and Windows

If you do not want to touch your printer host yet, try the app first. The Android APK is attached to every release on [GitHub](https://github.com/freakydude/sailhand/releases); it is not in the Play Store, but Obtainium can keep it up to date. For Windows there is a zip with `sailhand.exe`, for Linux the `.deb`. Then pick your printer under System → Printers. The [installation guide](https://blog.freakydu.de/sailhand/docs/install.html) describes all the ways to install it.

## Try it and tell me

I cannot own every printer, so I need you: install it, play with it and tell me what works and what does not. I am especially curious to hear from you if you run a tool changer, AFC or several Happy Hare units.

- Report bugs and missing features as [GitHub issues](https://github.com/freakydude/sailhand/issues/new/choose).
- Ask questions, share ideas or show me your printer in the [GitHub Discussions](https://github.com/freakydude/sailhand/discussions).

It is a private project I work on in my spare time, so answers may take a while. The [documentation](https://blog.freakydu.de/sailhand/docs/) also has a page on [troubleshooting](https://blog.freakydu.de/sailhand/docs/troubleshooting.html).

## Conclusion

Sailhand is my attempt at a touch screen that fits a printer instead of the other way around. It grows quickly, it is ready to try, and I would love to hear how it behaves on your machine. Keep an eye on the printer while you test it, and then let me know what you think.

## Further links

- [Sailhand website](https://blog.freakydu.de/sailhand/)
- [Sailhand on GitHub](https://github.com/freakydude/sailhand)
- [Sailhand documentation](https://blog.freakydu.de/sailhand/docs/)
- [Klipper](https://www.klipper3d.org/)
- [Moonraker](https://moonraker.readthedocs.io/)
- [Happy Hare](https://github.com/moggieuk/Happy-Hare)
- [AFC](https://github.com/AFCProject/AFC-Klipper-Add-On)
- [klipper-toolchanger](https://github.com/viesturz/klipper-toolchanger)
- [klipper-toolchanger-easy](https://github.com/jwellman80/klipper-toolchanger-easy)
- [Spoolman](https://github.com/Donkie/Spoolman)
- [Slint](https://slint.dev/)

{{< support >}}
