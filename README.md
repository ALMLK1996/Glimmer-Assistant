<div align="center">

<img src="docs/assets/glimmer-flame-definition-light.webp" width="100%" alt="One little flame. A warmer kind of technology."/>

# Glimmer

**An experimental Android prototype for a single ambient Light Being.**

[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL--3.0-7B61FF?style=for-the-badge&logo=gnu&logoColor=white)](LICENSE)
[![Android API 35+](https://img.shields.io/badge/Android-API%2035%2B-46CFA5?style=for-the-badge&logo=android&logoColor=white)](https://developer.android.com)
[![Status: Prototype](https://img.shields.io/badge/Status-Prototype-FF7A59?style=for-the-badge)](#current-status)

[Vision](docs/LIGHT_BEING.md) · [Roadmap](docs/ROADMAP.md) · [Changelog](docs/CHANGELOG.md) · [Contributing](CONTRIBUTING.md)

</div>

---

## What Glimmer is

Glimmer is an early-stage Android project exploring a single, light-based presence that can appear as a floating overlay. The current repository is a prototype, not a released general-purpose AI assistant. Its product direction and unimplemented concepts are described in the [Light Being specification](docs/LIGHT_BEING.md) and [technical roadmap](docs/ROADMAP.md).

## Current status

There is no public release. The checked-in Android code currently includes:

- A Compose `Canvas` rendering of a glowing form with simple pulse and drift animations.
- An Android overlay and foreground service, with a permission screen for overlay and Accessibility access.
- An Accessibility Service configured for selected system interaction events, plus a presence controller with visible, fading, hidden, and idle-performance states.
- Five Gradle modules: `:app`, `:core`, `:overlay`, `:character`, and `:data`.

This is an early foundation and has not been validated as production-ready across devices. The idle state currently changes the simple animation; the elaborate performances described in the design documents are not implemented.

The repository does **not** currently implement conversational AI, voice input or output, reminders, calendar or app-control actions, long-term memory, cloud services or sync, or Windows, Linux, iOS, or macOS apps. The former multi-companion / GlimmerSoul concept was retired; see the [vision update](docs/VISION_UPDATE.md) and [changelog](docs/CHANGELOG.md). Roadmap and design documents describe intentions, not available features.

## Platform and permissions

The Android app and library modules set `minSdk` and `targetSdk` to 35 (Android 15 / API 35); `compileSdk` is 35. The app requires Android's **Display over other apps** permission and asks the user to enable Glimmer's Accessibility Service before starting the overlay.

Accessibility access is sensitive. The current service listens to selected global interaction and window events to react to phone activity; its XML configuration sets `canRetrieveWindowContent` to `false`. Review the permissions and implementation before enabling the service. The repository currently contains no implemented AI/cloud integration or synchronization service.

## Build and run

### Requirements

- Android Studio with Android Gradle Plugin 8.5.2 support
- JDK 17 or 21 for running Gradle 8.7 (also select it as the Gradle JDK in Android Studio). Java 22 requires Gradle 8.8 or later to run Gradle; see the [Gradle compatibility matrix](https://docs.gradle.org/current/userguide/compatibility.html#java_runtime).
- Android SDK Platform 35 and a device or emulator running Android 15 / API 35 or newer

### Build

Clone the repository and open its root directory in Android Studio:

```bash
git clone https://github.com/ALMLK1996/Glimmer-Assistant.git
cd Glimmer-Assistant
```

Let Android Studio sync the project, then run the Gradle task `:app:assembleDebug` from the Gradle tool window. To install the debug build on a connected device, run `:app:installDebug`.

This repository does not include the Gradle Wrapper (`gradlew`). For a command-line build, use an installed Gradle 8.7 distribution with the Android SDK configured, then run:

```bash
gradle :app:assembleDebug
```

On first launch, follow the in-app prompts to grant overlay permission and enable the Accessibility Service in Android Settings. These permissions are required by the current prototype.

## Project direction

The project is focused on an ambient Light Being rather than a set of selectable characters. Screen awareness, memory, voice, and richer light performances remain design or roadmap items unless implemented in the source. Consult the [technical roadmap](docs/ROADMAP.md), [advanced systems notes](docs/ADVANCED_SYSTEMS.md), and [project changelog](docs/CHANGELOG.md) for the current plan and recorded direction changes.

## Contributing

Contributions are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) and the [Code of Conduct](CODE_OF_CONDUCT.md) before opening a change. Keep proposals aligned with the single-Light-Being direction and distinguish implemented behavior from future design work.

## License

The application source code is licensed under [GNU AGPL-3.0](LICENSE).
