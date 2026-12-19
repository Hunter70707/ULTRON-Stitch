---
name: "ULTRON — Futuristic AI Command Center"
description: "Hollywood-grade sci-fi desktop AI command center built on obsidian midnight-navy glassmorphism, electric cyan illumination, royal purple energy accents, and controlled golden highlights."
---

## Overview

ULTRON is a Windows 11 desktop AI command center that places the user inside the bridge of an advanced artificial intelligence system. The visual language combines **cinematic sci-fi**, **high-end glassmorphism**, and **precision telemetry**: deep obsidian and midnight-navy translucent panels float over a panoramic space-and-cityscape command environment, anchored by electric-cyan illumination, royal-purple energy rims, metallic silver typography, and controlled golden accents. Every surface must preserve high-contrast readability without flattening into a generic light or SaaS dashboard.

## Colors

The palette is anchored in obsidian black and deep midnight navy, illuminated by electric cyan-blue, royal purple, and controlled gold. Semantic status colors (green, yellow, red) are reserved strictly for system health, agent states, and alerts.

```yaml
colors:
  background: "#050914"
  on-background: "#F1F5F9"
  surface: "#081022"
  surface-dim: "#040711"
  surface-bright: "#132444"
  surface-container-lowest: "#040814"
  surface-container-low: "#0B162C"
  surface-container: "#0E1C36"
  surface-container-high: "#132444"
  surface-container-highest: "#1A2E54"
  on-surface: "#F1F5F9"
  surface-variant: "#1A2E54"
  on-surface-variant: "#A8B8D8"
  primary: "#00D4FF"
  on-primary: "#001B26"
  primary-container: "#004D6B"
  on-primary-container: "#B4EBFF"
  secondary: "#A78BFA"
  on-secondary: "#1E0B4B"
  secondary-container: "#3B1E7A"
  on-secondary-container: "#EDE9FE"
  tertiary: "#F5B82E"
  on-tertiary: "#281900"
  tertiary-container: "#4D3200"
  on-tertiary-container: "#FFE8B3"
  success: "#22C55E"
  on-success: "#052E16"
  warning: "#F59E0B"
  on-warning: "#281900"
  error: "#DC2626"
  on-error: "#FFFFFF"
  outline: "#3B6B9C"
  outline-variant: "#1E3A5F"
  shadow: "#000000"
  scrim: "#02050D"
```

## Typography

**Blinker** provides sharp, futuristic geometric authority for display greetings, headings, and the ULTRON wordmark. **Inter** delivers crisp legibility across dense navigation, telemetry, and command inputs. **Ubuntu Mono** handles technical readouts, keyboard shortcuts, and timestamps.

```yaml
typography:
  display-lg:
    fontFamily: "Blinker"
    fontSize: 48px
    fontWeight: 700
    lineHeight: 54px
    letterSpacing: 0.5px
  display-lg-mobile:
    fontFamily: "Blinker"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: 0.25px
  headline-lg:
    fontFamily: "Blinker"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 34px
    letterSpacing: 0.2px
  headline-md:
    fontFamily: "Blinker"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0.2px
  title-lg:
    fontFamily: "Inter"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  title-md:
    fontFamily: "Inter"
    fontSize: 15px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  body-md:
    fontFamily: "Inter"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 0.1px
  label-lg:
    fontFamily: "Inter"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0.2px
  label-md:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.25px
  label-sm:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 14px
    letterSpacing: 1px
  mono-sm:
    fontFamily: "Ubuntu Mono"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 0px
```

## Layout & Spacing

Designed for a primary Windows 11 desktop viewport of `1648 × 928` pixels with responsive adaptation across `1920 × 1080`, `1600 × 900`, and `1366 × 768`. The application shell uses a full-width compact top bar (`56px`), a collapsible left navigation rail (`200px` expanded, `64px` collapsed), a central panoramic command stage with floating right-hand telemetry and voice assistant modules, a 6-column horizontal Quick Actions row, a 3-column bottom intelligence row, and a slim cinematic platform footer.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 12px
  gutter-lg: 16px
  gutter-xl: 24px
  section: 20px
  page-margin: 16px
```

## Elevation & Depth

Depth is achieved through **layered translucent glassmorphism**: deep midnight-navy surfaces at 60–80% opacity with backdrop blur (`12px–20px`), crisp `1px` illuminated borders (`outline-variant` or subtle cyan/purple edge lighting), and controlled outer glow halos on active controls and the floating voice assistant. Never use flat opaque white cards or heavy muddy drop shadows.

## Shapes

Consistent futuristic bevel-free rounded geometry keeps the interface sleek and approachable: main dashboard panels use `16px–20px` radii, interactive cards and agent tiles use `12px–16px`, buttons and inputs use `8px–12px`, and pill chips or status badges use full pill radii.

```yaml
rounded:
  sm: 8px
  DEFAULT: 12px
  md: 12px
  lg: 16px
  xl: 20px
  full: 9999px
```

## Motion & Micro-interaction

Motion reinforces a living, responsive AI core while remaining restrained in data-dense areas. Interactive hover lighting and state transitions resolve in `150ms–200ms`. Ambient holographic elements (orbital rings, audio waveforms, and space particles) animate smoothly on `transform` and `opacity` only, honoring `prefers-reduced-motion`.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 280ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  ambient-pulse:
    duration: 2400ms
    delay: 0ms
    timingFunction: ease-in-out
```

## Voice & Content Strategy

Copy is direct, confident, and operational. Headings use Title Case; navigation and section eyebrows use uppercase (`MAIN`, `INTELLIGENCE`, `COMPUTER`, `AUTOMATION`, `MANAGEMENT`, `SYSTEM`). Actions name concrete outcomes (`Open VS Code`, `Research AI`, `Create Project`). Status labels remain concise (`All Systems Online`, `Ready`, `Running...`, `Active`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
