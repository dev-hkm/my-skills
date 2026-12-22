# Cross-Platform Cookbook: SwiftUI, UIKit (`Wave`), Web/React & Flutter

How to achieve identical Apple fluidity, unhurried deceleration tails, interruptible velocity retargeting, and spatial continuity across SwiftUI, UIKit + `Wave`, Modern Web (`Motion` / CSS / View Transitions), and Flutter.

---

## 1. SwiftUI & UIKit (Native Apple Physics)

### A. SwiftUI Springs & Named App Vocabulary
Define **3–5 named app-wide animations** — never scatter inline `.spring(response:dampingFraction:)` magic numbers across views!

```swift
extension Animation {
    static let appleNav     = Animation.spring(duration: 0.41, bounce: 0.08)
    static let appleFluid   = Animation.spring(duration: 0.39, bounce: 0.12)
    static let appleControl = Animation.snappy(duration: 0.33, extraBounce: 0.0)
    static let applePress   = Animation.spring(duration: 0.25, bounce: 0.05)
    static let appleRelease = Animation.spring(duration: 0.36, bounce: 0.25)
}
```
> Remember: Apple's `.smooth`, `.snappy`, and `.bouncy` **all default to `duration: 0.5`** (`0.0`, `0.15`, `0.30` bounce respectively). Do not assume `.snappy` is `0.3s`.

### B. iOS 18+ Native Zoom Hero Transition (Zero Math Required)
Enforce all 5 silent preconditions (must be inside `NavigationStack`/`NavigationSplitView`/sheet, outermost view, shared ancestor `@Namespace`, stable item ID — NEVER `selected?.id ?? ""`):

```swift
@Namespace private var heroNS

ForEach(cards) { card in
    NavigationLink(value: card) {
        CardSummaryView(card: card)
    }
    .matchedTransitionSource(id: card.id, in: heroNS)
}
.navigationDestination(for: CardModel.self) { card in
    CardDetailView(card: card)
        .navigationTransition(.zoom(sourceID: card.id, in: heroNS))
}
```
*(In UIKit: set `detailVC.preferredTransition = .zoom { _ in return sourceCellView }`!)*

### C. Same-View Asymmetric Morph (`Dynamic Island` / Compact Card)
Animate container bounds cleanly while letting interior copy stagger and slightly blur/scale instead of stretching awkwardly:

```swift
struct AdaptivePill: View {
    @State private var expanded = false
    @Environment(\.accessibilityReduceMotion) private var reduceMotion

    var body: some View {
        ZStack {
            RoundedRectangle(cornerRadius: expanded ? 30 : 22, style: .continuous)
                .fill(.black)
                .frame(width: expanded ? 340 : 128, height: expanded ? 116 : 38)

            if expanded {
                ExpandedContent()
                    .transition(reduceMotion ? .opacity : .opacity.combined(with: .scale(scale: 0.94)))
            } else {
                CompactContent()
                    .transition(reduceMotion ? .opacity : .opacity.combined(with: .scale(scale: 0.88)))
            }
        }
        .animation(reduceMotion ? .easeOut(duration: 0.16) : .spring(duration: 0.36, bounce: 0.12), value: expanded)
        .onTapGesture { expanded.toggle() }
    }
}
```
*(Important: Always attach `.animation(..., value:)` **outside** the `if/else` conditional so exiting views keep their animation context during removal!)*

### D. Odometer Numbers + Scroll Renderer Effects + Continuous Reduce Motion
```swift
// 1. Odometer rolling numeric text (iOS 17+, automatically adapts under Reduce Motion)
Text(price, format: .currency(code: "USD"))
    .monospacedDigit()
    .contentTransition(.numericText(value: price))
    .animation(.snappy, value: price)

// 2. Renderer-side parallax (zero body re-evaluation!)
HeaderArtwork()
    .visualEffect { content, proxy in
        let minY = proxy.frame(in: .scrollView).minY
        return content.offset(y: minY > 0 ? -minY * 0.45 : 0)
    }

// 3. Coarsened threshold chrome toggle (never animate inside raw scroll!)
.onScrollGeometryChange(for: Bool.self) {
    $0.contentOffset.y + $0.contentInsets.top > 56
} action: { _, collapsed in
    withAnimation(reduceMotion ? .easeOut(duration: 0.15) : .snappy(duration: 0.30)) {
        isHeaderCollapsed = collapsed
    }
}
```

### E. UIKit `UIViewPropertyAnimator` + `jtrivedi/Wave` Velocity Handoff
In `Info.plist`, always enable 120Hz ProMotion frame rates when running display-linked physics on iOS:
```xml
<key>CADisableMinimumFrameDuration</key>
<true/>
```
And normalize velocity cleanly when handing off a pan gesture to UIKit `UISpringTimingParameters`:
```swift
func relativeVelocity(for gestureVelocity: CGFloat, from current: CGFloat, to target: CGFloat) -> CGFloat {
    let remaining = target - current
    guard abs(remaining) > 1.0 else { return 0 }
    return max(-25, min(25, gestureVelocity / remaining))
}
```
For 2D floating corners (Picture-in-Picture), drive `center.x` and `center.y` as **two independent 1D springs** (or use `Wave.animate(withSpring:gestureVelocity:)`) so diagonal flicks arc organically without a velocity kink.

---

## 2. Web, React & Motion (`motion.dev`)

### A. Canonical CSS Motion Tokens & Rules
```css
:root {
  --ease-apple-sheet: cubic-bezier(0.32, 0.72, 0, 1);
  --ease-apple-silk:  cubic-bezier(0.28, 0.11, 0.14, 1);
  --ease-out:         cubic-bezier(0.23, 1, 0.32, 1);
  --ease-in-out:      cubic-bezier(0.77, 0, 0.175, 1);
}

/* Tactile button compression: pointer-down immediate, children move together */
.apple-btn {
  transition: transform 160ms var(--ease-out);
}
.apple-btn:active {
  transform: scale(0.97);
}

/* Hover lift gated strictly behind fine pointer capability */
@media (hover: hover) and (pointer: fine) {
  .apple-card:hover {
    transform: translateY(-2px);
  }
}

/* Trigger-anchored popover: never scale(0), never center origin */
.apple-popover {
  transform-origin: var(--transform-origin, top left);
  transition:
    opacity 200ms var(--ease-out),
    transform 200ms var(--ease-out);
}
.apple-popover[data-starting-style],
.apple-popover[data-ending-style] {
  opacity: 0;
  transform: scale(0.95);
}

/* Reduced motion: keep comprehension fades, strip spatial travel */
@media (prefers-reduced-motion: reduce) {
  .apple-popover,
  .apple-drawer {
    transition: opacity 150ms ease !important;
    transform: none !important;
  }
}
```

### B. Swipeable Drawer With Projection, Rubber-Banding & Single Progress Scalar
```tsx
import { motion, useMotionValue, useTransform, animate } from "motion/react";

const project = (v: number, d = 0.998) => (v / 1000) * (d / (1 - d));
const rubberBand = (overshoot: number, dim: number, c = 0.55) =>
  (overshoot * dim * c) / (dim + c * Math.abs(overshoot));

export function AppleDrawer({ height = 420, onClose, children }: Props) {
  const y = useMotionValue(0);
  // Single progress source of truth drives backdrop + background depth scale
  const backdropOpacity = useTransform(y, [0, height], [0.42, 0]);
  const bgScale = useTransform(y, [0, height], [0.94, 1]);

  return (
    <>
      <motion.div className="backdrop" style={{ opacity: backdropOpacity }} />
      <motion.div
        drag="y"
        dragConstraints={{ top: 0 }}
        dragElastic={0.18}
        dragMomentum={false}
        style={{ y, touchAction: "pan-x" }}
        onDrag={(_, info) => {
          if (info.offset.y < 0) y.set(-rubberBand(-info.offset.y, height, 0.55));
        }}
        onDragEnd={(_, info) => {
          const projected = info.offset.y + project(info.velocity.y, 0.99);
          if (projected > height * 0.4 || info.velocity.y > 500) {
            animate(y, height, { type: "spring", bounce: 0, duration: 0.36, velocity: info.velocity.y })
              .then(onClose);
          } else {
            animate(y, 0, { type: "spring", bounce: 0.15, duration: 0.4, velocity: info.velocity.y });
          }
        }}
      >
        {children}
      </motion.div>
    </>
  );
}
```

### C. Web Hero / Tab Morph (`layoutId`) & Jakub Krehel Blur-Swap
```tsx
// Shared pill tab underline/background
{tabs.map((tab) => (
  <button key={tab.id} onClick={() => setActive(tab.id)}>
    {active === tab.id && (
      <motion.div
        layoutId="active-pill"
        transition={{ type: "spring", duration: 0.38, bounce: 0.12 }}
      />
    )}
    <span>{tab.label}</span>
  </button>
))}

// Icon / text swap (Copy -> Checkmark) using popLayout + micro-blur
<AnimatePresence mode="popLayout" initial={false}>
  <motion.span
    key={copied ? "check" : "copy"}
    initial={{ opacity: 0, scale: 0.82, filter: "blur(3px)" }}
    animate={{ opacity: 1, scale: 1, filter: "blur(0px)" }}
    exit={{ opacity: 0, scale: 0.82, filter: "blur(3px)" }}
    transition={{ duration: 0.18, ease: [0.23, 1, 0.32, 1] }}
  >
    {copied ? <CheckIcon /> : <CopyIcon />}
  </motion.span>
</AnimatePresence>
```
> **Motion GPU Rule:** On `motion` versions prior to `14.2`, animate the full `transform` string (`transform: "translateX(100px)"`) rather than `x`/`y`/`scale` shorthands under heavy list load; keep transition-time `filter: blur(...)` at `<= 16–20px`. Never use `transition: all`.

---

## 3. Flutter (`SpringDescription`, `SpringSimulation` & Cupertino Transitions)

Use exact conversion formulas to build Apple springs natively in Flutter `AnimationController`:

```dart
import 'dart:math' as math;
import 'package:flutter/physics.dart';
import 'package:flutter/animation.dart';

/// Convert Apple perceptual (response, dampingRatio) -> Flutter SpringDescription
SpringDescription appleSpring({
  double response = 0.40,
  double dampingRatio = 0.90,
  double mass = 1.0,
}) {
  final omega = (2 * math.pi) / response;
  final stiffness = omega * omega * mass;
  final damping = 2 * dampingRatio * math.sqrt(stiffness * mass);
  return SpringDescription(mass: mass, stiffness: stiffness, damping: damping);
}

// Canonical Flutter Cubic deceleration curves
const Curve appleSheetCurve = Cubic(0.32, 0.72, 0.0, 1.0);
const Curve appleSilkCurve = Cubic(0.28, 0.11, 0.14, 1.0);
```

### Driving Drag-Release Velocity Into `AnimationController`
```dart
void handleDragEnd(AnimationController controller, double dragVelocityPxPerSec, double totalDistancePx) {
  final unitVelocity = dragVelocityPxPerSec / totalDistancePx;
  final simulation = SpringSimulation(
    appleSpring(response: 0.35, dampingRatio: 0.82),
    controller.value, // start from exact current value (interruptible!)
    targetValue,      // 0.0 or 1.0
    unitVelocity,     // preserves release momentum!
  );
  controller.animateWith(simulation);
}
```
And for full-screen pushes on Flutter, wrap routes with `CupertinoPageRoute` (or combine `CupertinoPageTransition` secondary `0.33` horizontal parallax shift + leading edge gradient shadow) instead of abrupt Material fades.
