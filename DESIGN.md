# Design System: Intentive — iOS (Expo / React Native)

**iOS Foundation:** [Apple HIG — Designing for iOS](https://developer.apple.com/design/human-interface-guidelines/designing-for-ios)
**Platform:** iOS 18 (iPhone, Face ID devices)
**Stack:** Expo SDK / React Native
**Brand Voice:** Quietly editorial print magazine, voice-AI product

---

## 0. Brand Overview

Intentive reads like a **quietly editorial print magazine that happens to be a voice-AI product**. The base canvas is off-white (`#f5f5f5`) holding warm near-black ink (`#0c0a09`). The brand voltage is **photographic and atmospheric, not chromatic**: soft pastel gradient orbs (mint, peach, lavender, sky, rose) drift through surfaces as the only color moments. There is no neon accent, no saturated CTA color, no dark-canvas dev-tools atmosphere.

Type pairs **Waldenburg Light** (custom serif at weight 300) for display with **Inter** for body, navigation, and captions. The 300 display weight is the editorial signature — never bold, never heavy. CTAs are subtle: a near-black ink pill is the primary action; a transparent outline is the secondary.

**Key characteristics:**
- Off-white canvas, warm near-black ink. No saturated CTA color.
- Single primary action: ink pill. Atmospheric gradients carry visual brand voltage.
- Display runs Waldenburg Light at weight 300 — editorial magazine voice.
- Body runs Inter at 400 with subtle letter-spacing (+0.15–0.18px).
- Pastel gradient orbs (5 tokens: mint, peach, lavender, sky, rose) used as atmospheric decoration only.
- Soft pill geometry for CTAs; `16pt` radius for cards.
- 96pt section rhythm (intentional brand pacing — see Section 5).

---

## 1. iOS Design Principles

Apple's iOS platform governs three foundational constraints — Intentive's brand operates within them, not against them:

- **Clarity** — Text is legible at every size. Icons are precise. Every element sharpens focus on what matters. Waldenburg's editorial weight and Inter's clean geometry both serve clarity naturally.
- **Deference** — The UI serves the content. Intentive's restrained ink-on-canvas palette is already deferential: no bright CTAs, no aggressive chrome. The interface recedes; the voice content leads.
- **Depth** — Communicated through iOS materials (blur + translucency via `expo-blur`) and Intentive's atmospheric gradient orbs — never through heavy shadows or flat color stacking.

**Platform character:** iPhone is intimate and personal — single-column, gesture-driven, thumb-operable. Every layout is optimized for one hand. Intentive's generous whitespace and editorial pacing translate naturally to the narrow canvas.

---

## 2. Color System

Intentive's palette replaces Apple's default blue-accented system. iOS system colors remain active for any truly system-rendered UI — but all custom views use Intentive tokens exclusively.

### Brand & Interaction

| Descriptive Name | Hex | Token | Functional Role |
|---|---|---|---|
| Ink Primary | `#292524` | `{colors.primary}` | Primary CTA pill background, primary interactive tint |
| Ink Primary Active | `#0c0a09` | `{colors.primary-active}` | Press/active state on ink pill |
| On Primary | `#ffffff` | `{colors.on-primary}` | Text on ink pill buttons |

> **Rule:** The ink pill is the **only** primary action color. Never introduce a saturated accent color.

### Surface Colors

| Descriptive Name | Hex | Token | Functional Role |
|---|---|---|---|
| Canvas | `#f5f5f5` | `{colors.canvas}` | Off-white page floor — primary background |
| Canvas Soft | `#fafafa` | `{colors.canvas-soft}` | Lighter band for subtle alternating sections |
| Canvas Deep | `#0c0a09` | `{colors.canvas-deep}` | Dark section canvas (hero bands, dark CTAs) |
| Surface Card | `#ffffff` | `{colors.surface-card}` | Pure white card surface |
| Surface Strong | `#f0efed` | `{colors.surface-strong}` | Badges, voice-icon plates, secondary fills |
| Surface Dark | `#0c0a09` | `{colors.surface-dark}` | Dark hero / CTA band |
| Surface Dark Elevated | `#1c1917` | `{colors.surface-dark-elevated}` | Cards on dark canvas |

### Text Colors

| Descriptive Name | Hex | Token | Functional Role |
|---|---|---|---|
| Ink | `#0c0a09` | `{colors.ink}` | Display text, primary headlines |
| Body | `#4e4e4e` | `{colors.body}` | Default running body text |
| Body Strong | `#292524` | `{colors.body-strong}` | Emphasized body / subheads |
| Muted *(iOS-adjusted)* | `#726e65` | `{colors.muted}` | Sub-titles, supporting copy — see contrast note |
| Muted Soft | `#a8a29e` | `{colors.muted-soft}` | Disabled text, placeholders (WCAG exempts disabled) |
| On Dark | `#ffffff` | `{colors.on-dark}` | Text on dark hero bands |
| On Dark Soft | `#a8a29e` | `{colors.on-dark-soft}` | Muted text on dark bands |

> **Contrast note — Muted:** The brand web token `#777169` yields 4.48:1 on canvas `#f5f5f5`, which technically misses WCAG AA (4.5:1) for normal-sized body text. For iOS, use the adjusted value `#726e65` which passes at 4.74:1 on canvas and 5.15:1 on Surface Card. `{colors.muted-soft}` (`#a8a29e`) is used exclusively for disabled/placeholder text, which WCAG 2.1 exempts from contrast requirements.

### Interactive Border Token (iOS-specific)

| Descriptive Name | Hex | Token | Functional Role |
|---|---|---|---|
| Interactive Border | `#8a857e` | `{colors.interactive-border}` | Outline button border, standalone input stroke (passes WCAG 2.1 SC 1.4.11 non-text contrast 3:1 on all Intentive surfaces) |

> `{colors.hairline-strong}` (#d6d3d1) at ~1.3:1 fails WCAG 2.1 SC 1.4.11 (Non-text Contrast, 3:1) and must not be used for interactive component borders.

### Hairlines & Borders

| Descriptive Name | Hex | Token | Functional Role |
|---|---|---|---|
| Hairline | `#e7e5e4` | `{colors.hairline}` | Default 1px card border, list divider |
| Hairline Soft | `#f0efed` | `{colors.hairline-soft}` | Lighter divider, subtle panel outline |
| Hairline Strong | `#d6d3d1` | `{colors.hairline-strong}` | Decorative panel outlines only (not for interactive borders) |

### Atmospheric Gradient Tokens (signature brand)

| Descriptive Name | Hex | Token | Character |
|---|---|---|---|
| Gradient Mint | `#a7e5d3` | `{colors.gradient-mint}` | Fresh, clean — primary hero orb |
| Gradient Peach | `#f4c5a8` | `{colors.gradient-peach}` | Warm, human — voice content sections |
| Gradient Lavender | `#c8b8e0` | `{colors.gradient-lavender}` | Creative, expansive |
| Gradient Sky | `#a8c8e8` | `{colors.gradient-sky}` | Informational, open |
| Gradient Rose | `#e8b8c4` | `{colors.gradient-rose}` | Emotive, expressive |

> **Rule:** Gradient orbs appear **only** as soft radial-gradient atmospheric blooms. Never as button fills, text colors, or card backgrounds. In dark mode, orb opacity reduces to 40–50% (from 60–80% in light).

### Semantic Colors

| Descriptive Name | Light Hex | Dark Hex | Token | Usage |
|---|---|---|---|---|
| Success | `#16a34a` | `#4ade80` | `{colors.semantic-success}` | Confirmations, success states |
| Error | `#dc2626` | `#f87171` | `{colors.semantic-error}` | Validation errors, destructive confirmations |

> **Semantic error deviation:** iOS HIG's default destructive red is `#FF3B30`. Intentive uses `#dc2626` (light) / `#f87171` (dark) — a deliberate brand decision. Dark mode `#f87171` achieves 7.15:1 on dark canvas, passing AA.

### Complete Dark Mode Token Mapping

Dark mode is a **required, first-class feature** — not an optional theme. In Expo, use the `useColorScheme` hook from `react-native` and resolve tokens at the theme layer.

```tsx
// themes/tokens.ts
import { useColorScheme } from 'react-native';

const lightTokens = {
  canvas: '#f5f5f5',
  surfaceCard: '#ffffff',
  ink: '#0c0a09',
  body: '#4e4e4e',
  muted: '#726e65',
  primary: '#292524',
  onPrimary: '#ffffff',
  // ... all tokens
};

const darkTokens = {
  canvas: '#0c0a09',
  surfaceCard: '#1c1917',
  ink: '#f5f5f5',
  body: '#d6d3d1',
  muted: '#a8a29e',
  primary: '#f5f5f5',
  onPrimary: '#0c0a09',
  // ... all tokens
};

export function useTokens() {
  const scheme = useColorScheme();
  return scheme === 'dark' ? darkTokens : lightTokens;
}
```

```tsx
// usage in any component
const t = useTokens();
<View style={{ backgroundColor: t.canvas }}>
  <Text style={{ color: t.ink }}>Hello</Text>
</View>
```

| Token | Light | Dark | Notes |
|---|---|---|---|
| `{colors.canvas}` | `#f5f5f5` | `#0c0a09` | Roles invert |
| `{colors.canvas-soft}` | `#fafafa` | `#0f0d0c` | Slight dark elevation |
| `{colors.canvas-deep}` | `#0c0a09` | `#f5f5f5` | Inverted |
| `{colors.surface-card}` | `#ffffff` | `#1c1917` | Card surface |
| `{colors.surface-strong}` | `#f0efed` | `#292524` | Badge fill, icon plate |
| `{colors.surface-dark}` | `#0c0a09` | `#f5f5f5` | Inverted in dark |
| `{colors.surface-dark-elevated}` | `#1c1917` | `#f0efed` | Inverted |
| `{colors.hairline}` | `#e7e5e4` | `#292524` | Dividers |
| `{colors.hairline-soft}` | `#f0efed` | `#1c1917` | |
| `{colors.hairline-strong}` | `#d6d3d1` | `#3c3836` | Decorative borders only |
| `{colors.interactive-border}` | `#8a857e` | `#5c5652` | Outline button, input border |
| `{colors.ink}` | `#0c0a09` | `#f5f5f5` | Display + primary text |
| `{colors.body}` | `#4e4e4e` | `#d6d3d1` | Body text |
| `{colors.body-strong}` | `#292524` | `#f0efed` | Emphasized body |
| `{colors.muted}` | `#726e65` | `#a8a29e` | Sub-titles, supporting copy |
| `{colors.muted-soft}` | `#a8a29e` | `#78716c` | Disabled text, placeholders |
| `{colors.primary}` | `#292524` | `#f5f5f5` | CTA pill — inverts to light on dark canvas |
| `{colors.primary-active}` | `#0c0a09` | `#ffffff` | CTA press state |
| `{colors.on-primary}` | `#ffffff` | `#0c0a09` | Text on CTA pill |
| `{colors.on-dark}` | `#ffffff` | `#0c0a09` | Inverted in dark mode |
| `{colors.on-dark-soft}` | `#a8a29e` | `#777169` | Muted inverted |
| `{colors.semantic-success}` | `#16a34a` | `#4ade80` | Success |
| `{colors.semantic-error}` | `#dc2626` | `#f87171` | Error |
| `{colors.gradient-*}` | (see above) | same hex, 40–50% opacity | Atmospheric only |

---

## 3. Typography

### Font Families

Load **Waldenburg Light** and **Inter** as custom fonts via `expo-font`:

```tsx
// app/_layout.tsx
import { useFonts } from 'expo-font';

const [loaded] = useFonts({
  'Waldenburg-Light': require('../assets/fonts/Waldenburg-Light.otf'),
  'Inter-Regular': require('../assets/fonts/Inter-Regular.ttf'),
  'Inter-Medium': require('../assets/fonts/Inter-Medium.ttf'),
  'Inter-SemiBold': require('../assets/fonts/Inter-SemiBold.ttf'),
});
```

**Fallbacks:**
- Waldenburg → `EB Garamond` at weight 300, or `GT Sectra`
- Inter → `System` (SF Pro on iOS — acceptable if Inter is unavailable)
- System UI chrome (native alerts, action sheets): always SF Pro — do not override

> **Rule:** Waldenburg stays at weight 300 everywhere. Never bold display copy. Inter body stays at 400/500.

### Dynamic Type — React Native Font Scaling

React Native's `Text` component respects the user's preferred text size via `allowFontScaling` (default `true`). This is the Expo equivalent of `UIFontMetrics` — no additional wrapping is required, but you must not disable it.

```tsx
// Correct — scales with user's text size preference
<Text
  style={{ fontFamily: 'Waldenburg-Light', fontSize: 34 }}
  allowFontScaling={true}
/>

// WRONG — breaks Dynamic Type / Accessibility text size
<Text
  style={{ fontFamily: 'Waldenburg-Light', fontSize: 34 }}
  allowFontScaling={false}  // never set this to false
/>
```

Use `maxFontSizeMultiplier` to cap runaway scaling on display text where layout breaks at extreme sizes — but only after testing at Accessibility XXXL:

```tsx
// Cap display text at 1.5× — use sparingly, test at all sizes
<Text
  style={{ fontFamily: 'Waldenburg-Light', fontSize: 34 }}
  allowFontScaling={true}
  maxFontSizeMultiplier={1.5}
/>
```

To read the current font scale factor programmatically:

```tsx
import { PixelRatio } from 'react-native';
const fontScale = PixelRatio.getFontScale(); // 1.0 = default, 1.3 = larger, etc.
```

> **Navigation bar title fonts:** In `expo-router`, set `headerLargeTitleStyle` for the Waldenburg large title and `headerTitleStyle` for the Inter inline title. Both support `fontFamily` — React Native handles the font scaling. The Waldenburg 300 → Inter 500 shift on scroll collapse is an **intentional brand decision** — the editorial serif scrolls away, the functional sans-serif takes over for navigation context.

```tsx
// app/(tabs)/_layout.tsx with expo-router
<Stack.Screen
  options={{
    headerLargeTitle: true,
    headerLargeTitleStyle: {
      fontFamily: 'Waldenburg-Light',
      fontSize: 34,
    },
    headerTitleStyle: {
      fontFamily: 'Inter-Medium',
      fontSize: 17,
    },
    headerTintColor: t.ink,
    headerStyle: { backgroundColor: t.canvas },
    headerTransparent: true,
    headerBlurEffect: 'regular', // expo-router blur
  }}
/>
```

### Type Scale with iOS Dynamic Type Mapping

| Token | Size | Weight | Family | Line Height | Letter Spacing | iOS Base Style | Use |
|---|---|---|---|---|---|---|---|
| `{typography.display-mega}` | 34pt | 300 | Waldenburg | 1.05 | −1.5pt | `.largeTitle` | App hero h1, splash screens |
| `{typography.display-xl}` | 28pt | 300 | Waldenburg | 1.08 | −0.75pt | `.title` | Section heroes |
| `{typography.display-lg}` | 22pt | 300 | Waldenburg | 1.17 | −0.3pt | `.title2` | Section heads |
| `{typography.display-md}` | 20pt | 300 | Waldenburg | 1.13 | −0.25pt | `.title3` | Card group titles |
| `{typography.display-sm}` | 17pt | 300 | Waldenburg | 1.2 | 0pt | `.headline` size | Sub-section labels ⚠️ see note |
| `{typography.title-md}` | 17pt | 500 | Inter | 1.35 | 0pt | `.headline` | Component titles, nav inline title |
| `{typography.title-sm}` | 15pt | 500 | Inter | 1.44 | +0.1pt | `.subheadline` | List labels, row titles |
| `{typography.body-md}` | 17pt | 400 | Inter | 1.5 | +0.15pt | `.body` | Default running text |
| `{typography.body-strong}` | 17pt | 500 | Inter | 1.5 | +0.15pt | `.body` | Emphasized body |
| `{typography.body-sm}` | 15pt | 400 | Inter | 1.47 | +0.13pt | `.subheadline` | Footer body, secondary copy |
| `{typography.caption}` | 13pt | 400 | Inter | 1.5 | 0pt | `.footnote` | Photo captions, metadata |
| `{typography.caption-uppercase}` | 11pt | 600 | Inter | 1.4 | +0.75pt | `.caption2` + uppercase | Section labels, badges |
| `{typography.button}` | 15pt | 500 | Inter | 1.0 | 0pt | `.subheadline` | CTA pill labels |
| `{typography.nav-link}` | 15pt | 500 | Inter | 1.4 | 0pt | `.subheadline` | Tab bar labels, nav items |

> **Sizes:** iOS works in points (pt). At 1x scale, 1pt ≈ 1px in React Native's logical pixel system.

> **⚠️ `{typography.display-sm}` legibility risk:** Waldenburg Light at 17pt / weight 300 is the smallest display tier and most likely to fail legibility as text scaling increases or decreases. Apple HIG cautions against light weights at body scale — thin strokes degrade at non-default sizes. **Use `{typography.display-sm}` only after manual legibility review at the smallest and largest Dynamic Type sizes.** If it fails, substitute `{typography.title-md}` (17pt / Inter 500) — same size, legible weight, preserves hierarchy.

### Typography Principles

- **Display weight stays at 300.** Never bold.
- **Negative letter-spacing on display.** Waldenburg pulls −0.25 to −1.5pt at large sizes.
- **Subtle positive letter-spacing on body.** Inter at +0.13–0.15pt — slightly looser than default.
- **`allowFontScaling={true}` on every `Text` element.** Never set `false`.

---

## 4. Component Stylings

### Buttons

**Primary CTA — Ink Pill:**

```tsx
import { Pressable, Text } from 'react-native';

<Pressable
  style={({ pressed }) => ({
    backgroundColor: pressed ? t.primaryActive : t.primary,
    borderRadius: 9999,
    paddingHorizontal: 20,
    height: 44,             // meets HIG 44pt minimum touch target
    alignItems: 'center',
    justifyContent: 'center',
    transform: [{ scale: pressed ? 0.97 : 1 }],
    opacity: pressed ? 0.85 : 1,
  })}
>
  <Text style={{ fontFamily: 'Inter-Medium', fontSize: 15, color: t.onPrimary }}>
    Get started
  </Text>
</Pressable>
```

> `borderRadius: 9999` is correct in React Native — the layout engine caps it to `height / 2`, producing a perfect capsule. One primary CTA per screen maximum.

**Outline CTA — Transparent Pill:**

```tsx
<Pressable
  style={{
    backgroundColor: 'transparent',
    borderRadius: 9999,
    borderWidth: 1,
    borderColor: t.interactiveBorder,  // #8a857e — passes WCAG non-text contrast 3:1
    paddingHorizontal: 20,
    height: 44,
    alignItems: 'center',
    justifyContent: 'center',
  }}
>
  <Text style={{ fontFamily: 'Inter-Medium', fontSize: 15, color: t.ink }}>
    Learn more
  </Text>
</Pressable>
```

**Tertiary — Inline Text:**
`Pressable` with no border or background, `{colors.ink}` text. Use `textDecorationLine: 'underline'` in the pressed state.

**Destructive:**
Plain text in `{colors.semantic-error}` inside a system confirmation dialog — never a filled pill.

### Cards & Containers

**Feature Card:**
```tsx
<View style={{
  backgroundColor: t.surfaceCard,
  borderRadius: 16,
  borderCurve: 'continuous',   // iOS squircle-style continuous curve
  padding: 24,
  borderWidth: 1,
  borderColor: t.hairline,
  boxShadow: '0 4px 16px rgba(0, 0, 0, 0.04)',  // CSS boxShadow (New Architecture)
}} />
```
Single shadow tier only — never stack. Never apply to buttons.

**Gradient Orb Card:**

> **Requires New Architecture (Fabric) — Expo SDK 55+.** CSS gradients use `experimental_backgroundImage` and are not available in the old architecture or Expo Go.

```tsx
// Atmospheric orb using CSS radial gradient — no extra library needed
<View style={{
  backgroundColor: t.canvasSoft,
  borderRadius: 24,
  borderCurve: 'continuous',
  padding: 32,
  // Orb sits behind content via the background layer
  experimental_backgroundImage: `radial-gradient(ellipse at 50% 40%, ${t.gradientMint}B3 0%, transparent 70%)`,
  // B3 = ~70% opacity hex suffix; reduce to 66 (~40%) for dark mode
}}>
  <Text>...</Text>
</View>
```

For dark mode, pass a lower-opacity orb string from the token hook:
```tsx
const orbOpacity = isDark ? '66' : 'B3'; // 40% dark / 70% light
experimental_backgroundImage: `radial-gradient(ellipse at 50% 40%, ${t.gradientMint}${orbOpacity} 0%, transparent 70%)`
```

**iOS Sheets (form sheets):**
Use expo-router's built-in `formSheet` presentation — no third-party library needed. It wraps the native `UISheetPresentationController` directly and handles safe areas, grabber, and drag-to-dismiss automatically.

```tsx
// app/_layout.tsx — declare the sheet screen
<Stack.Screen
  name="voice-detail"
  options={{
    presentation: 'formSheet',
    sheetAllowedDetents: [0.5, 1.0],   // 50% and full-height stops
    sheetGrabberVisible: true,          // system grabber — correct size/color automatically
    headerTransparent: true,
    contentStyle: { backgroundColor: 'transparent' },
  }}
/>
```

```tsx
// app/voice-detail.tsx — sheet screen content
<View style={{ flex: 1, backgroundColor: t.surfaceCard }}>
  <View style={{ flex: 1, padding: 24 }}>{/* content */}</View>
  <View style={{ padding: 16 }}>{/* footer CTA */}</View>
</View>
```

> **`sheetGrabberVisible: true`** renders the native system grabber at the correct 36×4pt proportion, adapts to dark mode, and is already known to VoiceOver. Never render a custom grabber unless the sheet has a non-standard background — and even then, use `width: 36, height: 4` minimum. Never use 4×4.

**Blur / Material backgrounds:**
```tsx
import { BlurView } from 'expo-blur';

// Use systemMaterial tints — they adapt to dark mode automatically
<BlurView intensity={100} tint="systemMaterial" style={StyleSheet.absoluteFill} />

// Rounded blur container — overflow: 'hidden' is required to clip corners
<BlurView
  intensity={80}
  tint="systemUltraThinMaterial"
  style={{ borderRadius: 16, borderCurve: 'continuous', overflow: 'hidden' }}
/>
```

For iOS 26+ liquid glass, use `expo-glass-effect` with a `BlurView` fallback:
```tsx
import { GlassView, isLiquidGlassAvailable } from 'expo-glass-effect';

function AdaptiveCard({ children, style }) {
  if (isLiquidGlassAvailable()) {
    return <GlassView style={style}>{children}</GlassView>;
  }
  return (
    <BlurView tint="systemMaterial" intensity={80} style={[style, { overflow: 'hidden' }]}>
      {children}
    </BlurView>
  );
}
```

### Inputs & Forms

**Text Input:**
```tsx
import { TextInput } from 'react-native';

<TextInput
  style={{
    backgroundColor: t.surfaceCard,
    color: t.ink,
    borderRadius: 8,
    paddingHorizontal: 16,
    paddingVertical: 12,
    height: 44,
    borderWidth: 1,
    borderColor: t.interactiveBorder,
    fontFamily: 'Inter-Regular',
    fontSize: 17,
  }}
  placeholderTextColor={t.mutedSoft}
/>
```
Focus state: manage `isFocused` via `onFocus`/`onBlur` and swap `borderWidth: 2` + `borderColor: t.primary`.

**Search Bar:**
Visual height 36pt; effective tap target **44pt** via vertical padding:
```tsx
<Pressable
  style={{ paddingVertical: 4 }}  // expands tap target to 44pt
  hitSlop={{ top: 4, bottom: 4 }}  // alternative: hitSlop
>
  <View style={{
    backgroundColor: t.canvas,
    borderRadius: 9999,
    height: 36,
    flexDirection: 'row',
    alignItems: 'center',
    paddingHorizontal: 12,
  }}>
    <SymbolView name="magnifyingglass" size={16} tintColor={t.muted} weight="regular" />
    <TextInput
      style={{ flex: 1, marginLeft: 8, fontFamily: 'Inter-Regular', fontSize: 15 }}
      placeholderTextColor={t.mutedSoft}
      allowFontScaling={true}
    />
  </View>
</Pressable>
```

**Badge Pill:**
```tsx
<View style={{
  backgroundColor: t.surfaceStrong,
  borderRadius: 9999,
  paddingHorizontal: 10,
  paddingVertical: 4,
}}>
  <Text style={{
    fontFamily: 'Inter-SemiBold',
    fontSize: 11,
    letterSpacing: 0.75,
    textTransform: 'uppercase',
    color: t.ink,
  }} allowFontScaling={true} />
</View>
```

**Toggles:**
Use React Native's built-in `Switch`. `trackColor.true` is the **one permitted brand tint exception** to the "use system defaults" rule — `trackColor` is an explicit React Native customization prop designed for brand use.

```tsx
import { Switch } from 'react-native';

<Switch
  trackColor={{
    false: '#C7C7CC',   // system Silver Mist — leave as-is
    true: t.primary,    // #292524 light / #f5f5f5 dark
  }}
  thumbColor="#ffffff"  // system white thumb — leave as-is
  ios_backgroundColor="#C7C7CC"
  value={isOn}
  onValueChange={setIsOn}
/>
```

**Segmented Controls:**
Use `@react-native-segmented-control/segmented-control` — this wraps the native `UISegmentedControl` on iOS, giving you the correct system behaviour (animation, accessibility, Dynamic Type) while allowing token-level styling:

```tsx
import SegmentedControl from '@react-native-segmented-control/segmented-control';

<SegmentedControl
  values={['Option A', 'Option B']}
  selectedIndex={selectedIndex}
  onChange={(e) => setSelectedIndex(e.nativeEvent.selectedSegmentIndex)}
  tintColor={t.surfaceCard}           // selected segment background
  backgroundColor={t.surfaceStrong}   // outer container fill
  fontStyle={{ color: t.muted, fontFamily: 'Inter-Regular' }}
  activeFontStyle={{ color: t.bodyStrong, fontFamily: 'Inter-Medium' }}
/>
```

> Do not build a fully custom segmented control from `View` + `Pressable` — the native wrapper handles accessibility, keyboard navigation, and system animation correctly.

### Navigation

**Navigation bar / headers** (expo-router SDK 55+):

Use the declarative `Stack.Screen.Title`, `Stack.SearchBar`, and `Stack.Toolbar` components as siblings of `ScrollView` inside the screen — not just `options` props. `ScrollView` must be the **first child** of the screen for the large title and transparent tab bar to work correctly.

```tsx
// app/(home)/index.tsx
import { Stack } from 'expo-router';
import { ScrollView } from 'react-native';

export default function HomeScreen() {
  return (
    <>
      <ScrollView
        contentInsetAdjustmentBehavior="automatic"
        style={{ flex: 1 }}
      >
        {/* screen content */}
      </ScrollView>

      {/* Large title — Waldenburg 300 via headerLargeTitleStyle in Stack layout */}
      <Stack.Screen.Title large>Voices</Stack.Screen.Title>

      {/* Search bar integrated into the header */}
      <Stack.SearchBar placeholder="Search voices" onChangeText={() => {}} />

      {/* Toolbar buttons — right side */}
      <Stack.Toolbar placement="right">
        <Stack.Toolbar.Button icon="plus" onPress={() => {}} />
      </Stack.Toolbar>
    </>
  );
}
```

Configure font styles in the Stack layout file:
```tsx
// app/(home)/_layout.tsx
<Stack
  screenOptions={{
    headerLargeTitleStyle: { fontFamily: 'Waldenburg-Light', fontSize: 34 },
    headerTitleStyle: { fontFamily: 'Inter-Medium', fontSize: 17 },
    headerTintColor: t.ink,
    headerTransparent: true,
    headerBlurEffect: 'regular',
    headerShadowVisible: false,
  }}
/>
```

The Waldenburg 300 → Inter 500 shift on large-title collapse is **intentional brand behaviour**.

**Tab bar** — use `NativeTabs` from `expo-router/unstable-native-tabs` (SDK 54+, SDK 55 recommended). It renders the native `UITabBar` on iOS, including liquid glass on iOS 26+.

```tsx
import { NativeTabs } from 'expo-router/unstable-native-tabs';
import { Platform, DynamicColorIOS } from 'react-native';

// Adaptive tint: use DynamicColorIOS so the tint works with liquid glass on iOS 26+
const tabTint = Platform.select({
  ios: DynamicColorIOS({ light: '#292524', dark: '#f5f5f5' }),
  default: '#292524',
});

export default function TabLayout() {
  return (
    <NativeTabs tintColor={tabTint} minimizeBehavior="onScrollDown">
      <NativeTabs.Trigger name="index">
        <NativeTabs.Trigger.Icon sf="house.fill" md="home" />
        <NativeTabs.Trigger.Label>Home</NativeTabs.Trigger.Label>
      </NativeTabs.Trigger>
      <NativeTabs.Trigger name="voices">
        <NativeTabs.Trigger.Icon sf="waveform" md="graphic_eq" />
        <NativeTabs.Trigger.Label>Voices</NativeTabs.Trigger.Label>
      </NativeTabs.Trigger>
      <NativeTabs.Trigger name="(search)" role="search">
        <NativeTabs.Trigger.Label>Search</NativeTabs.Trigger.Label>
      </NativeTabs.Trigger>
    </NativeTabs>
  );
}
```

> `NativeTabs` does not render headers — nest a `Stack` inside each tab group for navigation bar support. Trigger `name` must exactly match the route name including parentheses.

### Voice Library

**Voice Row:**
```tsx
<Pressable
  style={{ minHeight: 44, flexDirection: 'row', alignItems: 'center', paddingVertical: 12 }}
  accessible={true}
  accessibilityRole="button"
  accessibilityLabel={`${voice.name}, ${voice.accent}`}
>
  {/* Voice icon — visual 32pt, effective tap area covered by row's 44pt height */}
  <View style={{ width: 32, height: 32, borderRadius: 9999, backgroundColor: t.surfaceStrong }} />
  <Text style={{ fontFamily: 'Inter-Medium', fontSize: 15, color: t.ink }}>
    {voice.name}
  </Text>
</Pressable>
```

**Voice Icon Circular:** 32pt visual, wrapped in a row that provides the 44pt tap target.

### Hero & Atmospheric

**Hero Band:** Canvas background, Waldenburg 300 headline, Inter 400 subhead, primary ink pill + outline CTA, one atmospheric gradient orb behind the headline via `experimental_backgroundImage` CSS radial gradient (New Architecture required).

**Audio Waveform Card:**
```tsx
<View style={{ backgroundColor: t.surfaceCard, borderRadius: 16, padding: 24 }}>
  <Pressable
    accessibilityRole="button"
    accessibilityLabel={`${isPlaying ? 'Pause' : 'Play'} voice preview for ${voice.name}`}
    accessibilityValue={{ text: isPlaying ? 'Playing' : 'Paused' }}
  >
    <SymbolView name={isPlaying ? 'pause.fill' : 'play.fill'} size={20} tintColor={t.ink} weight="regular" />
  </Pressable>
</View>
```

---

## 5. Layout & Spacing

### iOS-Specific Screen Geometry

| Device | Points Wide | Safe Area Bottom | Content Margin |
|---|---|---|---|
| iPhone SE (3rd gen) | 375pt | 0pt | 16pt |
| iPhone 16 / 15 | 393pt | 34pt | 16pt |
| iPhone 16 Plus / 15 Plus | 430pt | 34pt | 16pt |
| iPhone 16 Pro | 402pt | 34pt | 16pt |
| iPhone 16 Pro Max | 440pt | 34pt | 16pt |

### Safe Areas — Non-Negotiable

Use `react-native-safe-area-context` (included in Expo). Never hardcode inset values.

```tsx
import { useSafeAreaInsets } from 'react-native-safe-area-context';

function Screen() {
  const insets = useSafeAreaInsets();
  return (
    <View style={{ paddingTop: insets.top, paddingBottom: insets.bottom }}>
      {/* content */}
    </View>
  );
}
```

Or use `SafeAreaView` for simple cases:
```tsx
import { SafeAreaView } from 'react-native-safe-area-context';
<SafeAreaView style={{ flex: 1, backgroundColor: t.canvas }} />
```

Backgrounds and full-bleed gradient orbs may extend behind safe areas. Interactive elements and readable text must not.

### Spacing System (4pt base unit)

| Token | Value | Usage |
|---|---|---|
| `{spacing.xxs}` | 4 | Micro-gaps: icon-to-label, badge offsets |
| `{spacing.xs}` | 8 | Tight internal padding: chips, badges |
| `{spacing.sm}` | 12 | Standard cell vertical padding |
| `{spacing.base}` | 16 | **Primary horizontal content margin (iPhone)** |
| `{spacing.md}` | 20 | Generous section spacing |
| `{spacing.lg}` | 24 | Card padding, hero inset |
| `{spacing.xl}` | 32 | Large section gaps, prominent card padding |
| `{spacing.xxl}` | 48 | Hero vertical breathing room |
| `{spacing.section}` | 96 | Major screen section separation |

> **96pt section spacing — intentional brand decision:** Apple's own apps typically use 24–48pt between sections. Intentive deliberately uses 96pt for editorial print-magazine pacing. QA testers and reviewers should treat this as a documented intentional deviation.

### Touch Targets

**44×44pt minimum** for all interactive elements. In React Native:

```tsx
// Option 1: hitSlop (expands tap area without affecting layout)
<Pressable hitSlop={{ top: 8, bottom: 8, left: 8, right: 8 }}>

// Option 2: padding on the pressable
<Pressable style={{ padding: 8 }}>

// Option 3: explicit minHeight/minWidth
<Pressable style={{ minHeight: 44, minWidth: 44, justifyContent: 'center' }}>
```

### Layout Regions

| Region | Height | Notes |
|---|---|---|
| Status bar | ~54pt (Face ID) / ~20pt (Touch ID) | Via `insets.top` from `useSafeAreaInsets` |
| Navigation bar | 44pt standard / ~96pt large-title | expo-router `Stack` |
| Content area | Remaining height | Scrollable, respects safe area |
| Tab bar | 49pt + `insets.bottom` | expo-router `Tabs` |
| Home indicator | 34pt (Face ID) | Never obscured — via `insets.bottom` |

### Elevation & Depth

Use CSS `boxShadow` (New Architecture / Fabric required). The legacy `shadowColor`/`shadowOffset`/`shadowOpacity`/`shadowRadius` object API still works but is superseded by the CSS property on New Architecture.

```tsx
// Feature card — CSS boxShadow (New Architecture)
<View style={{
  borderRadius: 16,
  borderCurve: 'continuous',
  boxShadow: '0 4px 16px rgba(0, 0, 0, 0.04)',
}} />
```

Never stack multiple shadow levels. Never apply shadows to buttons.

---

## 6. iOS Platform-Specific Patterns

### Dynamic Island

Never render custom UI that overlaps or mimics the Dynamic Island. For Live Activities, use `expo-live-activities` (or the native `ActivityKit` via an Expo Module). Background colors: `{colors.canvas}` with `{colors.ink}` text (light); `{colors.canvas-deep}` with `{colors.on-dark}` (dark).

### Gestures (System-Mandated)

| Gesture | Behavior | Rule |
|---|---|---|
| Swipe from left edge | Navigate back | Never block — expo-router handles this automatically |
| Swipe from bottom edge | Home / App Switcher | System-owned |
| Long press | Context menu | Supplementary actions only |
| Swipe left on list row | Destructive action | Use `react-native-swipe-list-view` or `@shopify/flash-list` swipe action; color: `{colors.semantic-error}` |

### Haptics

Use `expo-haptics`:

```tsx
import * as Haptics from 'expo-haptics';

// Ink pill press
await Haptics.impactAsync(Haptics.ImpactFeedbackStyle.Light);

// Voice playback start confirmation
await Haptics.notificationAsync(Haptics.NotificationFeedbackType.Success);

// Voice picker scroll ticks
await Haptics.selectionAsync();
```

> `expo-haptics` does not have an explicit `.prepare()` API — the Expo module handles warm-up internally. Trigger haptics close to the user's interaction event (in the `onPress` / gesture handler callback) rather than on a delay to minimize perceived latency. Never trigger haptics in loops or ambient animations.

> **Built-in haptics:** `Switch` and `DateTimePicker` fire their own system haptics automatically. Do not add `expo-haptics` calls in their `onValueChange` / `onChange` callbacks — it doubles the haptic and feels wrong.

### Orientation

Design primarily for **portrait**. If landscape is supported, use `useWindowDimensions` to adapt layout:

```tsx
import { useWindowDimensions } from 'react-native';

const { width } = useWindowDimensions();
const isWide = width >= 768;
const columns = isWide ? 2 : 1;
```

### Dark Mode

Dark mode is **required across all screens**. Drive it from `useColorScheme()` via the token hook described in Section 2. Test every screen with the iOS Simulator's dark mode toggle before shipping.

---

## 7. Motion & Animation

Use `react-native-reanimated` (v4) for all animations — it runs on the native thread and matches iOS spring physics.

> **PlatformColor + Reanimated:** You cannot pass `PlatformColor` or `DynamicColorIOS` values to Reanimated animated styles or `useAnimatedStyle`. Use static color values (resolved at render time from the token hook) instead.

### Spring Parameters

```tsx
import { withSpring } from 'react-native-reanimated';

withSpring(value, {
  mass: 1,
  stiffness: 300,
  damping: 35,
})
```

### Canonical Transitions

| Transition | Behavior | Duration |
|---|---|---|
| Navigation push | expo-router default slide from trailing edge | ~0.35s spring |
| Modal sheet present | expo-router `formSheet` slide up | ~0.35s spring |
| Tab switch | expo-router cross-fade | ~0.25s ease |
| Ink pill press | `Pressable` scale + opacity via Reanimated | ~0.10s, spring release |
| Context menu | `react-native-context-menu-view` or system `UIContextMenuInteraction` | ~0.30s spring |

### Duration Targets

- **Micro-interactions** (pill press, toggle): 100–200ms
- **View transitions** (push, modal): 300–400ms
- **Complex choreography** (onboarding): 400–600ms
- Never exceed 600ms for standard navigation.

> Gradient orb drift animations are deferred to the separate animation specification.

### Reduced Motion

```tsx
import { AccessibilityInfo } from 'react-native';
import { useEffect, useState } from 'react';

function useReduceMotion() {
  const [reduceMotion, setReduceMotion] = useState(false);

  useEffect(() => {
    AccessibilityInfo.isReduceMotionEnabled().then(setReduceMotion);
    const sub = AccessibilityInfo.addEventListener(
      'reduceMotionChanged',
      setReduceMotion
    );
    return () => sub.remove();
  }, []);

  return reduceMotion;
}

// Usage
const reduceMotion = useReduceMotion();
const animation = reduceMotion
  ? withTiming(value, { duration: 200 })   // cross-fade only
  : withSpring(value, springConfig);        // full spring
```

Required, not optional. Remove orb drift animations entirely when `reduceMotion` is true.

---

## 8. Iconography

Use `expo-symbols` exclusively for all iconography. It renders native SF Symbols on iOS and is the only approved icon library — never use `@expo/vector-icons`, Ionicons, FontAwesome, or any third-party icon set.

```tsx
import { SymbolView } from 'expo-symbols';

// SF Symbol at Regular weight — matches Inter 400 / Waldenburg 300 editorial tone
<SymbolView
  name="play.fill"
  size={20}
  tintColor={t.ink}
  weight="regular"
/>
```

- **Navigation and action icons:** Regular weight — matches editorial lightness.
- **Tab bar icons:** Regular weight, 25pt. Unselected: `{colors.muted}`. Selected: `{colors.primary}`.
- **Rendering mode:** `hierarchical` for multi-layer icons; `monochrome` for most brand contexts.
- Icons appear in Ink, Body, or Muted tones only — never colorful.

---

## 9. Accessibility

Accessibility is a first-class HIG requirement and a core expression of Clarity. Every component must be usable with VoiceOver, Dynamic Type at all sizes, and Reduce Motion enabled.

### VoiceOver Requirements

React Native maps accessibility props directly to iOS accessibility APIs:

```tsx
// Voice row play button
<Pressable
  accessible={true}
  accessibilityRole="button"
  accessibilityLabel={`Play voice preview for ${voice.name}`}
  accessibilityHint="Plays a 5-second audio preview"
  onPress={playPreview}
>
  <SymbolView name="play.fill" size={20} tintColor={t.muted} />
</Pressable>
```

```tsx
// Grouping compound elements (voice row icon + name + tag)
<View
  accessible={true}
  accessibilityRole="none"
  accessibilityLabel={`${voice.name}, ${voice.accent}, ${voice.style}`}
>
  <VoiceIconCircular />
  <VoiceNameStack />
</View>
```

### Per-Component Accessibility Notes

**Gradient orb cards:** Mark the orb container as non-accessible. With `experimental_backgroundImage`, the orb is applied to a `View` background — the `View` itself carries the content, so no separate element is needed. If the gradient sits in a sibling `View` used purely for decoration, hide it:
```tsx
<View
  importantForAccessibility="no-hide-descendants"
  accessibilityElementsHidden={true}
  style={StyleSheet.absoluteFill}
  // orb applied via experimental_backgroundImage on parent
/>
```

**Voice rows:** Group icon + name + tag as one accessible element (see above). Play button remains separate.

**Ink pill buttons:** Always provide `accessibilityLabel` if button text could be truncated.

**Audio waveform card:** Use `accessibilityValue` for playback state:
```tsx
<Pressable
  accessibilityRole="button"
  accessibilityLabel={`${isPlaying ? 'Pause' : 'Play'} voice preview for ${voice.name}`}
  accessibilityValue={{ text: isPlaying ? 'Playing' : 'Paused' }}
/>
```

**Tab bar:** expo-router uses the screen `name` as the tab label — always provide a human-readable name. The system handles VoiceOver focus on tabs automatically.

**Navigation bar title:** React Native Navigation / expo-router marks the header title as a heading automatically. Ensure the title accurately describes the current screen.

**Loading / async states:**
```tsx
import { AccessibilityInfo } from 'react-native';

// Announce loading start
AccessibilityInfo.announceForAccessibility('Loading voices');

// Announce completion
AccessibilityInfo.announceForAccessibility('Voices loaded');
```

### Contrast Compliance Table

| Pairing | Contrast Ratio | WCAG Level | Notes |
|---|---|---|---|
| `{colors.ink}` (#0c0a09) on `{colors.canvas}` (#f5f5f5) | ~19:1 | AAA ✓ | Display, primary text |
| `{colors.body}` (#4e4e4e) on `{colors.canvas}` (#f5f5f5) | ~5.7:1 | AA ✓ | Body text |
| `{colors.body}` (#4e4e4e) on `{colors.surface-card}` (#ffffff) | ~6.5:1 | AA ✓ | Body on card |
| `{colors.muted}` (#726e65) on `{colors.canvas}` (#f5f5f5) | ~4.74:1 | AA ✓ | iOS-adjusted value |
| `{colors.muted}` (#726e65) on `{colors.surface-card}` (#ffffff) | ~5.15:1 | AA ✓ | |
| `{colors.muted-soft}` (#a8a29e) on `{colors.canvas}` (#f5f5f5) | ~2.2:1 | Exempt | Disabled/placeholder only |
| `{colors.interactive-border}` (#8a857e) on `{colors.canvas}` (#f5f5f5) | ~3.19:1 | AA ✓ (non-text) | Outline button, input border |
| `{colors.interactive-border}` (#8a857e) on `{colors.surface-card}` (#ffffff) | ~3.47:1 | AA ✓ (non-text) | |
| `{colors.on-primary}` (#ffffff) on `{colors.primary}` (#292524) | ~16:1 | AAA ✓ | CTA pill text |
| Dark: `{colors.ink}` (#f5f5f5) on `{colors.canvas}` (#0c0a09) | ~18.7:1 | AAA ✓ | Dark mode display |
| Dark: `{colors.body}` (#d6d3d1) on `{colors.canvas}` (#0c0a09) | ~13.5:1 | AAA ✓ | Dark mode body |
| Dark: `{colors.muted}` (#a8a29e) on `{colors.canvas}` (#0c0a09) | ~7.83:1 | AAA ✓ | Dark mode sub-titles |
| Dark: `{colors.semantic-error}` (#f87171) on `{colors.canvas}` (#0c0a09) | ~7.15:1 | AA ✓ | Dark mode error text |

---

## 10. Shapes

### Border Radius Scale

| Token | Value | Use |
|---|---|---|
| `{rounded.none}` | 0 | Reserved — never on CTAs |
| `{rounded.xs}` | 4 | Inline tags |
| `{rounded.sm}` | 6 | Compact rows |
| `{rounded.md}` | 8 | Form inputs |
| `{rounded.lg}` | 12 | Compact cards |
| `{rounded.xl}` | 16 | Feature cards, pricing tiers |
| `{rounded.xxl}` | 24 | Gradient orb cards |
| `{rounded.pill}` | 9999 | All CTA buttons, badges — React Native caps to `height / 2` |
| `{rounded.full}` | 9999 | Voice icon circles, avatars |

---

## 11. Responsive Behavior (iOS Breakpoints)

Use `useWindowDimensions` for layout-responsive changes:

```tsx
const { width } = useWindowDimensions();
const isCompact = width < 402;
const heroFontSize = isCompact ? 28 : 34;
const orbDiameter = isCompact ? 320 : 480;
```

| Context | Width | Key Changes |
|---|---|---|
| iPhone compact | 375–393pt | `display-mega` at 34pt; single-column; orbs at 320pt diameter |
| iPhone regular | 402–440pt | Same layout; 16pt → 20pt margin breathing |
| iPad (future) | 768pt+ | Two-column feature grid; sidebar + detail nav; orbs at 480pt+ |

---

## 12. Do's and Don'ts

### Do
- Reserve `{colors.primary}` (ink pill) for primary CTAs only.
- Use Waldenburg Light at weight 300 for every display headline. Never bold.
- Use Inter at +0.13–0.15pt tracking for body.
- Use gradient orbs as decoration only — behind copy, never as UI fills.
- Use `borderRadius: 9999` for every CTA and badge.
- Use `useSafeAreaInsets()` for all safe area values. Never hardcode device-specific values.
- Set `allowFontScaling={true}` on every `Text` element. Never set `false`.
- Provide full light + dark token values for every custom color via `useColorScheme`.
- Mark decorative elements (gradient orbs) as `accessibilityElementsHidden={true}`.
- Use `expo-haptics` for touch feedback close to the triggering event.
- Use `@react-native-segmented-control/segmented-control` — not a custom-drawn equivalent.
- Use `react-native-reanimated` for all animations with `useReduceMotion` fallback.

### Don't
- Don't introduce a saturated brand action color. The ink pill is the only CTA color.
- Don't bold display copy. Weight 300 is the brand voice.
- Don't use gradient orbs as button fills, text colors, or card backgrounds.
- Don't set `allowFontScaling={false}` on any text element.
- Don't hardcode safe area insets — always use `useSafeAreaInsets()`.
- Don't use `{colors.hairline-strong}` (#d6d3d1) for interactive component borders — fails non-text contrast. Use `{colors.interactive-border}` (#8a857e).
- Don't use `{colors.muted}` web value `#777169` on iOS — use iOS-adjusted `#726e65`.
- Don't skip dark mode — every custom color must have a dark variant.
- Don't build custom segmented controls from `View` + `Pressable`.
- Don't apply shadows to buttons.
- Don't place two tappable elements closer than 8pt edge-to-edge.

---

## 13. Known Gaps

- **Waldenburg licensing:** EB Garamond (weight 300) and GT Sectra are documented open-source substitutes.
- **Gradient orb animations:** Ambient drift timings are deferred to a separate animation specification.
- **In-product screens:** Voice library editor, agent playground, and transcript views need a dedicated component pass.
- **Form validation states:** Error, success, and warning inline states beyond focus are unspecified.
- **iPad layout:** Two-column and sidebar patterns are high-level; full iPad component pass deferred.
- **`expo-symbols` availability:** SF Symbols via `expo-symbols` requires iOS 16+. The minimum supported iOS version for Intentive is iOS 16 — iOS 15 fallback is out of scope.

---

## 14. Stitch Prompting Quick Reference

> *"Intentive brand on iOS 18 via Expo / React Native — quietly editorial print magazine aesthetic on iPhone. Off-white canvas (`#f5f5f5`) with warm near-black ink text (`#0c0a09`). Single accent: near-black ink pill CTA (`borderRadius: 9999`, `#292524`), inverts to off-white pill (`#f5f5f5`) in dark mode. Waldenburg Light at weight 300 for display headlines (`allowFontScaling={true}`), Inter 400 for body with +0.15px letter-spacing. Soft pastel atmospheric gradient orbs (mint `#a7e5d3`, peach `#f4c5a8`, lavender `#c8b8e0`, sky `#a8c8e8`, rose `#e8b8c4`) via `experimental_backgroundImage` CSS radial gradient (New Architecture required, no extra library) — pure atmospheric decoration, 60–80% opacity light, 40–50% dark. White cards (`#ffffff` / dark `#1c1917`) with 1px `#e7e5e4` hairline borders. Accessible interactive borders at `#8a857e`. 16pt horizontal margins. expo-router navigation bar tinted to canvas with Waldenburg large title. SF Symbols at Regular weight via `expo-symbols`. 44pt minimum touch targets via `hitSlop`. No decorative shadows — depth via `expo-blur` BlurView and gradient orbs. 96pt section rhythm as intentional editorial pacing. Full dark mode via `useColorScheme` token hook required on all screens."*
