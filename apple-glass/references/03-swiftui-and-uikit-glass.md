# Apple Platforms Guide: SwiftUI & UIKit Glass (iOS 26+ & Fallbacks)

Verified SDK surface, availability firewall, toolbars/scroll-edge chrome, UIKit `UIVisualEffectView(UIGlassEffect)`, and pre-26 Material ladder compatibility.

---

## 1. Critical Availability & SDK Firewall

Always check exact OS version floors — circulating community blogs and LLM samples routinely misstate availability and invent nonexistent modifiers:

### Real Availability Matrix (iOS 26.0+ / macOS 26.0+ -> Unchanged in 27)
- `glassEffect(_:in:isEnabled:)`, `Glass` (`.regular`, `.clear`, `.identity`, `.tint(_:)`, `.interactive(_:)`), `GlassEffectContainer(spacing:)`, `glassEffectID(_:in:)`, `glassEffectUnion(id:namespace:)`, `glassEffectTransition(_:)` (`.matchedGeometry`, `.materialize`), `scrollEdgeEffectStyle(_:for:)` (`.automatic`, `.hard`, `.soft`), `tabBarMinimizeBehavior(_:)`, `sharedBackgroundVisibility(_:)` (scoped to `ToolbarContent`, NOT `View`), `backgroundExtensionEffect()`, `.buttonStyle(.glass)` / `.glassProminent` -> **iOS 26.0+, macOS 26.0+, tvOS 26.0+, watchOS 26.0+** (except toolbar/tab chrome unavailable where specified).
- **Correction on `.interactive()`:** Available on **both iOS 26.0 AND macOS 26.0** (Apple specifically pointer-tuned it for Mac!). Do not strip it on macOS SwiftUI.
- **Correction on `.glass(_:)` configurable button style:** Initializer taking custom `Glass` is **iOS 26.1+ / macOS 26.1+**.
- **Correction on `scrollEdgeEffectStyle` enum cases:** Real SDK cases are `.automatic`, `.hard`, `.soft` (`.sharp` / `.subtle` do NOT exist!).
- **Fabricated API Warning:** `scrollExtensionMode(.underSidebar)` does NOT exist — use **`backgroundExtensionEffect()`** (iOS/macOS/visionOS 26.0) on one underlying hero/wallpaper view in `NavigationSplitView` detail columns!
- **visionOS Split:** `glassEffect` / `GlassEffectContainer` / `scrollEdgeEffectStyle` are `@available(visionOS, unavailable)` (visionOS uses `glassBackgroundEffect()`, never use `glassBackgroundEffect` on iOS/macOS!). Meanwhile `ConcentricRectangle`, `backgroundExtensionEffect()`, and `tabBarMinimizeBehavior` work on visionOS 26.0.
- **Don't over-gate older APIs:** `matchedTransitionSource` & `.navigationTransition(.zoom)` are **iOS 18+** (not 26!); `appearsActive` is **iOS 18+/macOS 10.15+**; `ForEach` conforming to `ToolbarContent` back-deploys to iOS 16.

---

## 2. SwiftUI Modifier Order & Structural Rules

1. **`glassEffect` Goes LAST After Layout & Appearance:**
   ```swift
   Text("Filter")
       .font(.subheadline.weight(.semibold))
       .padding(.horizontal, 16)
       .padding(.vertical, 10)
       .glassEffect(.regular.tint(.blue).interactive(), in: .capsule)
   ```
   Applying padding *after* `glassEffect` starves the glass surface of its clickable capsule silhouette!
2. **Never Wrap `glassEffect` in a `.if()` Conditional Modifier Helper:**
   Swapping view types destroys SwiftUI structural identity, resets `@State`, and kills animation interpolation (**fails compilation on iOS 27 SDK**). Always toggle via value or `isEnabled`:
   ```swift
   content.glassEffect(isActive ? .regular : .identity, in: .rect(cornerRadius: 20))
   // or:
   content.glassEffect(.regular, in: .capsule, isEnabled: isActive)
   ```
3. **Custom-Shape Hit-Testing Safeguard:**
   Glass surface press animation covers the whole lens, yet icon-only circular/capsule buttons can drop edge taps unless `contentShape` matches the glass geometry explicitly:
   ```swift
   Button(action: action) {
       Image(systemName: "plus")
           .frame(width: 44, height: 44)
           .contentShape(Circle())
   }
   .buttonStyle(.glass)
   ```
4. **No Custom Shadows or Strokes on Native 26+ Glass:**
   The OS owns rim lighting, depth elevation, and Increase Contrast high-contrast outlines. Hand-drawn `.stroke()` or `.shadow()` fights Increase Contrast accessibility and creates muddy double borders.

---

## 3. Navigation Toolbars, Floating Controls & Scroll Edges

```swift
NavigationStack {
    ScrollView {
        FeedContent() // Flows edge-to-edge beneath glass bars!
    }
    .scrollEdgeEffectStyle(.soft, for: .top)
    .toolbar {
        ToolbarItem(id: "profile", placement: .topBarLeading) {
            UserAvatarView() // Image/swatch -> strip glass backdrop pill behind it!
        }
        .sharedBackgroundVisibility(.hidden)

        ToolbarItem(placement: .largeSubtitle) {
            Text("Updated just now")
        }

        ToolbarItemGroup(placement: .topBarTrailing) {
            Button("Search", systemImage: "magnifyingglass") { }
            Button("Add", systemImage: "plus") { }
                .buttonStyle(.glassProminent)
        }
    }
}
```

### Toolbar Hygiene Rules
- Use `.buttonStyle(.glass)` for secondary bar actions and `.buttonStyle(.glassProminent)` for primary CTA (never force `.glassProminent` on `.confirmationAction` — placement already promotes it).
- Group independent action clusters with `ToolbarSpacer(.fixed)` or `ToolbarSpacer(.flexible)` instead of stuffing raw `HStack`s into one `ToolbarItem`.
- Give surviving toolbar items a stable `id:` across navigation pushes so items don't re-animate redundantly on pop.
- **Never place read-only status badges or labels in regular `ToolbarItem` slots** — toolbar glass affordance tells users it's a button! Use `.largeSubtitle` or `navigationSubtitle` instead.

---

## 4. UIKit Glass (`UIVisualEffectView` + `UIGlassEffect`)

For UIKit view controllers or SwiftUI escape hatches (such as rotated glass views):

```swift
if #available(iOS 26.0, *) {
    let containerEffect = UIGlassContainerEffect()
    containerEffect.spacing = 24 // nearest-edge merge distance in points

    let containerView = UIVisualEffectView(effect: containerEffect)

    let glassEffect = UIGlassEffect()
    glassEffect.tintColor = .systemBlue
    glassEffect.isInteractive = true

    let pillView = UIVisualEffectView(effect: glassEffect)
    // REQUIRED since beta 4+: use cornerConfiguration, NOT layer.cornerRadius!
    pillView.cornerConfiguration = .capsule()

    let label = UILabel()
    label.text = "Action"
    // CRITICAL: Always add subviews to contentView, NEVER directly onto effectView!
    pillView.contentView.addSubview(label)
    containerView.contentView.addSubview(pillView)
}
```

### UIKit Pitfalls Avoided
- **Never emit `UIGlassEffect(glass:isInteractive:)`** or `UIViewCornerConfiguration(...)` — those LLM-invented initializers do not compile! Use `UIGlassEffect()` + properties and `.capsule()` / `.corners(radius: .fixed(20))` on `UICornerConfiguration`.
- When hosting SwiftUI glass inside `UIHostingController`, set `sizingOptions = [.intrinsicContentSize]` and prefer `navigationItem.titleView` over bar button wrappers for clean pill sizing.

---

## 5. Pre-26 Fallback & Minimal 3-Ingredient Compat Shim

Keep `#available(iOS 26.0, macOS 26.0, *)` cleanly isolated inside ONE shared `ViewModifier` so views stay pure and deletable when minimum OS rises:

```swift
private struct AppleGlassSurface<S: InsettableShape>: ViewModifier {
    let shape: S
    let tint: Color?
    let interactive: Bool

    func body(content: Content) -> some View {
        if #available(iOS 26.0, macOS 26.0, *) {
            let base = tint.map { Glass.regular.tint($0) } ?? .regular
            content.glassEffect(interactive ? base.interactive() : base, in: shape)
        } else {
            // Honest pre-26 fallback: Material + directional glint + 0.5pt hairline rim
            content
                .background {
                    shape
                        .fill(.regularMaterial)
                        .overlay {
                            shape.fill(
                                LinearGradient(
                                    colors: [.white.opacity(0.22), .clear, .black.opacity(0.06)],
                                    startPoint: .topLeading,
                                    endPoint: .bottomTrailing
                                )
                            )
                        }
                        .overlay {
                            shape.strokeBorder(
                                LinearGradient(
                                    colors: [.white.opacity(0.45), .white.opacity(0.10), .white.opacity(0.22)],
                                    startPoint: .topLeading,
                                    endPoint: .bottomTrailing
                                ),
                                lineWidth: 0.75
                            )
                        }
                }
        }
    }
}
```
> Keep `backgroundExtensionEffect()` and `scrollEdgeEffectStyle` `else` branches cleanly returning `self` rather than faking awkward mirrored scroll clones on iOS 18!
