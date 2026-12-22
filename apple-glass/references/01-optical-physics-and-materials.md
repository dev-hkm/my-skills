# Optical Physics, Luminance Vibrancy & Apple Material Hierarchy

Why Apple translucent surfaces look crisp, luminous, and organic instead of flat cloudy grey rectangles — covering both the classic Apple Materials system (`UIBlurEffect` / `UIVibrancyEffect` / `Material`) and Apple's optical **Liquid Glass** model (WWDC25+).

---

## 1. The Optical Stack: How Apple Builds Glass in Layers

Apple never draws a "transparent white rectangle." A believable glass surface is a strict 5-stage light pipeline (from back to front):

1. **Live Backdrop Source ($B$):** Underlying scrolling pixels, photography, gradients, or canvas content. Glass needs texture and color behind it — over flat monochrome black or grey, glass dies optically and reads as dull tinted plastic.
2. **Blur & Lensing Stage:**
   - **Classic Frosted Material:** Dual/Kawase or Gaussian downsampled blur ($Blur(B)$) scatters underlying pixels uniformly.
   - **Liquid Glass (Optical Lensing):** Samples edge gradients via a bevel curve so background content gently **bends/refracts** inward around perimeter curves, creating physical surface thickness.
3. **Luminance-Adaptive Saturation & Tint ($T$):**
   - Boost backdrop color saturation before/with blur (`saturate(1.6..1.85)`) so light doesn't wash out into dead gray mud!
   - Composite translucent surface wash:
     $$\text{Material}_{\text{base}} = (1 - \alpha_T) \cdot \text{Filter}(B) + \alpha_T \cdot C_T$$
4. **Fresnel Specular Rim & Inner Bevel Lighting:**
   - Real curved glass catches ambient room light along grazing perimeter edges (**Fresnel effect**):
     $$F(\mathbf{N}, \mathbf{V}) \propto (1 - \max(\mathbf{N} \cdot \mathbf{V},\ 0))^3$$
   - Simulated across 2D surfaces with a **diagonal 1px inner/outer border gradient** (`top-left 0.45..0.60 white -> mid 0.06 -> bottom-right 0.18..0.28 white`) plus a top `1px` bright inset catchlight and bottom soft contact shadow.
5. **Micro-Grain & Foreground Vibrancy ($N, V$):**
   - Optional ultra-subtle monochromatic grain ($\alpha_n \approx 0.015\text{--}0.03$) breaks digital 8-bit blur gradient banding (**posterization**):
     $$\text{Material}_{\text{matte}} = \text{Material}_{\text{base}} + \alpha_n \cdot (N - 0.5)$$
   - **Vibrancy Blending:** Foreground labels, dividers, and symbols pull luminance up/down dynamically against the sampled backdrop so thin text stays razor-sharp without opaque pills behind every word.

---

## 2. Snell's Law Refraction, Chromatic Dispersion & Bevel Math

For cross-platform shaders (AGSL `RuntimeShader`, GLSL/WebGL, Flutter Fragment Shader, Metal) simulating genuine Liquid Glass lenses:

### A. Rounded-Box Signed Distance Field (SDF)
Compute distance $d$ from local coordinate $\mathbf{p}$ inside a box of half-extents $\mathbf{b} = (w/2, h/2)$ and corner radius $r$:
$$\mathbf{q} = |\mathbf{p}| - \mathbf{b} + r, \qquad d(\mathbf{p}) = \|\max(\mathbf{q}, \mathbf{0})\| + \min(\max(q_x, q_y), 0) - r$$

- $d < 0$ is inside the glass shape; surface normal $\hat{\mathbf{n}}_{2\text{D}} = \text{normalize}(\nabla d)$ points cleanly outward everywhere along straight edges AND smooth G2 corners!

### B. Convex Bevel Profile & Edge Refraction
Map normalized penetration inward from the outer edge across `bezelWidth`:
- `bezel = 1.0 - smoothstep(-bezelWidth, 0.0, d)` (`0.0` at flat center, ramping smoothly to `1.0` at rim).
- Curved lens surface height gradient: $\text{curve} = \sqrt{\max(0,\ 1 - \text{bezel}^2)}$.
- Refraction strength ($\text{IOR}_{\text{crown}} \approx 1.50\text{--}1.52$): sample background backdrop shifted inward against $-\hat{\mathbf{n}}_{2\text{D}} \cdot (\text{IOR} - 1) \cdot \text{depth} \cdot \text{curve}$.

### C. Subtle Chromatic Dispersion (Prism Fringe)
Physical glass bends blue light slightly stronger than red light:
- Offset Red sample by `(1.0 - dispersion)`, Green by `1.0`, Blue by `(1.0 + dispersion)` (`dispersion ≈ 0.012–0.022` subtle — **never** heavy neon rainbow distortion unless an editorial hero showcase!).

---

## 3. Classic HIG Material Ladder vs Modern Liquid Glass Variants

### Classic Pre-26 Material Ladder (Frosted Hierarchy)

| Semantic Token | Density / Backdrop Bleed | Equivalent Web Blur + Tint (Light / Dark) | Primary Role |
|---|---|---|---|
| **`.ultraThinMaterial`** | Maximum transparency (~8–12% tint) | `blur(14px) saturate(165%)`, white `0.18` / dark `0.24` | Full-bleed floating overlays over vivid photography |
| **`.thinMaterial`** | Delicate scrim (~16–22% tint) | `blur(18px) saturate(175%)`, white `0.32` / dark `0.36` | Interactive widgets, floating media player pills |
| **`.regularMaterial`** | **Standard chrome default** (~35–48% tint) | `blur(22px) saturate(180%)`, white `0.56` / dark `0.58` | Toolbars, tab bars, sheets, persistent chrome |
| **`.thickMaterial`** | High legibility (~60–72% tint) | `blur(28px) saturate(185%)`, white `0.72` / dark `0.74` | Dense multi-column sidebars, popovers over busy text |
| **`.ultraThickMaterial`** | Maximum separation (~82% tint) | `blur(32px) saturate(185%)`, white `0.85` / dark `0.85` | Keyboards, high-legibility sheets |

### Liquid Glass Variants (WWDC25+ Model)

| Variant | Optical Behavior | Where to Use | Mandatory Safeguard |
|---|---|---|---|
| **`.regular`** | **Default for almost all chrome.** Medium optical density, full automatic light/dark backdrop polarity, automatic vibrant foreground text & content spillage. | Navigation bars, tab bars, action toolbars, floating controls, search pills. | Keep on the **floating functional layer** above scrolling content — never on content cards/rows. |
| **`.clear`** | High-transparency optical glass with **minimal background frosting** and *limited* automatic legibility adaptation. | Compact controls floating over **rich full-bleed photography or video**. | **Strict 3-condition gate:** (1) Media-rich backdrop, (2) Dimming layer (`black ~0.25..0.40`) under the control, (3) Bold/bright foreground glyphs. |
| **`.identity`** | "No glass" zero-effect state that preserves SwiftUI/Compose view structural identity. | Toggling glass cleanly on/off dynamically without remounting state. | Prefer ternary `.regular : .identity` over `.if` conditional wrapper removal. |

> **Coexistence Rule:** A single app **can and should** mix `.regular` (main navigation chrome) and `.clear` (video player overlay controls) across different regions. Consistency means **peer siblings in the same group** share one variant!

---

## 4. Luminance Polarity, Dark Mode & Chromatic Content Spillage

1. **Relative Luminance Equation:**
   $$Y = 0.2126 R + 0.7152 G + 0.0722 B$$
   - Small floating elements (tab bars, bottom pills, floating buttons) flip luminance polarity smoothly when bright or dark content passes beneath.
   - Large structural containers (sidebars, persistent menus) hold their polarity steady to avoid jarring full-panel flashing during continuous scroll.
2. **Dark Mode Bright-Backdrop Trap:**
   - In Dark Mode, rendering glass over pure light gray or glaring bright gradients makes dark tinted glass appear muddy charcoal. Apple confirms this is **intended optical physics** — the fix is keeping your app's own Dark Mode canvas backgrounds truly dark/rich, not hacking opaque white onto dark-mode glass.
3. **Content Spillage & Proximity Shadows:**
   - Vibrant imagery passing right up against floating chrome bleeds soft color temperature into the rim, while text scrolling beneath intensifies soft contact shadows slightly so floating controls never melt into high-contrast typography.

---

## 5. Golden Architectural Boundaries (Glass vs Solid Surface)

| Surface Role | Use Glass? | Why |
|---|---|---|
| **Floating Tab Bar / Bottom Pill / Navigation Chrome** | **Yes** | Floats permanently on the functional layer above moving content. |
| **Floating Action Cluster / Media Transport HUD** | **Yes** | Compact focal island that visibly refracts dynamic canvas/playback artwork underneath. |
| **Modal Controls / Compact Popover Over Vivid Hero** | **Selective** | Only when content behind has visual variety to refract (else use clean elevated card surface!). |
| **List Items, Table Rows, Settings Cells, Blog Prose** | **NO — NEVER** | Unbounded rows spawning individual backdrop blurs tank frame rates (`120Hz` budget fails) and erase figure-ground separation! |
| **Solid Monochrome Canvas (`#000000` / `#FFFFFF`)** | **NO** | Without tonal variation behind glass, refraction/blur has zero pixels to bend and looks like a broken flat rectangle. |
| **Glass Stacked Directly Inside Another Glass Sheet** | **NO — NEVER** | Double-sampling glass destroys optics and creates murky mud. Children *on top* of glass use clean solid fills, thin tints, or vibrancy! |
