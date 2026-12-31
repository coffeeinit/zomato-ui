---
name: "Breeze"
description: "Clean, friendly consumer light-mode design system with crisp white surfaces, bold Figtree typography, pill controls, and vibrant emerald accents."
---

## Overview

Breeze is a clean consumer design system built for everyday mobile commerce, food delivery, and checkout experiences. It pairs generous white surfaces and subtle cool-gray inset fields with a roomy, friendly sans-serif (**Figtree**), bold scannable titles, circular food photography, pill-shaped actions, and a single confident emerald primary accent (`#00A24E`).

The personality is approachable, trustworthy, and effortless—inspired by modern consumer marketplaces where clarity and speed at checkout matter most.

## Colors

The palette anchors on crisp white grounds (`#FFFFFF`) and soft neutral inset surfaces (`#F3F5F7`) so photography, pricing, and primary actions stand out without visual noise.

- **Primary (`#00A24E`):** Reserved for primary commit actions, active tabs, links, and key savings highlights.
- **Primary Soft (`#DBFCE1`):** Used for savings banners, tinted confirmation badges, and soft selected states.
- **Secondary (`#7A72D1`) & Tertiary (`#EBA650`):** Supporting accents for category highlights, tags, and promotional callouts.
- **Ink (`#181A1C`) & Ink 2 (`#66686D`):** High-contrast charcoal for primary copy and muted slate for metadata.
- **Semantic Status:** Success (`#159A49`), Warning (`#C97D00`), and Danger (`#D32F34`) communicate order, pending, and error states only.

```yaml
colors:
  primary: "#00A24E"
  on-primary: "#262626"
  primary-soft: "#DBFCE1"
  on-primary-soft: "#0A361F"
  secondary: "#7A72D1"
  on-secondary: "#141414"
  tertiary: "#EBA650"
  on-tertiary: "#181A1C"
  background: "#FFFFFF"
  on-background: "#181A1C"
  surface: "#FFFFFF"
  on-surface: "#181A1C"
  surface-2: "#F3F5F7"
  on-surface-2: "#181A1C"
  ink: "#181A1C"
  ink-2: "#66686D"
  line: "#E2E4E7"
  inverse: "#1C1E20"
  on-inverse: "#FFFFFF"
  success: "#159A49"
  on-success: "#1F1F1F"
  warning: "#C97D00"
  on-warning: "#282828"
  danger: "#D32F34"
  on-danger: "#FFFFFF"
```

## Typography

**Figtree** handles all display, headline, title, body, and label roles. Its open counters and friendly geometric proportions keep prices, addresses, and dense checkout summaries legible on 390px mobile viewports. All currency figures and counts use `tabular-nums`.

```yaml
typography:
  display-lg:
    fontFamily: "Figtree"
    fontSize: 36px
    fontWeight: 800
    lineHeight: 42px
    letterSpacing: -0.75px
  display-lg-mobile:
    fontFamily: "Figtree"
    fontSize: 28px
    fontWeight: 800
    lineHeight: 34px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Figtree"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 30px
    letterSpacing: -0.3px
  headline-md:
    fontFamily: "Figtree"
    fontSize: 20px
    fontWeight: 700
    lineHeight: 26px
    letterSpacing: -0.2px
  title-lg:
    fontFamily: "Figtree"
    fontSize: 18px
    fontWeight: 700
    lineHeight: 24px
    letterSpacing: -0.1px
  title-md:
    fontFamily: "Figtree"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0px
  body-md:
    fontFamily: "Figtree"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Figtree"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Figtree"
    fontSize: 15px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  label-md:
    fontFamily: "Figtree"
    fontSize: 13px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Figtree"
    fontSize: 11px
    fontWeight: 600
    lineHeight: 14px
    letterSpacing: 0.2px
```

## Layout & Spacing

Mobile screens use a fluid single-column layout (`390px` viewport) with `16px` horizontal page margins and a strict `4px`/`8px` spacing rhythm. Cards and sections stack with `16px` vertical gaps, while internal card padding stays at `16px` (`12px` for compact banners).

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 12px
  gutter-lg: 16px
  gutter-xl: 24px
  section: 24px
  page-margin: 16px
```

## Elevation & Depth

Breeze relies on **tonal surface layering** (`surface` `#FFFFFF` over `surface-2` `#F3F5F7` or `surface-2` inset panels inside white cards) paired with crisp `1px` `line` (`#E2E4E7`) hairlines and very subtle ambient shadows (`0 2px 8px rgba(24, 26, 28, 0.04)`) for floating cards and sticky bottom checkout bars. Heavy drop shadows and glassmorphism blurs are avoided.

## Shapes

Friendly, approachable corner radii: `16px` (`lg`) for primary content cards, `12px` (`md`) for inset panels and banners, `9999px` (`full`) for segmented tabs, filter chips, avatars, and primary pill buttons.

```yaml
rounded:
  sm: 8px
  DEFAULT: 12px
  md: 12px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Interactions are crisp and immediate. Button presses, tab switches, and radio selections settle in `120ms` with `ease-out`, while sheet or confirmation entrances decelerate smoothly over `220ms`.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

- **Tone:** Warm, clear, and direct—celebrating savings (`₹20 saved! On this order`) and confirming actions plainly without jargon.
- **Capitalisation:** Sentence case for body copy, banners, and list subtitles; Title Case for screen titles, section headers, and tab labels.
- **Numbers:** Always use `tabular-nums` for prices (`₹265`, `$142.50`), order numbers (`#84920`), and delivery estimates (`30-35 mins`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Banner** → `@components/banner.html` — `banner-info`, `banner-with-action`, `banner-dismissible`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **List** → `@components/list.html` — `list-single`, `list-two-line`, `list-leading-icon`, `list-trailing-action`, `list-interactive`, `list-interactive-2`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`
