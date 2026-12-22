# Jetpack Compose Apple Glass Cookbook (AGSL Lens, Haze Progressive & Adaptive Specular Glass)

Production Kotlin + Jetpack Compose implementations for Apple-grade frosted materials, progressive scroll-edge blur, and true AGSL `RuntimeShader` Liquid Glass across Android 10 through Android 15+ — designed to snap directly onto **`apple-motion`** (`AppMotion`, `applePressable`, `HeroBoundsRegistry`, `AppleLayeredNavigationHost`).

---

## 1. Architecture Strategy: 3-Tier Adaptive Android Glass

Android fragmentation requires deliberate tiering so glass looks astonishing on flagship devices and never crashes or stutters on API < 33:

| Tier | API Floor / Tool | Rendering Mechanism | Best For |
|---|---|---|---|
| **Tier 1: AGSL Refractive Liquid Lens** | **Android 13+ (API 33+)** (`RuntimeShader` + `RenderEffect`) | SDF rounded rectangle + surface gradient normal + Snell edge refraction + RGB dispersion + Fresnel specular rim. | Flagship hero HUD pills, sliding dock/segmented pill lenses, signature interactive dials. |
| **Tier 2: Haze 2.x Progressive Backdrop Blur** | **Compose Multiplatform (`dev.chrisbanes.haze`)** or `FletchMcKee/liquid` / `Kyant0/backdrop` | Live node-capture backdrop blur (`hazeBlur`, `HazeMaterials.regular/thin`) + `HazeProgressive.verticalGradient`. | Floating bottom nav bars, sticky top app bars, live frosted control centers over scrolling feeds. |
| **Tier 3: Luminous Frosted Surface & Fresnel Rim (Zero Deps)** | **All Android API 24+** (`Box` + `Brush.linearGradient` + optional `Modifier.blur` backing) | Dual-tone luminance adaptive fill + diagonal Fresnel hairline rim + subtle top catchlight + soft shadow. | Scrollable cards inside `LazyColumn` (where 50 live backdrop captures would blow the 8.3ms 120Hz budget!) & API < 31 fallback. |

---

## 2. Tier 1: Zero-Dependency AGSL `RuntimeShader` Liquid Glass Lens (API 33+)

Applies true curved-edge refraction, subtle RGB prism dispersion, top-left Fresnel specular glint, and continuous rounded-box SDF directly inside `Modifier.graphicsLayer { renderEffect = ... }` (GPU-only compositor pass):

```kotlin
package com.example.app.ui.theme

import android.graphics.RenderEffect
import android.graphics.RuntimeShader
import android.os.Build
import androidx.annotation.RequiresApi
import androidx.compose.runtime.*
import androidx.compose.ui.Modifier
import androidx.compose.ui.composed
import androidx.compose.ui.graphics.asComposeRenderEffect
import androidx.compose.ui.graphics.graphicsLayer
import androidx.compose.ui.layout.onSizeChanged
import androidx.compose.ui.platform.LocalDensity
import androidx.compose.ui.unit.Dp
import androidx.compose.ui.unit.dp
import org.intellij.lang.annotations.Language

@Language("AGSL")
private const val LIQUID_GLASS_LENS_AGSL = """
    uniform shader content;
    uniform float2 size;
    uniform float cornerRadius;
    uniform float bezelWidth;
    uniform float refractionStrength;
    uniform float dispersion;
    uniform float isDark;

    float sdRoundedBox(float2 p, float2 b, float r) {
        float2 q = abs(p) - b + r;
        return length(max(q, 0.0)) + min(max(q.x, q.y), 0.0) - r;
    }

    half4 main(float2 fragCoord) {
        float2 halfSize = size * 0.5;
        float2 p = fragCoord - halfSize;
        float maxR = min(cornerRadius, min(halfSize.x, halfSize.y));
        float d = sdRoundedBox(p, halfSize, maxR);

        if (d > 0.0) {
            return content.eval(fragCoord);
        }

        // SDF surface normal pointing outward near curved bezel
        float eps = 1.0;
        float2 grad = float2(
            sdRoundedBox(p + float2(eps, 0.0), halfSize, maxR) - sdRoundedBox(p - float2(eps, 0.0), halfSize, maxR),
            sdRoundedBox(p + float2(0.0, eps), halfSize, maxR) - sdRoundedBox(p - float2(0.0, eps), halfSize, maxR)
        );
        float gradLen = length(grad);
        float2 normal2D = gradLen > 0.0001 ? grad / gradLen : float2(0.0, 0.0);

        // Convex bevel ramp: 0 at interior plateau -> 1 at rim
        float bezel = 1.0 - smoothstep(-bezelWidth, 0.0, d);
        float lensProfile = sqrt(max(0.0, 1.0 - (1.0 - bezel) * (1.0 - bezel)));
        float2 offset = normal2D * (refractionStrength * bezel * lensProfile);

        // Subtle RGB wavelength dispersion (blue refracts stronger than red)
        half r = content.eval(clamp(fragCoord - offset * (1.0 - dispersion), float2(0.0), size)).r;
        half g = content.eval(clamp(fragCoord - offset, float2(0.0), size)).g;
        half b = content.eval(clamp(fragCoord - offset * (1.0 + dispersion), float2(0.0), size)).b;
        half4 refracted = half4(r, g, b, 1.0);

        // Grazing Fresnel specular catchlight from top-left (-0.55, -0.75)
        float3 surfaceN = normalize(float3(normal2D * bezel, max(0.25, 1.0 - bezel)));
        float3 lightDir = normalize(float3(-0.55, -0.75, 0.55));
        float spec = pow(max(dot(surfaceN, lightDir), 0.0), 14.0);
        float rimGlow = pow(bezel, 2.2) * (isDark > 0.5 ? 0.24 : 0.42);

        half3 glassTint = isDark > 0.5 ? half3(0.11, 0.12, 0.14) : half3(0.96, 0.97, 0.99);
        float tintMix = isDark > 0.5 ? 0.22 : 0.28;

        half3 lit = mix(refracted.rgb, glassTint, tintMix);
        lit += half3(1.0) * half(spec * 0.48 + rimGlow);

        return half4(lit, 1.0);
    }
"""

/**
 * Applies API 33+ optical Liquid Glass refraction over the child subtree / captured backdrop,
 * falling back cleanly without crash on older Android APIs.
 */
fun Modifier.appleLiquidRefraction(
    cornerRadius: Dp = 24.dp,
    bezelWidth: Dp = 20.dp,
    refractionPx: Float = 18f,
    dispersion: Float = 0.02f,
    isDark: Boolean,
    blurBehindRadius: Dp = 14.dp
): Modifier = composed {
    if (Build.VERSION.SDK_INT < Build.VERSION_CODES.TIRAMISU) return@composed this

    val density = LocalDensity.current
    var widthPx by remember { mutableFloatStateOf(1f) }
    var heightPx by remember { mutableFloatStateOf(1f) }
    val shader = remember { RuntimeShader(LIQUID_GLASS_LENS_AGSL) }

    this
        .onSizeChanged {
            widthPx = it.width.toFloat().coerceAtLeast(1f)
            heightPx = it.height.toFloat().coerceAtLeast(1f)
        }
        .graphicsLayer {
            val blurPx = with(density) { blurBehindRadius.toPx() }
            shader.setFloatUniform("size", widthPx, heightPx)
            shader.setFloatUniform("cornerRadius", with(density) { cornerRadius.toPx() })
            shader.setFloatUniform("bezelWidth", with(density) { bezelWidth.toPx() })
            shader.setFloatUniform("refractionStrength", refractionPx)
            shader.setFloatUniform("dispersion", dispersion)
            shader.setFloatUniform("isDark", if (isDark) 1f else 0f)

            val lensEffect = RenderEffect.createRuntimeShaderEffect(shader, "content")
            val combined = if (blurPx > 0.5f) {
                val blurEffect = RenderEffect.createBlurEffect(
                    blurPx, blurPx, android.graphics.Shader.TileMode.CLAMP
                )
                RenderEffect.createChainEffect(lensEffect, blurEffect)
            } else lensEffect

            renderEffect = combined.asComposeRenderEffect()
            clip = true
        }
}
```
> Note: On Android Views/Compose, `RenderEffect.createRuntimeShaderEffect` transforms the **node's own rendered content** unless fed by a backdrop capture container (`haze` / `liquid` / `AndroidLiquidGlass`). Use **Tier 2** below (`chrisbanes/haze` or `FletchMcKee/liquid`) when refracting an arbitrary scrolling `LazyColumn` behind a floating navbar!

---

## 3. Tier 2: Progressive Floating Glass Chrome with `chrisbanes/haze` 2.x

When building floating tab bars, headers, or control capsules over a scrolling list:

```kotlin
// build.gradle.kts:
// implementation("dev.chrisbanes.haze:haze:<latest>")
// implementation("dev.chrisbanes.haze:haze-blur:<latest>")
// implementation("dev.chrisbanes.haze:haze-blur-materials:<latest>")
// Optional refraction-driven glass module:
// implementation("dev.chrisbanes.haze:haze-glass:<latest>")

@Composable
fun AppleFloatingChromeLayout(
    isDark: Boolean,
    content: @Composable (PaddingValues) -> Unit
) {
    val hazeState = rememberHazeState()
    val reduceTransparency = rememberReduceTransparency()

    val topChromeStyle = remember(isDark, reduceTransparency) {
        HazeBlurStyle {
            blurRadius(if (reduceTransparency) 0.dp else 22.dp)
            tints(
                listOf(
                    HazeTint(
                        color = if (isDark) Color(0xCC16181D) else Color(0xCCF7F8FA),
                        blendMode = BlendMode.SrcOver
                    )
                )
            )
            noiseFactor(0.025f) // Eliminates blur banding like iOS etched glass!
        }
    }

    Box(Modifier.fillMaxSize()) {
        // CONTENT LAYER: Edge-to-edge scrolling source behind floating glass chrome!
        Box(
            Modifier
                .fillMaxSize()
                .hazeSource(state = hazeState)
        ) {
            content(PaddingValues(top = 84.dp, bottom = 96.dp))
        }

        // FUNCTIONAL TOP BAR: Progressive vertical fade (0 blur at scroll edge -> full frost at top)
        Box(
            modifier = Modifier
                .align(Alignment.TopCenter)
                .fillMaxWidth()
                .height(88.dp)
                .hazeBlur(input = HazeInput.Sources(hazeState), style = topChromeStyle) {
                    progressive = HazeProgressive.verticalGradient(
                        startIntensity = 1f,
                        endIntensity = 0f
                    )
                }
        )
    }
}
```
> Or with **`haze-glass`**: apply `Modifier.hazeGlass(input = HazeInput.Sources(hazeState), style = GlassStyle.regular.then { tint(...); shape(RoundedCornerShape(24.dp)) })` for refraction + depth lighting out of the box! Or **`FletchMcKee/liquid`** (`.liquefiable(liquidState)` on background, `.liquid(liquidState)` on floating bar) for customizable lens distortion.

---

## 4. Tier 3: Zero-Dependency Luminous Apple Glass Capsule + Fresnel Rim (Works API 24–35+, Combo With `apple-motion`)

For floating pills, chips, player bars, or pre-Android-12 surfaces that stay crisp in Light & Dark Mode with Fresnel rim lighting, adaptive luminance tint, zero blur overdraw jank, and full **`apple-motion` `applePressable`** integration:

```kotlin
@Composable
fun AppleGlassSurface(
    modifier: Modifier = Modifier,
    shape: Shape = RoundedCornerShape(24.dp),
    variant: AppleGlassVariant = AppleGlassVariant.Regular,
    isDark: Boolean = isSystemInDarkTheme(),
    reduceTransparency: Boolean = rememberReduceTransparency(),
    content: @Composable BoxScope.() -> Unit
) {
    val fillAlpha = when {
        reduceTransparency -> 0.94f
        variant == AppleGlassVariant.Clear -> if (isDark) 0.24f else 0.28f
        else -> if (isDark) 0.56f else 0.72f
    }

    val fillColor = if (isDark) {
        Color(0xFF1A1D24).copy(alpha = fillAlpha)
    } else {
        Color(0xFFFAFBFD).copy(alpha = fillAlpha)
    }

    // Grazing Fresnel Specular Rim (top-left bright catchlight -> soft mid -> subtle bounce rim)
    val specularBrush = remember(isDark) {
        Brush.linearGradient(
            colorStops = arrayOf(
                0.00f to Color.White.copy(alpha = if (isDark) 0.34f else 0.78f),
                0.35f to Color.White.copy(alpha = if (isDark) 0.08f else 0.22f),
                0.70f to Color.Black.copy(alpha = if (isDark) 0.18f else 0.04f),
                1.00f to Color.White.copy(alpha = if (isDark) 0.16f else 0.45f)
            )
        )
    }

    // Inner ambient top-sheen simulating room bounce overhead
    val innerSheen = remember(isDark) {
        Brush.verticalGradient(
            colors = listOf(
                Color.White.copy(alpha = if (isDark) 0.09f else 0.36f),
                Color.Transparent
            )
        )
    }

    Box(
        modifier = modifier
            .shadow(
                elevation = 16.dp,
                shape = shape,
                ambientColor = Color.Black.copy(alpha = if (isDark) 0.45f else 0.12f),
                spotColor = Color.Black.copy(alpha = if (isDark) 0.55f else 0.18f)
            )
            .clip(shape)
            .background(fillColor)
            .background(innerSheen)
            .border(width = 1.dp, brush = specularBrush, shape = shape),
        content = content
    )
}

enum class AppleGlassVariant { Regular, Clear }
```

### Checking Reduce Transparency / Accessibility Contrast on Android
```kotlin
@Composable
fun rememberReduceTransparency(): Boolean {
    val context = LocalContext.current
    return remember(context) {
        val resolver = context.contentResolver
        // Respect OEM / Android high-contrast text settings alongside system animation scale
        val highContrastText = try {
            android.provider.Settings.Secure.getInt(resolver, "high_text_contrast_enabled", 0) == 1
        } catch (_: Exception) { false }
        highContrastText
    }
}
```
Pair with `apple-motion`'s **`Modifier.applePressable(pressedScale = 0.965f)`** directly on clickable `AppleGlassSurface` pills/cards (keeping `graphicsLayer` scale strictly outside any inner bitmap blur so rim highlights compress crisply in sync with press!).
