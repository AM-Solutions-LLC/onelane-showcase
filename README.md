<p align="center">
  <img src=".github/assets/banner.svg" width="100%" alt="OneLane by AM Solutions. Pick the apps that get the internet. Everything else waits. A Mac app in Swift and SwiftUI on Network Extension, for macOS 15 or later. Coming soon to the Mac.">
</p>

<p align="center">
  <a href="https://one-lane.app"><img alt="Coming soon: one-lane.app" src="https://img.shields.io/badge/coming_soon-one--lane.app-3E48DA?style=flat-square"></a>
  <img alt="macOS 15 or later" src="https://img.shields.io/badge/macOS-15%2B-3E48DA?style=flat-square&logo=apple&logoColor=white">
  <img alt="Swift and SwiftUI" src="https://img.shields.io/badge/Swift-SwiftUI-3E48DA?style=flat-square&logo=swift&logoColor=white">
  <img alt="Built on Apple's Network Extension" src="https://img.shields.io/badge/Network_Extension-content_filter-3E48DA?style=flat-square">
  <img alt="No account, no ads, no tracking" src="https://img.shields.io/badge/data_collected-none-24292F?style=flat-square">
</p>

<img src=".github/assets/icon.png" width="112" align="right" alt="The OneLane icon: a two-lane road running to the horizon at night.">

**OneLane** is a Mac app for slow or limited connections, like a phone hotspot. On a hotspot, background syncing and updates can use up your signal before you do. Tick the one or two apps you need, flip the switch, and everything else waits until you turn it off. It was built during a snowstorm that knocked out the internet.

OneLane is coming soon to the Mac. Get an email when it's out at [one-lane.app](https://one-lane.app).

> [!NOTE]
> This is a presentation repo. OneLane's source code is private. This page describes what it does and how it's built.

## What it does

- **One switch.** Tick your apps and turn on *Only allow ticked apps*. Every app you haven't ticked is blocked, including downloads already in progress.
- **Ready for your hotspot.** OneLane can turn itself on when you join a hotspot, and back off when you leave.
- **Shows what's using data.** A running total for each app, with a reset button.
- **Stops at a limit.** Pick 1, 2, 5, 10 or 20 GB. While the switch is on, OneLane blocks every app once you reach it.
- **Lives in the menu bar.** The road icon is filled when OneLane is on and an outline when it's off. Click it to flip the switch.
- **Always lets go.** Quit OneLane, or if it ever crashes, and every app gets its internet back.

Printers and other devices on your own network are never blocked.

## Screenshots

<table>
  <tr>
    <td width="50%"><img src=".github/assets/1-pick-your-apps.jpg" alt="Pick the apps that get the internet: Safari and TV are ticked, the switch is on, and a list shows blocked attempts by Photos, Mail and Music."></td>
    <td width="50%"><img src=".github/assets/2-hotspot.jpg" alt="Ready when you join a hotspot: the option to turn on when joining a hotspot is ticked."></td>
  </tr>
  <tr>
    <td width="50%"><img src=".github/assets/3-data-used.jpg" alt="See which apps use your data: a running total for each app, 2.28 GB in all, with a Reset button."></td>
    <td width="50%"><img src=".github/assets/4-data-limit.jpg" alt="Set a limit and stick to it: the data limit is 5 GB, and the status says the limit was reached and every app is blocked."></td>
  </tr>
</table>

## How it works

<p align="center">
  <img src=".github/assets/architecture.svg" width="100%" alt="Diagram. You tick your apps and flip one switch, or let OneLane turn on when you join a hotspot, and you can set a data limit. On your Mac, the OneLane app sends your choices to a network filter. macOS shows the filter each new connection; it works out which app the connection comes from, lets ticked apps go online and makes everything else wait, and keeps a running total of data per app. If OneLane quits or crashes, every app gets its internet back.">
</p>

OneLane is two parts. The app is the window, the switch and the menu bar icon. The filter is a network extension that macOS runs in the background and shows each new connection. The filter works out which app a connection belongs to, including the helper programs apps use behind the scenes, and allows or blocks it. The app sends the filter your choices, and the filter stops blocking the moment the app goes away.

## Private by design

- **No account, no ads, no tracking.** The App Store page will say *Data Not Collected*.
- **No internet requests of its own.** OneLane sees which app opens each connection and how much data moves, never what's inside.
- **Stays on your Mac.** Your ticked apps and settings are saved on the Mac, and data totals are kept in memory only.

## Good to know

- The first time you open it, macOS asks you to approve OneLane's network filter.
- Browsers are allowed or blocked as a whole. OneLane can't tell one tab from another.
- Data totals are close estimates and may differ from your carrier's count.
- OneLane saves data. It isn't a security tool, and a program built to get around it could.

## Engineering highlights

- **Built on Apple's content filter.** The blocking happens in a Network Extension content filter, installed as a system extension. The app never sits in the path of your traffic: it only tells the filter what you chose.
- **Fails open.** The filter stops blocking as soon as the app disconnects from it, so a quit or a crash can never leave a Mac offline.
- **Knows whose traffic it is.** Apps hand much of their networking to helper processes. OneLane traces each connection back to the app that started it, so ticking an app covers its helpers too.
- **Never blocks the basics.** Name lookups keep working even when every app is blocked, and the local network is always open, so printers and other devices on your own network carry on.
- **One set of rules, tested.** The allow and block rules live in one shared module that the app and the filter both use. Twelve unit tests cover them: helpers inside a ticked app, look-alike paths that must not slip through, the data limit, and the hotspot rule turning on and off without overriding a choice you made yourself.
- **Small and dependency-free.** About 840 lines of Swift on Apple's frameworks alone, with no third-party packages, built with the hardened runtime.
- **A reproducible project.** The Xcode project is generated from a single `project.yml` with XcodeGen, so settings live in one reviewable file.
- **An icon drawn in code.** A short Python script draws the road at night as layered SVG, the source of the app icon and its 1024-pixel master.

## Tech stack

| | |
| --- | --- |
| **Language** | Swift |
| **App** | SwiftUI, with `MenuBarExtra` for the menu bar; AppKit for app icons and the list of running apps |
| **Filter** | Network Extension content filter, installed as a system extension with SystemExtensions |
| **Between them** | XPC, with the app's choices pushed to the filter |
| **Tests** | XCTest |
| **Build** | Xcode, XcodeGen, hardened runtime |
| **Runs on** | macOS 15 or later |

## More from AM Solutions

| | |
| --- | --- |
| [AM-Solutions-LLC](https://github.com/AM-Solutions-LLC) | The company on GitHub |
| [fixin-showcase](https://github.com/AM-Solutions-LLC/fixin-showcase) | fixin: repair diagnosis from a photo, for cars, homes and boats |
| [one-lane.app](https://one-lane.app) | OneLane's website |

---

<sub>OneLane is made by AM Solutions, LLC in Seattle. © 2026 AM Solutions, LLC. All rights reserved. OneLane's source code is not public, and the text and images in this repository may not be reused without permission; see <a href="LICENSE">LICENSE</a>. Mac, macOS and Safari are trademarks of Apple Inc., named only to describe what OneLane runs on.</sub>
