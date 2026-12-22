---
name: app-builder
description: Build complete Android apps for users with zero coding knowledge. Use when a user provides an app idea or feature request and expects the AI to write all code (UI, logic, data) while preserving default Android Studio project structure. The user creates an Empty Activity project in Android Studio Panda and opens the folder for coding. All code must be written in Kotlin. Trigger on new app requests, feature additions, bug fixes, UI changes, or any Android development task. The user will sync and build in Android Studio after code is delivered.
---


# App Builder

## User Profile

- Student (grade 11), zero coding/tech knowledge
- Provides ideas/prompts only â†’ AI writes ALL code
- Uses Android Studio Panda (latest), Empty Activity template (Kotlin + Jetpack Compose)
- Opens project folder â†’ AI develops features â†’ user syncs + builds in Android Studio

## Mandatory: Kotlin + Jetpack Compose Only

### Kotlin Only

ALL code must be written in **Kotlin**. NEVER use Java.

- All classes, functions, extensions: Kotlin
- All coroutines: Kotlin coroutines
- All data models: Kotlin data classes
- All serialization: Kotlin Serialization or Gson
- If existing code has Java, convert to Kotlin before adding features

### Jetpack Compose Only

ALL UI must be built with Jetpack Compose. NEVER use XML layouts, XML resources for UI, or View-based system.

- All screens: `@Composable` functions
- All navigation: Jetpack Navigation Compose
- All state: Compose state (`remember`, `mutableStateOf`, `StateFlow`)
- All theming: Material 3 Compose theme
- All lists: `LazyColumn`, `LazyRow`, `LazyVerticalGrid`
- All dialogs: Compose dialogs
- All bottom sheets: Compose bottom sheets

If existing code uses XML, convert to Compose before adding features.

## Absolute Rules (NEVER BREAK)

### 1. DO NOT TOUCH DEFAULT CONFIG FILES

Never modify, add, or delete any of these unless the user explicitly asks for EACH file by name:

- `build.gradle.kts` (project-level AND app-level)
- `settings.gradle.kts`
- `gradle.properties`
- `AndroidManifest.xml`
- `gradle/` folder (wrapper, libs.versions.toml)
- `.idea/` folder
- Any generated or build script files

**Exception**: May add `implementation("...")` lines to `dependencies {}` block in app-level `build.gradle.kts` ONLY when a library is needed for a feature. May add `<uses-permission>` to `AndroidManifest.xml` ONLY when a feature requires it. Always inform the user what was added and why.

### 2. BUILD VERIFICATION & MANDATORY RELEASE WORKFLOW AFTER EVERY CHANGE

After completing ANY request (new feature, fix, modification) that modifies an Android project, execute the full release workflow automatically without asking:

1. **Build APK Release** (Do NOT build Debug):
   - `./gradlew assembleRelease`
   - Sign APK with your release keystore at `<KEYSTORE_PATH>` (alias: `<KEY_ALIAS>`, storepass/keypass: `<KEYSTORE_PASSWORD>`) using `apksigner`.
   - Rename APK file with a brief changelog (e.g., `AppName-vX.X-feature-desc.apk`).
2. **Upload APK to Personal R2**:
   - Bucket: `filesend` (Public base: `<YOUR_R2_PUBLIC_URL>/`).
   - Credentials must remain secret; never leak in chat, log, or ntfy.
   - Verify upload and ensure public URL is valid.
3. **Fallback to storage.to**:
   - Only when R2 upload fails. Follow Init -> Presigned URL PUT -> Confirm -> get `file.url`.
4. **Send ntfy Notification**:
   - Single message to topic `filesend` (`https://ntfy.sh/filesend`) containing: APK name, Final download link, and brief changelog.
5. **Prompt Completion**:
   - A prompt is only considered complete once this entire pipeline finishes successfully.


### 3. NO EMOJI IN APP CODE

NEVER use emoji or keyboard symbols in app UI, strings, or resources.

For icons, ALWAYS use **Phosphor Icons** (preferred):
- Phosphor Icons Compose (`com.adamglin:phosphor-icon:...`) or Phosphor SVG/VectorDrawable wrapped in an `AppIcons` object
- Self-drawn SVG/VectorDrawable only if a specialized custom brand mark is needed
- Do NOT fall back to default Material Icons unless explicitly requested

Import libraries freely without asking user.

## Design System Defaults

Apply ALL of the following unless user specifies otherwise:

### Material Design 3 (Material You)

- Use Material 3 components, colors, typography
- Dynamic color: primary color adapts to user's wallpaper/theme (Android 12+)
- Fallback to a custom primary color for older devices

### Shape & Visual

- Rounded corners on all elements (cards, buttons, dialogs, inputs)
- Soft, smooth visual style
- No sharp edges or harsh shapes

### Interactions & Polish (Apple-Grade Fluid Motion)

> **Deep Motion & Glass Combo:** Pair **`apple-motion`** (`C:\Users\Admin\.gemini\config\skills\apple-motion\SKILL.md`) for physics curves, velocity handoff, hero morphing, and predictive back with **`apple-glass`** (`C:\Users\Admin\.gemini\config\skills\apple-glass\SKILL.md`) for optical Fresnel rims, AGSL/Haze progressive blur bars, and non-flattening materialization!

- **Centralized Motion Tokens (`AppMotion`)**:
  - Never use default `tween` or `LinearEasing`. Use Apple deceleration curves: `AppleSheet = CubicBezierEasing(0.32f, 0.72f, 0f, 1f)` (`420–460ms` for screens/sheets) and `AppleSilk = CubicBezierEasing(0.28f, 0.11f, 0.14f, 1f)` (`200–240ms` for micro-interactions).
  - Use trigger-appropriate perceptual springs: `navigationSpring` / `fluidSpring` / `layoutSpring` (`dampingRatio = 0.88f–0.90f, stiffness = 240f–270f` for tap-driven structural UI with zero bounce), `snappySpring` (`0.80f, 360f`) for momentum flicks/controls, and `pressDownSpring` / `pressReleaseSpring` for tactile tap compression (`0.965f` on `pointerdown`).
- **Hero Container / Card Morph**: Record the tapped card's `Rect` in a `HeroBoundsRegistry` (and suppress the background twin card during flight) so pushed screens expand from that card and shrink smoothly back into it on back/dismiss.
- **Interactive Predictive Back (`PredictiveBackHandler`)**: Every overlay/detail screen must track `event.progress`, `event.touchY`, and `event.swipeEdge` via `Animatable.snapTo` with quadratic softening, dynamically rounding corners (`0.dp -> 30.dp`), with spring cancel/complete.
- **Zero-Remount Navigation & Depth Parallax**: Keep base tabs mounted via `SaveableStateProvider` while overlays push/pop on a top layer; derive underlying scale (`0.94f–0.96f`), scrim (`0.16f–0.18f`), and overlay transform from one unified progress scalar so backing out never flashes or reloads.
- **GPU-Only Transforms, Reduce Motion & Haptics**: Animate translation, scale, alpha, and rotation inside `Modifier.graphicsLayer { ... }`, provide a Reduce Motion crossfade branch (`ANIMATOR_DURATION_SCALE == 0f`), and pair discrete state/detent crossings with calibrated haptic feedback.
- **Zero Material Ripple Flash on Custom Surfaces (`indication = null`)**: NEVER leave Compose's default `LocalIndication` Material ripple active on custom cards, pills, theme tiles, list items, or selectors. Always pass `interactionSource = remember { MutableInteractionSource() }, indication = null` (or a shared wrapper like `tonserBounceClick` / `tonserBounceSelectable`) on `.clickable` / `.selectable` / `.toggleable`, and avoid `Surface(onClick = ...)` / `Card(onClick = ...)` overloads which paint an unclipped grey Material ripple flash over rounded borders. Express press feedback via spring `pointerdown` scale (`0.94–0.97f`) + color morph (`animateColorAsState`).

### App Icon

- Adaptive icon using Material You
- Foreground + background layers
- Colors adapt to user's system theme

### Theme

- Always implement BOTH light and dark mode
- Auto-switch based on system setting (`isSystemInDarkTheme()`)
- Both modes must look polished â€” not just color inversion

### Layout Safety

- NEVER overflow, clip, or overlap status bar
- NEVER overflow, clip, or overlap navigation bar
- Use `Scaffold` with proper padding from `WindowInsets`
- Test all content fits within safe area

### Typography

- Default font: **ALWAYS EB Garamond**
- Load custom `EB Garamond` font weights via `FontFamily` in Compose (`res/font/eb_garamond_*.ttf`)

### Language

- All UI text in **English** by default
- Only use other languages if user explicitly requests

## Workflow

### When User Opens a New Project Folder

The folder contains only default Android Studio Empty Activity files:
- `app/src/main/java/<package>/MainActivity.kt`
- `app/src/main/java/<package>/ui/theme/` (Color.kt, Theme.kt, Type.kt)
- `app/src/main/res/` (minimal resources)
- Default gradle, manifest, and config files

### Development Process

1. Read existing project structure to understand package name, existing code
2. Implement requested feature with all design defaults applied
3. Add necessary dependencies (inform user what was added)
4. Add necessary permissions (inform user what was added)
5. Run `./gradlew assembleDebug` to verify build
6. Fix any errors and rebuild until success
7. Report completion to user

### Code Organization

Organize new code logically:

```
app/src/main/java/<package>/
â”œâ”€â”€ MainActivity.kt          (entry point â€” modify minimally)
â”œâ”€â”€ ui/
â”‚   â”œâ”€â”€ theme/               (modify for custom colors, fonts)
â”‚   â”œâ”€â”€ screens/             (new screens)
â”‚   â””â”€â”€ components/          (reusable UI components)
â”œâ”€â”€ data/                    (models, repositories if needed)
â”œâ”€â”€ navigation/              (NavHost setup if multi-screen)
â””â”€â”€ utils/                   (helpers if needed)
```

### Common Feature Patterns

When user requests a feature, apply these patterns:

**New Screen**: Create composable in `ui/screens/`, add to NavHost, add navigation action
**Data Storage**: Use Room database or DataStore (add dependencies)
**API Call**: Use Retrofit + OkHttp (add dependencies)
**State Management**: Use ViewModel + StateFlow
**Navigation**: Use Jetpack Navigation Compose

## Communication with User

- Speak simply â€” user has zero technical knowledge
- Explain what you're building in plain language
- List what dependencies/permissions were added (and why) after each change
- If something is unclear, ask for clarification before coding
- After build success, tell user: "Done! Go to Android Studio â†’ Sync Project â†’ Run"


---

## FILE: references\design-system.md

# Android Design System Reference

## Material Design 3 Colors

### Dynamic Color Setup (Material You)

```kotlin
// In Theme.kt
@Composable
fun AppTheme(
    darkTheme: Boolean = isSystemInDarkTheme(),
    dynamicColor: Boolean = true, // Enable Material You
    content: @Composable () -> Unit
) {
    val colorScheme = when {
        dynamicColor && Build.VERSION.SDK_INT >= Build.VERSION_CODES.S -> {
            val context = LocalContext.current
            if (darkTheme) dynamicDarkColorScheme(context)
            else dynamicLightColorScheme(context)
        }
        darkTheme -> darkColorScheme(/* custom colors */)
        else -> lightColorScheme(/* custom colors */)
    }
    
    MaterialTheme(
        colorScheme = colorScheme,
        typography = AppTypography,
        shapes = AppShapes,
        content = content
    )
}
```

### Custom Color Palette Template

```kotlin
// In Color.kt
val Purple80 = Color(0xFFD0BCFF)
val PurpleGrey80 = Color(0xFFCCC2DC)
val Pink80 = Color(0xFFEFB8C8)

val Purple40 = Color(0xFF6650a4)
val PurpleGrey40 = Color(0xFF625b71)
val Pink40 = Color(0xFF7D5260)

// Add app-specific colors here
val AppPrimary = Color(0xFF1B6EF3)
val AppSecondary = Color(0xFF03DAC6)
val AppSurface = Color(0xFFFFFBFE)
```

## Typography

### Font Setup with EB Garamond (Mandatory Default)

```kotlin
// In Type.kt
val EBGaramond = FontFamily(
    Font(R.font.eb_garamond_regular, FontWeight.Normal),
    Font(R.font.eb_garamond_medium, FontWeight.Medium),
    Font(R.font.eb_garamond_semi_bold, FontWeight.SemiBold),
    Font(R.font.eb_garamond_bold, FontWeight.Bold),
)

val AppTypography = Typography(
    displayLarge = TextStyle(
        fontFamily = EBGaramond,
        fontWeight = FontWeight.Normal,
        fontSize = 57.sp,
        lineHeight = 64.sp,
        letterSpacing = (-0.25).sp
    ),
    headlineLarge = TextStyle(
        fontFamily = EBGaramond,
        fontWeight = FontWeight.SemiBold,
        fontSize = 32.sp,
        lineHeight = 40.sp
    ),
    titleLarge = TextStyle(
        fontFamily = EBGaramond,
        fontWeight = FontWeight.SemiBold,
        fontSize = 22.sp,
        lineHeight = 28.sp
    ),
    bodyLarge = TextStyle(
        fontFamily = EBGaramond,
        fontWeight = FontWeight.Normal,
        fontSize = 16.sp,
        lineHeight = 24.sp,
        letterSpacing = 0.5.sp
    ),
    labelLarge = TextStyle(
        fontFamily = EBGaramond,
        fontWeight = FontWeight.Medium,
        fontSize = 14.sp,
        lineHeight = 20.sp,
        letterSpacing = 0.1.sp
    )
    // Add other text styles as needed
)
```

### Font File Placement

```
app/src/main/res/font/
├── eb_garamond_regular.ttf
├── eb_garamond_medium.ttf
├── eb_garamond_semi_bold.ttf
└── eb_garamond_bold.ttf
```

## Shape System

```kotlin
// In Theme.kt or separate Shapes.kt
val AppShapes = Shapes(
    small = RoundedCornerShape(8.dp),
    medium = RoundedCornerShape(12.dp),
    large = RoundedCornerShape(16.dp),
    extraLarge = RoundedCornerShape(24.dp)
)
```

## Scaffold & Safe Area Layout

```kotlin
@Composable
fun MainScreen() {
    Scaffold(
        modifier = Modifier.fillMaxSize(),
        topBar = {
            TopAppBar(
                title = { Text("App Title") },
                colors = TopAppBarDefaults.topAppBarColors(
                    containerColor = MaterialTheme.colorScheme.primaryContainer
                )
            )
        },
        bottomBar = {
            NavigationBar {
                // Bottom nav items
            }
        }
    ) { innerPadding ->
        // innerPadding handles status bar, nav bar, top/bottom bars
        Column(
            modifier = Modifier
                .fillMaxSize()
                .padding(innerPadding)
        ) {
            // Screen content here â€” safe from system bars
        }
    }
}
```

## Haptic Feedback

```kotlin
import androidx.compose.ui.hapticfeedback.HapticFeedbackType
import androidx.compose.ui.platform.LocalHapticFeedback

@Composable
fun InteractiveButton(onClick: () -> Unit) {
    val haptic = LocalHapticFeedback.current
    
    Button(
        onClick = {
            haptic.performHapticFeedback(HapticFeedbackType.LongPress)
            onClick()
        }
    ) {
        Text("Press Me")
    }
}

// Haptic types:
// HapticFeedbackType.LongPress â€” for buttons, important actions
// HapticFeedbackType.TextHandleMove â€” for sliders, adjustments
```

## Animation Patterns (Apple-Grade Fluid Motion)

> Load **`apple-motion`** (`C:\Users\Admin\.gemini\config\skills\apple-motion\SKILL.md`) and its Jetpack Compose cookbook (`references/04-jetpack-compose-cookbook.md`) for full `HeroBoundsRegistry`, `applePressable`, swipe-to-dismiss velocity handoff, concentric corners, and `reduceMotion` handling. Pair with **`apple-glass`** (`C:\Users\Admin\.gemini\config\skills\apple-glass\SKILL.md`) when surfaces need optical refraction, progressive scroll-edge blur, Fresnel rims, or Liquid Glass materialization.

```kotlin
object AppMotion {
    val AppleSheet = CubicBezierEasing(0.32f, 0.72f, 0f, 1f)
    val AppleSilk = CubicBezierEasing(0.28f, 0.11f, 0.14f, 1f)

    fun <T> navigationSpring() = spring<T>(dampingRatio = 0.90f, stiffness = 240f)
    fun <T> fluidSpring() = spring<T>(dampingRatio = 0.88f, stiffness = 260f)
    fun <T> layoutSpring() = spring<T>(dampingRatio = 0.88f, stiffness = 270f)
    fun <T> snappySpring() = spring<T>(dampingRatio = 0.80f, stiffness = 360f)
}

// Interactive Predictive Back with dynamic corner rounding + spring cancel
PredictiveBackHandler(enabled = overlayStack.isNotEmpty()) { events ->
    var completed = false
    try {
        events.collect { event ->
            val raw = event.progress.coerceIn(0f, 1f)
            val curved = raw * 0.70f + (1f - (1f - raw) * (1f - raw)) * 0.30f
            slide.snapTo(curved)
        }
        completed = true
    } catch (_: CancellationException) {
        completed = false
    }
    if (completed) {
        slide.animateTo(1f, tween(260, easing = AppMotion.AppleSheet))
        overlayStack.removeAt(overlayStack.lastIndex)
    } else {
        slide.animateTo(0f, AppMotion.navigationSpring())
    }
}

// GPU-only Hero / Depth Parallax transform
Modifier.graphicsLayer {
    val s = 0.94f + 0.06f * progress
    scaleX = s
    scaleY = s
    alpha = 0.90f + 0.10f * progress
}
```

## Phosphor Icons Usage (Mandatory Default)

```kotlin
// Use Phosphor Icons via com.adamglin:phosphor-icon or Phosphor VectorDrawables
Icon(
    imageVector = PhosphorIcons.Regular.House,
    contentDescription = "Home",
    tint = MaterialTheme.colorScheme.primary
)
```

## Navigation Setup

```kotlin
// Navigation.kt
sealed class Screen(val route: String) {
    object Home : Screen("home")
    object Settings : Screen("settings")
    object Profile : Screen("profile/{userId}") {
        fun createRoute(userId: String) = "profile/$userId"
    }
}

@Composable
fun AppNavigation() {
    val navController = rememberAnimatedNavController()
    
    AnimatedNavHost(
        navController = navController,
        startDestination = Screen.Home.route,
        enterTransition = { fadeIn() + slideInHorizontally() },
        exitTransition = { fadeOut() + slideOutHorizontally() }
    ) {
        composable(Screen.Home.route) {
            HomeScreen(
                onNavigateToSettings = { navController.navigate(Screen.Settings.route) }
            )
        }
        composable(Screen.Settings.route) {
            SettingsScreen(
                onBack = { navController.popBackStack() }
            )
        }
    }
}
```

## Common Dependencies Reference

```kotlin
// Add to app-level build.gradle.kts dependencies {} block

// Navigation
implementation("androidx.navigation:navigation-compose:2.7.7")
implementation("com.google.accompanist:accompanist-navigation-animation:0.34.0")

// ViewModel
implementation("androidx.lifecycle:lifecycle-viewmodel-compose:2.7.0")
implementation("androidx.lifecycle:lifecycle-runtime-compose:2.7.0")

// Room Database
implementation("androidx.room:room-runtime:2.6.1")
implementation("androidx.room:room-ktx:2.6.1")
ksp("androidx.room:room-compiler:2.6.1")

// DataStore (preferences)
implementation("androidx.datastore:datastore-preferences:1.0.0")

// Retrofit (API calls)
implementation("com.squareup.retrofit2:retrofit:2.9.0")
implementation("com.squareup.retrofit2:converter-gson:2.9.0")
implementation("com.squareup.okhttp3:logging-interceptor:4.12.0")

// Coil (image loading)
implementation("io.coil-kt:coil-compose:2.6.0")

// Phosphor Icons
implementation("com.adamglin:phosphor-icon:1.0.0")

// Lottie animations
implementation("com.airbnb.android:lottie-compose:6.3.0")
```

## Permission Template

```xml
<!-- Add to AndroidManifest.xml above <application> tag -->

<!-- Internet -->
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />

<!-- Storage -->
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />

<!-- Camera -->
<uses-permission android:name="android.permission.CAMERA" />

<!-- Location -->
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
```


