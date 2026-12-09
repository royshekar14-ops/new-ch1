---
name: "VIP VIDEO BD Design System"
description: "Dark-purple glassmorphic design system for the VIP VIDEO BD mobile-first Telegram Mini App anime catalogue, pairing Noto Sans Bengali with Space Grotesk."
---

## Overview

VIP VIDEO BD is a premium, mobile-first Telegram Mini App and anime catalogue platform. Rather than streaming video directly, it serves as a curated discovery hub and episode directory that routes playback and downloads to `@VIPVideoBD_bot`.

The visual language blends **Glassmorphism** with **Tonal Dark Surface Layering** over a deep purple-obsidian canvas. Translucent violet-tinted cards, soft backdrop blurs, crisp white/lavender typography, and warm amber-gold coin accents create an immersive, high-craft anime experience optimized for Android, iOS, and desktop Telegram viewports. Bengali is the default interface language with seamless English switching.

## Colors

The palette is anchored in deep royal violet (`#7C3AED` / `#D2BBFF`) and dark obsidian-purple surfaces (`#15121B` to `#37333E`), ensuring comfortable legibility in dark mode while keeping primary purple actions vibrant. Warm amber-gold (`#FFB784` / `#F59E0B`) is reserved for Coin Wallet balances, VIP Pass highlights, and reward badges.

- **Dark-Mode First:** Screens render in dark mode by default using deep purple-tinted neutrals (never pure `#000000`).
- **Primary & Primary Container:** Used for key CTAs (`▶ ভিডিও দেখুন`, `↓ ডাউনলোড করুন`), active navigation states, and featured highlights.
- **Tertiary / Coin Gold:** Used exclusively for coin balances, reward pricing, and VIP status indicators.

```yaml
colors:
  coin-gold: "#F59E0B"
  brand-violet: "#7C3AED"
  success: "#22C55E"
  light:
    primary: "#630ED4"
    on-primary: "#FFFFFF"
    primary-container: "#7C3AED"
    on-primary-container: "#EDE0FF"
    secondary: "#6A4FA0"
    on-secondary: "#FFFFFF"
    secondary-container: "#C4A7FF"
    on-secondary-container: "#523787"
    tertiary: "#7D3D00"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#A15100"
    on-tertiary-container: "#FFE0CD"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#FEF7FF"
    on-background: "#1D1A24"
    surface: "#FEF7FF"
    surface-dim: "#DFD7E6"
    surface-bright: "#FEF7FF"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F9F1FF"
    surface-container: "#F3EBFA"
    surface-container-high: "#EDE5F4"
    surface-container-highest: "#E8DFEE"
    on-surface: "#1D1A24"
    surface-variant: "#E9DEF4"
    on-surface-variant: "#4A4455"
    outline: "#7B7487"
    outline-variant: "#CCC3D8"
    inverse-surface: "#332F39"
    inverse-on-surface: "#F6EEFC"
    inverse-primary: "#D2BBFF"
    shadow: "#000000"
    scrim: "#000000"
  dark:
    primary: "#D2BBFF"
    on-primary: "#3F008E"
    primary-container: "#7C3AED"
    on-primary-container: "#EDE0FF"
    secondary: "#D2BBFF"
    on-secondary: "#3B1E6F"
    secondary-container: "#523787"
    on-secondary-container: "#C3A6FF"
    tertiary: "#FFB784"
    on-tertiary: "#4F2500"
    tertiary-container: "#A15100"
    on-tertiary-container: "#FFE0CD"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#15121B"
    on-background: "#E8DFEE"
    surface: "#15121B"
    surface-dim: "#15121B"
    surface-bright: "#3C3742"
    surface-container-lowest: "#100D16"
    surface-container-low: "#1D1A24"
    surface-container: "#221E28"
    surface-container-high: "#2C2833"
    surface-container-highest: "#37333E"
    on-surface: "#E8DFEE"
    surface-variant: "#4A4455"
    on-surface-variant: "#CCC3D8"
    outline: "#958DA1"
    outline-variant: "#4A4455"
    inverse-surface: "#E8DFEE"
    inverse-on-surface: "#332F39"
    inverse-primary: "#732EE4"
    shadow: "#000000"
    scrim: "#000000"
```

## Typography

A bilingual typographic system pairing **Noto Sans Bengali** for Bengali UI copy, titles, and navigation with **Space Grotesk** for English headings, episode numbers, and numeric counters, plus **JetBrains Mono** for Telegram IDs and transaction codes.

```yaml
typography:
  display-lg:
    fontFamily: "Space Grotesk"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 42px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Space Grotesk"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Noto Sans Bengali"
    fontSize: 26px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: 0px
  headline-md:
    fontFamily: "Noto Sans Bengali"
    fontSize: 20px
    fontWeight: 700
    lineHeight: 28px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Space Grotesk"
    fontSize: 18px
    fontWeight: 700
    lineHeight: 24px
    letterSpacing: -0.1px
  title-md:
    fontFamily: "Noto Sans Bengali"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Noto Sans Bengali"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  body-md:
    fontFamily: "Noto Sans Bengali"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Noto Sans Bengali"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.1px
  label-md:
    fontFamily: "Space Grotesk"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.2px
  label-sm:
    fontFamily: "Noto Sans Bengali"
    fontSize: 11px
    fontWeight: 500
    lineHeight: 14px
    letterSpacing: 0.2px
  mono-sm:
    fontFamily: "JetBrains Mono"
    fontSize: 11px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0px
```

## Layout & Spacing

Mobile-first fluid grid tailored for a 390px Telegram Mini App viewport, scaling gracefully to tablet and desktop (`max-w-md` centered container on wide screens for app views, or fluid 12-column grid for the Admin Dashboard). Built on a 4px/8px base rhythm.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 12px
  gutter-lg: 16px
  gutter-xl: 24px
  section: 28px
  page-margin: 16px
```

## Elevation & Depth

Depth is achieved through **Glassmorphism** and **Tonal Surface Layering**:

- **Canvas Background:** Deep purple vertical gradient (`from-dark-surface-container-lowest via-dark-surface to-dark-surface-container-low`).
- **Glassmorphic Chrome:** Sticky top headers, floating search bars, and the fixed bottom navigation bar use translucent dark-purple surfaces (`bg-dark-surface-container/80 backdrop-blur-md`) paired with subtle `1px` `outline-variant/30` borders.
- **Anime & Reward Cards:** Elevated tonal containers (`bg-dark-surface-container`) with soft ambient purple-tinted shadows and clean image scrims for poster legibility.

## Shapes

Generous rounded corners give poster cards and interactive buttons a tactile, modern mobile feel. Nested elements step down their corner radius to match outer padding.

```yaml
rounded:
  sm: 6px
  DEFAULT: 12px
  md: 16px
  lg: 20px
  xl: 28px
  full: 9999px
```

## Motion & Micro-interaction

Transitions are crisp and responsive for touch interactions on Telegram Mobile. Only `transform`, `opacity`, and color properties are animated, respecting `prefers-reduced-motion`.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 250ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone:** Welcoming, enthusiastic, and clear—written primarily in natural Bengali with English anime titles preserved in Space Grotesk where appropriate (e.g., `Naruto Shippuden`, `Solo Leveling`).
- **Series-First Catalogue Rule:** The homepage always displays **one card per anime series** showing poster, title, category, and total uploaded episode count—never individual episodes as separate homepage cards.
- **Explicit Action Labels:** Video actions always state their Telegram destination clearly (`▶ ভিডিও দেখুন`, `↓ ডাউনলোড করুন`), and rewarded ads are strictly optional and clearly labeled (`বিজ্ঞাপন দেখুন এবং কয়েন আয় করুন`).
- **Numbers & Counters:** Episode counts (`EP 500`), coin balances (`1,250`), and timestamps use `tabular-nums` for clean alignment.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Searchbar** → `@components/searchbar.html` — `searchbar-standard`, `searchbar-with-suggestions`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
