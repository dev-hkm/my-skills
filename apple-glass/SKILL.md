---
name: apple-glass
description: Apple Glassmorphism, Vibrancy/Materials, and Liquid Glass optics engineered to pair seamlessly with apple-motion across SwiftUI, UIKit, Jetpack Compose (AGSL RuntimeShader, Haze Progressive, RenderEffect), Web (CSS backdrop-filter, SVG displacement refraction, Fresnel specular rim), and Flutter Impeller. Use when designing or reviewing floating translucent bars, refractive HUD pills, frosted sheets, scroll-edge progressive blur, vibrancy contrast, luminance polarity, or glass morph transitions alongside apple-motion.
---

# Apple Glass Engineering

Why Apple translucent surfaces look crisp, luminous, and alive instead of murky grey plastic — and how to pair **optics (`apple-glass`)** with **kinematics (`apple-motion`)** so movement never breaks refraction, rim highlights, or 120Hz fluidity.

Covers **both** native Apple iOS 26+/macOS 26+ Liquid Glass (`glassEffect`, `GlassEffectContainer`, `UIGlassEffect`, `scrollEdgeEffectStyle`), classic Apple HIG Materials/Vibrancy (`.regularMaterial`, `UIBlurEffect`), and authentic cross-platform engines (**Compose AGSL SDF Refraction + `chrisbanes/haze`**, **Web CSS + SVG `feDisplacementMap` + Fresnel Mask**, **Flutter Impeller `BackdropFilter`**).

---

## Core Philosophy: The 6 Optical Laws

1. **Functional Layer Only — Float Above Rich Content:** Glass belongs solely on floating chrome (navigation bars, tab pills, action clusters, media HUDs) over content that scrolls edge-to-edge underneath. Putting glass on list rows, body text, or solid monochrome backgrounds ruins hierarchy and leaves nothing to refract.
2. **Material Pipeline Over Transparent Fills:** Real Apple glass combines **backdrop scatter/refraction** + **chroma saturation (`saturate(1.7–1.85)`)** + **adaptive luminance wash** + **grazing Fresnel rim light (`top-left 1px catchlight`)** + **subtle grain (`~0.02`)** to stop gradient banding.
3. **Never Stack Glass on Glass:** Glass cannot sample other glass cleanly. Keep **one dominant glass layer per region**. Items sitting *on* or *inside* a glass toolbar (text, icons, avatars) use vibrant ink or strip background sampling (`sharedBackgroundVisibility(.hidden)`).
4. **Glass Materializes — Never Opacity-Fades (`opacity < 1`):** Setting partial opacity on a glass container or ancestor forces offscreen layer flattening and freezes live backdrop sampling. Pair with **`apple-motion`** to ramp blur/refraction/tint/rim + `scale(0.94 -> 1.0)` synchronously!
5. **Size Equals Optical Thickness:** Expanding a tiny capsule (`120×38`) into a wide sheet (`360×240`) deepens ambient shadow, broadens blur diffusion, and softens edge refraction continuously — driven by the exact same `apple-motion` progress scalar.
6. **Luminance Polarity & Accessibility Ownership:** Small floating controls flip light/dark cleanly as bright or dark pixels pass underneath; large containers stay stable. Always own contrast (`>= 4.5:1`), `.clear` backdrop dimming, and Reduce Transparency fallbacks.

---

## The Killer Combo: `apple-glass` × `apple-motion`

Always combine both skills together when building hero UIs:

| Combo Scenario | `apple-glass` Role (Optics) | `apple-motion` Role (Kinematics) | Combined Result |
|---|---|---|---|
| **Floating Action Cluster / Pill Morph** | One shared `GlassEffectContainer(spacing:)` (or Compose AGSL Fresnel pill) so shapes fuse smoothly like droplets | `layoutSpring` / `fluidSpring` (`0.88f, 260f`), `popLayout` micro-blur glyph swaps | Droplets fuse and split cleanly without sampling flicker |
| **Card Expand / Sheet Overlay** | Keep Layer 1 content crisp; tint Layer 0 depth scrim subtly + progressive edge frost under bars | `HeroBoundsRegistry`, Layer 0 `SaveableStateProvider` (`0.94..1.0` scale), `PredictiveBackHandler` (`0 -> 30dp` corners) | Instant touch, fluid zoom out of card, buttery shrink back home |
| **Interactive Glass Pill Button** | `.regular.interactive()` or Compose `AppleGlassSurface` Fresnel bevel + luminance tint | `applePressable` (`0.965` compression on `pointerdown`, `pressReleaseSpring`, crisp haptic tick) | Feels like physical polished lens under fingertip |
| **Scrolling Content Under Sticky Bar** | `.scrollEdgeEffectStyle(.soft)` / `HazeProgressive.verticalGradient` / CSS linear `mask-image` | Read scroll strictly in `graphicsLayer` / `visualEffect` + `derivedStateOf` chrome flips | Zero harsh cutoff line & locked 120Hz frame pacing |

---

## Decision Matrix: Which Glass Tier & Variant?

| Platform / Context | Recommended Choice | Key Reference |
|---|---|---|
| **iOS 26+ / macOS 26+ Chrome** | Native `.glassEffect(.regular, in: .capsule)` inside `GlassEffectContainer`; `.buttonStyle(.glass)` / `.glassProminent` | [03-swiftui-and-uikit-glass.md](references/03-swiftui-and-uikit-glass.md) |
| **Media-Rich Floating Control (Video/Hero Photo)** | `.clear` / low-alpha glass **only** with dimmed underlying scrim + bold bright foreground icons | [01-optical-physics-and-materials.md](references/01-optical-physics-and-materials.md) |
| **iOS < 26 / Pre-Tahoe Fallback** | Isolated `#available` `ViewModifier` falling back cleanly to `.regularMaterial` / `.ultraThinMaterial` | [03-swiftui-and-uikit-glass.md](references/03-swiftui-and-uikit-glass.md) |
| **Android 13+ (API 33+) Signature Lens** | Zero-dep AGSL `RuntimeShader` (SDF rounded box + Snell bevel refraction + RGB dispersion + Fresnel glint) | [04-jetpack-compose-glass-cookbook.md](references/04-jetpack-compose-glass-cookbook.md) |
| **Android Floating Top/Bottom Bars (Live Blur)** | `chrisbanes/haze` 2.x (`hazeSource` + `hazeBlur` + `HazeProgressive.verticalGradient` or `hazeGlass`) / `FletchMcKee/liquid` | [04-jetpack-compose-glass-cookbook.md](references/04-jetpack-compose-glass-cookbook.md) |
| **Android List Cards / API < 31 Light Glass** | Lightweight `AppleGlassSurface` (adaptive luminance wash + diagonal Fresnel border brush + zero heavy blur overdraw) | [04-jetpack-compose-glass-cookbook.md](references/04-jetpack-compose-glass-cookbook.md) |
| **Modern Web / Chrome / Safari** | CSS `backdrop-filter: blur(20px) saturate(180%)` + Fresnel `mask-composite: exclude` rim + `sRGB` SVG `feDisplacementMap` refraction | [05-web-and-flutter-glass.md](references/05-web-and-flutter-glass.md) |
| **Flutter (Impeller Engine)** | `AppleGlassSurface` (`BackdropFilter` + `ImageFilter.blur` + progressive `ShaderMask` + `_FresnelRimPainter` + `RepaintBoundary`) | [05-web-and-flutter-glass.md](references/05-web-and-flutter-glass.md) |

---

## Reference Documentation Map (Load On Demand)

- **Optics Math, Snell SDF, Chromatic Dispersion, Material Ladder & Contrast Polarity:** [references/01-optical-physics-and-materials.md](references/01-optical-physics-and-materials.md)
- **Motion × Glass Combo (Materialization, `GlassEffectContainer`, Progressive Scroll Edges, `HeroBoundsRegistry` Pairing):** [references/02-motion-combo-and-morphing.md](references/02-motion-combo-and-morphing.md)
- **SwiftUI & UIKit Guide (26+ Firewall, Toolbars, `UIVisualEffectView(UIGlassEffect)`, Pre-26 Compatibility):** [references/03-swiftui-and-uikit-glass.md](references/03-swiftui-and-uikit-glass.md)
- **Jetpack Compose Glass Cookbook (AGSL SDF Shader, `HazeProgressive`, Luminous Specular Rim, Combo With `apple-motion`):** [references/04-jetpack-compose-glass-cookbook.md](references/04-jetpack-compose-glass-cookbook.md)
- **Web & Flutter Glass Cookbook (CSS Fresnel Rim, `color-interpolation-filters="sRGB"` SVG Lens, Impeller Widget):** [references/05-web-and-flutter-glass.md](references/05-web-and-flutter-glass.md)
- **Accessibility Firewall, The 12 Deadly Glass Sins & Combined 12-Point Master Sign-Off Checklist:** [references/06-glass-audit-accessibility.md](references/06-glass-audit-accessibility.md)

---

## Standard Implementation & Polish Workflow

1. **Validate Placement First:** Confirm glass lives on the floating functional layer over dynamic/scrollable content — never on dense list items or flat single-color backdrops.
2. **Choose Optical Variant & Concentric Radius:** Pick `.regular` (default chrome) vs `.clear` (dimmed media overlay), and compute concentric inner corners (`R_inner = max(min, R_outer - padding)`).
3. **Wire Unified Sampling / Layering:** Group sibling controls inside one container (`GlassEffectContainer` / single `hazeSource`), guarantee zero stacked glass-on-glass, and keep images/avatars free of double pill backing.
4. **Animate via Materialization (`apple-motion`):** Ramp blur, tint, Fresnel rim, and scale (`0.94..1.0`) cleanly from one progress scalar (`fluidSpring` / `AppleSheet`) — never wrap live glass in `opacity < 1` or `.if()` helpers.
5. **Lock 120Hz & Accessibility Fallbacks:** Isolate scrolling underlays (`RepaintBoundary`, `hazeSource`), run scroll offsets inside compositor/draw phases, and verify Reduce Transparency + High Contrast legibility (`>= 4.5:1`).
6. **Verify Against Master Checklist:** Check all 12 Deadly Sins + static grep scans in [06-glass-audit-accessibility.md](references/06-glass-audit-accessibility.md).
