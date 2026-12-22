# Apple Physics, Springs, Curves & Continuity Math

This module explains *why* Apple interfaces feel unhurried, silky, weightful, and cohesive — and synthesizes exact equations, cubic-Bezier tokens, spring parameters, momentum formulas, and continuous geometry math from Apple WWDC (*Designing Fluid Interfaces* 2018, *Animate with springs* 2023, *Enhance UI animations* 2024), Janum Trivedi's `Wave` engine, Emil Kowalski's design engineering standards, and production Compose implementations.

---

## 1. Why Apple Motion Feels "Slow, Soft, Yet Instant"

A common mistake is mimicking Apple by slowing linear or generic animations to `600ms`. Slow linear motion feels **sluggish and laggy**. Apple motion feels *both* instantaneous on touch and unhurried at rest because of four underlying mechanics:

1. **Instant Lift-Off, Long Feather Settle:** Curves like `cubic-bezier(0.32, 0.72, 0, 1)` and near-critically-damped springs cover roughly **70–80% of total travel in the first ~30% of elapsed time**, then spend the remaining **70% gliding asymptotically into rest** down to sub-pixel velocity. Your eye registers responsiveness on frame 1 (`8.3ms` on 120Hz ProMotion displays), followed by a calm, unhurried landing.
2. **Derivative Continuity ($C^1$ Position + Velocity):** Real physical objects cannot change velocity instantaneously. When interrupted or redirected mid-flight, additive springs integrate seamlessly from current position *and* live velocity rather than stopping cold or snapping to a new fixed-duration timer.
3. **Zero Bounce by Default on Structural UI:** Critically damped (`dampingRatio ≈ 0.90–1.0`, `bounce = 0.0`) motion conveys confident, quiet engineering. Visible overshoot is earned *only* by physical momentum (a flick/throw) or small playful accents.
4. **One Unified Timing Family:** Rather than every screen inventing ad-hoc timings (`150ms` here, `480ms` there, random stiffness elsewhere), all transitions share a compact 3–5 token motion vocabulary. Because cards, sheets, backdrops, tabs, and bars obey the same physics family, the entire OS feels like **one cohesive physical medium**.

---

## 2. Perceptual Spring Model (Apple WWDC18 & WWDC23 + `Wave`)

Classical physics (`mass`, `stiffness`, `damping`) is unintuitive to tune because changing `stiffness` simultaneously alters speed *and* overshoot. Apple replaced those raw constants with two perceptual parameters (`response`, `dampingFraction` in WWDC18; refined to `duration`, `bounce` in WWDC23).

### The Two Perceptual Axes

- **`response` / `duration` (seconds):** Perceptual duration — equal to one undamped oscillation period $T = 2\pi / \omega_0$. Controls how fast the bulk of motion resolves. Notice: a spring technically decays exponentially and completes later (`settlingDuration`); `response` tunes the **feel**, not a rigid stop clock.
- **`dampingRatio` ($\zeta$) vs `bounce` ($b$):**
  - $\zeta = 1.0$ (`bounce = 0.0`): **Critically damped.** Fast settle with **zero overshoot**. Default for layout changes, tap-triggered reveals, navigation stacks.
  - $0.70 \le \zeta < 1.0$ ($0.0 < b \le 0.30$): **Underdamped.** Gentle, organic overshoot reserved for velocity-driven throws or tiny tactile pills. Never exceed `bounce > 0.4` in normal UI.
  - $\zeta > 1.0$ ($b < 0$): **Overdamped.** Flattened, thick deceleration with no overshoot (use rarely; easily feels heavy/syrupy).
  - $\zeta = 0$: Infinite undamped oscillation. **Never ship.**

### Exact Conversion Formulas (Unit Mass $m = 1$)

Use these unit-consistent equations to convert Apple `duration`/`bounce` or `response`/`dampingRatio` into Jetpack Compose (`spring(dampingRatio, stiffness)`), Framer Motion (`stiffness`, `damping`, `mass`), Flutter (`SpringDescription`), UIKit (`UISpringTimingParameters`), or `requestAnimationFrame` integrators:

#### 1. Apple WWDC23 `bounce` $\leftrightarrow$ `dampingRatio` ($\zeta$)
$$\zeta = \begin{cases} 1 - \text{bounce} & \text{if } \text{bounce} \ge 0 \\ \dfrac{1}{1 + \text{bounce}} & \text{if } \text{bounce} < 0 \end{cases}$$

#### 2. Perceptual `duration` / `response` ($R$, seconds) $\rightarrow$ Physics (`stiffness` $k$, `damping` $c$)
$$\omega_0 = \frac{2\pi}{R}$$

$$k = \omega_0^2 \cdot m = \left(\frac{2\pi}{R}\right)^2 \cdot m \approx \frac{39.4784 \cdot m}{R^2}$$

$$c = 2 \cdot \zeta \cdot \sqrt{k \cdot m} = \frac{4\pi \cdot \zeta \cdot m}{R}$$

*(From `jtrivedi/Wave`: to prevent unstable overdamped blowup on tiny responses during rubber-banded drags, clamp extreme `c` softly via rubberbanding if $c > 60$.)*

#### 3. Settling Time Estimate (`Wave` / analytical envelope, $p = 0.0001$)
$$t_{\text{settle}} = -\frac{\ln(0.0001)}{\zeta \cdot \sqrt{k / m}} \approx \frac{9.2103}{\zeta \cdot \omega_0}$$
*(When $\zeta \ge 1.0$, critically damped tail extends ~25%: $t_{\text{settle, crit}} \approx 1.25 \cdot t_{\text{settle}}(\zeta \to 1^-)$.)*

#### 4. Reverse Conversion (`stiffness` $k$, `damping` $c$, `mass` $m$ $\rightarrow$ `response` $R$, `dampingRatio` $\zeta$)
$$R = 2\pi\sqrt{\frac{m}{k}}, \qquad \zeta = \frac{c}{2\sqrt{k \cdot m}}$$

### Cross-Engine Reference Cheat Sheet ($m = 1.0$)

| Apple Feeling / Preset | `duration` / `R` | `bounce` ($b$) | `dampingRatio` ($\zeta$) | Compose `stiffness` ($k$) | Motion / Physics `c` | Primary Use |
|---|---|---|---|---|---|---|
| **WWDC `.smooth`** | `0.50s` | `0.00` | `1.00` | `158f` | `25.1` | Calm full-screen shifts, cross-layout settles |
| **Navigation / Stack** | `0.405s` | `0.10` | `0.90` | `240f` | `27.9` | Push/pop stacks, predictive-back cancel recovery |
| **Fluid Content / Hero** | `0.390s` | `0.12` | `0.88` | `260f` | `28.4` | Card-to-screen hero morphs, sliding selectors |
| **App Store Today Expand** | `0.420s` | `0.18` | `0.82` | `224f` | `24.5` | Heavy hero container open with faint settle |
| **Layout Reflow** | `0.382s` | `0.12` | `0.88` | `270f` | `28.9` | Accordion/chip expansion, `animateContentSize` |
| **Gentle Background** | `0.434s` | `0.08` | `0.92` | `210f` | `26.7` | Underlying Z-depth parallax, subtle state shifts |
| **Dynamic Island Morph** | `0.350s` | `0.14` | `0.86` | `322f` | `30.9` | Pill-to-panel width/height geometry expansion |
| **WWDC `.snappy`** | `0.50s` *(0.33s fast)* | `0.15` | `0.85` | `158f` *(360f fast)* | `21.4` *(32.3 fast)* | Segmented pills, toggles, compact controls |
| **Press Down** | `0.307s` | `0.14` | `0.86` | `420f` | `35.3` | Finger/pointer down compression (`scale 0.97`) |
| **Press Release** | `0.363s` | `0.32` | `0.68` | `300f` | `23.6` | Touch-up spring back to `1.0f` |
| **Soft Pop / Action** | `0.322s` | `0.28` | `0.72` | `380f` | `28.1` | Small context pills, checkmark pop |
| **WWDC `.bouncy`** | `0.50s` | `0.30` | `0.70` | `158f` | `17.6` | Deliberate playful alerts, onboarding delight |
| **Drag Drawer (WWDC18)** | `0.30s` | `0.20` | `0.80` | `439f` | `33.5` | Flicked sheet/drawer landing with momentum |
| **Interactive PiP (`Wave`)** | `0.20s` | `0.20` | `0.80` | `987f` | `50.3` | Tiny dragged floating window corner snap |
| **Move / PiP (WWDC18)** | `0.40s` | `0.00` | `1.00` | `247f` | `31.4` | Programmatic floating corner repose |

> **Golden Rule — "Read the Trigger, Not the Component Name":**
> - A sheet **tapped open** via a button takes **damping `0.90–1.0`** (`bounce = 0.0–0.1`) — no gesture threw it, so bounce feels fake.
> - That exact sheet **flicked or dragged** takes **damping `0.80`** (`bounce = 0.2`) and inherits release velocity.
> - Look out for the widespread internet myth claiming `.snappy` in SwiftUI is `0.3s` or `0.4s`: Apple's `.smooth`, `.snappy`, and `.bouncy` all default to **`duration = 0.5`**!
> - **Compose nuance:** Because Compose's integer/dp visibility threshold terminates slightly sooner than UIKit's sub-point threshold, setting Compose `dampingRatio = 0.88–0.90f, stiffness = 240–270f` (`R ≈ 0.38–0.41s`) yields SwiftUI-like whisper-soft deceleration with zero cartoon bounce.

---

## 3. Canonical Apple Cubic-Bezier Timing Curves

When driving compositor-only CSS transitions, scrim fades, predictive-back commit glide, or platforms lacking continuous velocity-retaining springs, use these exact tokens — **never** `LinearEasing` on UI or weak default `ease-out`:

| Token | Control Points `(x1, y1, x2, y2)` | Typical Duration | Character & Usage |
|---|---|---|---|
| **`AppleSheet`** | `(0.32, 0.72, 0.0, 1.0)` | `420–500ms` (full sheet/screen) | Signature iOS/Ionic sheet curve. Explosive initial velocity (`slope ≈ 2.25`), ultra-long smooth tail landing. |
| **`AppleSilk`** | `(0.28, 0.11, 0.14, 1.0)` | `200–240ms` (micro) / `360–380ms` (content) | Warm, velvety curve with soft lift and unhurried rest for cross-dissolves, secondary text, and fading layers. |
| **`AppleEaseOut`** | `(0.23, 1.0, 0.32, 1.0)` | `150–260ms` | High-craft web/UI strong ease-out (Emil Kowalski). Much crisper than CSS built-in `ease-out`; ideal for popovers, menus, floating drawers. |
| **`AppleExpoOut`** | `(0.16, 1.0, 0.30, 1.0)` | `250–380ms` | Exponential-like crisp entrance curve for large reveals. |
| **`AppleInOut`** | `(0.77, 0.0, 0.175, 1.0)` | `250–380ms` | Strong symmetric ease for **on-screen repositioning** of elements that remain visible throughout. |
| **`AppleEase`** | `(0.25, 0.1, 0.25, 1.0)` | `150–200ms` (toasts `400ms`) | Subtle color/opacity hover, toast glide (Sonner). |

### Why `ease-in` Is Forbidden for UI Entrances/Exits
- `ease-in` starts at **zero initial slope**, starving the eye during the exact first `80ms` after a tap or swipe. At identical `200ms`, `ease-out` perceptually feels **30–40% faster**.
- Reserve **`linear`** exclusively for **time-progress visualizations** (2s hold-to-delete fill rings, audio scrubbers, shimmer/marquee loops). **Never** use springs on constant-speed loops (a spring accelerates and slows down, creating a visible hitch at loop seams).

---

## 4. Asymmetric Timing, Distance Scaling & Size Rules

1. **Scale Bounce Inversely with Element Surface Area:**
   - Small badges, chips, and icon swaps (`20–48pt`) tolerate or benefit from `bounce = 0.15–0.28` (`dampingRatio = 0.72–0.85`).
   - Full-screen cards or sheets (`360×800pt`) carry massive visual inertia: apply the same `0.28` bounce to a full screen and it shakes violently; keep full screens at `dampingRatio = 0.85–1.0`.
2. **Scale Duration by Distance / Surface Attachment:**
   - Full edge-attached iOS sheets (`translateY(100%)` sliding 500–850pt): **`420–500ms`** (`AppleSheet`).
   - Small floating drawer/popover moving `12–40pt`: **`160–220ms`** (`AppleEaseOut`). Running a small popover on a `500ms` timer makes the UI feel broken.
   - Resizing dynamic card/pill heights: clamp duration proportional to height change:
     $$d = \text{clamp}\left(0.15\text{s},\ \frac{|\Delta H|}{500\text{ px/s}},\ 0.27\text{s}\right)$$
3. **Asymmetry by Intent:**
   - Deliberate user confirmation (hold-to-delete progress, tactile press-down): measured/slow (`linear` hold or `100–160ms` down).
   - System cancel / release / exit: **always faster and simpler** (`160–220ms` release/exit; no reverse stagger on dismissal).
4. **Never Animate From `scale(0)`:**
   - Nothing in the physical world pops into existence from an infinitely small `0px` dot. Floor all scale entrances and exits at **`0.90–0.97` + `opacity: 0`** (even aggressive icon swaps floor at `~0.75–0.85` paired with `2–4px` micro-blur).
5. **Motion Frequency Budgeting (Dan Saffer / Rauno Freiberg / Kowalski):**
   - **100+ times/day** (keyboard shortcuts, command palette toggle, rapid list navigation): **0ms / No animation.** Velocity beats ornament.
   - **Tens of times/day** (hover tooltips, subtle tab switches): crisp `120–240ms`, low displacement (`4–12px`), zero bounce.
   - **Occasional** (opening detail cards, modals, sheets): full Apple spatial continuity & hero morph (`360–460ms`).
   - **Rare / First-time** (onboarding, payment confirmation, milestone achievement): full delight budget (`0.3` bounce, celebratory micro-choreography).

---

## 5. Momentum Projection & Rubber-Banding Math

### Momentum Projection (`UIScrollView` Exponential Decay)
Never pick a snap target from the raw position when the user lifts their finger. Project where natural inertia would bring the object to rest, snap to the nearest target to that **projected** location, then hand the live velocity vector directly into the spring:

$$\text{projectedDelta}(v_0, d) = \frac{v_0}{1000} \cdot \frac{d}{1 - d}$$

- $v_0$: release velocity in **points/px per second**.
- $d$: deceleration rate per millisecond: **`0.998`** for normal `UIScrollView` coast ($\times 0.499$), **`0.990`** for crisp carousel/sheet snapping ($\times 0.099$).
- Projected rest coordinate: $p_{\text{proj}} = p_{\text{release}} + \text{projectedDelta}(v_0, d)$.

Frame-rate independent velocity decay (essential so **120Hz ProMotion** doesn't scroll twice as fast as 60Hz):
$$v(t) = v_0 \cdot d^{\Delta t_{\text{ms}}}$$
*(Wait note: standard iOS `0.998` constant applies per **millisecond**, so $\Delta t_{\text{ms}}$ normalization $d^{\Delta t_{\text{ms}}}$ yields identical distance on 60Hz, 90Hz, and 120Hz screens!)*

### Rubber-Banding (Asymptotic Elastic Boundaries)
Hard walls (`coerceIn(min, max)`) feel frozen. When dragging past a limit by overshoot $x'$ inside a viewport/container of dimension $D$, apply Apple's asymptotic damping formula (constant $c = 0.55$):

$$b(x', D) = \left(1 - \frac{1}{\dfrac{|x'| \cdot c}{D} + 1}\right) \cdot D = \frac{|x'| \cdot D \cdot c}{D + c \cdot |x'|}$$
*(Preserve sign of $x'$; limit never exceeds $D$ even as $|x'| \to \infty$.)*

---

## 6. Continuous Geometry & Concentricity

Seamless transitions don't just come from timing curves — they come from **shape geometry** moving in harmony:

1. **G1 Circular Arcs vs G2 Curvature-Continuous Squircles:**
   - Standard `RoundedRectangle` joins flat edge (curvature $0$) abruptly to a circular arc (curvature $1/r$), creating a **G1 curvature discontinuity** that catches light and feels visually tight during zoom morphs.
   - Apple OS corners, app icons (~**22.37%** corner-radius-to-width ratio), Dynamic Island pills, and SwiftUI `.rect(style: .continuous)` follow **G2/superellipse continuity**:
     $$\left|\frac{x}{a}\right|^n + \left|\frac{y}{b}\right|^n = 1 \qquad (n \approx 4\text{--}5)$$
2. **Concentricity (`innerRadius` Rule):**
   Inner panels nested inside a padded card or screen bezel must share the **exact geometric center** as their enclosing radius:
   $$R_{\text{inner}} = \max\left(R_{\text{min}},\ R_{\text{outer}} - \text{padding}\right)$$
   During animated card-to-fullscreen expansions or interactive swipe-back peels, **animate corner radius continuously** (`cardRadius 22dp -> 0dp` at full rest, and `0dp -> 28..30dp` during active edge-peel drag) so geometry never snaps mid-motion.
