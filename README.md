<p align="center">
  <img src="02_docs/readme/banner.webp" alt="VisionPath. A low-cost smart white cane that senses ahead at head, knee and ground level. Prototype, MCA Semester III, IIT Patna and IIIT Ranchi." width="100%">
</p>

<p align="center">
  <b>A low-cost smart white cane that senses ahead at head, knee and ground level.</b><br>
  One ESP32, three distance sensors, a water probe at the tip, and a vibration rhythm for each level.<br>
  A working prototype with a phone app, VisionPath Link. Not yet tested with blind or low-vision people.
</p>

<p align="center">
  <a href="https://github.com/mayank-sarathe"><img src="https://img.shields.io/static/v1?style=for-the-badge&label=GITHUB&message=FOLLOW&color=24292f&logo=github&logoColor=white" alt="Mayank Sarathe on GitHub"></a>
  <a href="https://discord.gg/8YBNjNqHh2"><img src="https://img.shields.io/static/v1?style=for-the-badge&label=DISCORD&message=JOIN&color=5865F2&logo=discord&logoColor=white" alt="Join the Dynamic Mack Discord"></a>
  <a href="https://www.instagram.com/dynamic_mack"><img src="https://img.shields.io/static/v1?style=for-the-badge&label=INSTAGRAM&message=FOLLOW&color=E4405F&logo=instagram&logoColor=white" alt="Follow on Instagram"></a>
  <a href="https://www.linkedin.com/in/mayank-sarathe"><img src="https://img.shields.io/static/v1?style=for-the-badge&label=LINKEDIN&message=FOLLOW&color=0A66C2&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik0yMC40NDcgMjAuNDUyaC0zLjU1NHYtNS41NjljMC0xLjMyOC0uMDI3LTMuMDM3LTEuODUyLTMuMDM3LTEuODUzIDAtMi4xMzYgMS40NDUtMi4xMzYgMi45Mzl2NS42NjdIOS4zNTFWOWgzLjQxNHYxLjU2MWguMDQ2Yy40NzctLjkgMS42MzctMS44NSAzLjM3LTEuODUgMy42MDEgMCA0LjI2NyAyLjM3IDQuMjY3IDUuNDU1djYuMjg2ek01LjMzNyA3LjQzM2MtMS4xNDQgMC0yLjA2My0uOTI2LTIuMDYzLTIuMDY1IDAtMS4xMzguOTItMi4wNjMgMi4wNjMtMi4wNjMgMS4xNCAwIDIuMDY0LjkyNSAyLjA2NCAyLjA2MyAwIDEuMTM5LS45MjUgMi4wNjUtMi4wNjQgMi4wNjV6bTEuNzgyIDEzLjAxOUgzLjU1NVY5aDMuNTY0djExLjQ1MnpNMjIuMjI1IDBIMS43NzFDLjc5MiAwIDAgLjc3NCAwIDEuNzI5djIwLjU0MkMwIDIzLjIyNy43OTIgMjQgMS43NzEgMjRoMjAuNDUxQzIzLjIgMjQgMjQgMjMuMjI3IDI0IDIyLjI3MVYxLjcyOUMyNCAuNzc0IDIzLjIgMCAyMi4yMjIgMGguMDAzeiIvPjwvc3ZnPg%3D%3D" alt="Follow on LinkedIn"></a>
  <a href="#support-visionpath"><img src="https://img.shields.io/static/v1?style=for-the-badge&label=SUPPORT&message=VISIONPATH&color=FF3B30&logo=githubsponsors&logoColor=white" alt="Support VisionPath"></a>
  <a href="https://github.com/sponsors/mayank-sarathe"><img src="https://img.shields.io/static/v1?style=for-the-badge&label=SPONSOR&message=ON+GITHUB&color=EA4AAA&logo=githubsponsors&logoColor=white" alt="Sponsor on GitHub"></a>
  <a href="https://razorpay.me/@mayanksarathe5518"><img src="https://img.shields.io/static/v1?style=for-the-badge&label=DONATE&message=UPI+%2F+CARD&color=0C7AE2&logo=razorpay&logoColor=white" alt="Donate by UPI or card with Razorpay"></a>
</p>

<p align="center">
  <a href="#why-visionpath">Why</a> ·
  <a href="#support-visionpath">Support</a> ·
  <a href="#about-the-developer">About</a> ·
  <a href="#where-it-stands-today">Status</a> ·
  <a href="#visionpath-link-the-phone-app">Screenshots</a> ·
  <a href="#what-you-get">Features</a> ·
  <a href="#the-website">Website</a> ·
  <a href="#how-visionpath-compares">Comparison</a> ·
  <a href="#test-results">Results</a> ·
  <a href="#test-builds">Test builds</a> ·
  <a href="#privacy-and-security">Privacy</a> ·
  <a href="#credits-and-licence">Credits</a>
</p>

<p align="center">
  <img src="02_docs/readme/hero.webp" alt="The VisionPath concept cane with its three sensing beams, next to four screenshots of the VisionPath Link app: home, walking steps, help centre and the Me page" width="100%">
</p>

<p align="center"><sub>Left: the design for the next cane, a concept that is not built yet. Right: real screenshots of the prototype app. The cane that exists today is a set of modules clamped to a white cane.</sub></p>

<p align="center"><sub>Prototype · MCA Semester III project, IIT Patna and IIIT Ranchi · © 2026 Mayank Sarathe, all rights reserved · not open source</sub></p>

> **About this page.** This repository is the public showcase of VisionPath: this page and its pictures. The source code, the documents and the test builds are in a private repository. All rights reserved. See [LICENSE](LICENSE).

<p align="center"><img src="02_docs/readme/sec_why.webp" alt="A cane feels only what its tip touches." width="100%"></p>

## Why VisionPath

A white cane is a very good tool. It needs no battery and it never crashes. Its limit is simple: **it feels only what its tip touches.**

A shop signboard at forehead height, the handlebar of a parked scooter at the chest, a bollard at the knee: these arrive without warning. In one survey of 307 blind and legally blind people, 13 % had a head-level accident at least once a month, and 23 % of those accidents needed medical attention. A national survey estimates 4.8 million blind people in India. The sources are listed in the project's progress report.

VisionPath is a small add-on for the cane that looks ahead:

1. **Three sensors watch three heights.** One for the head and chest, one for the knee, one for the ground ahead. Two screws at the tip feel water.
2. **The hand feels where the obstacle is.** Three quick taps mean head. Two thumps mean knee. One long thump means ground. A rattle means water. Stronger means closer.
3. **It stays quiet in a crowd.** In a busy street something is always near. Street mode announces an obstacle once, then only ticks softly.
4. **It works alone.** The cane senses, decides and vibrates by itself. No phone, no internet, no account. The phone app adds comfort and can never mute an alert.

<p align="center">
  <img src="02_docs/readme/fig_sensing.webp" alt="A person with a white cane. Three beams leave the cane: head and chest, knee, and ground ahead. A probe at the tip feels water. Alerts go to the hand by vibration." width="92%">
</p>

VisionPath is not the first affordable electronic cane. Low-cost add-ons made in India already exist and are used by many people. What VisionPath tries to add is a different signal for each body level, alerts that stay few in a crowd, a water warning, and one system that can later include a caregiver and smart glasses. See [How VisionPath compares](#how-visionpath-compares).

> **Honest note.** VisionPath is a student prototype. It is not a product and not a medical device. **It has not been tested with blind or low-vision people.** Every result on this page comes from a bench test, a test on the chip, a computer simulation, or live tests with one cane and one tablet. It supports a white cane and mobility training and never replaces them. It does not detect drops such as steps down, kerbs and holes. See [Where it stands today](#where-it-stands-today) and [Known limits](#known-limits).

<p align="center"><img src="02_docs/readme/sec_support.webp" alt="One developer, one project." width="100%"></p>

## Support VisionPath

VisionPath is built by **one person**, as a student project. If you think a cane like this should exist, here is how you can help.

<table>
<tr>
<td width="24%" valign="top"><img src="02_docs/app/screens/ui7_support.jpg" alt="The Support tab of the app: Support VisionPath, join the Discord community, tell a friend"><br><sub><b>Support.</b> The same list lives inside the app: join the Discord, tell a friend, follow the developer.</sub></td>
<td width="24%" valign="top"><img src="02_docs/app/screens/ui7_about.jpg" alt="The About tab of the app: VisionPath Link, prototype version 0.3.0, created and developed by Mayank Sarathe"><br><sub><b>About.</b> Who made VisionPath, the version, and where to find the developer.</sub></td>
<td valign="top">

- **Star this page** on [GitHub](https://github.com/mayank-sarathe/VisionPath-Showcase) and follow the [developer](https://github.com/mayank-sarathe). It is the simplest way for others to find it.
- **Join the Dynamic Mack Discord** and say hello: [discord.gg/8YBNjNqHh2](https://discord.gg/8YBNjNqHh2).
- **Tell someone who should know.** A mobility instructor, a teacher at a school for the blind, an eye hospital, an NGO. Their advice shapes the trials.
- **Share what does not work.** If you are blind or have low vision, or care for someone who is, tell the developer what a cane like this must never get wrong.
- **Follow** [Instagram](https://www.instagram.com/dynamic_mack) and [LinkedIn](https://www.linkedin.com/in/mayank-sarathe) for progress.
- **Donate.** [Sponsor me on GitHub](https://github.com/sponsors/mayank-sarathe), once or monthly, or [donate in India with Razorpay](https://razorpay.me/@mayanksarathe5518) by UPI or card. Both links are live. It is always optional and never unlocks anything, and the money goes to test hardware, sensors and the time that goes into the next cane. The Donate row inside the VisionPath app is not in the current build yet; it will follow in a later one.

</td>
</tr>
</table>


<p align="center"><img src="02_docs/readme/sec_about.webp" alt="Who made VisionPath." width="100%"></p>

## About the developer

<table>
<tr>
<td width="110" valign="top"><img src="02_docs/author.jpg" width="96" height="96" alt="Mayank Sarathe"></td>
<td valign="top">

### Made by [**Mayank Sarathe**](https://github.com/mayank-sarathe) · *Dynamic_Mack*

VisionPath is designed, written, built and tested by **Mayank Sarathe**: the firmware, the test tools, the hardware, the app, the backend, the website and the documents. He is an MCA student in the joint programme of IIT Patna and IIIT Ranchi. He also makes [MackDex](https://github.com/mayank-sarathe/MackDex) and [Mack Web Browser](https://github.com/mayank-sarathe/Mack-Web-Browser).

[GitHub](https://github.com/mayank-sarathe) · [Instagram @dynamic_mack](https://www.instagram.com/dynamic_mack) · [LinkedIn](https://www.linkedin.com/in/mayank-sarathe) · [Discord](https://discord.gg/8YBNjNqHh2)

</td>
</tr>
</table>

**Credits in short.** Mayank Sarathe is the sole creator, designer and developer of VisionPath. Nobody else wrote any part of it. The libraries, the map services and the project context are listed in [Credits and licence](#credits-and-licence).

If you write about VisionPath in a video, a post or a paper, a mention of **Mayank Sarathe (Dynamic_Mack)** is the credit that helps most.

<p align="center"><img src="02_docs/readme/sec_status.webp" alt="What works today, and what does not yet." width="100%"></p>

## Where it stands today

VisionPath is an MCA Semester III project in the joint programme of IIT Patna and IIIT Ranchi. On 25 December 2026 about **57 %** of the planned work was done. The words below mean the same as in the report: *built* means it ran on real hardware or passed its tests, *coded* means the code exists but the real-world check is open, *planned* means it does not exist yet.

| | What |
|---|---|
| **Built** | Cane firmware v0.29.0 (4,486 lines) with a trust filter, Street mode and dead-sensor detection. Three vibration rhythms and a water rattle. An encrypted Bluetooth link. The VisionPath Link app for Android, with a cane user view and a caregiver view on one phone. A shared core library and the backend logic. A project website. |
| **Coded, not yet verified** | Automatic sleep and wake on movement, the battery gauge and low-battery alerts, the fall alert and SOS from the cane. Each waits for a part that is not on the cane yet. Walking a route outdoors with the app is also not verified. |
| **Planned** | Trials with people, in stages, with an orientation and mobility instructor, after approval. A fuse, a switch and a motion sensor on the cane. Two phones through a server. The next cane (a concept today). Smart glasses. An iPhone app. |
| **Where it still fails** | In simulation the cane never detected a tree branch at head height, and a steep cane angle cut its success by about half. In a crush of 4 people per square metre, Street mode gave no relief. Drops are not detected. |

| Number | What it is | Kind of evidence |
|---|---|---|
| 41 of 41 | on-chip safety and mode checks pass | Fact, real chip |
| 148 of 148 | software tests pass (core 22, backend 30, navigation logic 96) | Fact |
| 253 | simulated walks for each of two firmware versions | Simulation |
| 10 per second | live readings from the real cane over an encrypted link, 25 December 2026 | Fact, first live session |
| 2 | live sessions with the real cane, both on 25 December 2026, same cane and same tablet | Fact |
| 0 | trials with blind or low-vision people | Not done |

<p align="center"><img src="02_docs/readme/sec_cane.webp" alt="Three sensors, one motor, one small chip." width="100%"></p>

## The cane

The prototype is one ESP32 DevKit and common modules on a white cane. There is no custom circuit board, so it can be rebuilt from the guide.

| Part | What it does |
|---|---|
| HC-SR04 ultrasonic sensor | Head and chest obstacles |
| RCWL-1655 ultrasonic sensor with a waterproof probe | Knee and shin obstacles |
| VL53L0X laser time-of-flight sensor | Ground ahead, up to 150 cm |
| Two stainless screws at the tip | Wet floor |
| Coin vibration motor | Alerts, the main feedback |
| Small speaker, white LED, one push button | System sounds, status light, tap gestures |
| 2S lithium-ion pack (7.4 V, 2200 mAh) and an LM2596 converter | Power |

### What the hand feels

Obstacles use vibration only, so hearing stays free for traffic. Sound is kept for system messages. The speaker plays tones, not speech.

<p align="center">
  <img src="02_docs/readme/fig_haptic_language.webp" alt="The haptic language: three quick taps for head, two thumps for knee, one long thump for ground, a rattle for water. Strength rises as the obstacle comes closer." width="92%">
</p>

| You feel | It means |
|---|---|
| Three quick taps | Something at head or chest level |
| Two thumps | Something at knee level |
| One long thump | Something on the ground ahead |
| A rattle every 3 seconds | Water at the tip |
| A steady buzz | Danger, closer than 30 cm: stop |

### Normal mode and Street mode

Normal mode is for quiet places and reports objects up to 130 cm (knee and ground) or 150 cm (head). Street mode is for crowds: it reports only what is close, announces a staying obstacle once, then only ticks softly. The cane switches by itself. Two taps on the button switch by hand.

<p align="center">
  <img src="02_docs/readme/fig_modes.webp" alt="Normal and Street modes and the rules for automatic switching between them" width="92%">
</p>

### The cane is always in charge

The phone, the glasses and a caregiver are never in the safety loop. A hint from outside may add a warning. It can never mute or delay the cane's own alerts.

<p align="center">
  <img src="02_docs/readme/fig_safety_loop.webp" alt="The warning loop is closed inside the cane. The phone, the glasses, the caregiver and the cloud sit outside it." width="92%">
</p>

<details>
<summary><b>Button gestures</b></summary>

| Gesture | Result |
|---|---|
| 1 tap | Battery level by chimes |
| 2 taps | Switch between Normal and Street mode |
| 3 taps | Sleep now |
| 4 taps | Quiet mode on or off (sound off, vibration stays) |
| 5 taps | Open the 30-second pairing window for a new phone |
| 6 taps | Clear sensor faults |
| Tap, then hold 1 s | Report a false alarm |
| Hold 3 s, hold 1.5 s | Switch off, switch on |

</details>

<details>
<summary><b>How an echo becomes an alert</b></summary>

- **Ten times a second** each sensor is read. Sensing runs on one processor core, sound and Bluetooth on the other.
- **Echo trust filter.** One ultrasonic reading can be a ghost. An alert needs two to five agreeing rounds, depending on the distance and on how much the sensor has earned trust.
- **False-alarm guard.** Tap, then hold, to report a wrong alarm. The cane mutes only the sensor that alerted most: 10 minutes, then one hour, then until cleared. The last working sensor is never muted.
- **Dead-sensor detection.** About two seconds of silence mark a sensor dead. The cane gives a fault cue, tells the phone and reminds every two minutes. A dead sensor must never look like a clear path.
- **Bluetooth.** LE Secure Connections with bonding. A new phone can pair only inside a 30-second window opened by five taps on the cane. The protocol is written down in full.

</details>

<p align="center"><img src="02_docs/readme/sec_app.webp" alt="The app adds comfort. The cane keeps warning." width="100%"></p>

## VisionPath Link, the phone app

VisionPath Link is the Android app for the cane. It is written in TypeScript with React Native and Expo. It has one profile and two views: one for the person who holds the cane and one for a caregiver. In this prototype both views live on one phone, and the data stays on that phone.

The names in the screenshots (Ravi Sharma, Meera Sharma) are made-up sample data. "VisionPath F0CC" is the cane's own Bluetooth name. Real place names are covered with solid bars. The newest screenshots are from the release build on the test tablet, with the real cane connected.

### The opening

<p align="center">
  <img src="02_docs/app/VisionPath_Link_splash_storyboard.jpg" alt="Storyboard of the opening animation of VisionPath Link" width="100%">
</p>

<sub><b>Opening animation.</b> Key moments, recorded on the test tablet: the wordmark with the logo as its V, the logo turning into an arrow that lies down on a path, and a person with a white cane walking over it and away. The walker is a 3D character with a recorded walk, rendered to frames. A tap skips it. Reduce motion and screen readers get a short still version.</sub>

### The cane user

<p align="center">
  <img src="02_docs/readme/app_user.webp" alt="Four app screens: home with the 3D cane in a demo loop, the pairing sheet, home with the real cane connected, and the My cane page" width="100%">
</p>

<table>
<tr>
<td width="25%" valign="top"><sub><b>Home, no cane.</b> The 3D cane runs a demo loop under a tag that says "Demo, not live". The readouts stay empty.</sub></td>
<td width="25%" valign="top"><sub><b>Pairing.</b> Five taps on the cane open a 30-second window. The sheet says to pair in a place you trust.</sub></td>
<td width="25%" valign="top"><sub><b>Real cane connected.</b> Live readings from the real cane: ground 28 cm, shown as danger. The 100 % battery is a fixed value: no gauge is fitted yet.</sub></td>
<td width="25%" valign="top"><sub><b>My cane.</b> Readings, water at the tip, the alert mode and the controls.</sub></td>
</tr>
</table>

### Refresh, sensor health and adding a device

<p align="center">
  <img src="02_docs/readme/app_live.webp" alt="Four app screens: pull to refresh with the logo on a path, the cane found again, the sensor health list, and the Add a device sheet" width="100%">
</p>

<table>
<tr>
<td width="25%" valign="top"><sub><b>Pull to refresh.</b> The logo travels on a path while you pull. On Home, a pull checks for the cane again.</sub></td>
<td width="25%" valign="top"><sub><b>Cane found again.</b> After the pull the app reconnected to the real cane, which this tablet already knew.</sub></td>
<td width="25%" valign="top"><sub><b>Sensor health.</b> An honest list. In this session the head and knee sensors reported Off and the ground sensor Working. The cause is not known yet.</sub></td>
<td width="25%" valign="top"><sub><b>Add a device.</b> A cane, and headphones or a speaker, work now. A caregiver's phone, smart glasses and a smartwatch are marked Planned.</sub></td>
</tr>
</table>

### Navigate and devices

<p align="center">
  <img src="02_docs/readme/app_navigate.webp" alt="Four app screens: the Navigate tab, a destination sheet, walking steps, and the Devices tab" width="100%">
</p>

<table>
<tr>
<td width="25%" valign="top"><sub><b>Navigate.</b> Find a place by name or pick a saved one. The screen says what leaves the phone.</sub></td>
<td width="25%" valign="top"><sub><b>A destination.</b> Walk here with spoken steps, hand it to Google Maps, or save it as a place. The name and address are covered.</sub></td>
<td width="25%" valign="top"><sub><b>Walking steps.</b> One step at a time, in large type and spoken. A long walk is flagged. A walk was simulated with a test GPS position; walking outdoors is not verified.</sub></td>
<td width="25%" valign="top"><sub><b>Devices.</b> The connected cane with its firmware number, an "Add a device" button, and the list of my devices.</sub></td>
</tr>
</table>

### Accessibility first

<p align="center">
  <img src="02_docs/readme/app_access.webp" alt="Four app screens: accessibility settings, the same page with text at 130 percent, hearing and touch settings, and the home screen in Hindi" width="100%">
</p>

<table>
<tr>
<td width="25%" valign="top"><sub><b>Accessibility.</b> Text size from 85 to 150 %, bold text, high contrast and reduce motion.</sub></td>
<td width="25%" valign="top"><sub><b>Text at 130 %.</b> One setting changes every screen. It adds to the font size set in Android.</sub></td>
<td width="25%" valign="top"><sub><b>Hearing and touch.</b> An optional buzz on each press, alerts spoken aloud, and the TalkBack status.</sub></td>
<td width="25%" valign="top"><sub><b>Hindi.</b> Every screen has Hindi text. A native reader has not checked the wording yet.</sub></td>
</tr>
</table>

### Help, alerts, Me and SOS

<p align="center">
  <img src="02_docs/readme/app_help.webp" alt="Four app screens: the help centre, My alerts, the Me page, and the red SOS countdown" width="100%">
</p>

<table>
<tr>
<td width="25%" valign="top"><sub><b>Help centre.</b> Short answers in plain words. Each one has a Listen button.</sub></td>
<td width="25%" valign="top"><sub><b>My alerts.</b> Each person chooses their own alerts. A caregiver cannot change this list.</sub></td>
<td width="25%" valign="top"><sub><b>Me.</b> Who can see where I am: Off, Trips only or Always. Pausing never needs permission.</sub></td>
<td width="25%" valign="top"><sub><b>SOS.</b> Slide or hold, then a countdown. One tap cancels. The countdown and the cancel were tried; the dialer step was not run.</sub></td>
</tr>
</table>

### The caregiver proposes, the cane user decides

<p align="center">
  <img src="02_docs/readme/app_care.webp" alt="Four app screens: the consent step, the Requests list, and the caregiver view with Places and Rules" width="100%">
</p>

<table>
<tr>
<td width="25%" valign="top"><sub><b>Consent.</b> Asked during setup, before any sharing. The cane user decides.</sub></td>
<td width="25%" valign="top"><sub><b>Requests.</b> A place, a route or a rule from the caregiver waits here until it is accepted.</sub></td>
<td width="25%" valign="top"><sub><b>Caregiver: Places.</b> A new place waits until the cane user accepts it.</sub></td>
<td width="25%" valign="top"><sub><b>Caregiver: Rules.</b> Comfort settings only. Safety alerts, sensors, SOS and switch-off can never be changed from here.</sub></td>
</tr>
</table>

<sub>The caregiver row and the SOS screen are from the first design pass of 25 December 2026. Following a second phone needs a server, which is planned.</sub>

<p align="center"><img src="02_docs/readme/sec_pages.webp" alt="Who made it, how to reach him, how to start." width="100%"></p>

## About, Support, Contact and Guide

The app has one page called **About and support**. It has five tabs: Account, About, Support, Contact and Guide. You reach it from the Me tab, from the help centre, and by tapping the VisionPath logo at the top of a screen. It was seen working in the release build on the test tablet on 25 December 2026.

<p align="center">
  <img src="02_docs/readme/app_pages.webp" alt="Four screens of the About and support page: About, About further down, Support and Guide" width="100%">
</p>

<table>
<tr>
<td width="25%" valign="top"><sub><b>About.</b> The app name, "Prototype, version 0.3.0", and who created and developed it.</sub></td>
<td width="25%" valign="top"><sub><b>About, further down.</b> Where to find the developer: GitHub, Instagram, LinkedIn and Discord. Then the libraries the app is built with.</sub></td>
<td width="25%" valign="top"><sub><b>Support.</b> Free ways to help: join the Discord, tell a friend, follow the developer. The app's donation row switches on in a later build.</sub></td>
<td width="25%" valign="top"><sub><b>Guide.</b> Five first steps, from pairing the cane to what the vibrations mean. Each card has a Listen button.</sub></td>
</tr>
</table>

<p align="center">
  <img src="02_docs/readme/app_feedback.webp" alt="Three app screens: the About and support rows on the Me tab, the Contact tab, and the feedback form" width="100%">
</p>

<table>
<tr>
<td width="33%" valign="top"><sub><b>From the Me tab.</b> Four rows open the page: About, Support, Contact and Guide.</sub></td>
<td width="33%" valign="top"><sub><b>Contact.</b> It starts with a warning: this is not for emergencies, use SOS or call 112. Then a feedback form, Discord, GitHub and LinkedIn. There is no e-mail address.</sub></td>
<td width="33%" valign="top"><sub><b>Feedback form.</b> Choose Problem, Idea or Praise and write a message. "Send on GitHub" opens a filled-in issue on the public page. "Send on Discord" opens the share menu.</sub></td>
</tr>
</table>

The fifth tab, **Account**, says plainly that there is no online account and that everything stays on the phone.

<p align="center"><img src="02_docs/readme/sec_features.webp" alt="Each feature, and how far it is proven." width="100%"></p>

## What you get

Each block says what the feature is, how it works, and why it matters to a person who walks with a cane or to a caregiver. The tag says how far it is proven, in the words of the report: **Built** ran on real hardware or passed its tests. **Coded, not verified** exists as code, but the real-world check is open. **Planned** does not exist yet. Nothing here was tested with blind or low-vision people.

### On the cane

<table>
<tr>
<td width="38%" valign="top"><img src="02_docs/readme/feat_sensing.webp" alt="Feature card: three levels, and water. The concept cane with three beams."></td>
<td valign="top">

**Three sensing levels, and water at the tip** · `Built`

*Three distance sensors look ahead at head and chest, at the knee and at the ground. Two screws at the tip feel water.*

Each sensor is read ten times a second. An ultrasonic sensor covers the head and chest, a second one with a waterproof probe covers the knee, and a laser sensor covers the ground ahead.

A plain cane finds a signboard only when the forehead does. This is the warning VisionPath tries to give earlier. It does not detect drops such as steps down, kerbs and holes, and in simulation it never detected a thin branch at head height.

</td>
</tr>
<tr>
<td width="38%" valign="top"><img src="02_docs/readme/feat_haptics.webp" alt="Feature card: a vibration language. Head three short pulses, knee two, ground one long, water a rattle."></td>
<td valign="top">

**A vibration language** · `Built`

*One motor, four rhythms. The hand learns where the obstacle is without a word.*

Three quick taps mean head or chest. Two thumps mean knee. One long thump means ground. A rattle every three seconds means water. The vibration gets stronger as the object comes closer, and a steady buzz under 30 cm means stop.

Obstacles use vibration only, so the ears stay free for traffic. The speaker is kept for system tones. It does not speak.

</td>
</tr>
<tr>
<td width="38%" valign="top"><img src="02_docs/readme/feat_modes.webp" alt="Feature card: Normal and Street modes."></td>
<td valign="top">

**Normal and Street modes** · `Built`

*Two alert modes, one for quiet places and one for crowds. The cane switches by itself.*

Normal mode reports objects up to 130 cm at knee and ground level and 150 cm at head level. Street mode reports only what is close, announces an obstacle that stays once, then only ticks softly. Two taps on the button switch by hand.

A cane that buzzes for every passer-by gets switched off. The mode rules pass 18 of 18 checks on the chip. In simulation Street mode cut alerts by 51 to 59 % at 0.5 to 2 people per square metre. At 4 people per square metre it gave no relief.

</td>
</tr>
<tr>
<td width="38%" valign="top"><img src="02_docs/readme/feat_alone.webp" alt="Feature card: the cane works alone. No phone needed, no internet, no account."></td>
<td valign="top">

**The cane works alone** · `Built`

*The whole warning loop is inside the cane. The phone, the glasses and a caregiver are outside it.*

The cane senses, decides and vibrates by itself. Sensing runs on one processor core, sound and Bluetooth on the other, so a long tone never delays a reading. A hint from outside may add a warning. It can never mute or delay the cane's own alerts.

A flat phone battery, a lost signal or a closed app must not take a warning away from the person who is walking.

</td>
</tr>
<tr>
<td width="38%" valign="top"><img src="02_docs/readme/feat_guards.webp" alt="Feature card: safety guards. Echo trust filter, false-alarm report, dead-sensor detection."></td>
<td valign="top">

**Safety guards** · `Built`

*Three guards keep alerts few and honest.*

The **echo trust filter** needs two to five agreeing readings before it alerts, because one ultrasonic echo can be a ghost. The **false-alarm report** is one gesture, tap then hold: the cane mutes only the sensor that alerted most, for 10 minutes, then one hour, then until cleared. The last working sensor is never muted. **Dead-sensor detection** marks a sensor dead after about two seconds of silence, gives a fault cue, tells the phone and reminds every two minutes.

A dead sensor must never look like a clear path. All 41 safety and mode checks on the chip pass.

</td>
</tr>
<tr>
<td width="38%" valign="top"><img src="02_docs/readme/feat_waiting.webp" alt="Feature card: waiting for a part. Sleep and wake on movement, battery gauge, fall alert and SOS from the cane."></td>
<td valign="top">

**Sleep, battery gauge, fall alert** · `Coded, not verified`

*Features that are written and switched off, because each needs a part that is not on the cane yet.*

Automatic sleep and wake on movement and the fall alert need a motion sensor. The battery gauge and the low-battery alerts need a voltage divider. SOS from the cane itself follows the fall alert.

Until then the firmware reports a fixed 100 % battery and gives no low-battery alert. These count as design, not as results.

</td>
</tr>
</table>

### In the app

<table>
<tr>
<td width="38%" valign="top"><img src="02_docs/readme/feat_cane3d.webp" alt="Feature card: a living 3D cane, with a crop of the home screen and its Demo, not live tag."></td>
<td valign="top">

**A living 3D cane** · `Built`

*The picture on the home screen is a 3D model of the concept cane. It never sits still, and it never pretends.*

With no cane connected it runs a demo loop under a tag that says "Demo, not live", and the readouts stay empty. With a cane connected each beam takes the colour of its live reading, and the words beside it say the same, so the picture is never the only signal. The cane can be turned, folded and reset. It works without the internet. Both states were seen on the test tablet.

A caregiver or a person with some sight sees at a glance which level is blocked. A screen reader skips the picture and reads one sentence in its place. The model shows the concept cane, not the prototype on the bench.

</td>
</tr>
<tr>
<td width="38%" valign="top"><img src="02_docs/readme/feat_health.webp" alt="Feature card: My cane, readings and sensor health, with a crop of the sensor health list."></td>
<td valign="top">

**My cane: readings and sensor health** · `Built`

*One page for the connected cane: live readings, the alert mode, the controls, and the health of each sensor.*

The controls are quiet mode, Find my cane, stop ringing and the battery by chimes. Under "Sensor health" each sensor is listed as Working or Off, and the page says that a sensor shown as off does not warn you.

A walker should know when a level is not being watched. In the live session of 25 December the list showed the head and knee sensors as Off and the ground sensor as Working. The cause is not known yet.

</td>
</tr>
<tr>
<td width="38%" valign="top"><img src="02_docs/readme/feat_refresh.webp" alt="Feature card: pull to refresh with the logo, with a crop of the home screen and the words Release to refresh."></td>
<td valign="top">

**Pull to refresh with the logo** · `Built`

*Pull a screen down and the VisionPath logo travels along a path until you let go.*

On Home a pull checks for the cane again and reconnects a cane this phone already knows. This was seen on the test tablet: after one pull the app reconnected to the real cane and showed live readings.

It is the gesture people already use to say "look again", and the wait shows the project's own mark.

</td>
</tr>
<tr>
<td width="38%" valign="top"><img src="02_docs/readme/feat_loading.webp" alt="Feature card: the logo as the only loading sign. Map, place search, directions and cane search."></td>
<td valign="top">

**The logo as the only loading sign** · `Built`

*While the app waits, it shows the logo moving on a path. There is no stock spinner.*

The map, a place search, directions and the search for the cane all use the same sign. Tapping the logo at the top of a screen opens the About page.

One sign for "please wait" is easier to learn than four.

</td>
</tr>
<tr>
<td width="38%" valign="top"><img src="02_docs/readme/feat_navigate.webp" alt="Feature card: Navigate, with a crop of the walking steps screen."></td>
<td valign="top">

**Navigate** · `Built`, walk simulated, outdoor walk not verified

*Where am I, find a place, walking steps, and a hand-off to Google Maps.*

**Places have names, not numbers.** A position is shown and spoken as a place name, not as latitude and longitude. The name comes from the phone's own location service first, and from OpenStreetMap too when the phone knows no road. A saved place within 60 m is named first. At a test position in New Delhi it gave the road and the landmark; at the tablet's real position it gives the neighbourhood and the town, because the map data has no road name there.

A place can be found by name, and "this spot" can be saved. Walking steps come one at a time, in large type and spoken, and a long walk is flagged. Any destination can be handed to the Google Maps app. The map library is bundled in the app. The position, the map, a search and routes of 13 and 20 steps were seen on the tablet. Nobody has walked a route outdoors with it yet.

</td>
</tr>
<tr>
<td width="38%" valign="top"><img src="02_docs/readme/feat_routes.webp" alt="Feature card: places and landmark routes, with a crop of a route screen: Home to bus stop, step 1 of 5."></td>
<td valign="top">

**Places and landmark routes** · `Built`

*Saved places, and routes written as a short list of landmarks.*

A route such as "Home to bus stop" is written once: leave the gate and turn right, walk to the chai stall, and so on. One large button moves to the next landmark. The screen says honestly that the app does not know where you are on this route yet.

A walk that is taken every day can be kept in the walker's own words. It was tried with sample data.

</td>
</tr>
<tr>
<td width="38%" valign="top"><img src="02_docs/readme/feat_sos.webp" alt="Feature card: SOS, with a crop of the red countdown screen."></td>
<td valign="top">

**SOS** · `Built`, dialer step not run

*A red bar in the same place on every screen of the cane user.*

It needs a slide, or a press and hold, so a pocket cannot start it. Then it counts down for 5 or 10 seconds, and one tap cancels. At zero it opens the phone's dialer for the first contact, the caregiver or 112. It does not call by itself.

A false alarm costs trust, so the cancel is the largest button on the screen. The countdown and the cancel were tried on the tablet. SOS from the cane itself is coded and not verified.

</td>
</tr>
<tr>
<td width="38%" valign="top"><img src="02_docs/readme/feat_access.webp" alt="Feature card: accessibility, with a crop of the accessibility settings."></td>
<td valign="top">

**Accessibility** · `Built`, heard with TalkBack and a keyboard, finger gestures not verified

*Accessibility is the main setting of the app, not a hidden page.*

Text size has five steps from 85 to 150 %, on top of the font size set in Android. Bold text, high contrast and reduce motion change every screen. The phone can buzz on each press and can speak changes aloud for people who do not use a screen reader. Every screen has Hindi text, and the help centre reads its answers aloud.

On 11 screens all 164 controls give a label to a screen reader, and none is smaller than 48 dp. Not checked yet: using the app with TalkBack switched on, and the Hindi wording by a native reader.

</td>
</tr>
<tr>
<td width="38%" valign="top"><img src="02_docs/readme/feat_alerts.webp" alt="Feature card: alerts chosen by the user, with a crop of the My alerts list."></td>
<td valign="top">

**Alerts chosen by the user** · `Built`, lock screen `Planned`

*A notification centre, and a list where each person chooses what they are told about.*

The centre lists what happened: a sensor switched off, the cane disconnected, an arrival, a request from the caregiver. Under "My alerts" each person switches their own alerts on and off. A caregiver cannot change that list.

Notifications appear while the app is open. Lock-screen notifications and alerts to a second phone are planned.

</td>
</tr>
<tr>
<td width="38%" valign="top"><img src="02_docs/readme/feat_devices.webp" alt="Feature card: Devices and Add a device, with a crop of the sheet What do you want to connect."></td>
<td valign="top">

**Devices and "Add a device"** · `Built`, glasses and watch `Planned`

*One tab for the cane and everything that works with it, and one sheet that asks: what do you want to connect?*

Three things work now: a VisionPath cane, headphones or a speaker through Android's Bluetooth settings, and a second cane, one at a time. Three are marked Planned and cannot be connected yet: a caregiver's phone, smart glasses and a smartwatch. The tab was seen on the test tablet with the real cane connected.

With headphones paired, spoken steps and alerts play through them. The sheet never shows a planned device as if it worked.

</td>
</tr>
<tr>
<td width="38%" valign="top"><img src="02_docs/readme/feat_feedback.webp" alt="Feature card: the feedback form, with a crop of the Send feedback sheet."></td>
<td valign="top">

**Feedback form** · `Built`

*A short form in the app: Problem, Idea or Praise, and a message.*

"Send on GitHub" opens a filled-in issue on the public VisionPath page. It needs a GitHub account, and the issue is public. "Send on Discord" opens the share menu with your words. A switch adds one line with the app and Android version. Nothing else is collected: no location, no name, nothing from your profile.

There is no e-mail address in the app. Nothing is sent until you press send in GitHub or Discord.

</td>
</tr>
</table>

### Between two people

<table>
<tr>
<td width="38%" valign="top"><img src="02_docs/readme/feat_consent.webp" alt="Feature card: the caregiver proposes, the cane user decides, with a crop of the Requests list."></td>
<td valign="top">

**The caregiver proposes, the cane user decides** · `Built` on one phone, two phones `Planned`

*The person who holds the cane owns the data. A caregiver can suggest, never decide.*

Consent is asked during setup: three switches, all off until the cane user turns them on. Every place, route and rule from the caregiver waits under Requests until it is accepted. Sharing has three levels, Off, Trips only and Always, and pausing never needs permission. A caregiver may change comfort settings only. Safety alerts, sensors, SOS and switch-off can never be changed from outside. Both people can read the activity log.

Today both views live on one phone. The same rules are written and tested in the backend, which is not in use yet.

</td>
</tr>
<tr>
<td width="38%" valign="top"><img src="02_docs/readme/feat_privacy.webp" alt="Feature card: privacy by design, with a crop of the Me page and its Erase all app data button."></td>
<td valign="top">

**Privacy by design** · `Built`

*No account, no VisionPath server, nothing sent in the background.*

What you type stays on that phone and is left out of Android's cloud backup. "Erase all app data on this phone" deletes it. Location is read only while the app is open and only after you allowed it. The cane holds no personal data.

Some things do leave the phone when you use the map, a search or directions. They are listed in [Privacy and security](#privacy-and-security).

</td>
</tr>
</table>

### Also in the project

- **Bluetooth link** · `Built`. LE Secure Connections with bonding and seven data channels. Only the version can be read without pairing. A new phone can pair only inside a 30-second window opened by five taps on the cane.
- **Themes and screen sizes** · `Built`. Light and dark themes, and a layout that follows the real window from 320 dp phones to tablets.
- **Backend and core library** · `Built` and tested, not in use. Roles, invite and approval, consent scopes, location, history, alerts and an audit log, with no outside dependencies. The app does not call the backend yet. It has no real sign-in and is not online.
- **Project website** · `Built`, not published. See [The website](#the-website).

<p align="center"><img src="02_docs/readme/sec_website.webp" alt="A project site with a cane you can try." width="100%"></p>

## The website

The project has a website. It is plain HTML, CSS and JavaScript, with no trackers and no outside fonts. It runs from the folder and is not on the internet. Its own 157 automated checks pass in a headless browser.

<table>
<tr>
<td width="50%" valign="top"><img src="02_docs/readme/web_home.jpg" alt="Website home page: A white cane that senses ahead, with the 3D concept cane and its beams"><br><sub><b>Home.</b> The 3D concept cane turns and shows its three beams. The note under it says the design is not built yet.</sub></td>
<td width="50%" valign="top"><img src="02_docs/readme/web_try.jpg" alt="Website section Try the cane: sliders for head, knee and ground distance beside the 3D cane"><br><sub><b>Try the cane.</b> A simulator. Set a distance for each level and see which rhythm the hand would feel. It uses the firmware's real alert distances.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="02_docs/readme/web_how.jpg" alt="Website section How it works: three levels, three rhythms, with a Play button for each rhythm"><br><sub><b>How it works.</b> Each rhythm can be played, four times slower than the real one, so the eye can follow.</sub></td>
<td width="50%" valign="top"><img src="02_docs/readme/web_app.jpg" alt="Website section about the phone app, with a row of app screens"><br><sub><b>The app.</b> The screens of VisionPath Link, in groups: cane user, accessibility and help, navigation and devices, caregiver.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="02_docs/readme/web_status.jpg" alt="Website section What works today, and what does not yet: 57 percent done, with tabs Built, Coded, Planned and Where it still fails"><br><sub><b>Honest status.</b> What is built, what is coded but not verified, what is planned, and where it still fails.</sub></td>
<td width="50%" valign="top" align="center"><img src="02_docs/readme/web_mobile.jpg" alt="The website home page on a phone-width screen" width="46%"><br><sub><b>On a phone.</b> The same page at a width of 390 px.</sub></td>
</tr>
</table>

<sub>Screenshots of the site running on the developer's computer, light theme. The site also has a dark theme and its own accessibility panel.</sub>

<p align="center"><img src="02_docs/readme/sec_concept.webp" alt="The design for the next cane. Not built yet." width="100%"></p>

## The next cane: a concept

Today the electronics are loose modules clamped to a cane. This is the design the developer wants to build next: a slim handle unit on a folding shaft, with the head sensor under the handle, small collars for the knee and ground sensors, one large button, a vibration zone under the palm and a USB-C port. The shaft keeps white reflective bands and a red lower section, so it is still recognised as a white cane.

**It is a concept. It is not built.**

<p align="center">
  <img src="02_docs/cane_design/cane_concept_preview.png" alt="Concept design of the VisionPath cane: open, the handle unit, and folded. Marked: concept, not built." width="92%">
</p>

<p align="center">
  <img src="02_docs/readme/cane_concept_renders.webp" alt="Three renders of the concept cane 3D model: open, folded, and open on a dark background" width="92%">
</p>

<sub><b>Renders of the 3D model.</b> The same model can be turned in the app and on the website.</sub>

<p align="center"><img src="02_docs/readme/sec_compare.webp" alt="Other canes, and where this one differs." width="100%"></p>

## How VisionPath compares

The table below comes from the product pages and articles listed in the progress report. The developer has not tested any of these products. "Not stated" means it was not found on the pages that were read, not that the product lacks it. The VisionPath column says how far each item is proven.

| Feature | White cane | SmartCane | Saarthi | WeWALK 2 | UltraCane | **VisionPath** |
|---|---|---|---|---|---|---|
| Warns at head and chest level | No | Yes | Not stated | Yes | Yes | **Prototype** |
| Warns at knee level | No | Yes | Not stated | Not stated | Not stated | **Prototype** |
| A different signal for each body level | n/a | Not stated | Not stated | Not stated | Two zones | **Three zones** |
| Wet floor at the tip | No | Not stated | Not stated | Not stated | Not stated | **Bench built** |
| Crowd mode that limits repeat alerts | n/a | Range modes | Range setting | Not stated | Range setting | **Simulation tested** |
| Phone app | n/a | Not stated | Not stated | Yes | Not stated | **Core built** |
| Turn-by-turn navigation | n/a | Not stated | Not stated | Yes | Not stated | No (planned) |
| Caregiver link | n/a | Not stated | Not stated | Location sharing | Not stated | **Built, one phone** |
| Camera glasses in the same system | n/a | Not stated | Sold separately | Not stated | Not stated | No (planned) |
| Used by blind people at scale | Yes | Yes, 20,000+ | Yes | Yes | Yes | **No, prototype** |

> **Reading the table honestly.** VisionPath is **not shown to be better** than any product in this table. Those are real products with years of use by blind people. VisionPath is a prototype with none. The table shows where VisionPath aims to be different: body-level signals, crowd behaviour, water, and a connected system. A fair comparison needs the same obstacle course walked with each device. That is future work.

Listed prices, as the sources gave them: SmartCane (IIT Delhi and Phoenix Medical Systems) about Rs 3,500 in 2021, Torchit Saarthi Rs 2,500 in 2019, WeWALK Smart Cane 2 £849 excluding VAT. The target for VisionPath's parts is under about Rs 3,000. That cost is not verified yet.

<p align="center"><img src="02_docs/readme/sec_results.webp" alt="Chip tests, simulation, two live sessions." width="100%"></p>

## Test results

> **Read this first.** There was no trial with blind or low-vision people, none with blindfolded people, and none outdoors. The numbers below are hypotheses to test with people. They are not proof of safety.

### Tests on the chip (fact)

The real firmware ran on the real ESP32 and was checked through the serial port.

| Test | What it checks | Result |
|---|---|---|
| Fault guard | False-alarm reports, mute times, the last-sensor rule | 11 of 11 pass |
| Modes | Normal and Street rules and automatic switching | 18 of 18 pass |
| Safety fixes | Dead-sensor detection and the other v0.28 fixes | 12 of 12 pass |

### Simulated walks (simulation, not a trial with people)

The real firmware ran unchanged on the real ESP32. A laptop program worked out what each sensor would read from the beam angle, the lean and sweep of the cane, the obstacle, the crowd and the noise, and fed those numbers to the chip. No real sensor and no person took part. There were 253 walks for each firmware version.

<table>
<tr>
<td width="50%"><img src="02_docs/readme/chart_lean.webp" alt="Chart: stopping in time against cane lean"><br><sub><b>How the cane is held matters most.</b> At 15° from vertical the simulated cane stopped the walker in time in every run. At 30° it managed 60 %.</sub></td>
<td width="50%"><img src="02_docs/readme/chart_crowd.webp" alt="Chart: alerts per minute in a crowd, Normal against Street mode"><br><sub><b>Quieter in a crowd.</b> Street mode cut alerts by 51 to 59 % at 0.5 to 2 people per m². At 4 people per m² it gave no relief. Two walks per bar.</sub></td>
</tr>
<tr>
<td width="50%"><img src="02_docs/readme/chart_obstacles.webp" alt="Chart: stopping in time by obstacle type"><br><sub><b>Strong on big objects, blind to a thin branch.</b> A tree branch at head height was never detected. Three walks per bar.</sub></td>
<td width="50%"><img src="02_docs/readme/chart_compare.webp" alt="Chart: the same walks with firmware v0.28.1 and v0.29.0"><br><sub><b>Two firmware versions.</b> Open circle: v0.28.1. Filled circle: v0.29.0.</sub></td>
</tr>
</table>

| Measure, same 253 walks | v0.28.1 | v0.29.0 |
|---|---|---|
| Obstacles missed, 140 random-pose walks | 28 (20 %) | 22 (16 %) |
| Stops in time, cane sweep ±12° | 60 % | 77 % |
| Stops in time, cane lean 30° | 47 % | 60 % |
| Stops in time, cane lean 20° | 88 % | 92 % |
| Crowd alerts per minute, mean of 30 walks | 44.6 | 47.8 (within noise) |
| Switch to Street after the crowd began, 3 walks | never, 69 s, 16 s | never, 5 s, 13 s |

The hazard pole that appeared in each of the 30 crowd walks was still announced in every one. "Stops in time" means a person with a 0.7 s reaction time and gentle braking can stop 25 cm before contact. Small cells have two or three walks and are noisy. The method, its limits and the version comparison are written up in the project's evidence report.

### Two live sessions (fact, one cane, one tablet)

**First session.** On 25 December 2026 the real cane and the app on one Android tablet bonded over Bluetooth and exchanged live readings ten times a second. Find my cane and the battery chimes were heard. Bonding worked on the fifth attempt; the first four failed because the Android pairing prompt was not answered in time. The app reported both ultrasonic sensors as "sensor off" and the cause is not yet known.

**Second session.** The same evening, at about 22:45, the rebuilt app in its release build reconnected to the bonded cane after one pull to refresh on the home screen, on the same tablet. It showed live readings: the ground sensor worked and read 28 cm, which the app showed as danger. The head and knee sensors again reported Off, and the cause is still not known. In that session the app first showed the two silent sensors as "Clear"; it now shows and speaks them as "Off", because a sensor that is off cannot warn.

<p align="center"><img src="02_docs/readme/sec_tested.webp" alt="One cane, one tablet. And the known limits." width="100%"></p>

## Tested on

- **The cane:** one prototype cane, in two sessions on the same evening. In both, the head and knee sensors reported Off and the ground sensor worked. The source holds firmware v0.29.0. Which build is on the cane is not verified, because the version number sent over Bluetooth still reads 0.28.0 for both builds.
- **The app:** one Redmi Pad Pro 5G with Android 16. The release build (now 0.3.0) was installed and run on it. The home screen was also viewed at seven emulated screen sizes, from a 320 dp phone to a 690 dp foldable, and with the system font doubled.
- **Accessibility tree:** read on 11 screens of the final build. All 164 controls expose a label to a screen reader, and no fully visible control is smaller than 48 dp.

- **TalkBack (26 December 2026):** with TalkBack switched on, the home screen and the Navigate screen were walked through with a keyboard, 24 stops each. TalkBack spoke every stop in reading order with its name and its kind. A picture of every sentence it spoke is kept as evidence.
- **Other Android versions:** the same release file ran on Google's Android emulator as a phone with Android 8.0, 11 and 14: the sample data and the six main screens, with no crash. An emulator is not a real phone of another brand.
- **A simulated walk:** a test GPS position was moved along a real 930 m walking route. The steps moved on by themselves, the off-route warning and "New route from here" worked, and the arrival was announced. This is a simulation, not a walk outdoors.
- **Feedback:** the form built the pre-filled GitHub issue link with the right fields and opened GitHub, which asked for a sign-in. No issue was sent.

Three faults were found by these checks and fixed: a keyboard-focus trap around the 3D cane and the map, an off-route warning that one rough GPS reading could erase, and a place name that said the town twice.

Not tried yet: a real phone, real phones of other brands, an iPhone, TalkBack with finger gestures and by a person who relies on it, the Hindi wording by a native reader, walking a route outdoors, and any use by blind people.

### Known limits

- **No drop detection.** Steps down, kerbs and holes are not detected. The user must keep normal cane technique.
- **Battery safety is open.** The pack's protection and cut-off are not measured. The fuse and the power switch are not fitted. This comes before any person holds the device.
- **No battery gauge.** The firmware reports a fixed 100 % and gives no low-battery alert.
- **The knee sensor is unreliable on the bench.** The RCWL-1655 shows ghost echoes. The trust filter and the false-alarm guard reduce this.
- **The new wiring is not bench-verified.** The head sensor is a 5 V part now run at 3.3 V, and its range at that voltage is not measured.
- **No sunlight, rain, electromagnetic or drop tests.**
- **Pairing has no PIN.** Anyone in range during the 30-second window could pair first. Pair in a place you trust.
- **A start-up bug was found and fixed.** A first GPS fix at start-up could overwrite the saved profile with an empty one. It was found and fixed on 25 December 2026.

The developer's own audit of 2 December 2026 concluded: not ready for blind users yet.

<p align="center"><img src="02_docs/readme/sec_test_builds.webp" alt="Test builds are shared privately." width="100%"></p>

## Test builds

The newest test build of the app is **VisionPath Link 0.3.0** for Android. During the prototype phase test builds are shared privately. They are not published here.

If you are an examiner, a mobility instructor or a possible partner and want to try it, ask on [Discord](https://discord.gg/8YBNjNqHh2) or [LinkedIn](https://www.linkedin.com/in/mayank-sarathe).

> **Honest note.** The test build is signed with a test key, so it is for private testing only. It has run on one Android tablet. Without a cane the app opens, but it shows no readings.

<p align="center"><img src="02_docs/readme/sec_source_code.webp" alt="The source code is not published." width="100%"></p>

## Source code

The source code is not published. The firmware, the app, the backend, the website and the documents are in a private repository, and all rights are reserved (see [Credits and licence](#credits-and-licence)). Examiners and partners can ask the developer for access.

| Part | Language and tools | Tests |
|---|---|---|
| Cane firmware | C++ for Arduino on ESP32, 4,486 lines | 41 on-chip checks pass |
| Core library | TypeScript | 22 of 22 pass |
| Backend | TypeScript on Node 24, no outside dependencies | 30 of 30 pass |
| Phone app | TypeScript, React Native, Expo | Type check passes; 96 of 96 navigation logic tests pass; no automated screen tests |
| Test, simulation and document tools | Python | Used to produce the results on this page |

<p align="center"><img src="02_docs/readme/sec_privacy.webp" alt="What stays on the phone, and what leaves it." width="100%"></p>

## Privacy and security

- **No account and no VisionPath server.** What you type into the app stays on that phone. "Erase all app data on this phone" deletes it.
- **What leaves the phone, and when.** Opening the map asks OpenStreetMap for map pictures. The map library itself is bundled in the app. A page that shows where you are sends the position, to look up its name, to the phone's own location service (Google's on most Android phones) or, when that gives no answer, to OpenStreetMap. Search sends your words and a rough area to OpenStreetMap Nominatim. "Start directions" sends your position and the destination to a public OpenStreetMap routing server. A Google Maps button hands the destination to the Google Maps app.
- **These map services are public community services** with no contract. They suit a prototype only.
- **Nothing is sent in the background.** Location is read only while the app is open and only after you allowed it.
- **The cane holds no personal data.**

This is a plain statement by the developer, not a reviewed legal policy.

The developer reviewed the backend, the app and the website from the attacker's side on 25 December 2026. Four findings were rated High. Two are fixed with tests. Two are open: the backend has no real sign-in, so it must stay off the internet, and the release build is signed with a test key. This is a self-review, not an independent penetration test. To report a problem, contact the developer privately on [LinkedIn](https://www.linkedin.com/in/mayank-sarathe) or [Discord](https://discord.gg/8YBNjNqHh2).

<p align="center"><img src="02_docs/readme/sec_next.webp" alt="First prove it. Then harden it." width="100%"></p>

## What comes next

<p align="center">
  <img src="02_docs/readme/fig_roadmap.webp" alt="Project roadmap in five phases: cane prototype and phone link done at prototype level; prove and harden next; caregiver and cloud, and smart glasses, later" width="92%">
</p>

1. Bench-check the new wiring and find why both ultrasonic sensors read "off".
2. Fit the fuse, the switch, the battery divider and the motion sensor.
3. Decide how to detect drops, and re-aim the head sensor for hanging obstacles.
4. Trials in stages: sighted and blindfolded people in a cleared corridor first, then blind participants with an orientation and mobility instructor. This needs supervisor and ethics approval and informed consent.
5. Host the backend with real sign-in, and connect two phones.
6. Later: smart glasses with a camera and a depth sensor that send hints to the cane. Only the rule is built today: a hint may add a warning, never remove one.

---

### FAQ

<details><summary><b>Can I buy VisionPath?</b></summary>No. VisionPath is a student prototype. It is not a product and not a medical device.</details>
<details><summary><b>Has it been tested with blind people?</b></summary>No. So far there are bench tests, tests on the chip, computer simulation and two live sessions with one cane and one tablet. Trials with people are planned in stages, with an orientation and mobility instructor, after approval.</details>
<details><summary><b>Does it replace a white cane?</b></summary>No. It is an add-on for a white cane. It supports a white cane and mobility training and never replaces them.</details>
<details><summary><b>Does the cane need a phone?</b></summary>No. The cane senses, decides and vibrates by itself. It needs no phone, no internet and no account. The phone app adds comfort. It can never mute an alert.</details>
<details><summary><b>What is Street mode?</b></summary>Street mode is for crowds. It reports only what is close. It announces an obstacle that stays once, and then only ticks softly. The cane switches between Normal and Street by itself. Two taps on the button switch by hand.</details>
<details><summary><b>Can a caregiver track the cane user?</b></summary>Only if the cane user allows it. The cane user chooses the sharing level and can pause it at any time, without asking. Today this works on one phone. Sharing between two phones is planned.</details>
<details><summary><b>Is there an iPhone app?</b></summary>Not yet. The app runs on Android. An iOS build is planned.</details>
<details><summary><b>Is VisionPath open source?</b></summary>No. All rights are reserved. You may read this page to learn about the project. Copying, building or reuse needs written permission. See <a href="#credits-and-licence">Credits and licence</a>.</details>
<details><summary><b>Where is the source code?</b></summary>In a private repository. This page is the public showcase. Examiners and partners can ask the developer for access.</details>

<p align="center"><img src="02_docs/readme/sec_documents.webp" alt="The full story is in the report." width="100%"></p>

## Documents

These documents are in the private repository. They are shared on request.

| Document | What it is |
|---|---|
| Progress report | The full story: problem, design, results, limits and plan, with every source |
| UX redesign notes | Why the app looks and works the way it does |
| Privacy statement | What the app does with personal data |
| Security self-review | What was checked, what was found, what is fixed and what is open |
| Bluetooth protocol | How the cane and the phone talk |
| Full audit | The developer's audit of 2 December 2026 |
| Changelog | Every firmware version |

<p align="center"><img src="02_docs/readme/sec_community.webp" alt="Questions, feedback and advice." width="100%"></p>

## Community and contact

- **Discord:** the Dynamic Mack community, [discord.gg/8YBNjNqHh2](https://discord.gg/8YBNjNqHh2). Questions, ideas and news about the project.
- **Feedback, problems and ideas:** [open an issue](https://github.com/mayank-sarathe/VisionPath-Showcase/issues/new/choose) on this page, or write in the Discord. The feedback form inside the app opens the same issue form. There is no e-mail address for the project. Issues are public, so please leave out private details.
- **Research, pilots and partnerships:** message the developer on [LinkedIn](https://www.linkedin.com/in/mayank-sarathe) or on Discord. If you teach orientation and mobility, or work with blind and low-vision people, your advice is very welcome.
- **Safety and security reports:** contact the developer privately, on LinkedIn or by a direct message on Discord. Please do not post the details in public.
- **Contributing:** VisionPath does not accept outside code.
- **Support and developer:** see [Support VisionPath](#support-visionpath) and [About the developer](#about-the-developer).

<p align="center"><img src="02_docs/readme/sec_credits.webp" alt="All rights reserved. Not open source." width="100%"></p>

## Credits and licence

VisionPath is created by **Mayank Sarathe (Dynamic_Mack)**, the sole creator, designer and developer. See [NOTICE.md](NOTICE.md) for every credit and licence.

> **Copyright and licence: ALL RIGHTS RESERVED.** (c) 2026 Mayank Sarathe. This page is public so people can read about the project.
> It is **not** open source. **No licence is granted** to copy, modify, build, sell, redistribute, or use the code, designs, documents, data or
> sounds for any purpose, personal or commercial, without written permission. See [LICENSE](LICENSE). Permission requests: through [GitHub](https://github.com/mayank-sarathe) or [LinkedIn](https://www.linkedin.com/in/mayank-sarathe).

- **Project context:** MCA Semester III Minor Project (Project-I / MCA20-381), joint MCA programme of IIT Patna and IIIT Ranchi, academic year 2026-27. The institutes are named as the project's context. No endorsement is implied.

VisionPath builds on:

- [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors (ODbL) for the map, place search through Nominatim, and walking routes from the public server routing.openstreetmap.de, which runs OSRM.
- [three.js](https://threejs.org) (MIT) for the 3D cane, and [Leaflet](https://leafletjs.com) (BSD-2-Clause) for the map.
- [React Native](https://reactnative.dev) and [Expo](https://expo.dev) (MIT), [react-native-ble-plx](https://github.com/dotintent/react-native-ble-plx) (Apache-2.0), the [Inter](https://rsms.me/inter/) typeface (SIL Open Font License) and [Ionicons](https://ionic.io/ionicons) (MIT) for the app.
- The [Arduino core for ESP32](https://github.com/espressif/arduino-esp32) (LGPL-2.1), [NimBLE-Arduino](https://github.com/h2zero/NimBLE-Arduino) (Apache-2.0) and the [Pololu VL53L0X library](https://github.com/pololu/vl53l0x-arduino) (MIT-style) for the firmware.

These components keep their own licences. They are not covered by the VisionPath licence.

Google Maps, Android, TalkBack, iPhone and Bluetooth are trademarks of their owners. The products named in the comparison belong to their makers. VisionPath is not affiliated with or endorsed by any of them, or by OpenStreetMap.

**Safety.** VisionPath is a prototype assistive device. It is not a medical device, and it must never replace a long cane or orientation and mobility training.
