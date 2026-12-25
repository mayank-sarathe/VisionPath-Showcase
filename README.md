<p align="center">
  <img src="02_docs/report/figures/img/logo_visionpath.png" alt="VisionPath" width="120">
</p>

<h1 align="center">VisionPath</h1>

<p align="center">
  <b>A low-cost smart white cane that senses ahead at head, knee and ground level.</b><br>
  One ESP32, three distance sensors, a water probe at the tip, and a vibration rhythm for each level.<br>
  A working prototype with a phone app, VisionPath Link. Not yet tested with blind or low-vision people.
</p>

<p align="center">
  <a href="https://github.com/mayank-sarathe"><img src="https://img.shields.io/static/v1?style=for-the-badge&label=GITHUB&message=FOLLOW&color=24292f&logo=github&logoColor=white" alt="Mayank Sarathe on GitHub"></a>
  <a href="https://discord.gg/jEbw6UYEkN"><img src="https://img.shields.io/static/v1?style=for-the-badge&label=DISCORD&message=JOIN&color=5865F2&logo=discord&logoColor=white" alt="Join the Dynamic Mack Discord"></a>
  <a href="https://www.instagram.com/dynamic_mack"><img src="https://img.shields.io/static/v1?style=for-the-badge&label=INSTAGRAM&message=FOLLOW&color=E4405F&logo=instagram&logoColor=white" alt="Follow on Instagram"></a>
  <a href="https://www.linkedin.com/in/mayank-sarathe"><img src="https://img.shields.io/static/v1?style=for-the-badge&label=LINKEDIN&message=FOLLOW&color=0A66C2&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik0yMC40NDcgMjAuNDUyaC0zLjU1NHYtNS41NjljMC0xLjMyOC0uMDI3LTMuMDM3LTEuODUyLTMuMDM3LTEuODUzIDAtMi4xMzYgMS40NDUtMi4xMzYgMi45Mzl2NS42NjdIOS4zNTFWOWgzLjQxNHYxLjU2MWguMDQ2Yy40NzctLjkgMS42MzctMS44NSAzLjM3LTEuODUgMy42MDEgMCA0LjI2NyAyLjM3IDQuMjY3IDUuNDU1djYuMjg2ek01LjMzNyA3LjQzM2MtMS4xNDQgMC0yLjA2My0uOTI2LTIuMDYzLTIuMDY1IDAtMS4xMzguOTItMi4wNjMgMi4wNjMtMi4wNjMgMS4xNCAwIDIuMDY0LjkyNSAyLjA2NCAyLjA2MyAwIDEuMTM5LS45MjUgMi4wNjUtMi4wNjQgMi4wNjV6bTEuNzgyIDEzLjAxOUgzLjU1NVY5aDMuNTY0djExLjQ1MnpNMjIuMjI1IDBIMS43NzFDLjc5MiAwIDAgLjc3NCAwIDEuNzI5djIwLjU0MkMwIDIzLjIyNy43OTIgMjQgMS43NzEgMjRoMjAuNDUxQzIzLjIgMjQgMjQgMjMuMjI3IDI0IDIyLjI3MVYxLjcyOUMyNCAuNzc0IDIzLjIgMCAyMi4yMjIgMGguMDAzeiIvPjwvc3ZnPg%3D%3D" alt="Follow on LinkedIn"></a>
  <a href="#support-visionpath"><img src="https://img.shields.io/static/v1?style=for-the-badge&label=SUPPORT&message=VISIONPATH&color=FF3B30&logo=githubsponsors&logoColor=white" alt="Support VisionPath"></a>
  <!-- DONATE: when a donation page exists, add its badge here, next to SUPPORT. See the second DONATE comment in "Support VisionPath". -->
</p>

<p align="center">
  <a href="#why-visionpath">Why</a> ·
  <a href="#where-it-stands-today">Status</a> ·
  <a href="#visionpath-link-the-phone-app">Screenshots</a> ·
  <a href="#how-visionpath-compares">Comparison</a> ·
  <a href="#test-results">Results</a> ·
  <a href="#test-builds">Test builds</a> ·
  <a href="#privacy-and-security">Privacy</a> ·
  <a href="#support-visionpath">Support</a> ·
  <a href="#about-the-developer">About</a> ·
  <a href="#credits-and-licence">Credits</a>
</p>

<p align="center">
  <img src="02_docs/readme/hero.jpg" alt="The VisionPath concept cane with its three sensing beams, next to four screenshots of the VisionPath Link app: home, walking steps, help centre and the Me page" width="100%">
</p>

<p align="center"><sub>Left: the design for the next cane, a concept that is not built yet. Right: real screenshots of the prototype app. The cane that exists today is a set of modules clamped to a white cane.</sub></p>

<p align="center"><sub>Prototype · MCA Semester III project, IIT Patna and IIIT Ranchi · © 2026 Mayank Sarathe, all rights reserved · not open source</sub></p>

> **About this page.** This repository is the public showcase of VisionPath: this page and its pictures. The source code, the documents and the test builds are in a private repository. All rights reserved. See [LICENSE](LICENSE).

---

## Why VisionPath

A white cane is a very good tool. It needs no battery and it never crashes. Its limit is simple: **it feels only what its tip touches.**

A shop signboard at forehead height, the handlebar of a parked scooter at the chest, a bollard at the knee: these arrive without warning. In one survey of 307 blind and legally blind people, 13 % had a head-level accident at least once a month, and 23 % of those accidents needed medical attention. A national survey estimates 4.8 million blind people in India. The sources are listed in the project's progress report.

VisionPath is a small add-on for the cane that looks ahead:

1. **Three sensors watch three heights.** One for the head and chest, one for the knee, one for the ground ahead. Two screws at the tip feel water.
2. **The hand feels where the obstacle is.** Three quick taps mean head. Two thumps mean knee. One long thump means ground. A rattle means water. Stronger means closer.
3. **It stays quiet in a crowd.** In a busy street something is always near. Street mode announces an obstacle once, then only ticks softly.
4. **It works alone.** The cane senses, decides and vibrates by itself. No phone, no internet, no account. The phone app adds comfort and can never mute an alert.

<p align="center">
  <img src="02_docs/readme/fig_sensing.png" alt="A person with a white cane. Three beams leave the cane: head and chest, knee, and ground ahead. A probe at the tip feels water. Alerts go to the hand by vibration." width="92%">
</p>

VisionPath is not the first affordable electronic cane. Low-cost add-ons made in India already exist and are used by many people. What VisionPath tries to add is a different signal for each body level, alerts that stay few in a crowd, a water warning, and one system that can later include a caregiver and smart glasses. See [How VisionPath compares](#how-visionpath-compares).

> **Honest note.** VisionPath is a student prototype. It is not a product and not a medical device. **It has not been tested with blind or low-vision people.** Every result on this page comes from a bench test, a test on the chip, a computer simulation, or one live test with one cane and one tablet. It supports a white cane and mobility training and never replaces them. It does not detect drops such as steps down, kerbs and holes. See [Where it stands today](#where-it-stands-today) and [Known limits](#known-limits).

---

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
| 116 of 116 | software tests pass (core 22, backend 30, navigation logic 64) | Fact |
| 253 | simulated walks for each of two firmware versions | Simulation |
| 10 per second | live readings from the real cane over an encrypted link, 25 December 2026 | Fact, one session |
| 0 | trials with blind or low-vision people | Not done |

---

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
  <img src="02_docs/readme/fig_haptic_language.png" alt="The haptic language: three quick taps for head, two thumps for knee, one long thump for ground, a rattle for water. Strength rises as the obstacle comes closer." width="92%">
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
  <img src="02_docs/readme/fig_modes.png" alt="Normal and Street modes and the rules for automatic switching between them" width="92%">
</p>

### The cane is always in charge

The phone, the glasses and a caregiver are never in the safety loop. A hint from outside may add a warning. It can never mute or delay the cane's own alerts.

<p align="center">
  <img src="02_docs/readme/fig_safety_loop.png" alt="The warning loop is closed inside the cane. The phone, the glasses, the caregiver and the cloud sit outside it." width="92%">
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

---

## VisionPath Link, the phone app

VisionPath Link is the Android app for the cane. It is written in TypeScript with React Native and Expo. It has one profile and two views: one for the person who holds the cane and one for a caregiver. In this prototype both views live on one phone, and the data stays on that phone.

The names in the screenshots are sample data. Place names are blurred.

### The opening

<p align="center">
  <img src="02_docs/app/VisionPath_Link_splash_storyboard.jpg" alt="Storyboard of the opening animation: the VisionPath wordmark, the logo turning into a navigation arrow, and a person with a white cane walking over it" width="100%">
</p>

<sub><b>Opening animation.</b> The wordmark with the logo as its V, the logo turning into a navigation arrow, and a person with a white cane walking over it. A tap skips it. Reduce motion and screen readers get a short still version.</sub>

### The cane user

<table>
<tr>
<td width="25%"><img src="02_docs/app/screens/ui6_home.jpg" alt="Home screen with the 3D cane, no cane connected"><br><sub><b>Home.</b> The 3D cane can be turned and folded. It works without the internet. Here no cane is connected.</sub></td>
<td width="25%"><img src="02_docs/app/screens/ui6_pair.jpg" alt="Pairing sheet with a 30 second countdown"><br><sub><b>Pairing.</b> Five taps on the cane open a 30-second window. The sheet says to pair in a place you trust.</sub></td>
<td width="25%"><img src="02_docs/app/screens/ui4_home_connected.jpg" alt="Home screen with the real cane connected, all three levels Clear"><br><sub><b>Real cane connected.</b> Head, knee and ground read Clear over Bluetooth. From the first design pass, drawn in a phone frame on the tablet.</sub></td>
<td width="25%"><img src="02_docs/app/screens/ui4_cane_readings.jpg" alt="Cane details: readings, water at the tip, alert mode"><br><sub><b>Cane details.</b> Readings, water at the tip and the alert mode. The 100 % is a fixed value: no battery gauge is fitted yet.</sub></td>
</tr>
</table>

### Navigate and devices

<table>
<tr>
<td width="25%"><img src="02_docs/app/screens/ui6_navigate.jpg" alt="Navigate tab: find a place and saved places"><br><sub><b>Navigate.</b> Find a place by name or pick a saved one. The screen says what leaves the phone.</sub></td>
<td width="25%"><img src="02_docs/app/screens/ui4_route_walk.jpg" alt="A landmark route: Home to bus stop, step 1 of 5"><br><sub><b>Landmark route.</b> A short list of landmarks, written once and stepped through with one large button. From the first design pass.</sub></td>
<td width="25%"><img src="02_docs/app/screens/ui6_walk.jpg" alt="Walking steps: walk 240 metres, then turn right"><br><sub><b>Walking steps.</b> One step at a time, in large type and spoken. A long walk is flagged. Walking a route outdoors is not verified.</sub></td>
<td width="25%"><img src="02_docs/app/screens/ui6_devices.jpg" alt="Devices tab: the cane, add a device, glasses and watch marked planned"><br><sub><b>Devices.</b> The cane, another cane, earphones. Smart glasses and a watch are marked Planned.</sub></td>
</tr>
</table>

### Accessibility first

<table>
<tr>
<td width="25%"><img src="02_docs/app/screens/ui6_access.jpg" alt="Accessibility settings: text size, bold text, high contrast"><br><sub><b>Accessibility.</b> Text size from 85 to 150 %, bold text, high contrast and reduce motion.</sub></td>
<td width="25%"><img src="02_docs/app/screens/ui6_access_large.jpg" alt="The same page with text at 130 percent"><br><sub><b>Text at 130 %.</b> One setting changes every screen. It adds to the font size set in Android.</sub></td>
<td width="25%"><img src="02_docs/app/screens/ui6_access_speech.jpg" alt="Hearing and touch settings: vibration, speak alerts aloud, TalkBack status"><br><sub><b>Hearing and touch.</b> An optional buzz on each press, alerts spoken aloud, and the TalkBack status.</sub></td>
<td width="25%"><img src="02_docs/app/screens/ui6_hindi_home.jpg" alt="Home screen in Hindi"><br><sub><b>Hindi.</b> Every screen has Hindi text. A native reader has not checked the wording yet.</sub></td>
</tr>
</table>

### Help, alerts, Me and SOS

<table>
<tr>
<td width="25%"><img src="02_docs/app/screens/ui6_help.jpg" alt="Help centre with a Listen button on each answer"><br><sub><b>Help centre.</b> Short answers in plain words. Each one has a Listen button.</sub></td>
<td width="25%"><img src="02_docs/app/screens/ui6_alerts.jpg" alt="My alerts: the person chooses what they are told about"><br><sub><b>My alerts.</b> Each person chooses their own alerts. A caregiver cannot change this list.</sub></td>
<td width="25%"><img src="02_docs/app/screens/ui6_me.jpg" alt="Me page: profile, who can see where I am, pause sharing"><br><sub><b>Me.</b> Who can see where I am: Off, Trips only or Always. Pausing never needs permission.</sub></td>
<td width="25%"><img src="02_docs/app/screens/ui4_sos_countdown.jpg" alt="Red SOS countdown with a Cancel, I am fine button"><br><sub><b>SOS.</b> Slide or hold, then a countdown. One tap cancels. The countdown and the cancel were tried; the dialer step was not run.</sub></td>
</tr>
</table>

### The caregiver proposes, the cane user decides

<table>
<tr>
<td width="25%"><img src="02_docs/app/screens/ui4_onboard_consent.jpg" alt="Consent step: three sharing switches"><br><sub><b>Consent.</b> Asked during setup, before any sharing. The cane user decides.</sub></td>
<td width="25%"><img src="02_docs/app/screens/ui4_requests.jpg" alt="Requests: accept or decline what the caregiver suggests"><br><sub><b>Requests.</b> A place, a route or a rule from the caregiver waits here until it is accepted.</sub></td>
<td width="25%"><img src="02_docs/app/screens/ui4_care_places.jpg" alt="Caregiver view: places, one waiting to be accepted"><br><sub><b>Caregiver: Places.</b> A new place waits until the cane user accepts it.</sub></td>
<td width="25%"><img src="02_docs/app/screens/ui4_care_rules.jpg" alt="Caregiver view: rules"><br><sub><b>Caregiver: Rules.</b> Comfort settings only. Safety alerts, sensors, SOS and switch-off can never be changed from here.</sub></td>
</tr>
</table>

<sub>The last row, the landmark route and the SOS screen are from the first design pass of 25 December 2026. Following a second phone needs a server, which is planned.</sub>

---

## What you get

**The cane (built, prototype)**
- Sensing at head, knee and ground level, and water at the tip, ten times a second.
- A vibration language with a rhythm for each body level and a strength for each distance.
- Normal and Street modes with automatic switching.
- An echo trust filter, a false-alarm report with one gesture, and dead-sensor detection.
- Tap gestures on one button, Find my cane, quiet mode, sleep by three taps.
- An encrypted Bluetooth link with seven data channels. Only the version can be read without pairing.

**VisionPath Link, the app (built, run on one Android tablet)**
- Live readings from the cane, modes, quiet mode, Find my cane, battery chimes.
- Navigate: where am I in words, save this spot, find a place by name, spoken walking steps, a map, and a hand-off to Google Maps.
- SOS with a slide or a hold, a countdown and a one-tap cancel. It opens the phone's dialer; it does not call by itself.
- Accessibility as the main setting, a help centre that reads aloud, notifications while the app is open, and Hindi on every screen.
- An animated 3D model of the concept cane that works offline.
- Light and dark themes, and a layout that follows the real window from 320 dp phones to tablets.

**The caregiver view (built on one phone)**
- Today, Places, Rules and Settings. Every place, route and rule is a proposal until the cane user accepts it.
- A "Last seen" card that shows a position only if the cane user's sharing choice allows it.
- An activity log that both people can read.

**Backend and core library (built and tested, not in use)**
- Roles, invite and approval, consent scopes, location, history, alerts and an audit log, with no outside dependencies.
- The app does not call the backend yet. It has no real sign-in and is not online.

**Project website (built, not published)**
- Plain HTML, CSS and JavaScript, with no trackers and no outside fonts. It has a "Try the cane" simulator that uses the firmware's real alert distances.

<p align="center">
  <img src="02_docs/report/figures/img/web_home.jpg" alt="Home page of the project website with the 3D concept cane" width="86%">
</p>

<sub><b>The website.</b> It runs from the folder and is not on the internet. Its own 157 automated checks pass in a headless browser.</sub>

---

## The next cane: a concept

Today the electronics are loose modules clamped to a cane. This is the design the developer wants to build next: a slim handle unit on a folding shaft, with the head sensor under the handle, small collars for the knee and ground sensors, one large button, a vibration zone under the palm and a USB-C port. The shaft keeps white reflective bands and a red lower section, so it is still recognised as a white cane.

**It is a concept. It is not built.**

<p align="center">
  <img src="02_docs/cane_design/cane_concept_preview.png" alt="Concept design of the VisionPath cane: open, the handle unit, and folded. Marked: concept, not built." width="92%">
</p>

<p align="center">
  <img src="02_docs/readme/cane_concept_renders.jpg" alt="Three renders of the concept cane 3D model: open, folded, and open on a dark background" width="92%">
</p>

<sub><b>Renders of the 3D model.</b> The same model can be turned in the app and on the website.</sub>

---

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

---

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
<td width="50%"><img src="02_docs/readme/chart_lean.png" alt="Chart: stopping in time against cane lean"><br><sub><b>How the cane is held matters most.</b> At 15° from vertical the simulated cane stopped the walker in time in every run. At 30° it managed 60 %.</sub></td>
<td width="50%"><img src="02_docs/readme/chart_crowd.png" alt="Chart: alerts per minute in a crowd, Normal against Street mode"><br><sub><b>Quieter in a crowd.</b> Street mode cut alerts by 51 to 59 % at 0.5 to 2 people per m². At 4 people per m² it gave no relief. Two walks per bar.</sub></td>
</tr>
<tr>
<td width="50%"><img src="02_docs/readme/chart_obstacles.png" alt="Chart: stopping in time by obstacle type"><br><sub><b>Strong on big objects, blind to a thin branch.</b> A tree branch at head height was never detected. Three walks per bar.</sub></td>
<td width="50%"><img src="02_docs/readme/chart_compare.png" alt="Chart: the same walks with firmware v0.28.1 and v0.29.0"><br><sub><b>Two firmware versions.</b> Open circle: v0.28.1. Filled circle: v0.29.0.</sub></td>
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

### One live test (fact, one session)

On 25 December 2026 the real cane and the app on one Android tablet bonded over Bluetooth and exchanged live readings ten times a second. Find my cane and the battery chimes were heard. Bonding worked on the fifth attempt; the first four failed because the Android pairing prompt was not answered in time. The app reported both ultrasonic sensors as "sensor off" and the cause is not yet known.

---

## Tested on

- **The cane:** one prototype cane, in one session. The source holds firmware v0.29.0. Which build is on the cane is not verified, because the version number sent over Bluetooth still reads 0.28.0 for both builds.
- **The app:** one Redmi Pad Pro 5G with Android 16. The release build was installed and run on it. The home screen was also viewed at seven emulated screen sizes, from a 320 dp phone to a 690 dp foldable, and with the system font doubled.
- **Accessibility tree:** read on 11 screens of the final build. All 164 controls expose a label to a screen reader, and no fully visible control is smaller than 48 dp.

Not tried yet: a real phone, phones of other brands, an iPhone, the app with TalkBack switched on, the Hindi wording by a native reader, walking a route outdoors, and any use by blind people.

### Known limits

- **No drop detection.** Steps down, kerbs and holes are not detected. The user must keep normal cane technique.
- **Battery safety is open.** The pack's protection and cut-off are not measured. The fuse and the power switch are not fitted. This comes before any person holds the device.
- **No battery gauge.** The firmware reports a fixed 100 % and gives no low-battery alert.
- **The knee sensor is unreliable on the bench.** The RCWL-1655 shows ghost echoes. The trust filter and the false-alarm guard reduce this.
- **The new wiring is not bench-verified.** The head sensor is a 5 V part now run at 3.3 V, and its range at that voltage is not measured.
- **No sunlight, rain, electromagnetic or drop tests.**
- **Pairing has no PIN.** Anyone in range during the 30-second window could pair first. Pair in a place you trust.

The developer's own audit of 2 December 2026 concluded: not ready for blind users yet.

---

## Test builds

There is one test build of the app so far: **VisionPath Link 0.2.0** for Android. During the prototype phase test builds are shared privately. They are not published here.

If you are an examiner, a mobility instructor or a possible partner and want to try it, ask on [Discord](https://discord.gg/jEbw6UYEkN) or [LinkedIn](https://www.linkedin.com/in/mayank-sarathe).

> **Honest note.** The test build is signed with a test key, so it is for private testing only. It has run on one Android tablet. Without a cane the app opens, but it shows no readings.

---

## Source code

The source code is not published. The firmware, the app, the backend, the website and the documents are in a private repository, and all rights are reserved (see [Credits and licence](#credits-and-licence)). Examiners and partners can ask the developer for access.

| Part | Language and tools | Tests |
|---|---|---|
| Cane firmware | C++ for Arduino on ESP32, 4,486 lines | 41 on-chip checks pass |
| Core library | TypeScript | 22 of 22 pass |
| Backend | TypeScript on Node 24, no outside dependencies | 30 of 30 pass |
| Phone app | TypeScript, React Native, Expo | Type check passes; 64 of 64 navigation logic tests pass; no automated screen tests |
| Test, simulation and document tools | Python | Used to produce the results on this page |

---

## Privacy and security

- **No account and no VisionPath server.** What you type into the app stays on that phone. "Erase all app data on this phone" deletes it.
- **What leaves the phone, and when.** Opening the map asks OpenStreetMap for map pictures and loads the Leaflet map library from unpkg.com. A page that shows where you are sends the position, to look up its name, to the phone's own location service (Google's on most Android phones) or, when that gives no answer, to OpenStreetMap. Search sends your words and a rough area to OpenStreetMap Nominatim. "Start directions" sends your position and the destination to a public OpenStreetMap routing server. A Google Maps button hands the destination to the Google Maps app.
- **These map services are public community services** with no contract. They suit a prototype only.
- **Nothing is sent in the background.** Location is read only while the app is open and only after you allowed it.
- **The cane holds no personal data.**

This is a plain statement by the developer, not a reviewed legal policy.

The developer reviewed the backend, the app and the website from the attacker's side on 25 December 2026. Four findings were rated High. Two are fixed with tests. Two are open: the backend has no real sign-in, so it must stay off the internet, and the release build is signed with a test key. This is a self-review, not an independent penetration test. To report a problem, contact the developer privately on [LinkedIn](https://www.linkedin.com/in/mayank-sarathe) or [Discord](https://discord.gg/jEbw6UYEkN).

---

## What comes next

<p align="center">
  <img src="02_docs/readme/fig_roadmap.png" alt="Project roadmap in five phases: cane prototype and phone link done at prototype level; prove and harden next; caregiver and cloud, and smart glasses, later" width="92%">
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
<details><summary><b>Has it been tested with blind people?</b></summary>No. So far there are bench tests, tests on the chip, computer simulation and one live test with a single device. Trials with people are planned in stages, with an orientation and mobility instructor, after approval.</details>
<details><summary><b>Does it replace a white cane?</b></summary>No. It is an add-on for a white cane. It supports a white cane and mobility training and never replaces them.</details>
<details><summary><b>Does the cane need a phone?</b></summary>No. The cane senses, decides and vibrates by itself. It needs no phone, no internet and no account. The phone app adds comfort. It can never mute an alert.</details>
<details><summary><b>What is Street mode?</b></summary>Street mode is for crowds. It reports only what is close. It announces an obstacle that stays once, and then only ticks softly. The cane switches between Normal and Street by itself. Two taps on the button switch by hand.</details>
<details><summary><b>Can a caregiver track the cane user?</b></summary>Only if the cane user allows it. The cane user chooses the sharing level and can pause it at any time, without asking. Today this works on one phone. Sharing between two phones is planned.</details>
<details><summary><b>Is there an iPhone app?</b></summary>Not yet. The app runs on Android. An iOS build is planned.</details>
<details><summary><b>Is VisionPath open source?</b></summary>No. All rights are reserved. You may read this page to learn about the project. Copying, building or reuse needs written permission. See <a href="#credits-and-licence">Credits and licence</a>.</details>
<details><summary><b>Where is the source code?</b></summary>In a private repository. This page is the public showcase. Examiners and partners can ask the developer for access.</details>

---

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

---

## Community and contact

- **Discord:** the Dynamic Mack community, [discord.gg/jEbw6UYEkN](https://discord.gg/jEbw6UYEkN). Questions, ideas and news about the project.
- **Research, pilots and partnerships:** message the developer on [LinkedIn](https://www.linkedin.com/in/mayank-sarathe) or on Discord. If you teach orientation and mobility, or work with blind and low-vision people, your advice is very welcome.
- **Safety and security reports:** contact the developer privately, on LinkedIn or by a direct message on Discord. Please do not post the details in public.
- **Contributing:** VisionPath does not accept outside code.
- **Developer:** see [About the developer](#about-the-developer).

---

## Support VisionPath

VisionPath is built by **one person**, as a student project. If you think a cane like this should exist, here is how you can help:

- **Star this page** on [GitHub](https://github.com/mayank-sarathe/VisionPath-Showcase) and follow the [developer](https://github.com/mayank-sarathe). It is the simplest way for others to find it.
- **Join the Dynamic Mack Discord** and say hello: [discord.gg/jEbw6UYEkN](https://discord.gg/jEbw6UYEkN).
- **Tell someone who should know.** A mobility instructor, a teacher at a school for the blind, an eye hospital, an NGO. Their advice shapes the trials.
- **Share what does not work.** If you are blind or have low vision, or care for someone who is, tell the developer what a cane like this must never get wrong.
- **Follow** [Instagram](https://www.instagram.com/dynamic_mack) and [LinkedIn](https://www.linkedin.com/in/mayank-sarathe) for progress.
- **Donate.** Donations are always optional and never unlock anything. **A donation page is being set up. When it is live it will appear here, as a badge at the top of this page, and inside the app.**

<!-- DONATE: when a donation page exists, add its badge next to SUPPORT at the top, replace the "Donate" bullet above with the link, and add the same link to the Support page inside VisionPath Link. -->

## About the developer

<table>
<tr>
<td width="110" valign="top"><img src="02_docs/author.jpg" width="96" height="96" alt="Mayank Sarathe"></td>
<td valign="top">

### Made by [**Mayank Sarathe**](https://github.com/mayank-sarathe) · *Dynamic_Mack*

VisionPath is designed, written, built and tested by **Mayank Sarathe**: the firmware, the test tools, the hardware, the app, the backend, the website and the documents. He is an MCA student in the joint programme of IIT Patna and IIIT Ranchi. He also makes [MackDex](https://github.com/mayank-sarathe/MackDex) and [Mack Web Browser](https://github.com/mayank-sarathe/Mack-Web-Browser).

[GitHub](https://github.com/mayank-sarathe) · [Instagram @dynamic_mack](https://www.instagram.com/dynamic_mack) · [LinkedIn](https://www.linkedin.com/in/mayank-sarathe) · [Discord](https://discord.gg/jEbw6UYEkN)

</td>
</tr>
</table>

If you write about VisionPath in a video, a post or a paper, a mention of **Mayank Sarathe (Dynamic_Mack)** is the credit that helps most.

## Credits and licence

VisionPath is created by **Mayank Sarathe (Dynamic_Mack)**, the sole creator, designer and developer. See [NOTICE.md](NOTICE.md) for every credit and licence.

> **Copyright and licence: ALL RIGHTS RESERVED.** (c) 2026 Mayank Sarathe. This page is public so people can read about the project.
> It is **not** open source. **No licence is granted** to copy, modify, build, sell, redistribute, or use the code, designs, documents, data or
> sounds for any purpose, personal or commercial, without written permission. See [LICENSE](LICENSE). Permission requests: through [GitHub](https://github.com/mayank-sarathe) or [LinkedIn](https://www.linkedin.com/in/mayank-sarathe).

- **Industry supervisor:** Jatin Mukesh Babariya, Director and CTO, Shreeji i-Tech. Supervision and guidance only. He wrote no code and holds no rights in the work.
- **Project context:** MCA Semester III Minor Project (Project-I / MCA20-381), joint MCA programme of IIT Patna and IIIT Ranchi, academic year 2026-27. The institutes are named as the project's context. No endorsement is implied.

VisionPath builds on:

- [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors (ODbL) for the map, place search through Nominatim, and walking routes from the public server routing.openstreetmap.de, which runs OSRM.
- [three.js](https://threejs.org) (MIT) for the 3D cane, and [Leaflet](https://leafletjs.com) (BSD-2-Clause) for the map.
- [React Native](https://reactnative.dev) and [Expo](https://expo.dev) (MIT), [react-native-ble-plx](https://github.com/dotintent/react-native-ble-plx) (Apache-2.0), the [Inter](https://rsms.me/inter/) typeface (SIL Open Font License) and [Ionicons](https://ionic.io/ionicons) (MIT) for the app.
- The [Arduino core for ESP32](https://github.com/espressif/arduino-esp32) (LGPL-2.1), [NimBLE-Arduino](https://github.com/h2zero/NimBLE-Arduino) (Apache-2.0) and the [Pololu VL53L0X library](https://github.com/pololu/vl53l0x-arduino) (MIT-style) for the firmware.

These components keep their own licences. They are not covered by the VisionPath licence.

Google Maps, Android, TalkBack, iPhone and Bluetooth are trademarks of their owners. The products named in the comparison belong to their makers. VisionPath is not affiliated with or endorsed by any of them, or by OpenStreetMap.

**Safety.** VisionPath is a prototype assistive device. It is not a medical device, and it must never replace a long cane or orientation and mobility training.
