# DayTing Android client

Kotlin + Jetpack Compose. Screens are shells: navigation graph and package layout
are fixed so features can be built in parallel, and nothing else is written yet.

## Layout

    app/src/main/kotlin/io/dayting/app/
      MainActivity.kt          single activity, hosts the nav graph
      navigation/              routes and NavHost
      core/                    envelope, enums and realtime event names mirrored
                               from the TypeScript packages
      feature/auth             signup, login, OTP, college social login
      feature/profile          own profile, photos, verification state
      feature/discovery        candidate deck, like / dislike / super like
      feature/matching         match list, who-liked-me
      feature/chat             one conversation
      feature/premium          tier comparison, upgrade flow
      feature/settings         preferences, notifications, account

## Running it

The Gradle wrapper is not committed. Generate it once with a local Gradle install:

    cd android
    gradle wrapper --gradle-version 8.11.1

Then open `android/` in Android Studio, or:

    ./gradlew :app:assembleDebug

`API_BASE_URL` and `REALTIME_URL` are `buildConfigField`s in `app/build.gradle.kts`
pointing at `10.0.2.2:4000`, which is how the emulator reaches an API running on
the host. A physical device needs the machine's LAN address instead.

## Not decided yet

- HTTP client and JSON library (Retrofit + kotlinx.serialization / Ktor client).
- DI (Hilt or manual).
- Socket.io client vs raw OkHttp WebSocket for the realtime layer.
- Design system: colours and type are Material 3 defaults for now.

Android is not in CI, because the wrapper is not committed. Add a job once it is.

## Keeping enums in sync

`core/Enums.kt` and `core/ApiEnvelope.kt` are hand-mirrored from
`packages/shared`. That package is the source of truth - change it there first,
then update these in the same PR. Generating them from the TypeScript definitions
is an option once the API surface settles.
