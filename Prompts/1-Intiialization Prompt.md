Create a CLAUDE.md file in the root of the ScreenKit project.
This file will be read by Claude Code at the start of every session. It should contain the following sections:
Project overview

ScreenKit is an Android screen recorder app built with Kotlin and Jetpack Compose. 
The app allows users to record their device screen and save recordings to the gallery as MP4 files.

Architecture

Multi-module Gradle project using Kotlin DSL
Pattern: MVVM with Clean Architecture (lite)
UI: Jetpack Compose with Material 3
DI: Hilt
Navigation: Navigation Compose with a sealed class Screen for routes
State: StateFlow + ViewModel
Recording engine: MediaProjection + VirtualDisplay + MediaCodec + MediaMuxer
Storage: MediaStore API (scoped storage compliant)
Local DB: Room (recording history)
Preferences: DataStore

Module structure

List every module with a one-line description of its responsibility and which episode created it.
Strict architectural rules

:core:core-recording must never import any UI framework or feature module
:core:core-ui must never import any feature module
Feature modules must never import each other directly
All dependency versions must live in gradle/libs.versions.toml — no hardcoded versions anywhere
No XML layouts anywhere in the project — Compose only
No hardcoded colors, dimensions, or font sizes — all must reference Material 3 theme tokens

Naming conventions

Composables: PascalCase, noun-first (HomeScreen, RecordingCard, ScreenKitButton)
ViewModels: PascalCase with ViewModel suffix (RecorderViewModel)
StateFlow properties exposed from ViewModel: always named uiState
Files: one class or composable per file, filename matches class name
Constants: SCREAMING_SNAKE_CASE in companion objects

Current build state

List what has been completed so far and what each episode delivered.
What Claude should always do

Read this file before making any changes to the project
Follow all architectural rules without exception — do not ask whether to follow them
When adding a dependency, always add it to libs.versions.toml first
When creating a new composable, always place it in the correct module
After completing any task, verify the project compiles before reporting done

What Claude should never do

Add a dependency without adding it to the version catalog first
Create a composable that hardcodes colors, sizes, or font values
Put business logic inside a composable — it belongs in the ViewModel
Import a UI framework class into :core:core-recording
Use GlobalScope for any coroutine — always use a lifecycle-aware scope