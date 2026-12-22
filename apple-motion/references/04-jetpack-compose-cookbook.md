# Jetpack Compose Apple Motion Cookbook

Production-tested Kotlin & Jetpack Compose patterns delivering iOS-grade deceleration tails, interruptible springs, zero-remount depth parallax, hero bounds morphing, interactive `PredictiveBackHandler`, GPU-only transforms, and calibrated haptics.

---

## 1. Centralized Motion Token System (`AppMotion.kt`)

Keep every easing curve, spring, and transition transform in one shared file. Never scatter `tween(300)` or `LinearEasing` magic numbers across screens.

```kotlin
package com.example.app.ui.theme

import androidx.compose.animation.*
import androidx.compose.animation.core.*
import androidx.compose.runtime.*
import androidx.compose.ui.Modifier
import androidx.compose.ui.composed
import androidx.compose.ui.graphics.graphicsLayer
import androidx.compose.ui.unit.IntOffset
import androidx.compose.ui.unit.IntSize
import kotlinx.coroutines.delay

object AppMotion {
    // Canonical Apple cubic-bezier deceleration curves
    val AppleSheet = CubicBezierEasing(0.32f, 0.72f, 0f, 1f)
    val AppleSilk = CubicBezierEasing(0.28f, 0.11f, 0.14f, 1f)
    val AppleEaseOut = CubicBezierEasing(0.23f, 1f, 0.32f, 1f)
    val AppleEase = CubicBezierEasing(0.25f, 0.1f, 0.25f, 1f)

    // Calibrated duration tokens (ms)
    const val Screen = 460
    const val ScreenPop = 420
    const val Tab = 360
    const val Sheet = 440
    const val Content = 380
    const val Fast = 240
    const val Micro = 200

    // Perceptual springs converted from Apple (response, dampingRatio)
    // See 01-physics-and-curves.md for exact formulas
    fun <T> navigationSpring() = spring<T>(dampingRatio = 0.90f, stiffness = 240f)
    fun <T> fluidSpring() = spring<T>(dampingRatio = 0.88f, stiffness = 260f)
    fun <T> layoutSpring() = spring<T>(dampingRatio = 0.88f, stiffness = 270f)
    fun <T> gentleSpring() = spring<T>(dampingRatio = 0.92f, stiffness = 210f)
    fun <T> snappySpring() = spring<T>(dampingRatio = 0.80f, stiffness = 360f)
    fun <T> pressDownSpring() = spring<T>(dampingRatio = 0.86f, stiffness = 420f)
    fun <T> pressReleaseSpring() = spring<T>(dampingRatio = 0.68f, stiffness = 300f)
    fun <T> softPopSpring() = spring<T>(dampingRatio = 0.72f, stiffness = 380f)
    fun <T> bouncySpring() = spring<T>(dampingRatio = 0.65f, stiffness = 320f)

    // Integer / pixel & size variants for AnimatedContent / SizeTransform
    fun floatLayoutSpring() = spring<Float>(dampingRatio = 0.88f, stiffness = 270f)
    fun intOffsetFluidSpring() = spring<IntOffset>(dampingRatio = 0.88f, stiffness = 260f)
    fun intSizeLayoutSpring() = spring<IntSize>(dampingRatio = 0.88f, stiffness = 270f)

    // Peer tab switch: subtle cross-dissolve + quiet vertical breath (never slides like stack push)
    fun tabTransform(): ContentTransform {
        val enter = fadeIn(tween(Tab, easing = AppleSilk)) +
            slideInVertically(tween(Tab, easing = AppleSheet)) { (it * 0.025f).toInt() }
        val exit = fadeOut(tween(Micro, easing = AppleEase))
        return enter togetherWith exit
    }

    // In-place sibling section switch (sub-tabs, segments, filters)
    fun sectionTransform(): ContentTransform {
        val enter = fadeIn(tween(Content, easing = AppleSilk)) +
            scaleIn(
                animationSpec = tween(Content, easing = AppleSheet),
                initialScale = 0.975f
            )
        val exit = fadeOut(tween(Fast, easing = AppleEase))
        return enter togetherWith exit
    }

    // Quiet content swap (card inner states, loaders -> data)
    fun softCrossDissolve(): ContentTransform =
        fadeIn(tween(Content, easing = AppleSilk)) togetherWith
            fadeOut(tween(Fast, easing = AppleEase))

    // Accordion / expandable drawer block (no bounce)
    val softExpandEnter: EnterTransition =
        expandVertically(animationSpec = tween(320, easing = AppleSheet)) +
            fadeIn(tween(300, easing = AppleSilk))

    val softExpandExit: ExitTransition =
        shrinkVertically(animationSpec = tween(240, easing = AppleSilk)) +
            fadeOut(tween(180, easing = AppleEase))

    // Floating dock / pill / FAB reveal (scaled >= 0.94, never 0)
    val floatingBarEnter: EnterTransition =
        slideInVertically(tween(Sheet, easing = AppleSheet)) { it / 2 } +
            fadeIn(tween(320, easing = AppleSilk)) +
            scaleIn(tween(Sheet, easing = AppleSheet), initialScale = 0.94f)

    val floatingBarExit: ExitTransition =
        slideOutVertically(tween(300, easing = AppleSilk)) { it / 2 } +
            fadeOut(tween(220, easing = AppleEase)) +
            scaleOut(tween(300, easing = AppleSilk), targetScale = 0.95f)
}

/**
 * Staggered wave entrance capped at 5 items so long lists stay responsive.
 * Animates exclusively inside graphicsLayer (zero layout pass per frame).
 */
fun Modifier.appleEntrance(
    index: Int = 0,
    stepDelayMs: Int = 42,
    translationYFromPx: Float = 28f,
    reduceMotion: Boolean = false
): Modifier = composed {
    if (reduceMotion) return@composed this

    var visible by remember { mutableStateOf(false) }
    val clampedDelay = (index.coerceIn(0, 5) * stepDelayMs)

    LaunchedEffect(Unit) {
        if (clampedDelay > 0) delay(clampedDelay.toLong())
        visible = true
    }

    val alpha by animateFloatAsState(
        targetValue = if (visible) 1f else 0f,
        animationSpec = tween(AppMotion.Content, easing = AppMotion.AppleSilk),
        label = "entrance_alpha"
    )
    val offsetY by animateFloatAsState(
        targetValue = if (visible) 0f else translationYFromPx,
        animationSpec = tween(AppMotion.Content, easing = AppMotion.AppleSheet),
        label = "entrance_ty"
    )
    val scale by animateFloatAsState(
        targetValue = if (visible) 1f else 0.975f,
        animationSpec = tween(AppMotion.Content, easing = AppMotion.AppleSheet),
        label = "entrance_scale"
    )

    graphicsLayer {
        this.alpha = alpha
        this.translationY = offsetY
        this.scaleX = scale
        this.scaleY = scale
    }
}
```

---

## 2. Physics Helpers (`projectOffset` & `rubberBand`)

Include exact WWDC18 formulas in `AppMotion` or `PhysicsHelpers.kt` for flicks, sheets, and overscroll:

```kotlin
fun projectOffset(velocityPxPerSec: Float, decelerationRate: Float = 0.998f): Float =
    (velocityPxPerSec / 1000f) * decelerationRate / (1f - decelerationRate)

fun rubberBand(overshoot: Float, dimension: Float, constant: Float = 0.55f): Float {
    if (dimension <= 0f) return 0f
    return (overshoot * dimension * constant) / (dimension + constant * kotlin.math.abs(overshoot))
}
```

---

## 3. HeroBoundsRegistry + Zero-Remount Layer Stack + Predictive Back

This architecture achieves the signature Apple App Store / iOS Photos continuity:
1. Base tabs live inside `SaveableStateProvider` (`Layer 0`) so scrolling, text inputs, and layout never reload or flash when returning.
2. Tapping a card records its window `Rect` (`HeroBoundsRegistry`), expands `Layer 1` directly out of that card, scales & dims `Layer 0` (`0.94f`, `0.16f` scrim), and supports finger-coupled `PredictiveBackHandler` with dynamic bezel corners (`0.dp -> 30.dp`) before shrinking cleanly back into the clicked card!

```kotlin
@Stable
class HeroBoundsRegistry {
    private val rects = mutableStateMapOf<String, Rect>()
    fun record(key: String, rect: Rect) { rects[key] = rect }
    operator fun get(key: String?): Rect? = if (key == null) null else rects[key]
}

val LocalHeroBounds = staticCompositionLocalOf<HeroBoundsRegistry> {
    error("LocalHeroBounds must be provided at root")
}

// Attach to every clickable card / row that opens a detail overlay:
fun Modifier.heroSource(key: String, registry: HeroBoundsRegistry): Modifier =
    this.onGloballyPositioned { coords ->
        if (coords.isAttached) {
            registry.record(key, coords.boundsInRoot())
        }
    }
```

### Root Host Implementation (`Layer 0 + Layer 1 + PredictiveBackHandler`)

```kotlin
@Composable
fun AppleLayeredNavigationHost(
    currentTab: String,
    overlayKey: String?,
    heroKey: String?,
    onDismissOverlay: () -> Unit,
    renderTab: @Composable (String) -> Unit,
    renderOverlay: @Composable (String) -> Unit
) {
    val heroBounds = LocalHeroBounds.current
    val density = LocalDensity.current
    val saveableHolder = rememberSaveableStateHolder()
    val haptic = LocalHapticFeedback.current
    val reduceMotion = rememberReduceMotion()

    // Frozen on overlay push so return always aims at the clicked slot
    val activeHeroRect = remember(overlayKey, heroKey) {
        if (overlayKey != null) heroBounds[heroKey] else null
    }

    // Unified reveal progress: 0f = resting on Layer 0, 1f = overlay fully expanded
    // During PredictiveBack, dismissProgress drives reveal = 1f - dismissProgress
    val dismissProgress = remember { Animatable(0f) }
    var swipeEdge by remember { mutableIntStateOf(BackEventCompat.EDGE_LEFT) }
    var startTouchY by remember { mutableFloatStateOf(0f) }
    var currentTouchY by remember { mutableFloatStateOf(0f) }
    var isPeeling by remember { mutableStateOf(false) }

    LaunchedEffect(overlayKey) {
        if (overlayKey != null) {
            dismissProgress.snapTo(1f)
            dismissProgress.animateTo(
                targetValue = 0f,
                animationSpec = if (reduceMotion) tween(160) else AppMotion.navigationSpring()
            )
        }
    }

    // Layer 0 + Layer 1 stay in one shared coordinate box
    BoxWithConstraints(modifier = Modifier.fillMaxSize()) {
        val rootW = with(density) { maxWidth.toPx() }
        val rootH = with(density) { maxHeight.toPx() }

        // LAYER 0: Zero-remount base tabs + depth parallax + optical scrim
        val overlayVisible = overlayKey != null
        val reveal = if (overlayVisible) (1f - dismissProgress.value).coerceIn(0f, 1f) else 0f

        Box(
            modifier = Modifier
                .fillMaxSize()
                .graphicsLayer {
                    val depthScale = if (reduceMotion) 1f else 1f - 0.06f * reveal
                    scaleX = depthScale
                    scaleY = depthScale
                    alpha = 1f - 0.10f * reveal
                }
        ) {
            AnimatedContent(
                targetState = currentTab,
                transitionSpec = { AppMotion.tabTransform() },
                label = "root_tabs"
            ) { tab ->
                saveableHolder.SaveableStateProvider(tab) {
                    renderTab(tab)
                }
            }

            if (reveal > 0.001f) {
                Box(
                    Modifier
                        .fillMaxSize()
                        .background(Color.Black.copy(alpha = 0.18f * reveal))
                )
            }
        }

        // LAYER 1: Detail overlay with Hero Bounds Morph + Predictive Back Peel
        if (overlayKey != null) {
            PredictiveBackHandler(enabled = true) { events ->
                var committed = false
                isPeeling = true
                var capturedStart = false
                try {
                    events.collect { event ->
                        val raw = event.progress.coerceIn(0f, 1f)
                        val curved = raw * 0.70f + (1f - (1f - raw) * (1f - raw)) * 0.30f
                        swipeEdge = event.swipeEdge
                        if (!capturedStart) {
                            startTouchY = event.touchY
                            capturedStart = true
                            haptic.performHapticFeedback(HapticFeedbackType.TextHandleMove)
                        }
                        currentTouchY = event.touchY
                        dismissProgress.snapTo(curved)
                    }
                    committed = true
                } catch (_: CancellationException) {
                    committed = false
                } finally {
                    isPeeling = false
                }

                if (committed) {
                    val spec: AnimationSpec<Float> = if (reduceMotion) {
                        tween(140)
                    } else if (activeHeroRect != null) {
                        AppMotion.navigationSpring()
                    } else {
                        tween(260, easing = AppMotion.AppleSheet)
                    }
                    dismissProgress.animateTo(1f, spec)
                    onDismissOverlay()
                } else {
                    dismissProgress.animateTo(0f, AppMotion.navigationSpring())
                }
            }

            val pReveal = (1f - dismissProgress.value).coerceIn(0f, 1f)
            val cornerDp = if (reduceMotion) 0.dp else {
                when {
                    activeHeroRect != null -> ((1f - pReveal) * 24f + if (isPeeling) dismissProgress.value * 30f else 0f).coerceIn(0f, 30f).dp
                    isPeeling || dismissProgress.value > 0.001f -> (dismissProgress.value * 30f).dp
                    else -> 0.dp
                }
            }

            Surface(
                shape = RoundedCornerShape(cornerDp),
                shadowElevation = if (dismissProgress.value > 0.01f) 14.dp else 0.dp,
                modifier = Modifier
                    .fillMaxSize()
                    .graphicsLayer {
                        if (reduceMotion) {
                            alpha = pReveal
                            return@graphicsLayer
                        }
                        if (activeHeroRect != null) {
                            // Hero Morph back into clicked card bounds
                            val minScale = (activeHeroRect.width / rootW).coerceIn(0.20f, 0.88f)
                            val s = minScale + (1f - minScale) * pReveal
                            val peelBonusScale = if (isPeeling) 1f - 0.06f * dismissProgress.value else 1f
                            scaleX = s * peelBonusScale
                            scaleY = s * peelBonusScale
                            translationX = (activeHeroRect.center.x - rootW / 2f) * (1f - pReveal)
                            translationY = (activeHeroRect.center.y - rootH / 2f) * (1f - pReveal)
                            alpha = (pReveal / 0.18f).coerceIn(0f, 1f)
                        } else {
                            // Edge-peel card physics with vertical touchY tracking
                            val d = dismissProgress.value
                            val s = 1f - 0.14f * d
                            val edgeDir = if (swipeEdge == BackEventCompat.EDGE_LEFT) 1f else -1f
                            val deltaY = ((currentTouchY - startTouchY) * 0.08f).coerceIn(-16.dp.toPx(), 16.dp.toPx())
                            scaleX = s
                            scaleY = s
                            translationX = edgeDir * 28.dp.toPx() * d
                            translationY = deltaY * d
                            rotationZ = edgeDir * (deltaY / 16.dp.toPx()) * 0.9f * d
                            alpha = (1f - (d - 0.72f).coerceAtLeast(0f) / 0.28f).coerceIn(0f, 1f)
                        }
                    }
            ) {
                renderOverlay(overlayKey)
            }
        }
    }
}
```

---

## 4. Compose 1.7+ Native `SharedTransitionLayout`

For screen sections or parent-child cards inside the same navigation tree, Compose 1.7+ provides `SharedTransitionLayout` + `sharedBounds` / `sharedElement`:
- Always attach an Apple spring (`dampingRatio = 0.85–0.90f, stiffness = 240–300f`) inside `boundsTransform`.
- Choose **`ResizeMode.scaleToBounds()`** for photographic media or complex header cards so interior layouts don't jitter reflowing every frame; use **`RemeasureToBounds`** only when multi-line text genuinely needs dynamic reflow.

```kotlin
val appleBoundsTransform = BoundsTransform { _, _ ->
    spring(dampingRatio = 0.86f, stiffness = 280f)
}
```

---

## 5. Tactile Press Feedback Modifier (`Modifier.applePressable`)

Immediate compression on `ACTION_DOWN`, spring rebound on release (`pressReleaseSpring`), automatic cancel if finger drags out, plus synchronized haptic:

```kotlin
fun Modifier.applePressable(
    pressedScale: Float = 0.965f,
    enableHaptic: Boolean = true,
    onClick: () -> Unit
): Modifier = composed {
    val haptic = LocalHapticFeedback.current
    val interactionSource = remember { MutableInteractionSource() }
    val isPressed by interactionSource.collectIsPressedAsState()

    val scale by animateFloatAsState(
        targetValue = if (isPressed) pressedScale else 1f,
        animationSpec = if (isPressed) AppMotion.pressDownSpring() else AppMotion.pressReleaseSpring(),
        label = "press_scale"
    )

    this
        .graphicsLayer {
            scaleX = scale
            scaleY = scale
        }
        .clickable(
            interactionSource = interactionSource,
            indication = null, // Replace loud ripple with subtle physical compression
            onClick = {
                if (enableHaptic) haptic.performHapticFeedback(HapticFeedbackType.TextHandleMove)
                onClick()
            }
        )
}
```

---

## 6. Interactive Swipe-to-Dismiss Card / Sheet (Velocity Handoff + Projection)

Tracks 1:1 with finger, applies `rubberBand` past the upper resting limit, projects flick momentum (`projectOffset`), and hands release velocity straight into `Animatable.animateTo`:

```kotlin
@Composable
fun AppleSwipeableSheetContainer(
    onDismiss: () -> Unit,
    content: @Composable () -> Unit
) {
    val offsetY = remember { Animatable(0f) }
    val scope = rememberCoroutineScope()
    val velocityTracker = remember { VelocityTracker() }

    BoxWithConstraints(Modifier.fillMaxSize()) {
        val heightPx = constraints.maxHeight.toFloat().coerceAtLeast(1f)
        Box(
            modifier = Modifier
                .fillMaxSize()
                .graphicsLayer { translationY = offsetY.value }
                .pointerInput(heightPx) {
                    detectVerticalDragGestures(
                        onDragStart = { velocityTracker.resetTracking() },
                        onVerticalDrag = { change, dragAmount ->
                            velocityTracker.addPosition(change.uptimeMillis, change.position)
                            change.consume()
                            val candidate = offsetY.value + dragAmount
                            val mapped = if (candidate < 0f) {
                                -rubberBand(-candidate, heightPx, 0.55f)
                            } else candidate
                            scope.launch { offsetY.snapTo(mapped) }
                        },
                        onDragEnd = {
                            val vy = velocityTracker.calculateVelocity().y
                            val projected = offsetY.value + projectOffset(vy, decelerationRate = 0.99f)
                            val shouldDismiss = projected > heightPx * 0.35f || vy > 1100f
                            scope.launch {
                                if (shouldDismiss) {
                                    offsetY.animateTo(
                                        targetValue = heightPx,
                                        initialVelocity = vy,
                                        animationSpec = spring(dampingRatio = 0.85f, stiffness = 300f)
                                    )
                                    onDismiss()
                                } else {
                                    offsetY.animateTo(
                                        targetValue = 0f,
                                        initialVelocity = vy,
                                        animationSpec = spring(dampingRatio = 0.80f, stiffness = 360f)
                                    )
                                }
                            }
                        },
                        onDragCancel = {
                            scope.launch { offsetY.animateTo(0f, AppMotion.navigationSpring()) }
                        }
                    )
                }
        ) {
            content()
        }
    }
}
```

---

## 7. Sliding Segmented Pill & Odometer Numerics

### Sliding Pill Indicator
Animate one pill indicator smoothly behind tab labels using `layoutSpring()` + a single crisp haptic tick on tab selection:

```kotlin
@Composable
fun <T> AppleSegmentedControl(
    options: List<T>,
    selected: T,
    label: (T) -> String,
    onSelect: (T) -> Unit
) {
    val selectedIndex = options.indexOf(selected).coerceAtLeast(0)
    val haptic = LocalHapticFeedback.current

    BoxWithConstraints(
        Modifier
            .fillMaxWidth()
            .clip(RoundedCornerShape(14.dp))
            .background(MaterialTheme.colorScheme.surfaceVariant.copy(alpha = 0.6f))
            .padding(4.dp)
    ) {
        val pillWidth = maxWidth / options.size.coerceAtLeast(1)
        val pillOffsetX by animateDpAsState(
            targetValue = pillWidth * selectedIndex,
            animationSpec = AppMotion.layoutSpring(),
            label = "pill_offset"
        )

        Box(
            Modifier
                .offset(x = pillOffsetX)
                .width(pillWidth)
                .height(36.dp)
                .clip(RoundedCornerShape(10.dp)) // Concentric: 14dp - 4dp padding = 10dp!
                .background(MaterialTheme.colorScheme.surface)
        )

        Row(Modifier.fillMaxWidth()) {
            options.forEach { item ->
                Box(
                    contentAlignment = Alignment.Center,
                    modifier = Modifier
                        .weight(1f)
                        .height(36.dp)
                        .clickable(
                            interactionSource = remember { MutableInteractionSource() },
                            indication = null
                        ) {
                            if (item != selected) {
                                haptic.performHapticFeedback(HapticFeedbackType.TextHandleMove)
                                onSelect(item)
                            }
                        }
                ) {
                    Text(label(item), maxLines = 1)
                }
            }
        }
    }
}
```

### Rolling Digital Counter (`tnum` + Directional Slide)
```kotlin
@Composable
fun AppleOdometerNumber(value: Int, style: TextStyle = MaterialTheme.typography.headlineMedium) {
    var previous by remember { mutableIntStateOf(value) }
    val dir = if (value >= previous) 1 else -1
    SideEffect { previous = value }

    AnimatedContent(
        targetState = value,
        transitionSpec = {
            (slideInVertically(tween(260, easing = AppMotion.AppleSheet)) { it * dir } +
                fadeIn(tween(200, easing = AppMotion.AppleSilk)))
                .togetherWith(
                    slideOutVertically(tween(220, easing = AppMotion.AppleSilk)) { -it * dir } +
                        fadeOut(tween(150, easing = AppMotion.AppleEase))
                ).using(SizeTransform(clip = false))
        },
        label = "odometer"
    ) { count ->
        Text(
            text = count.toString(),
            style = style.copy(fontFeatureSettings = "tnum")
        )
    }
}
```

---

## 8. Respecting Android Reduce Motion (`ANIMATOR_DURATION_SCALE`)

Always substitute spatial travel with short opacity crossfades when the user has disabled or minimized animations in system accessibility settings:

```kotlin
@Composable
fun rememberReduceMotion(): Boolean {
    val context = LocalContext.current
    return remember(context) {
        val scale = android.provider.Settings.Global.getFloat(
            context.contentResolver,
            android.provider.Settings.Global.ANIMATOR_DURATION_SCALE,
            1.0f
        )
        scale == 0f
    }
}
```
