# Motion Audit, Anti-Patterns & Craft Verification

A brutal diagnostic rubric synthesized from Emil Kowalski (`review-animations`, `improve-animations`, `animation-performance`), `apple-motion-feel`, Dan Saffer (`microinteractions`), and native Apple HIG guidelines.

---

## 1. The 12 Deadly Non-Apple Sins

Every single item below breaks Apple's illusion of lightness, continuity, and physical trust:

| # | Anti-Pattern | Why It Breaks the Illusion | Apple Fix |
|---|---|---|---|
| 1 | **`LinearEasing` / `ease-in` on UI** | Zero-slope start creates input lag during the exact first `80ms` the user watches; linear ends feel like hitting a brick wall. | Use `AppleSheet (0.32, 0.72, 0, 1)`, `AppleEaseOut (0.23, 1, 0.32, 1)`, or an interruptible spring. |
| 2 | **`scale(0)` on Popovers / Cards** | Nothing in physical reality emerges out of an infinitely small `0px` point. | Scale from `0.90–0.96` + `opacity: 0`. |
| 3 | **Centered `transformOrigin` on Dropdowns** | Disconnected from the button clicked — breaks spatial cause-and-effect. | Anchor `transformOrigin` directly at the tapped trigger (`var(--transform-origin)`, `TopEnd`, etc.). *(Modals exempt.)* |
| 4 | **`@keyframes` / Fixed Timers on Rapid UI** | Keyframes restart at `0%` when re-triggered; fixed timers drop gesture velocity on reversal. | Use transitions or stateful springs (`Animatable`, Motion spring, SwiftUI spring) reading live presentation value. |
| 5 | **Bouncy `damping <= 0.65` on Screens/Sheets** | Full-screen layers have huge visual mass; cartoon overshoot makes structural navigation look amateurish. | Reserve bounce (`0.68–0.80`) for tiny controls or **momentum flicks**; keep tap-opened screens/sheets at `0.88–1.0`. |
| 6 | **Blank Flash / Scroll Reset on Back** | Unmounting Layer 0 tabs destroys state and shows an empty white frame during interactive swipe-back. | Preserve Layer 0 (`SaveableStateProvider` / persistent stack) + drive `0.94..1.0` depth parallax during peel. |
| 7 | **Duplicate Twin Card Under Hero Flight** | Leaving the tapped card rendered in the background list while a full-screen clone zooms out over it looks buggy. | Fade/hide the source slot (`alpha = 0`) during hero flight & open state; reveal cleanly as the card shrinks home. |
| 8 | **Animating Layout Properties (`width`/`height`/`margin`/`top`)** | Triggers CPU layout + paint passes on every frame (easily blows past the `8.3ms` 120Hz frame budget!). | Move, scale, rotate, and fade exclusively via GPU compositor transforms (`graphicsLayer`, CSS `transform`/`opacity`/`clip-path`). |
| 9 | **Reading Scroll Offset in Render Tree Body** | Re-composes / re-renders dozens of rows at 120Hz while scrolling. | Read scroll offsets inside `graphicsLayer`, `visualEffect`, or CSS scroll timelines; coarsen state flips via `derivedStateOf` / threshold checks. |
| 10 | **Input Lockouts During Transitions** | Blocking clicks/touches while a sheet is closing forces the user to wait on the machine. | Never disable hit-testing mid-transition; springs naturally allow catching and reversing mid-flight. |
| 11 | **Mismatched Inner/Outer Corner Radii** | Random `8dp` box tucked inside a `28dp` padded card (`16dp` padding) breaks geometric concentricity. | Enforce $R_{\text{inner}} = \max(R_{\text{min}}, R_{\text{outer}} - \text{padding})$ and interpolate corner radius synchronously during card-to-screen zoom. |
| 12 | **Ignoring Reduce Motion / Pointer Type** | Kinetic zooms trigger vestibular discomfort; ungated `:hover` sticks on touchscreens. | Always ship a reduced-motion branch (replace spatial travel with `150ms` opacity crossfade; **keep direct 1:1 finger tracking**) and gate hovers behind fine-pointer checks. |
| 13 | **Material Ripple Flash on Custom Cards** | Default `LocalIndication` paints a dated grey ripple/scrim flash (often unclipped around corners) on top of Apple press-down scale. | Always set `indication = null` (`tonserBounceClick` / `tonserBounceSelectable`) on `.clickable` / `.selectable` / `.toggleable`, avoid `Surface(onClick = ...)`, and communicate press purely through spring compression + color morph. |

---

## 2. Diagnostic Symptom -> Root Cause Table

| What It Looks / Feels Like | Real Root Cause | Concrete Fix |
|---|---|---|
| **"Sluggish / Heavy / Delayed"** | Used `ease-in`, response `> 0.55s`, long bounce delay on a frequently-used button, or waited until `pointerup` instead of `pointerdown`. | Switch to `AppleEaseOut` / `AppleSheet`, trigger compression (`0.97`) on `pointerdown`, keep UI controls `< 280ms` (`0ms` for keyboard shortcuts). |
| **"Wobbly / Cheap / Toy-like"** | Applied momentum bounce (`dampingRatio < 0.72`) to a tap-triggered sheet, drawer, or full screen. | Check the trigger: **tap -> damping `0.88–1.0`** (`bounce: 0`). Reserve visible overshoot for small pills or flick releases. |
| **"Choppy / Stuttering"** | Animating layout (`width`/`height`/`top`/`padding`), reading raw scroll state in composable/React render body, or `transition: all`. | Move to GPU `graphicsLayer` / CSS `transform` + `opacity`; move scroll tracking into draw scope / `visualEffect`; name explicit CSS properties. |
| **"Jumps / Snaps on Quick Re-Tap"** | Starting animation from hardcoded baseline `0f` or restartable `@keyframes`, or mixing two competing animation drivers on one property. | Read current `Animatable` / presentation value; unify onto **one** spring owner per property placed **outside** conditionals. |
| **"Foreground & Backdrop Drift Apart"** | Animating sheet position, scrim alpha, corner radius, and Layer 0 scale via separate unlinked durations. | Derive **all four** from **one normalized `progress ∈ [0, 1]` scalar** (`useTransform`, `graphicsLayer`, or SwiftUI transaction). |
| **"Small Popover Feels Weirdly Slow"** | Applied edge-attached `500ms` full-sheet duration to a floating `180px` dropdown/menu. | Scale duration to travel distance: floating popovers use `160–220ms AppleEaseOut`. |
| **"Crossfade Looks Blurry / Muddy"** | Two dense views overlapping slowly in a resizing box, or `500ms` exit overlapping slow enter. | Keep exit much faster (`140–200ms`) than enter (`320–380ms`), use `mode="popLayout"` (or asymmetric `enter/exit`), and add tiny `2–4px` blur + `0.95` scale on small icon/text swaps. |
| **"Swiping Down Feels Dead After Finger Stops"** | Dropped finger velocity on release (`initialVelocity = 0`) instead of projecting/inheriting throw inertia. | Pass `VelocityTracker` / gesture velocity into spring, and select snap detent using `projectOffset(v, 0.99)`. |

---

## 3. Code Review Comparison Format (Before -> After)

When auditing any codebase, report concrete fixes cleanly with exact Before / After diffs:

| Before | After | Why |
|---|---|---|
| `tween(300)` (default FastOutSlowIn) | `tween(AppMotion.Screen, easing = AppMotion.AppleSheet)` | Steep launch + long feather deceleration tail eliminates abrupt stop. |
| `scale(0f)` popup entrance | `scale(0.94f) + alpha(0f)` anchored at trigger corner | Real elements don't burst from zero; trigger origin preserves spatial source. |
| Separate `LaunchedEffect` timers for sheet & scrim | Single `Animatable progress (0..1)` deriving offset, corner radius, Layer 0 scale, and scrim | Eliminates mid-gesture desync if user catches or reverses swipe. |
| `modifier.offset(y = scrollState.value.dp)` | `modifier.graphicsLayer { translationY = -scrollState.value * 0.4f }` | Executes parallax in GPU draw pass instead of recomposing layout 120 times/sec. |
| `spring(dampingRatio = 0.5f, stiffness = 400f)` on modal open | `spring(dampingRatio = 0.90f, stiffness = 240f)` (`AppMotion.navigationSpring()`) | Tap-opened structural views must never wobble like jelly. |
| `transition: all 300ms ease` | `transition: transform 200ms var(--ease-out), opacity 180ms var(--ease-out)` | Never animate unintended layout properties via `all`. |

---

## 4. Fast Automated Audit Checks (`grep` / Inspection Commands)

Run quick static scans across a codebase before final approval:

### Jetpack Compose
```powershell
# Find raw magic tween/LinearEasing calls outside theme Motion file
rg -n "tween\(|LinearEasing|FastOutSlowInEasing" app/src/main/java/
# Check if interactive screens use PredictiveBackHandler & graphicsLayer
rg -n "PredictiveBackHandler|graphicsLayer|dampingRatio" app/src/main/java/
# Catch unsafe state reads inside Lazy/Scroll layouts
rg -n "scrollState\.value\b" app/src/main/java/
# Catch raw Material ripple triggers missing `indication = null` on custom cards
rg -n "\.selectable\(|\.clickable\(|Surface\([^)]*onClick\s*=" app/src/main/java/
```

### SwiftUI / iOS
```bash
# Hand-rolled unnamed magic springs
grep -rn "\.spring(response:\|dampingFraction:" --include="*.swift" .
# Bare unchosen withAnimation { } alongside designed tokens
grep -rn "withAnimation {" --include="*.swift" .
# Transitions trapped inside conditionals (removal never animates)
grep -rn -B3 "\.animation(" --include="*.swift" . | grep -A3 "if "
# Broken zoom transition source ID bug
grep -rn "matchedTransitionSource" --include="*.swift" . | grep "??"
```

### Web / CSS / React
```bash
# Forbidden property-all and ease-in
grep -rn "transition:\s*all\|ease-in\b\|scale(0)" src/
# Motion shorthand props if running legacy motion (<14.2) or layout animations in busy lists
grep -rn "<motion\." src/ | grep -E "layout|x=|y=|scale="
```

---

## 5. Final 10-Point Apple Motion Sign-Off Checklist

Before declaring any screen, flow, or component finished, verify every single box:

- [ ] **1. Purpose & Frequency Validated:** Motion serves spatial orientation, state feedback, focus, or flow continuity; 100+/day keyboard actions stay `0ms` instant.
- [ ] **2. Zero Linear / `ease-in` UI Easing:** All curves pull from a central 3–5 token Apple system (`AppleSheet`, `AppleSilk`, `AppleEaseOut`) — never raw linear/material defaults.
- [ ] **3. Trigger-True Damping:** Tap-triggered panels/screens sit at `dampingRatio = 0.88–1.0` (`bounce = 0.0–0.12`); visible overshoot only occurs on small pops or physical momentum flicks.
- [ ] **4. Instant `pointerdown` Ack + `≥ 44pt` Hitboxes:** Tappable surfaces compress subtly (`0.96–0.97`) immediately on touch down before commit.
- [ ] **5. Direct 1:1 Drag & Momentum Release:** Dragged surfaces stick 1:1 to initial grab offset, rubber-band softly (`c = 0.55`) at bounds, project rest position (`0.99–0.998`), and hand live release velocity to springs.
- [ ] **6. Interruptible End-to-End:** Clicking twice, catching a closing sheet mid-flight, or cancelling Predictive Back mid-peel smoothly reverses from the current live frame with zero jumps or input locks.
- [ ] **7. Spatial Source / Zero-Remount Underlay:** Cards expand from and shrink back to registered source `Rect` / matched IDs while underlying Layer 0 tabs stay mounted and scale cleanly (`0.94..1.0`).
- [ ] **8. Dynamic Concentric Corners:** Corner radii adhere to `R_inner = max(min, R_outer - padding)` at rest and interpolate smoothly (`cardRadius -> 0dp -> 30dp peel`) mid-transition.
- [ ] **9. GPU-Only Compositing (120Hz Budget):** Positional, scale, opacity, and scroll parallax effects execute inside draw/compositor layers without layout passes; no uncoalesced scroll state writes.
- [ ] **10. Calibrated Haptics + Reduce Motion Substitutes:** Haptics fire once on discrete state/detent crossings; Reduce Motion substitutes spatial slides/zooms with calm `150ms` crossfades while preserving 1:1 direct manipulation.
