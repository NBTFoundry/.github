<!-- SPDX-License-Identifier: MPL-2.0 -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NBTFoundry/.github/main/profile/assets/logo-dark.png">
    <img src="https://raw.githubusercontent.com/NBTFoundry/.github/main/profile/assets/logo-light.png" alt="NBTFoundry" height="56">
  </picture>
</p>

<p align="center">
  <b>New apps for your iDrive screen:</b> Android Auto, live engine gauges, fault codes, classic games.<br>
  Installed from your phone, approved on the car. And the tools to write your own.<br>
  For BMW, MINI and the Toyota GR Supra with iDrive 6.
</p>

<p align="center">
  <a href="https://nbtfoundry.github.io"><b>Website</b></a> ·
  <a href="https://nbtfoundry.github.io/#car">Will it work on my car?</a> ·
  <a href="https://nbtfoundry.github.io/#start">Get started</a> ·
  <a href="https://nbtfoundry.github.io/#faq">FAQ</a> ·
  <a href="https://github.com/orgs/NBTFoundry/discussions">Discussions</a> ·
  <a href="https://discord.gg/tYKTaZn9wB">Join Discord</a>
</p>

<p align="center">
  <a href="https://play.google.com/store/apps/details?id=org.nbtfoundry.manager"><img src="https://img.shields.io/badge/Google_Play-Get_the_app-1c69d4?style=for-the-badge&amp;logo=googleplay&amp;logoColor=white" alt="Get the app on Google Play" height="28"></a>
  <a href="https://apps.apple.com/app/id6842500882"><img src="https://img.shields.io/badge/App_Store-Get_the_app-1c69d4?style=for-the-badge&amp;logo=appstore&amp;logoColor=white" alt="Get the app on the App Store" height="28"></a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/NBTFoundry/.github/main/profile/assets/gauges-demo.webp" width="860" alt="Gauges on the iDrive screen: torque and power curves, wheel speeds, the gear and the xDrive torque split"><br>
  <sub>Gauges on the head unit's screen (simulated readings)</sub>
</p>

<table>
  <tr>
    <td width="56%" align="center"><img src="https://raw.githubusercontent.com/NBTFoundry/.github/main/profile/assets/manager-install.gif" alt="On the car: an update arrives over the app icons, the driver reviews and installs it, the health check passes"><br>
      <sub>On the car: review, install, health check</sub></td>
    <td width="22%" align="center"><img src="https://raw.githubusercontent.com/NBTFoundry/.github/main/profile/assets/mobile-install.webp" alt="On the phone: an install is requested, approved on the car, and listed"><br>
      <sub>On the phone</sub></td>
    <td width="22%" align="center"><img src="https://raw.githubusercontent.com/NBTFoundry/.github/main/profile/assets/doom-demo.webp" alt="Doom running on the head unit's screen"><br>
      <sub>Doom on the head unit</sub></td>
  </tr>
</table>

NBT Manager runs on the head unit and hosts applications: it gives them the
screen, the iDrive controller, gamepads, the speakers and car data, and brings
back the last good version when an update fails. Drivers install apps from a
paired phone, Android or iPhone, over the car's Wi-Fi or, on Android, a USB cable
(beta); developers write them in C++ with the SDK. Its screen
takes the car's look, as a BMW, a MINI or a Supra shows iDrive, and the phone
app follows.

**Supported:** BMW NBT Evo head units with iDrive 6 (the home screen of large
tiles), in BMWs, MINIs and the Toyota GR Supra. On a Supra, and some other cars,
the head unit must first be [coded for apps](https://nbtfoundry.github.io/install.html#coding).
**Beta testing:** the original NBT (software builds `NBT_…`): a first test release of
NBT Manager, installed with the desktop installer; [what to test](https://nbtfoundry.github.io/compatibility.html#original-nbt).
**Status:** early.
[NBT Manager 0.43.0](https://github.com/NBTFoundry/manager/releases/tag/v0.43.0) and the
[desktop installer 0.11.0](https://github.com/NBTFoundry/installer/releases/tag/v0.11.0)
are released; the phone app is free on [Google Play](https://play.google.com/store/apps/details?id=org.nbtfoundry.manager)
and the [App Store](https://apps.apple.com/app/id6842500882), or [build it from source](https://github.com/NBTFoundry/mobile-app).

### Become a beta tester

Get new versions first and tell us how they run in your car, open to anyone:
on Android through Google Play, on iPhone through Apple's TestFlight.

- **New versions first.** Turn on *Beta releases* in the phone app (More ›
  Settings): NBT Manager and app betas arrive as soon as they are out.
- **Easy to go back.** An app's *Versions* installs an older release, and a bad
  update rolls back by itself.
- **Your car counts.** Share the phone app's self test and logs, and say what
  works in the [compatibility reports](https://github.com/orgs/NBTFoundry/discussions/2).
  Supra owners: [help us test](https://github.com/orgs/NBTFoundry/discussions/1).

**[Join the test](https://nbtfoundry.github.io/beta.html)**: three steps on Google Play or TestFlight.

### Applications

Android Auto, live gauges, fault codes, Doom and four console and arcade emulators:
[see them all](https://nbtfoundry.github.io/#apps), with their releases.

### For developers

- **Apps in minutes.** Open the [template](https://github.com/NBTFoundry/template),
  start your coding agent and tell it what you want on the screen: the SDK ships
  the [skills](https://github.com/NBTFoundry/sdk/blob/main/docs/porting.md) that
  teach it the API, the car's controls and packaging. Doom and four emulators
  reached the car this way.
- **Desktop first.** The same C++ code runs on a Linux desktop and builds for the
  car with a free compiler for Linux, macOS and Windows.
- **Publish it.** Open a pull request on
  [community-apps](https://github.com/NBTFoundry/community-apps): we build your
  application from its source, sign it and list it in the phone app.

| Repository | What it is |
| --- | --- |
| [manager](https://github.com/NBTFoundry/manager) | NBT Manager, on the head unit: the iDrive menu entry, signed installs and updates with rollback, the application bridge |
| [mobile-app](https://github.com/NBTFoundry/mobile-app) | The phone app, Android and iPhone: pairing, the app catalog, installs, updates, settings, files and logs |
| [installer](https://github.com/NBTFoundry/installer) | The desktop installer: puts NBT Manager on the car over the ENET cable |
| [sdk](https://github.com/NBTFoundry/sdk) | The C++ SDK: display, audio, input, files, a front end and a libretro host for emulators |
| [template](https://github.com/NBTFoundry/template), [examples](https://github.com/NBTFoundry/examples) | A bare application to start from; controls, settings and an LVGL interface |
| [toolchains](https://github.com/NBTFoundry/toolchains) | The NBT toolchain: Clang and LLD with the runtime applications link |
| [community-apps](https://github.com/NBTFoundry/community-apps) | Third-party applications, built and signed here |

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NBTFoundry/.github/main/profile/assets/pieces-dark.png">
    <img src="https://raw.githubusercontent.com/NBTFoundry/.github/main/profile/assets/pieces-light.png" width="860"
         alt="The phone app (signed packages over Wi-Fi or USB) and the desktop installer (SSH over ENET) reach NBT Manager on the head unit, driven by iDrive's menu and controller; NBT Manager gives the applications, built with the SDK and the NBT toolchain, the screen, input, audio, files and settings">
  </picture>
</p>

### Support

If NBTFoundry is useful to you, you can support its development on
[GitHub Sponsors](https://github.com/sponsors/fpoussin) or
[Ko-fi](https://ko-fi.com/fpoussin). Donations are optional and buy nothing:
every application stays free.

<p>
  <a href="https://github.com/sponsors/fpoussin"><img src="https://img.shields.io/badge/Sponsor_on_GitHub-ea4aaa?style=for-the-badge&logo=githubsponsors&logoColor=white" alt="Sponsor on GitHub" height="28"></a>
  <a href="https://ko-fi.com/fpoussin"><img src="https://img.shields.io/badge/Support_on_Ko--fi-FF5E5B?style=for-the-badge&logo=kofi&logoColor=white" alt="Support on Ko-fi" height="28"></a>
</p>

### Safety

> **Warning: installing or modifying this software can brick your head unit. Recovery may require professional service or replacement, at your expense. Provided AS IS; use at your own risk, subject to applicable law.** [Read the risk and liability disclaimer](https://github.com/NBTFoundry/.github/blob/main/DISCLAIMER.md).

Use applications only while parked. Changing the software of a head unit is at
your own risk: it can affect the car's systems and its warranty.

---

<sub>Not affiliated with or endorsed by BMW AG, Toyota Motor Corporation or any other
trademark owner named here. BMW, MINI, iDrive and NBT are trademarks of BMW AG; Toyota and
Supra of Toyota Motor Corporation; DOOM of id Software; Android, Android Auto and
Google Play of Google LLC; iPhone, App Store and TestFlight of Apple Inc.; QNX of
BlackBerry Limited.</sub>

## License

Copyright (c) 2026 Fabien Poussin. **MPL-2.0** ([LICENSE](https://github.com/NBTFoundry/.github/blob/main/LICENSE)), logos, artwork and screenshots included; third-party parts keep their own terms ([notices](https://github.com/NBTFoundry/.github/blob/main/legal/README.md)). No trademark rights are granted.
