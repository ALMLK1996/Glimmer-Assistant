# Project Structure

The following tree shows the current Gradle modules and selected tracked files. It is not an exhaustive file listing.

```text
Glimmer-Assistant/
├── app/
│   ├── build.gradle.kts
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/dev/glimmer/ai/
│       │   ├── GlimmerApp.kt
│       │   ├── MainActivity.kt
│       │   ├── character/        # README only
│       │   ├── overlay/          # README only
│       │   ├── ui/
│       │   └── util/
│       └── res/
├── character/
│   ├── build.gradle.kts
│   └── src/main/java/dev/glimmer/character/
│       └── LightBeingView.kt
├── core/
│   ├── build.gradle.kts
│   └── src/main/java/dev/glimmer/core/model/
│       ├── LightBeingState.kt
│       └── PresenceState.kt
├── data/
│   └── build.gradle.kts
├── overlay/
│   ├── build.gradle.kts
│   └── src/main/java/dev/glimmer/overlay/
│       ├── AccessibilityInteractionTracker.kt
│       ├── GlimmerAccessibilityService.kt
│       ├── InteractionTracker.kt
│       ├── LightBeingOverlayService.kt
│       ├── PresenceController.kt
│       └── ui/
├── docs/
│   ├── LIGHT_BEING.md
│   ├── ARCHITECTURE.md
│   ├── ADVANCED_SYSTEMS.md
│   ├── OVERLAY.md
│   ├── DECISIONS.md
│   ├── NOTES.md
│   ├── TODO.md
│   ├── ROADMAP.md
│   ├── PROJECT_STRUCTURE.md
│   ├── VISION_UPDATE.md
│   ├── CHANGELOG.md
│   ├── PRIVACY.md
│   ├── LEGAL.md
│   ├── AI_ETHICS.md
│   ├── CONSTITUTIONAL_PRINCIPLES.md
│   ├── COMPLIANCE_FRAMEWORK.md
│   ├── DATA_GOVERNANCE.md
│   ├── GOVERNANCE.md
│   ├── SECURITY.md
│   ├── TRANSPARENCY.md
│   ├── USER_RIGHTS.md
│   └── assets/
│       ├── glimmer-flame-definition-light.webp
│       └── glimmer-flame-mark.png
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── LICENSE
├── NOTICE
├── SECURITY.md
├── build.gradle.kts
├── settings.gradle.kts
├── gradle.properties
└── README.md
```

The modules listed in [settings.gradle.kts](../settings.gradle.kts) are [`app`](../app/), [`core`](../core/), [`overlay`](../overlay/), [`character`](../character/), and [`data`](../data/). The `data` module currently contains a build file but no tracked source files.

Code is still early. Documentation and product decisions are further ahead. That is intentional for now.
