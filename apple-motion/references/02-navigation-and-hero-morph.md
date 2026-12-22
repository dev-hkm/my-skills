# Navigation, Hero Morph, Signature Transitions & Interactive Back

This module focuses purely on **spatial continuity and screen-to-screen motion choreography** — explaining how Apple eliminates hard cuts, preserves mental map orientation, and builds App Store / Photos / SpringBoard / Dynamic Island caliber transitions.

---

## 1. The Spatial Continuity Principle

> "If something disappears one way, we expect it to emerge from where it came."

When a user opens a card, photo, item, or flow in an Apple app:
1. **Cause-and-Effect Vector:** The new screen expands smoothly out of the exact tapped element (Hero Bounds Morph / Matched Geometry) or slides cleanly along a coherent axis while receding the parent view backward in Z-depth.
2. **Living Underlay (No Unmount Blank Flash):** The underlying view remains live and stateful beneath the modal/detail layer, allowing continuous peeking during an interactive swipe-back or downward drag.
3. **Traceable Return:** Backing out reverses the geometric trajectory — dragging from the screen edge or pulling down on media shrinks the view cleanly *back into the card or grid tile you originally tapped*, dynamically rounding corners so nothing ever feels clipped or orphaned.

---

## 2. Zero-Remount Layered Navigation Architecture

Standard naive routers unmount Screen A as soon as Screen B finishes presenting. During an interactive back-swipe or quick pop, Screen A then has to re-compose, refetch, jump scroll position, or flash an empty frame.

### Required Architecture: Two-Tier Host (`Layer 0` + `Layer 1`)

- **Layer 0 (Base Tab / Root Hosts):**
  - Keep primary tab screens **mounted and state-preserved** (`SaveableStateProvider` in Jetpack Compose, persistent `NavigationStack`/`TabView` in SwiftUI, cached route containers on Web/Flutter).
  - Top-level sibling tabs swap in-place with a calm cross-dissolve + tiny vertical/scale breath (`tabTransform`) — **never** slide sibling tabs across horizontally as if one is a child of the other.
  - Never tear down Layer 0 when pushing a detail view onto Layer 1.
- **Layer 1 (Unified Push / Modal / Hero Overlay Stack):**
  - Renders active pushed detail screens and interactive sheets above Layer 0.
  - Exposes **one normalized scalar** `revealProgress ∈ [0f, 1f]` (`0f` = closed on Layer 0, `1f` = fully expanded on Layer 1; during dismiss swipe, `dismissProgress = 1f - revealProgress`).

### Synchronized Z-Depth Parallax + Scrim

Drive Layer 0's depth scale and backdrop scrim directly from the **same normalized scalar** controlling Layer 1 (never trigger a separate detached timer):

```
revealProgress = 1f - dismissProgress   // [0f .. 1f]

Layer 0 transform:
  scale = 1.0f - (0.04f .. 0.06f) * revealProgress   // settles smoothly at 0.94f..0.96f
  alpha = 1.0f - 0.10f * revealProgress              // subtle depth attenuation (0.90f..1.0f)

Scrim between Layer 0 & Layer 1:
  blackAlpha = 0.16f .. 0.32f * revealProgress       // clear visual separation
```

For classic iOS horizontal stack push (`UINavigationController` style):
- Instead of (or paired with) slight scale, the underlying screen translates backward at **parallax ratio $\approx 0.30$** (`translationX = -0.30f * width * revealProgress`) while the foreground screen slides in (`(1f - revealProgress) * width`) casting a subtle leading-edge vertical gradient shadow (`width ~16dp`, `alpha 0.0 -> 0.14`) so edges feel tactile.

---

## 3. Hero Bounds Morph (App Store Today Card / Home Screen Expand)

When tapping a card, tile, or icon to view its detail view, anchor motion to the real coordinates of that element.

### Reverse-Engineered Anatomy (App Store Today Card & SpringBoard Launch)

1. **Pre-Tap Press Compression:** On `pointerdown` / `ACTION_DOWN`, compress tapped card slightly (`scale -> 0.96–0.97`) with snappy damping (`pressDownSpring`).
2. **Duplicate Suppression During Flight:** Hide/blank the source card inside Layer 0's scroll list (`alpha = 0` while hero overlay is flying or open) so users never see a ghostly twin card sitting in the slot underneath!
3. **Register & Freeze Source `Rect`:** Store `Map<HeroKey, Rect>` in root/window coordinates via `HeroBoundsRegistry`. Capture `sourceRect` on tap; if scrolled offscreen when dismissed, fall back gracefully to bottom slide + scale fade (`0.96 -> 1.0`).
4. **Synchronized Geometry & Corner Radius Interpolation:**
   - **Transform over layout resize:** Calculate `minHeroScale = (sourceRect.width / rootWidth).coerceIn(0.18f, 0.85f)` and interpolate `scale = lerp(minHeroScale, 1f, p)`.
   - **Center Translation Arc:** Map center offset `((srcCx - rootW/2) * (1 - p), (srcCy - rootH/2) * (1 - p))` inside a GPU transform layer.
   - **Continuous Corner Radius:** Morph container clip radius smoothly from source card radius (e.g. `22dp`, or `22.37%` of icon width for app launches!) $\rightarrow$ full-screen `0dp` (or hardware bezel radius when peeling interactively `28–30dp`).
5. **Inner Content Choreography (Avoid Squish Artifacts):**
   - Full detail copy looks jittery if squished down inside a 40% card! Keep the card header/cover/gradient anchored from `p = 0` while cross-fading full detail body content softly over `p ∈ [0.20, 0.85]` (and fading body out early `dismiss ∈ [0, 0.45]` on the way back so shrinking reveals a clean card silhouette returning home!).
6. **Spring Calibration:**
   - Opening expand: `fluidSpring()` (`dampingRatio = 0.85–0.88f, stiffness = 240–260f`, equivalent `response ≈ 0.39–0.42s`) — assertive start, whisper-soft final settle.
   - Dismiss back to slot: slightly brisker `navigationSpring()` (`dampingRatio = 0.88–0.90f`) inheriting drag release velocity!

### Native SwiftUI iOS 18+ Zoom Navigation Preconditions
If building natively in SwiftUI iOS 18+ / UIKit iOS 18+ (`detailVC.preferredTransition = .zoom`), verify all **5 silent preconditions** (violating any one quietly falls back to a generic sideways push):
1. Destination lives inside `NavigationStack`, `NavigationSplitView`, `.sheet`, or `.fullScreenCover` (never legacy `NavigationView` or ad-hoc `ZStack`).
2. `.navigationTransition(.zoom(sourceID:in:))` sits on the **outermost** destination view.
3. `@Namespace` is declared in a **common ancestor** above both source and destination.
4. Source and destination IDs match in **exact Hashable value and concrete type**.
5. Source ID identifies the static **item** itself — **never** `selected?.id ?? ""` (which starts as `""` on tap and breaks the link!).

---

## 4. Signature Morph Choreographies (How Apple Coordinates Multi-Part Motion)

### A. Apple Photos Media Dismiss (2D Finger Drag + Thumbnail Return)
1. Dragging horizontally *and* vertically follows finger 1:1 (`tx = panX`, `ty = panY`) when `ty > 0` (dragging upward past rest applies **`rubberBand`** resistance with `c = 0.55`).
2. Scale shrinks gently proportional to vertical drag distance: `scale = (1f - (abs(panY) / screenHeight) * 0.45f).coerceAtLeast(0.55f)`.
3. Background grid reveal uses **non-linear delayed fade** (`scrimAlpha = (1f - (progress / 0.6f).coerceIn(0f, 1f)).pow(2)`) so peeking starts softly rather than exposing high-contrast grid lines at 2px pull.
4. On release: if `panY > dismissThreshold || velocityY > 950 px/s`, animate X and Y **with independent 1D springs** carrying `(velocityX, velocityY)` toward the source thumbnail `Rect` while morphing aspect/corner clip smoothly into place!

### B. Dynamic Island / Adaptive Pill Morphing (Changing Width *and* Height)
Morphing a compact pill (`120×36`) into an expanded detail module (`360×120`) fails if treated as one sloppy fade:
1. **Container Leads With Physics:** Animate width, height, and corner radius (`22dp -> 32dp`) together under one cohesive spring (`response: 0.35–0.38s, dampingFraction: 0.82–0.86`) with `overflow: hidden`.
2. **Stagger & Micro-Blur Content Handoff (Never Crossfade Two Dense Views Directly):**
   - Outgoing compact icons exit fast (`120–150ms`, `opacity -> 0`, slight `scale 1.0 -> 0.82`, optional `blur 0 -> 4px`).
   - Incoming expanded UI waits `~40–60ms` (or uses `mode="popLayout"` / asymmetric enter) sliding gently `+8dp -> 0` + `scale 0.94 -> 1.0` so interior elements never collide visually with shrinking/expanding boundaries.
3. **Bounce Rules Apply by Size:** Tiny pill transitions can carry subtle `damping = 0.80–0.82` for crisp mechanical snap; avoid bounce on tall full-width expansions.
4. **Dual-Item Split (`matchedGeometryEffect` / `layoutId`):** Keep persistent badge/waveform anchored to its identity across compact & expanded states while peripheral controls materialize around it.

---

## 5. Interactive Predictive Back & Edge Swipe Architecture

On Android 14+ (`PredictiveBackHandler`) and iOS edge swipe-back, exiting a screen should behave like **peeling a physical sheet of paper/card off the display**:

### Frame-by-Frame Edge Peel Mapping

When user swipes inward (`rawProgress ∈ [0f, 1f]`, knowing `swipeEdge` LEFT/RIGHT and finger `touchY`):

1. **Perceptual Softening Curve:**
   Smooth raw linear swipe near the start edge so initial peel feels supple instead of taut:
   $$c = 0.70 \cdot r + 0.30 \cdot \left(1 - (1 - r)^2\right)$$
2. **2D Finger-Coupled Offset & Micro-Tilt:**
   - **Horizontal shift:** Push overlay slightly opposite the pulled edge (`+24..32dp * c` if pulled from LEFT edge, `-24..32dp * c` from RIGHT edge).
   - **Vertical finger tracking:** Track vertical displacement from initial touch (`((touchY - startTouchY) * 0.08f).coerceIn(-16dp, +16dp)`) so lifting or lowering the finger tilts/floats the card realistically in your hand.
   - **Subtle rotational weight:** Keep under `±1.2°` max so it feels physical, never dizzying.
3. **Peel Scale & Dynamic Corner Bezel:**
   - Scale overlay smoothly inward from `1.0f -> 0.86f..0.88f` as $c \to 1$ (or blend linearly toward `heroRect` scale if returning to a hero slot!).
   - Dynamically round screen corners from **`0.dp` (flush full screen)** $\rightarrow$ **`28.dp..30.dp` (floating hardware-matched card)** as soon as `progress > 0.001f`.
4. **Release Outcome:**
   - **Cancelled (`CancellationException`):** Animate progress cleanly back to `0f` via **`navigationSpring()`** (`dampingRatio = 0.90f, stiffness = 240f`). Corners un-round to `0.dp` and Layer 0 scales softly back to `0.94f`.
   - **Committed:**
     - If `heroRect` exists: drive `heroMorphProgress` (`1f -> 0f`) with `AppleSheet` / `navigationSpring()` shrinking directly back into the exact source card!
     - Otherwise: finish horizontal/downward exit in **`260ms AppleSheet`** while Layer 0 rises smoothly to `1.0f`.

---

## 6. Asymmetric Forward/Back & Trigger-Anchored Overlays

- **Wizard / Step Flows (`custom` Direction):**
  - Forward shifts old left, brings new from right (`+110% -> 0%`); Back shifts old right, brings new from left (`-110% -> 0%`).
  - Always bind live direction at **exit trigger time** so clicking "Back" immediately after "Next" never exits in the wrong direction.
  - Use **calm `0.38s` spring (`bounce: 0`)** for multi-step card wizards, or compact `12px` horizontal shift + `4px` micro-blur for small modal forms so eyes stay calm.
- **Trigger-Anchored Menus, Popovers & Tooltips:**
  - Always anchor **`transformOrigin`** to the clicked trigger button/corner (`TopEnd`, `BottomStart`, `var(--transform-origin)`) — **never center** (only centered alert dialogs stay centered!).
  - Scale from **`0.90–0.95` + `opacity: 0`** over **`160–220ms AppleEaseOut`** (`125ms` for tooltips).
  - **Neighbor Instant-Tooltip Rule (Apple Desktop / High-Craft Web):** Once *one* tooltip is already open on a toolbar, hovering neighboring buttons skips delay and animates in **`0ms`**, eliminating tedious repeated fades while scanning tools!
