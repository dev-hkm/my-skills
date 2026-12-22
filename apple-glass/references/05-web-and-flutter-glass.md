# Web (CSS + SVG Refraction) & Flutter Impeller Glass Cookbook

Production optical glass implementations for modern browsers and Flutter's Impeller engine, built to interlock cleanly with **`apple-motion`** curves (`cubic-bezier(0.32, 0.72, 0, 1)`, `--ease-out`, `SpringSimulation`).

---

## 1. Web: CSS `backdrop-filter` + SVG Refraction & Fresnel Rim

### Core Optical Tokens (`apple-glass.css`)
```css
:root {
  --glass-bg-light: rgba(250, 251, 253, 0.58);
  --glass-bg-dark:  rgba(24, 26, 32, 0.58);
  --glass-clear-bg: rgba(255, 255, 255, 0.14);

  --glass-blur: blur(20px) saturate(180%);
  --glass-shadow-light:
    0 12px 32px rgba(0, 0, 0, 0.10),
    0 2px 6px rgba(0, 0, 0, 0.05),
    inset 0 1px 0 rgba(255, 255, 255, 0.72);
  --glass-shadow-dark:
    0 18px 40px rgba(0, 0, 0, 0.45),
    inset 0 1px 0 rgba(255, 255, 255, 0.22);
}
```

### Full Fresnel Rim + Material Base + Motion Materialization
Uses CSS `mask-composite: exclude` so the `1px` diagonal specular bevel hugs curved corners cleanly without darkening the center:

```css
.apple-glass {
  position: relative;
  border-radius: 24px;
  background: var(--glass-bg-dark);
  backdrop-filter: var(--glass-blur);
  -webkit-backdrop-filter: var(--glass-blur);
  box-shadow: var(--glass-shadow-dark);
  /* Paired with apple-motion curves — NEVER transition opacity on backdrop container alone! */
  transition:
    transform 260ms cubic-bezier(0.23, 1, 0.32, 1),
    backdrop-filter 340ms cubic-bezier(0.32, 0.72, 0, 1),
    box-shadow 340ms cubic-bezier(0.32, 0.72, 0, 1);
}

/* Top-left grazing Fresnel rim light */
.apple-glass::before {
  content: "";
  position: absolute;
  inset: 0;
  border-radius: inherit;
  padding: 1px;
  pointer-events: none;
  background: linear-gradient(
    135deg,
    rgba(255, 255, 255, 0.52) 0%,
    rgba(255, 255, 255, 0.10) 32%,
    rgba(255, 255, 255, 0.02) 55%,
    rgba(255, 255, 255, 0.24) 100%
  );
  mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0);
  mask-composite: exclude;
  -webkit-mask-composite: xor;
}

/* Tactile press from apple-motion */
.apple-glass-interactive:active {
  transform: scale(0.968);
}

/* Progressive scroll-edge chrome mask (fades frost smoothly into content!) */
.apple-glass-header-progressive {
  backdrop-filter: blur(22px) saturate(180%);
  -webkit-backdrop-filter: blur(22px) saturate(180%);
  mask-image: linear-gradient(to bottom, #000 58%, transparent 100%);
  -webkit-mask-image: linear-gradient(to bottom, #000 58%, transparent 100%);
}

@media (prefers-reduced-transparency: reduce) {
  .apple-glass,
  .apple-glass-header-progressive {
    backdrop-filter: none;
    -webkit-backdrop-filter: none;
    background: rgba(24, 26, 32, 0.94);
    mask-image: none;
  }
}
```

### Chromium Liquid Refraction + Dispersion SVG Filter (`color-interpolation-filters="sRGB"`!)
Always set `color-interpolation-filters="sRGB"` — omitting it runs SVG displacement in `linearRGB` and destroys mid-tone texture contrast! Use `backdrop-filter: blur(12px) url(#apple-liquid-refract)` where Safari/Firefox automatically keep their crisp blurred `.apple-glass` style:

```html
<svg width="0" height="0" style="position:absolute" aria-hidden="true">
  <defs>
    <!-- Feed a smooth radial/bevel gradient image or procedural feTurbulence map into #glass-bezel -->
    <filter id="apple-liquid-refract" color-interpolation-filters="sRGB" x="0%" y="0%" width="100%" height="100%">
      <feImage href="#glass-bezel-map" result="bevelMap" preserveAspectRatio="none" />
      <feDisplacementMap
        in="SourceGraphic"
        in2="bevelMap"
        scale="22"
        xChannelSelector="R"
        yChannelSelector="G"
        result="refracted" />
      <feGaussianBlur in="refracted" stdDeviation="0.4" />
    </filter>
  </defs>
</svg>
```

> **Web GPU Budget Warnings:**
> 1. Never nest one `backdrop-filter` glass element inside another `backdrop-filter` parent (browsers isolate compositing layers and kill sampling!).
> 2. Keep animated `blur()` radii **$\le 20\text{px}$** (especially in Safari where heavy dynamic blur causes severe frame drops).
> 3. Use CSS `backdrop-filter` ONLY on floating functional chrome/hero surfaces, NOT on 100 scrolling table rows.

---

## 2. Flutter (Impeller Frosted Glass + Progressive Mask + Specular Rim)

Flutter's **Impeller** engine renders `ImageFilter.blur` cleanly at 120Hz when heavy scrolling backgrounds stay wrapped inside `RepaintBoundary`. Pair this widget with `apple-motion`'s `SpringSimulation` and `appleSheetCurve`:

```dart
import 'dart:ui';
import 'package:flutter/material.dart';

class AppleGlassSurface extends StatelessWidget {
  final Widget child;
  final double borderRadius;
  final double blurSigma;
  final bool clearVariant;
  final bool progressiveFade;

  const AppleGlassSurface({
    super.key,
    required this.child,
    this.borderRadius = 24.0,
    this.blurSigma = 20.0,
    this.clearVariant = false,
    this.progressiveFade = false,
  });

  @override
  Widget build(BuildContext context) {
    final isDark = Theme.of(context).brightness == Brightness.dark;
    final disableTranslucency = MediaQuery.highContrastOf(context);

    final bgColor = disableTranslucency
        ? (isDark ? const Color(0xF0181A20) : const Color(0xF0FAFBFD))
        : clearVariant
            ? (isDark ? const Color(0x38181A20) : const Color(0x38FFFFFF))
            : (isDark ? const Color(0x90181A20) : const Color(0xB8FAFBFD));

    final rrect = BorderRadius.circular(borderRadius);

    Widget surface = CustomPaint(
      painter: _FresnelRimPainter(borderRadius: borderRadius, isDark: isDark),
      child: DecoratedBox(
        decoration: BoxDecoration(color: bgColor, borderRadius: rrect),
        child: child,
      ),
    );

    if (!disableTranslucency) {
      surface = BackdropFilter(
        filter: ImageFilter.blur(sigmaX: blurSigma, sigmaY: blurSigma),
        child: surface,
      );
    }

    if (progressiveFade) {
      surface = ShaderMask(
        shaderCallback: (bounds) => const LinearGradient(
          begin: Alignment.topCenter,
          end: Alignment.bottomCenter,
          colors: [Colors.white, Colors.white, Colors.transparent],
          stops: [0.0, 0.62, 1.0],
        ).createShader(bounds),
        blendMode: BlendMode.dstIn,
        child: surface,
      );
    }

    return ClipRRect(borderRadius: rrect, child: surface);
  }
}

class _FresnelRimPainter extends CustomPainter {
  final double borderRadius;
  final bool isDark;

  const _FresnelRimPainter({required this.borderRadius, required this.isDark});

  @override
  void paint(Canvas canvas, Size size) {
    final rect = Offset.zero & size;
    final rrect = RRect.fromRectAndRadius(rect, Radius.circular(borderRadius));
    final paint = Paint()
      ..style = PaintingStyle.stroke
      ..strokeWidth = 1.0
      ..shader = LinearGradient(
        begin: Alignment.topLeft,
        end: Alignment.bottomRight,
        colors: isDark
            ? [Colors.white.withOpacity(0.36), Colors.white.withOpacity(0.06), Colors.white.withOpacity(0.18)]
            : [Colors.white.withOpacity(0.75), Colors.white.withOpacity(0.18), Colors.white.withOpacity(0.42)],
        stops: const [0.0, 0.45, 1.0],
      ).createShader(rect);
    canvas.drawRRect(rrect, paint);
  }

  @override
  bool shouldRepaint(_FresnelRimPainter old) =>
      old.borderRadius != borderRadius || old.isDark != isDark;
}
```
> **Flutter Perf Tip:** Always isolate busy `ListView.builder` / camera / chart content beneath `AppleGlassSurface` inside a `RepaintBoundary` so backdrop blur only composites already-rasterized textures!
