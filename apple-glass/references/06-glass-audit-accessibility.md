# Glass Audit, Accessibility Firewall & Master Review Checklist

How to audit translucent/glass interfaces for visual clarity, WCAG contrast compliance, 120Hz performance, and airtight integration with **`apple-motion`**.

---

## 1. The Accessibility Split: Free vs Owned

### What Native Apple Glass (26+) Handles Automatically
- **Reduce Transparency:** Increases frosting density and reduces lens transparency automatically.
- **Increase Contrast:** Switches to stark solid/high-contrast fills with clear outlines.
- **Appearance Slider / Dynamic Flip:** Adjusts foreground vibrancy (`color` + saturation) and small-bar light/dark polarity dynamically.
- *Do NOT fight or bypass system adaptation with hardcoded opaque hacks on iOS 26+!*

### What YOU Always Own (Across SwiftUI, Compose, Web, Flutter)
1. **Your Motion (`apple-motion` Reduce Motion):** Native systems never gate your `withAnimation` morphs or spring transitions — read `accessibilityReduceMotion` / `ANIMATOR_DURATION_SCALE` / `prefers-reduced-motion` per animated component!
2. **Your Contrast (`>= 4.5:1` Text / `>= 3:1` Large UI):** Vibrancy cannot rescue hairline light gray text over noisy photos. Keep primary text high-contrast bold/medium, and **enforce a dimming scrim behind `.clear` glass over bright media**.
3. **Never Tint-Only Semantics:** Since glass tint shifts subtly against colorful backgrounds, pair every status badge or active filter with text, icon geometry, or weight — never translucent color shift alone.
4. **Explicit Hit Shapes:** Always attach `.contentShape(Circle())` / `44×44pt` (`48×48dp`) minimum hit bounds on floating glass icon buttons.
5. **Custom / Cross-Platform Fallbacks:** In Compose, Web, and Flutter, explicitly honor `prefers-reduced-transparency` / high-contrast mode by swapping backdrop blur to a clean ~92–95% opaque semantic fill (`rememberReduceTransparency()`, `@media (prefers-reduced-transparency: reduce)`).

---

## 2. The 12 Deadly Glass Sins

| # | Sin | What Goes Wrong | Exact Fix |
|---|---|---|---|
| 1 | **Stacking Glass on Glass** | Inner glass has only outer blur to sample -> muddy grey contrast soup. | Max ONE dominant glass chrome layer per screen region; children on glass use solid fills/tints/vibrancy. |
| 2 | **Glass on Flat Solid Canvas** | Over `#000000` or solid gray there's zero tonal gradient to refract -> reads like cheap flat plastic. | Let rich content scroll edge-to-edge under floating chrome, or drop glass for a clean card surface. |
| 3 | **Glass on Scrolling List Rows** | 50+ dynamic backdrop blurs destroy 120Hz frame time (`8.3ms`) and ruin figure-ground hierarchy. | Put glass ONLY on persistent floating bars/HUDs above content; keep list items crisp non-blurred surfaces. |
| 4 | **`opacity < 1` on Glass View or Ancestor** | Forces offscreen compositing -> freezes/kills live refraction mid-animation! | Materialize via `.glassEffectTransition(.materialize)` or animate blur/tint/scale independently of group alpha. |
| 5 | **`.if()` Conditional Wrapper on `glassEffect`** | Destroys structural identity, resets child `@State`, kills animation, breaks iOS 27 compilation. | Toggle via `.glassEffect(on ? .regular : .identity)` or `isEnabled: on`. |
| 6 | **`.clipShape()` Applied After `glassEffect`** | Chops off perimeter edge lensing and desyncs hit testing. | Pass shape straight into `glassEffect(_:in:)`. |
| 7 | **`rotationEffect` on SwiftUI `glassEffect`** | Bounds drift and glass shape stretches/flickers with angle (confirmed iOS 26 bug). | Never rotate `glassEffect`; use UIKit `UIVisualEffectView(UIGlassEffect())` + `cornerConfiguration` if rotation is needed. |
| 8 | **Sibling Pills Not Inside One `GlassEffectContainer`** | Nearby pills sample independently and show mismatched lighting/colors; morph silently fails. | Group nearby/morphing glass controls inside ONE container with tuned `spacing:`. |
| 9 | **`if/else` Mutual-Exclusion Shape Morph** | Neither branch overlaps on any frame -> morph turns into abrupt jump/cut. | Animate ONE persistent glass view's frame + continuous corners while crossfading inner content! |
| 10 | **Opaque Dark Mode Over Bright Gradients** | Rendering Dark glass above blinding light backgrounds turns muddy charcoal. | Fix your underlying Dark Mode background palette instead of plastering bright white over dark glass. |
| 11 | **Missing `color-interpolation-filters="sRGB"` on Web SVG** | Browser defaults to `linearRGB`, washing out background details into neon/ghosting artifacts. | Always declare `color-interpolation-filters="sRGB"` on `<filter>`. |
| 12 | **Heavy Animated CSS Blur (`> 20px`) or `allowsHitTesting(false)`** | High-radius CSS blur stutters Safari; SwiftUI glass still animates squish under `.allowsHitTesting(false)`. | Keep animated blur `<= 16–20px`; use `.disabled(true)` to suppress touch reaction in SwiftUI. |

---

## 3. Master Combo Checklist (`apple-glass` × `apple-motion`)

Verify **every** box when building polished Apple-grade translucent & fluid UI:

- [ ] **Functional Separation:** Glass sits exclusively on floating chrome/bars/HUD controls over edge-to-edge scrolling/rich content — never on content list rows or empty monochrome backgrounds.
- [ ] **No Stacked Glass:** Zero glass-inside-glass; items *inside* a glass toolbar (avatars, thumbnails) hide shared glass (`sharedBackgroundVisibility(.hidden)`) instead of sitting on double material.
- [ ] **Materialized Transitions (Zero Group `opacity < 1`):** Glass reveals ramp blur/tint/rim highlights + scale (`0.94 -> 1.0`) under `apple-motion` (`AppleSheet` / `fluidSpring()`), never flattening backdrop sampling.
- [ ] **Trigger-Aware Physics (`apple-motion`):** Tap-triggered glass drawers use zero bounce (`damping 0.90–1.0`); drag/flick glass panels inherit release `VelocityTracker` + rubber-band at edges (`c = 0.55`).
- [ ] **Concentric G2 Geometry:** Nested glass controls satisfy `R_inner = max(min, R_outer - padding)`, and interactive predictive-back / card expansions interpolate corner radii cleanly (`cardRadius -> 0dp -> 30dp`).
- [ ] **Progressive Scroll-Edge Blending:** Top/bottom glass chrome softens content crossing edges (`scrollEdgeEffectStyle(.soft)` / `HazeProgressive.verticalGradient` / CSS `mask-image`) while reading scroll offsets strictly inside draw/renderer phase (`120Hz` safe).
- [ ] **Grazing Specular Catchlight (Cross-Platform):** Compose/Web/Flutter glass includes a crisp `1px` diagonal Fresnel rim (`top-left white -> transparent/soft bottom-right`) + saturation boost (`saturate(170–185%)`) so edges sparkle without harsh muddy borders.
- [ ] **Full Accessibility Compliance:** Reduce Transparency / Increase Contrast / High-Contrast fallback renders crystal-clear `>= 4.5:1` surfaces; Reduce Motion replaces zooms/slides with `150ms` crossfades while keeping 1:1 finger tracking; hit targets meet `>= 44×44pt`.

---

## 4. Quick Static Audit Commands

### SwiftUI / iOS
```bash
# Un-gated glass APIs, .if traps, or forbidden opacity/rotation combinations
grep -rn "glassEffect\|\.if(\|rotationEffect" --include="*.swift" .
# Nonexistent / misnamed APIs that must never ship
grep -rn "scrollExtensionMode\|DefaultGlassEffectShape\|UIViewCornerConfiguration\|layer\.cornerRadius" --include="*.swift" .
```

### Android Jetpack Compose
```powershell
# Catch heavy Backdrop blur / RuntimeShader accidentally inside LazyColumn items or unscoped draw loops
rg -n "hazeBlur|hazeGlass|RuntimeShader|RenderEffect\.createBlurEffect" app/src/main/java/
```

### Web CSS
```bash
# Check missing -webkit prefix, excessive blur > 20px, or missing sRGB SVG attribute
grep -rn "backdrop-filter\|feDisplacementMap" src/
```
