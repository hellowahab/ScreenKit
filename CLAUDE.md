# CLAUDE.md

This file is read by Claude Code at the start of every session. Read it before making any changes to the project.

## Project overview

ScreenKit is an Android screen recorder app built with **Kotlin** and **Jetpack Compose**. The app allows users to record their device screen and save recordings to the gallery as MP4 files.

## Architecture

- **Build:** Multi-module Gradle project using the Kotlin DSL
- **Pattern:** MVVM with Clean Architecture (lite)
- **UI:** Jetpack Compose with Material 3
- **DI:** Hilt
- **Navigation:** Navigation Compose, with a sealed class `Screen` for routes
- **State:** `StateFlow` + `ViewModel`
- **Recording engine:** MediaProjection + VirtualDisplay + MediaCodec + MediaMuxer
- **Storage:** MediaStore API (scoped-storage compliant)
- **Local DB:** Room (recording history)
- **Preferences:** DataStore

Project coordinates: namespace/applicationId `com.cck.screenkit`, `minSdk 26`, `targetSdk 36`, `compileSdk 36`.

## Module structure

> List every module with a one-line description of its responsibility and which episode created it.
> Keep this section in sync as modules are added.

| Module | Responsibility                                                             | Created in |
| ------ | -------------------------------------------------------------------------- | ---------- |
| `:app` | Application entry point, DI wiring, navigation host, assembles all modules | Episode 1  |

**Planned modules** (not yet created — add a row above and remove from this list when introduced):

- `:core:core-recording` — recording engine (MediaProjection/VirtualDisplay/MediaCodec/MediaMuxer). No UI, no feature deps.
- `:core:core-ui` — shared Compose UI: Material 3 theme, design tokens, reusable composables.
- `:core:core-data` — Room (recording history) + DataStore (preferences) + MediaStore access.
- `:feature:home` — home screen, recording list.
- `:feature:recorder` — record/stop controls and recorder UI.
- `:feature:settings` — app settings.

## Strict architectural rules

These are non-negotiable. Follow them without exception — do not ask whether to follow them.

- `:core:core-recording` must **never** import any UI framework or feature module.
- `:core:core-ui` must **never** import any feature module.
- Feature modules must **never** import each other directly.
- All dependency versions must live in `gradle/libs.versions.toml` — **no hardcoded versions anywhere**.
- **No XML layouts anywhere** in the project — Compose only.
- **No hardcoded colors, dimensions, or font sizes** — all must reference Material 3 theme tokens.

## Naming conventions

- **Composables:** PascalCase, noun-first (`HomeScreen`, `RecordingCard`, `ScreenKitButton`).
- **ViewModels:** PascalCase with `ViewModel` suffix (`RecorderViewModel`).
- **StateFlow exposed from a ViewModel:** always named `uiState`.
- **Files:** one class or composable per file; filename matches the class/composable name.
- **Constants:** SCREAMING_SNAKE_CASE in companion objects.

## Current build state

> List what has been completed so far and what each episode delivered.

**Episode 1 — Initialization**

- Single-module project scaffolded with the Android Application plugin (Kotlin DSL).
- `gradle/libs.versions.toml` version catalog in place; `build.gradle.kts` and `app/build.gradle.kts` reference it via `libs.*`.
- Base config set: `com.cck.screenkit`, `minSdk 26`, `targetSdk 36`, `compileSdk 36`.
- This `CLAUDE.md` authored.

Not yet present: Compose, Material 3, Hilt, Navigation, Room, DataStore, the recording engine, and the multi-module split. These arrive in later episodes — update the table and this section as each lands.

## What Claude should always do

- Read this file before making any changes to the project.
- Follow all architectural rules above without exception — do not ask whether to follow them.
- When adding a dependency, add it to `gradle/libs.versions.toml` first, then reference it via `libs.*`.
- When creating a new composable, place it in the correct module.
- After completing any task, verify the project compiles before reporting done.

## What Claude should never do

- Add a dependency without adding it to the version catalog first.
- Create a composable that hardcodes colors, sizes, or font values.
- Put business logic inside a composable — it belongs in the ViewModel.
- Import a UI framework class into `:core:core-recording`.
- Use `GlobalScope` for any coroutine — always use a lifecycle-aware scope.
