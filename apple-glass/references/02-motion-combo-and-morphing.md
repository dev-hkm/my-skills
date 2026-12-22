# Motion × Glass Combo Architecture (Pairing `apple-glass` with `apple-motion`)

This is the bridge between **`apple-glass`** (optics) and **`apple-motion`** (kinematics). Moving, resizing, appearing, or dismissing a translucent surface obeys strict optical laws — violate any of them and live refraction collapses into a flat flickering box mid-animation.

---

## 1. Law 1: Glass Materializes — It Never Fades With `opacity < 1`

> **Silent Optical Killer:** Setting `alpha < 1` / `.opacity(0..1)` on a backdrop-sampling glass view or *any ancestor container* forces the graphics pipeline to flatten the glass and its children into an offscreen bitmap buffer. Live backdrop sampling freezes or vanishes!

### How to Appear & Dismiss Glass Properly (Paired with `apple-motion`)
- **Native SwiftUI (`iOS 26+`):** Apply `.glassEffectTransition(.materialize)` on conditional glass children inside `GlassEffectContainer`, wrapped in an `apple-motion` spring (`fluidSpring` / `.snappy`). The system ramps optical lensing and rim catchlight out of the live background smoothly instead of fading a flat snapshot!
- **Pre-26 / Compose / Web / Flutter:** Never wrap the blurred `BackdropFilter` / `hazeGlass` container itself inside `.opacity(p)` during enter/exit! Instead, drive these optical channels synchronously from **`apple-motion`'s single normalized `progress` (`0f -> 1f`)**:
  1. **Blur Radius Ramp:** `blurSigma = targetBlur * p` (or `4dp -> 22dp`) so backdrop scatters progressively into place.
  2. **Tint Alpha Ramp:** `tintAlpha = targetTint * p`.
  3. **Rim & Lensing Ramp:** Scale specular stroke alpha & shadow elevation smoothly with `p`.
  4. **Tiny Apple Scale Transform (`>= 0.94`):** Animate `scale = lerp(0.94f, 1.0f, p)` with `AppleSheet` / `layoutSpring()` so it blooms physically rather than jumping!
  5. **Foreground Content Fade:** Fade the inner *label/icon/content layer* over `p ∈ [0.15, 0.90]` independently of the backdrop layer so text never clips awkwardly at 20% size!

---

## 2. Law 2: Size Change = Material Thickness Change

Physical glass doesn't stretch like rubber; when a tiny pill morphs into a wide control panel or bottom sheet:
- **Larger surface = deeper shadow + stronger light scatter + higher optical authority.**
- Small floating pill (`120×38`): lighter blur (`14–16dp`), tighter rim highlight, higher refraction curvature near rounded endcaps (`capsule`).
- Expanded card/sheet (`360×220`): deeper blur (`22–26dp`), broader ambient shadow, gentler inner tint uniformity, and concentrically matched corners ($R_{\text{inner}} = \max(R_{\text{min}}, R_{\text{outer}} - \text{padding})$).

Couple all of these to the exact same normalized `progress` scalar driving `apple-motion`'s `layoutSpring()` (`dampingRatio = 0.88f, stiffness = 270f`) or `fluidSpring()`.

---

## 3. Law 3: `GlassEffectContainer` Merging & Dynamic Island Droplets

When two or more glass controls sit adjacent and morph together (tab pill moving between items, toolbar buttons splitting apart, floating FAB expanding into an action cluster):

### Four Mandatory Preconditions (Miss One and Morph Silently No-Ops)
1. **Shared Container:** Both surfaces belong to ONE parent `GlassEffectContainer(spacing: ...)` (never two separate containers, never nested containers).
   - **Shared Sampling Correctness:** Aside from morphing, wrapping nearby sibling glass buttons in one container makes them sample one shared underlying region so lighting & tint match pixel-for-pixel across neighboring pills!
   - **Spacing = Nearest-Edge Merge Distance (points), NOT Stack Padding:** If edge gap $\le \text{spacing}$, droplets fuse smoothly with gooey optical meniscus tension; if gap $> \text{spacing}$, they stay cleanly separated. (`20–40pt` common on iOS; `0` default on macOS AppKit batches sampling without forcing unintended fusion.)
2. **One Common `@Namespace` + Stable IDs:** Each morphing member uses `.glassEffectID(id, in: ns)` with `Hashable & Sendable` IDs (never `UUID()` per frame!).
3. **True Structural Insertion/Removal (Or Single Persistent Shape):**
   - `.matchedGeometry` requires **co-present siblings** overlapping or swapping while present (e.g., a sliding pill selector inside a tab strip where the background lens jumps between active cells).
   - **Confirmed Live Trap (`macOS 26.2`):** Using `if/else` to swap two mutually exclusive `glassEffectID` views often prevents geometry lookup because no frame holds both shapes! **For collapsed $\leftrightarrow$ expanded card morphs, animate ONE persistent glass view's frame + corner radius via `apple-motion`'s `fluidSpring()`, and crossfade interior contents at fixed layout width inside it!**
4. **Mutation Inside `withAnimation`:** Context sits outside the conditional (`withAnimation(.snappy)` or `.animation(..., value:)` on the surviving parent container).

### `glassEffectUnion` (Separated Controls Sharing One Shape)
To fuse controls across a `ForEach` or wider layout gap (e.g., Apple Maps `+ / -` zoom rocker), tag members with `.glassEffectUnion(id: "zoomGroup", namespace: ns)` using identical `Glass` variant and tint!

---

## 4. Law 4: Paired Depth Layering (`HeroBoundsRegistry` + Progressive Chrome Blur)

Combine **`apple-motion` Layer 0/1 Navigation** with **`apple-glass` Progressive Optics** for an extraordinary multi-screen feel:

### A. Opening Hero Glass Sheet / Popover Above Layer 0
- **Layer 0 (Live App Canvas):** Remains mounted (`SaveableStateProvider` / `NavigationStack`). Driven by unified `reveal ∈ [0f, 1f]`:
  - `scale = 1.0f - 0.05f * reveal` (`apple-motion` Z-depth recede)
  - Optional subtle background optical defocus (`blur(0dp -> 6dp * reveal)`) **ONLY on static/low-frequency modal transitions** (keep `<= 16px` blur radius for 120Hz Web/Android GPU budget!), plus clean darkening scrim (`0f -> 0.22f * reveal`).
- **Layer 1 (Glass Sheet / Floating Card):**
  - Rises from registered `heroRect` or bottom edge under `navigationSpring()` (`0.90f, 240f`), interpolating continuous squircle corner radius (`24dp -> 30dp` interactive peel bezel -> `0dp` flush).
  - Never put heavy nested glass inside Layer 1; keep Layer 1 surface clean (`regularMaterial` or crisp solid adaptive surface) and reserve floating glass for the **top chrome / bottom pill** hovering cleanly above scrolled content!

### B. Scroll-Edge Progressive Glass Chrome (`scrollEdgeEffectStyle` / `HazeProgressive`)
Why flat bottom bars cut off text abruptly when scrolling:
1. Place floating navigation bars / top headers **overlaying** edge-to-edge scrolled content (`Scaffold` content draws underneath system insets & top/bottom bars!).
2. Use a **progressive vertical blur gradient** (Compose `HazeProgressive.verticalGradient()`, SwiftUI `.scrollEdgeEffectStyle(.soft, for: .all)`, Web masked progressive `backdrop-filter`) that ramps blur intensity smoothly from `0dp` at the inner edge to `22dp` behind the floating capsule/buttons!
3. Read scroll offsets **strictly inside render/draw phase** (`graphicsLayer` / `visualEffect`) or coarsen chrome visibility toggles via `derivedStateOf` / `onScrollGeometryChange(for: Bool.self)` (`apple-motion` 120Hz rule) so animated glass chrome never stutters on 120Hz ProMotion/OLED!

---

## 5. Dangerous Collision Bugs When Animating Glass (Known Traps)

1. **`rotationEffect` on SwiftUI `glassEffect`:** Corrupts bounding geometry and pops shape proportionally with angle (**confirmed unfixed on iOS 26 releases**). Fix: Never rotate `glassEffect`; use UIKit `UIVisualEffectView(effect: UIGlassEffect())` + `cornerConfiguration` behind `UIViewRepresentable` if tilted glass is genuinely required.
2. **`.clipShape()` Over `glassEffect`:** Cuts off outer edge lensing and breaks hit-test shape alignment. Always pass geometry into `glassEffect(_:in:)` directly!
3. **`Menu` Inside `GlassEffectContainer`:** Breaks collapse morph shadows/shapes across iOS 26.1–26.3. Test any `Menu` + glass pairing on physical iOS hardware and prefer keeping `Menu` outside morph containers.
4. **Animated Glass Cards Inside `RecyclerView` / `LazyColumn`:** Never animate live backdrop blur per row during staggered list entrances! Put glass *only* on persistent floating HUD/chrome overlays, and use lightweight luminous bordered/tinted cards with `apple-motion` `appleEntrance` inside scroll lists.
5. **Dual Animation Owners:** Never animate a glass morph's position via `withAnimation` while driving its corner radius or tint via an inner `.animation(...)` — drive all geometry, scale, corner radius, and blur parameters from one shared state transition!
