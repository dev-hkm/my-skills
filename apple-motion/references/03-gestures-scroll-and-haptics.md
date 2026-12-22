# Gestures, Interruptibility, Scroll Choreography & Haptics

This module details how Apple builds tactile, zero-latency gesture handling, interruptible retargeting, scroll-linked motion without frame drops, coordinated staggers, and calibrated haptic sync — synthesized from Apple WWDC (*Designing Fluid Interfaces*), `jtrivedi/Wave`, Rauno Freiberg (*Invisible Details*), Jakub Krehel, Dan Saffer (*Microinteractions*), and Emil Kowalski.

---

## 1. Killing Latency (The Input Path Audit)

> "When lag appears, directness falls off a cliff." — Apple WWDC18

Users evaluate responsiveness in the first **16–32 milliseconds** after touch hits glass:

1. **React on Pointer-Down, Commit on Pointer-Up:**
   - Visually acknowledge taps immediately on `ACTION_DOWN` / `pointerdown` / `DragGesture(minimumDistance: 0)` (`scale: 1.0 -> 0.96–0.97` with `pressDownSpring` or `100–160ms ease-out`). `scale()` scales label and icon together so the whole button reads as one physical keycap.
   - Commit the actual click/navigation only on pointer-up inside target bounds — sliding the finger outside cancels the press cleanly back to `1.0f`.
   - **Touch Hitbox Floor:** Maintain **`≥ 44×44pt` (`48×48dp`)** tappable bounds (expand invisible hitboxes instead of inflating visual icon layout).
   - **Pointer-Type Gating:** Wrap hover-lift effects strictly behind pointer-capability guards (`@media (hover: hover) and (pointer: fine)` on Web) so touchscreens never suffer sticky phantom hovers after taps.
2. **Eliminate Artificial Delays:**
   - Strip unnecessary click debounces, Material ripple settle waits before navigation pushes, and unrequested double-tap recognizers (a double-tap recognizer forces every single tap to wait ~250–300ms before firing!).
3. **Track Grab Offset (Respect Where the Finger Landed):**
   - Never jump a dragged slider thumb, card, or PiP center to the pointer coordinates on grab. Record `grabOffset = pointer - elementOrigin` on pointer-down and preserve that exact offset through every `drag` frame.
4. **Parallel Disambiguation + Hysteresis:**
   - Recognize horizontal vs vertical vs scroll axes in parallel with **`~8–10dp` movement hysteresis**. Once intent resolves, capture the pointer (`setPointerCapture` on Web / Android pointer capture) and cancel losing recognizers cleanly without jumping.

---

## 2. True Interruptibility & Velocity Handoff (`Wave` / `UIViewPropertyAnimator`)

> "The thought and the gesture happen in parallel."

What separates genuine Apple motion from rigid animation libraries is seamless behavior when a user **catches, throws, or reverses a moving object mid-flight**.

### Five Non-Negotiable Laws of Interruptibility

1. **Never Lock Input Mid-Animation:** Avoid blocking overlays (`isAnimating`, `pointer-events: none`, `.allowsHitTesting(false)`) during UI transitions unless preventing duplicate network payments. A 420ms spring feels faster than a 200ms lock because it obeys interruption immediately.
2. **Always Start From Live Presentation State:**
   - Never initialize a transition from its target or resting baseline (`0`). Read the current animated frame value (`animatable.value`, `presentationLayer`, or running `SpringAnimator`).
   - **Ban `@keyframes` on Rapid / Gesture / Stacking UI:** Keyframes restart from `0%` on re-trigger and drop state velocity; always use stateful transitions or velocity-aware springs on toasts, toggles, accordions, drawers, and cards.
3. **Preserve & Hand Off Release Velocity:**
   - Track a rolling buffer of trailing pointer samples (`50–100ms` window) using `VelocityTracker` / gesture velocity so `pointerup` coincidences don't read a false `0 px/s`.
   - **Absolute Velocity Engines** (Compose `Animatable.animateTo(..., initialVelocity = v)`, Motion `velocity: v`, `Wave.animate(..., gestureVelocity: v)`): pass `px/s` directly.
   - **Unit-Normalized Engines** (UIKit `UISpringTimingParameters` / `UIViewPropertyAnimator.continueAnimation`):
     $$v_{\text{rel}} = \frac{v_{\text{gesture}}}{\text{targetValue} - \text{currentValue}}$$
     *(Clamp/guard when remaining distance $|target - current| < 1px$.)*
4. **Decompose 2D Throws Into Independent X and Y Springs (Arc Retargeting):**
   - Consider an iOS Picture-in-Picture window thrown diagonally toward a corner, then grabbed mid-flight and tossed elsewhere: driving a single `progress` scalar `0 -> 1` moves in a rigid straight line (`brick wall` turn!).
   - Driving `animX` with $v_x$ and `animY` with $v_y$ independently lets X continue decelerating horizontally while Y reverses downward — producing a **graceful curved ballistic arc**!
5. **UIKit Interactive Scrubbing Formula (`fractionComplete`):**
   - Pause animator on touch-down; during pan bind `animator.fractionComplete = clampedTranslation / totalDistance`.
   - On release, inspect both translation fraction *and* velocity vector along drag axis, flip `animator.isReversed = shouldCancel`, and call `continueAnimation(withTimingParameters: UISpringTimingParameters(dampingRatio: ..., response: ...), durationFactor: 1.0)`.

---

## 3. Touch-Driven Sheets, Keyboard Scroll Dismiss & Rotary Pickers

### Complete Swipeable Sheet / Card Flow
1. **1:1 Direct Tracking:** Update vertical/horizontal offset via immediate `snapTo` while finger touches glass.
2. **Past-Limit Resistance:** Pass upward pull past top detent through **`rubberBand(overshoot, sheetHeight, 0.55f)`**.
3. **One Single Normalized Progress Scalar:** Derive backdrop alpha, underlying Layer 0 scale (`1.0 -> 0.94`), and handle bar transform from **that single sheet progress** so nothing drifts apart during partial pulls or reversals.
4. **Momentum-Projected Detent Snap:**
   - Compute `projectedY = currentY + projectOffset(velocityY, decelerationRate = 0.99f)`.
   - Choose target detent closest to `projectedY` (plus hard flick override e.g. `velocityY > 900 dp/s` or past `45%`).
   - Fire spring with **`initialVelocity = velocityY`** (`dampingRatio = 0.80f–0.85f` for flick release; `0.90f` if settled gently).
5. **Seamless Nested Scroll Transfer:** Inside scrollable sheets, inner scroll consumes upward drags and consumes downward drags until `firstVisibleItemIndex == 0 && scrollOffset == 0`. At the exact boundary pixel, hand downward pointer velocity straight into sheet dismissal without lifting the finger!
6. **Interactive Keyboard Scroll Dismiss (iOS `keyboardDismissMode = .interactive`):** Couple IME bottom inset / keyboard offset linearly with downward scroll drag once pointer crosses top edge of keyboard accessory bar, snapping cleanly open or shut via spring velocity at lift.

### Wheel / Rotary Picker Physics & Angular Velocity
For circular dials, scrubber bars, or Apple timer/date drum pickers:
- Compute instantaneous angular displacement $\Delta\theta = \text{atan2}(\Delta y, \Delta x)$ and coast after release using `0.998` millisecond decay ($\omega_t = \omega_0 \cdot 0.998^{\Delta t_{\text{ms}}}$).
- Cross each discrete tick step (e.g. every `12°` or index boundary) cleanly once per step change — snap remaining fractional angle into exact detent center via a fast `.snappy` spring as coast velocity nears zero.

---

## 4. Scroll-Driven Motion Without Frame Drops (120Hz / 8.3ms Budget)

Scroll events fire at **60–120 Hz** (only **8.3ms** per frame on ProMotion / 120Hz OLED!). Never convert raw scroll pixels into reactive state on every tick.

1. **Execute Visuals Inside Render / Draw Scope (Zero Recomposition):**
   - **Compose:** Read `scrollState.value` / `LazyListState` **only** inside `Modifier.graphicsLayer { translationY = ...; alpha = ... }` or `drawBehind`/`drawWithContent` — never in composable body!
   - **SwiftUI:** Use `.visualEffect { content, proxy in ... }` and `.scrollTransition { content, phase in ... }` (runs off main view invalidation loop in renderer).
   - **Web:** Use CSS `animation-timeline: scroll()` or Motion `useScroll` + `useTransform` writing directly to `transform` without React re-renders.
2. **Coarsen Logic & Chrome Mode Switches to Discrete Thresholds:**
   - When toggling collapsed header titles, floating pills, or elevation lines, wrap condition in `derivedStateOf` (Compose) or `onScrollGeometryChange(for: Bool.self)` (SwiftUI) so animations fire **only when the boolean threshold flips**.
3. **Collapsible Large Title Mechanics:** Derive **one** normalized `collapseProgress ∈ [0f, 1f]` from scroll range `[0, collapseDistancePx]`, then interpolate large-title fade/scale (`1.0 -> 0.92`), sticky inline-title reveal (`0 -> 1` in top `0.65..1.0` tail), and top hairline alpha from that single scalar.

---

## 5. Micro-Interactions: Swaps, Hold-to-Confirm, Counters & Stagger

### Jakub Krehel Micro-Blur State Swaps (Copy -> Checkmark, Status Badges)
Plain hard crossfades between icons or short text badges visibly double-expose two glyphs over each other. Pair opacity with tiny scale + subtle blur (`≤ 4–6px`):
- **Exit old state:** `opacity 1 -> 0`, `scale 1.0 -> 0.78`, `blur 0 -> 3px` over **`120–150ms`**.
- **Enter new state:** `opacity 0 -> 1`, `scale 0.78 -> 1.0`, `blur 3px -> 0` with `popLayout` so container width resizes synchronously under one spring (`duration: 0.25s, bounce: 0`).
*(Keep animated CSS/Compose `blur()` radii modest $\le 12\text{--}20\text{px}$ and prefer only small status pills/icons so rasterization never drops frames.)*

### Asymmetric Hold-to-Confirm (Destructive / Irreversible Actions)
- **Active Hold Phase:** **`linear`** progression (`1.5s–2.0s`) via `clipPath: inset()` or circular stroke progress + gentle button press compression (`scale 0.97`). `linear` is mandatory because the animation visualizes literal wall-clock time remaining!
- **Early Release / Cancel:** **Fast `180–200ms AppleEaseOut`** snap-back so aborting feels instant and forgiving.

### Rolling Digital / Odometer Counters
- Use **tabular numerals (`tnum` / `.monospacedDigit()`)** so changing digit glyphs (`1` vs `8`) never jitter neighboring digits horizontally.
- Direction of roll matches delta sign: increments slide upward (`+100% -> 0%` enter, `0% -> -100%` exit); decrements reverse (`-100% -> 0%`, `0% -> +100%`) with `.snappy` / `240ms AppleSilk`.
- Only digits that actually changed column should roll; stable prefixes (`$1,2`) stay anchored rock-steady!

### Choreography, Non-Uniform Staggers & Flow Compaction
- **Non-Uniform "Wave" Entrances:** Mechanical equal gaps (`60ms, 120ms, 180ms`) feel scripted. Shrink delays slightly as items progress (`0ms` lead title + subtitle, `100ms` support block, `170ms` CTA — or index curve `delay = min(index, 5) * 40ms`) and **cap total cascade $\le 280\text{ms}$** so lists remain immediately usable.
- **Vary Displacement by Hierarchy:** Lead element travels furthest (`12–16dp`), support travels less (`6–8dp`), subtle tags/badges fade purely in place (`0dp`).
- **Simultaneous Exits:** Never reverse-stagger leaving items one by one. Exit everything together in `160–200ms`.
- **Flow Compaction on Delete:** Detach removed items from flow (`animateItem()` in Compose `LazyColumn`, `AnimatePresence mode="popLayout"` in Motion) while shrinking slightly (`scale 0.94 + opacity 0`) so siblings glide upward into empty space simultaneously rather than snapping after fade completes.
- **Clipped Active-State Tab Pills:** Rather than timing awkward color interpolation per letter, duplicate active-styled tab text above base tabs and animate `clipPath` / bounds along `layoutSpring()` so fill and contrast swap smoothly across glyph edges mid-slide!

---

## 6. Synchronized Haptic Palette (Making Motion Physically Tactile)

Apple motion feels extraordinarily solid because transient **haptic ticks land on the exact frame a detent locks or spring settles** (never over-fired continuously):

| Interaction Event | Fire Moment | iOS SwiftUI / UIKit | Android Compose / View |
|---|---|---|---|
| **Press / CTA Confirm** | Touch commit or firm tap | `.sensoryFeedback(.impact(weight: .light), trigger:)` / `UIImpactFeedbackGenerator(.light)` | `HapticFeedbackType.TextHandleMove` (subtle) or `LongPress` (primary CTA) |
| **Detent / Picker / Segmented Snap** | **Once per threshold crossing** during drag/spin (velocity-gated) | `.sensoryFeedback(.selection, trigger:)` / `UISelectionFeedbackGenerator.selectionChanged()` | `TextHandleMove` or Android `HapticFeedbackConstants.CLOCK_TICK` (via `LocalView.current`) |
| **Long-Press Peek Pop** | Exact expand trigger frame | `UIImpactFeedbackGenerator(.medium)` | `HapticFeedbackType.LongPress` |
| **Switch / Toggle Flip** | Threshold crossed | `.sensoryFeedback(.impact(flexibility: .soft), trigger:)` | `TextHandleMove` |
| **Success / Transaction Complete** | Checkmark stroke completion peak | `.sensoryFeedback(.success, trigger:)` / `UINotificationFeedbackGenerator(.success)` | API 30+ `HapticFeedbackConstants.CONFIRM` (fallback `LongPress`) |
| **Error / Locked Boundary Shake** | First horizontal shake peak | `.sensoryFeedback(.error, trigger:)` / `UINotificationFeedbackGenerator(.error)` | API 30+ `HapticFeedbackConstants.REJECT` |

> **Latency Tip:** On iOS UIKit, call `generator.prepare()` on `pointerdown` so the Taptic Engine wakes before threshold crossing (`0ms` haptic delay!). Always gate haptics inside discrete threshold edge checks (`if (step != lastStep)`), never raw frame ticks.
