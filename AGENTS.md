# materialisheep — Agent Guidelines & Rules

Instructions for building and testing this Android repository.

## Build Environment

- **JDK**: Java 21 (`temurin` in CI; verify `java -version`).
- **Android SDK**: `compileSdk` **37**, `targetSdk` **36**, `minSdk` **31** (`ANDROID_HOME` set; AGP auto-downloads matching `buildToolsVersion`).
- **Toolchain** (use the included Gradle wrapper `./gradlew` for all commands):
  - Gradle: **9.5.1** (`gradle/wrapper/gradle-wrapper.properties`)
  - Android Gradle Plugin (AGP): **9.2.1**
  - Kotlin: **2.4.20**
  - KSP: **2.3.9**

## Commands

```bash
./gradlew clean
./gradlew assembleDebug
./gradlew test
```

## Troubleshooting

- **Build failures on `R` class not found**: Almost always a downstream symptom of an earlier resource/compilation error — fix the primary error in the Gradle output rather than editing `R` references directly.
- **Sandbox permission issues on `.gradle/`, `.kotlin/`, or `app/build/`**: Fix ownership/clean stale build artifacts inside the workspace before retrying `./gradlew`.
