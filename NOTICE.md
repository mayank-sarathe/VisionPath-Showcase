# NOTICE

VisionPath and VisionPath Link
Copyright (c) 2026 Mayank Sarathe. All rights reserved.

VisionPath is **not** open source. No licence is granted to copy, modify, build, sell, redistribute or use this work without written permission. The terms are in [LICENSE](LICENSE). Permission requests: through GitHub (https://github.com/mayank-sarathe) or LinkedIn (https://www.linkedin.com/in/mayank-sarathe).

This is the notice of the public showcase. The source code is private, and the folder names below are folders of that private repository.

This file lists who made VisionPath and every third-party component, data source and service it uses. Those components keep their own licences. They are not covered by the VisionPath licence, and the VisionPath licence does not limit the rights their licences give you in them.

## 1. Who made VisionPath

- **Creator, designer and developer:** Mayank Sarathe (Dynamic_Mack), https://github.com/mayank-sarathe. He is the sole author of the firmware, the tools, the hardware design, the app, the core library, the backend, the website, the concept cane design and the documents.
- **Project context:** MCA Semester III Minor Project (Project-I / MCA20-381), joint MCA programme of the Indian Institute of Technology Patna and the Indian Institute of Information Technology Ranchi, academic year 2026-27. The institutes are named as the context of the project. No endorsement by either institute is implied. Their logos appear only on the cover of the academic report.

There are no other authors or contributors.

## 2. Cane firmware (`01_firmware/visionpath_cane`)

These are compiled into the firmware. Versions are the ones the firmware is built with.

| Component | Version | By | Licence |
|---|---|---|---|
| [Arduino core for ESP32](https://github.com/espressif/arduino-esp32) (includes `Wire`, `Preferences` and, in builds where they are switched on, `Update`, `WiFi`, `WebServer`, `ArduinoOTA` and the core's own BLE library) | 3.3.13 | Espressif Systems | LGPL-2.1 |
| ESP-IDF and the FreeRTOS kernel, which the Arduino core is built on | as shipped with the core | Espressif Systems; Amazon Web Services | Apache-2.0; MIT |
| [NimBLE-Arduino](https://github.com/h2zero/NimBLE-Arduino) | 2.6.0 | h2zero | Apache-2.0 |
| [VL53L0X library for Arduino](https://github.com/pololu/vl53l0x-arduino) | 1.3.1 | Pololu Corporation | MIT-style licence for Pololu's code. Parts are derived from the VL53L0X API, Copyright (c) 2016 STMicroelectronics International N.V., under the BSD-style terms printed in the library's `LICENSE.txt` |

The libraries are not stored in this repository. They are installed from their own sources.

**Demo tune, development build only.** The development build of the firmware holds a demo power-on and power-off tune that follows the Nokia Tune. It was added for a listening test. The Nokia Tune is a registered sound mark of Nokia Corporation and is not part of VisionPath's own work. It is removed by `PRODUCT_BUILD 1` and must never ship in a product.

## 3. Phone app, VisionPath Link (`app/mobile`)

| Component | Version | By | Licence |
|---|---|---|---|
| [React Native](https://reactnative.dev) and [React](https://react.dev) | 0.88, 19 | Meta Platforms and contributors | MIT |
| [Expo](https://expo.dev) SDK and its modules (`expo-location`, `expo-speech`, `expo-haptics`, `expo-splash-screen`, `expo-status-bar`, `expo-system-ui`, `expo-dev-client`, `expo-build-properties`) | 58 | Expo (650 Industries) and contributors | MIT |
| [react-native-ble-plx](https://github.com/dotintent/react-native-ble-plx) | 3.5 | Dotintent and contributors | Apache-2.0 (the `LICENSE` file in the package; its `package.json` says MIT) |
| [react-native-webview](https://github.com/react-native-webview/react-native-webview) | 14 | React Native Community | MIT |
| [react-native-safe-area-context](https://github.com/AppAndFlow/react-native-safe-area-context) | 5 | Th3rd Wave and contributors | MIT |
| [@react-native-async-storage/async-storage](https://github.com/react-native-async-storage/async-storage) | 2 | React Native Community | MIT |
| [Inter](https://rsms.me/inter/) typeface, through `@expo-google-fonts/inter` | | The Inter Project Authors (Rasmus Andersson) | SIL Open Font License 1.1 (the package code is MIT) |
| [Ionicons](https://ionic.io/ionicons), through `@expo/vector-icons` | | Ionic | MIT |
| [TypeScript](https://www.typescriptlang.org) (build tool) | 6 | Microsoft | Apache-2.0 |

## 4. 3D cane and map

| Component | Version | Where it is used | Licence |
|---|---|---|---|
| [three.js](https://threejs.org) and its `OrbitControls` | r160 | The 3D model of the concept cane: `02_docs/cane_design/vendor`, `web/vendor`, and inlined in the app | MIT, Copyright (c) 2010-2023 three.js authors. |
| [Leaflet](https://leafletjs.com) | 1.9.4 | The map in the app's Navigate tab. It is bundled in the app | BSD-2-Clause, Copyright (c) Volodymyr Agafonkin and contributors |
| [Microsoft Rocketbox Avatar Library](https://github.com/microsoft/Microsoft-Rocketbox) | commit `0943055d` | The walking person in the app's opening animation: one avatar and one walk animation, used only to render the frames (`app/mobile/tools/vendor/splash_character`, raw files not in the repository). The app ships the rendered pictures, not the model | MIT, Copyright (c) 2020 Microsoft Corporation |

## 5. Map data and online services

The app's Navigate tab uses public community services. There is no contract with them, so they suit a prototype only. What is sent to them, and when, is summarised in the [README](README.md#privacy-and-security).

| Source | What it gives | Terms |
|---|---|---|
| [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors | Map data. The map shows the line "(c) OpenStreetMap contributors" | Open Database License (ODbL) 1.0 |
| OpenStreetMap tile server, `tile.openstreetmap.org` | Map pictures | OpenStreetMap Foundation tile usage policy |
| [Nominatim](https://nominatim.org), `nominatim.openstreetmap.org` | Place search by name, and the name of a place for a position | Data under ODbL; Nominatim usage policy |
| The phone's own location service (Google's on most Android phones) | The name of a place for a position, asked first | The phone maker's and Google's own terms |
| `routing.openstreetmap.de`, which runs [OSRM](https://project-osrm.org) (Open Source Routing Machine) | Walking routes | Data under ODbL; OSRM itself is BSD-2-Clause |
| Google Maps app | Only a hand-off: VisionPath Link opens the Google Maps app with a destination | Google's own terms. No Google code or data is included |

## 6. Backend and core library (`app/server`, `app/packages/core`)

No third-party packages. They use only what is built into [Node.js](https://nodejs.org) 24 (`node:http`, `node:sqlite`, `node:test`), which is MIT-licensed with its own bundled components.

## 7. Website (`web/`)

No third-party code other than three.js (section 4). No outside fonts, no trackers.

## 8. Tools used to build and test (not part of the cane or the app)

The Python tools in `01_firmware/tools` and `02_docs` use these libraries, each under its own licence: Pillow (MIT-CMU), Matplotlib (Matplotlib licence), WeasyPrint (BSD-3-Clause), Python-Markdown (BSD-3-Clause), Beautiful Soup (MIT), pypdf (BSD-3-Clause), svglib (LGPL-3.0) and bleak (MIT). The firmware is compiled with the Arduino toolchain, and the app with the Android SDK and Gradle.

Some other projects were read for ideas only. None of their code is in VisionPath.

AI assistance (Claude, by Anthropic) was used for code review, test writing, documentation and research under the author's direction. The author decided, ran and checked the work.

## 9. Research sources

The numbers about blindness, accidents and other products on the README and in the report come from published sources. They are listed, with what could not be verified, in the references of the project's progress report.

## 10. Trademarks

Google Maps, Android and TalkBack are trademarks of Google LLC. iPhone and iOS are trademarks of Apple Inc. Nokia is a trademark of Nokia Corporation. Bluetooth is a trademark of Bluetooth SIG, Inc. ESP32 is a trademark of Espressif Systems. Arduino is a trademark of Arduino S.r.l. OpenStreetMap is a trademark of the OpenStreetMap Foundation. SmartCane, Saarthi, WeWALK, UltraCane and the other product names in the comparison belong to their makers.

VisionPath is not affiliated with, sponsored by or endorsed by any of them.

## 11. Safety

VisionPath is a prototype assistive device. It is not a medical device, and it must never replace a long cane or orientation and mobility training. It has not been tested with blind or low-vision people.
