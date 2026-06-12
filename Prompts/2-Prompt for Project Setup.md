## Claude Code Prompt Playbook (Beginner-Friendly)

## The Prompts

### Prompt 1 — Project Initialization

> Create a new Android project called **ScreenKit** with the following specifications:
>
> - Package name: `com.codekin.screenkit`
> - Language: Kotlin
> - Build system: Gradle with Kotlin DSL (all files use `.kts` extension)
> - Min SDK: 26, Target SDK: 35
> - Single Activity architecture using Jetpack Compose
> - No legacy XML layouts anywhere in the project
>
> Do not add any features yet. Just scaffold the base project structure and confirm it compiles cleanly.

### Prompt 2 — Version Catalog Setup

> Replace all hardcoded dependency versions in this project with a centralized Gradle version catalog.
>
> Create the file `gradle/libs.versions.toml` and define versions, libraries, and plugins for the following:
> - Kotlin 2.x
> - Jetpack Compose BOM (latest stable)
> - Hilt for dependency injection
> - Navigation Compose
> - Lifecycle ViewModel
> - Coroutines
> - Room
> - DataStore Preferences
>
> Update all `build.gradle.kts` files to reference the catalog using `libs.` aliases. Confirm nothing is hardcoded after this change.

### Prompt 3 — Multi-Module Structure

Convert this single-module Android project into a multi-module Gradle project.

Create the following modules, each with its own `build.gradle.kts`. Use `com.android.library` for all modules except `:app`:

- `:app` — application shell only, no business logic
- `:core:core-ui` — shared Compose theme and design tokens
- `:core:core-recording` — pure Kotlin module, no Android UI dependencies
- `:core:core-storage` — MediaStore and file management logic
- `:core:core-notifications` — foreground notification builder
- `:feature:feature-recorder` — recording screen UI
- `:feature:feature-gallery` — gallery screen UI
- `:feature:feature-settings` — settings screen UI

Register all modules in `settings.gradle.kts`. Each module should have an empty placeholder Kotlin file so Gradle can resolve them. Confirm the full project syncs without errors.

### Prompt 4 — Hilt Dependency Injection

Set up Hilt dependency injection across this multi-module Android project.

- Add the Hilt Gradle plugin to the root `build.gradle.kts`
- Add Hilt dependencies to `:app` and any feature module that will need ViewModels
- Create a class `ScreenKitApp` in `:app` annotated with `@HiltAndroidApp`
- Register `ScreenKitApp` as the application class in `AndroidManifest.xml`
- Annotate `MainActivity` with `@AndroidEntryPoint`

Do not create any modules or inject anything yet — just wire the foundation so Hilt is ready to use in later prompts.

### Prompt 5 — Navigation Graph

Set up Jetpack Navigation Compose in the `:app` module.

- Create a sealed class `Screen` with three routes: `Home`, `Gallery`, `Settings`
- Create a `ScreenKitNavGraph` composable that uses `NavHost` with `Home` as the start destination
- Each destination should render a simple placeholder composable that shows the screen name as centered text — no real UI yet
- Call `ScreenKitNavGraph` from `MainActivity` inside a `setContent` block, wrapped in the app theme from `:core:core-ui`

The navigation graph is the skeleton only. All real screens will be wired in later episodes.

### Prompt 6 — Home Placeholder Screen

In the `:feature:feature-recorder` module, create a composable called `HomeScreen`.

It should display:
- A centered video camera icon from Material Icons
- The app name "ScreenKit" in `headlineMedium` typography
- A subtitle: "Record. Save. Share." in `bodyMedium` using `onSurfaceVariant` color
- A large disabled button labeled "Start Recording" — non-functional, greyed out

Wire `HomeScreen` into the `Home` route in the nav graph inside `:app`. The button does nothing yet — it will be activated in Episode 3.

Use Material 3 components throughout. No hardcoded colors or dimensions.

### Prompt 7 — Base Theme

In the `:core:core-ui` module, create the base Material 3 theme for ScreenKit.

- Theme name: `ScreenKitTheme`
- Support both light and dark color schemes using Material 3 dynamic color as the default, with a custom fallback palette based on a deep navy blue primary color
- Define a `Type.kt` file with a custom typography scale using the default system font
- Export `ScreenKitTheme` as a composable that wraps content with `MaterialTheme`

Apply this theme in `MainActivity`. No other modules should define their own theme — all feature modules consume `:core:core-ui`.

### Prompt 8 — Manifest Permissions Scaffold

Update `AndroidManifest.xml` in `:app` to declare the permissions that will be required across the series.

Add the following, each with an inline comment explaining which episode uses it:
- `FOREGROUND_SERVICE` — Episode 4
- `FOREGROUND_SERVICE_MEDIA_PROJECTION` — Episode 4
- `RECORD_AUDIO` — Episode 3
- `POST_NOTIFICATIONS` — Episode 4

Do not request any permissions at runtime yet. This is declaration only so the manifest is correct from the start and reviewers watching the series understand why each permission exists.

### Prompt 9 — Verify and Clean Up

Perform a final review of the entire project setup for Episode 1:

1. Confirm all modules are declared in `settings.gradle.kts`
2. Confirm no hardcoded dependency versions exist outside `libs.versions.toml`
3. Confirm `:core:core-recording` has zero dependencies on any UI or Android framework library
4. Confirm Hilt is wired in `:app` and the project compiles cleanly
5. Confirm the home screen renders on an emulator showing the disabled "Start Recording" button

Fix anything that fails these checks. Report what was changed.

