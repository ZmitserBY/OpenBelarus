# Traveler (Android)

A modern Android app scaffold for a travelers application built with Kotlin, Jetpack Compose, Material 3, and Navigation Compose. Includes RU/EN localization and a bottom navigation with placeholder screens.

## Requirements
- Android Studio Ladybug | 2024.2.1 or newer
- JDK 17
- Android SDK 34

## Project structure
- `app/` – Android app module
  - `src/main/java/com/example/traveler/` – Kotlin sources
  - `src/main/res/` – Resources (`values`, `values-ru`, `xml`)
  - `AndroidManifest.xml`
- Gradle Kotlin DSL: `build.gradle.kts`, `settings.gradle.kts`

## Build & run
1. Open the root folder in Android Studio
2. Let Gradle sync finish
3. Run the `app` configuration on an emulator or device (API 24+)

CLI:
```bash
./gradlew :app:assembleDebug
./gradlew :app:installDebug
```

## Screens and navigation
- Bottom navigation with 4 screens: Home, Map, Trips, Profile
- Start destination: Home
- RU/EN strings configured via `values/strings.xml` and `values-ru/strings.xml`
- Supported locales declared in `res/xml/locales_config.xml`

## Next steps (SRS + Figma)
Please share your SRS and Figma links. I will:
- Map SRS features to screens and navigation routes
- Translate Figma components to Compose UI, create design system tokens
- Implement state, data layer, and offline-first storage as required
- Add analytics, permissions, and map SDK integrations (e.g., Google Maps/Yandex)

## Notes
- Compose BOM keeps UI deps aligned
- Material 3 theme scaffolded in `ui/theme`
- Placeholder screens live in `ui/screens`
