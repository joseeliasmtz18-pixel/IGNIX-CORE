---
name: "Ignix Core"
description: "Dark charcoal and ember-orange design system for Ignix Core, an operations and user management platform for neighborhood rotisseries and grill restaurants."
---

## Overview

Ignix Core embodies a modern, confident, high-contrast dark-mode aesthetic built for neighborhood rotisseries and grill restaurants ("asaderos de barrio"). The interface pairs deep charcoal surfaces with vibrant ember-orange calls to action, clean geometric typography, and generous breathing room so owners, staff, and administrators can manage access, roles, and daily operations without visual clutter.

## Colors

The palette preserves the exact dark charcoal canvas and ember-orange brand identity from the Ignix Core mockups.

- **Primary (`#FF7A28`):** Used for primary CTA buttons ("Ingresar", "Registrarme", "Nuevo usuario"), active navigation states, and key brand highlights, paired with dark `#111113` (`on-primary`) text for crisp legibility.
- **Surfaces (`#0D0D0F` → `#161618` → `#1F1F23`):** Deep charcoal layers separate the page canvas, elevated cards, and interactive input fields without harsh borders.
- **Semantic status:** Green (`success`), amber (`warning`), and coral-red (`error`) are reserved strictly for status badges, form validation, and confirmation feedback.

```yaml
colors:
  primary: "#FF7A28"
  on-primary: "#111113"
  primary-container: "#341100"
  on-primary-container: "#FF8D4D"
  secondary: "#1B1B1D"
  on-secondary: "#F3F0F2"
  surface: "#0D0D0F"
  surface-container-low: "#121215"
  surface-container: "#161618"
  surface-container-high: "#1F1F23"
  surface-container-highest: "#2A2A2F"
  on-surface: "#F3F0F2"
  on-surface-variant: "#ADAAAD"
  outline: "#2E2E32"
  outline-variant: "#232327"
  success: "#22C55E"
  on-success: "#052E16"
  warning: "#F59E0B"
  on-warning: "#271800"
  error: "#FF5449"
  on-error: "#410002"
```

## Typography

Ignix Core uses **Red Hat Text** for expressive geometric headlines and **Radio Canada Big** for high-legibility form labels, table rows, and body copy, paired with **Source Code Pro** (`tabular-nums`) for document numbers, phone numbers, and timestamps.

```yaml
typography:
  display-lg:
    fontFamily: "Red Hat Text"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 46px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Red Hat Text"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Red Hat Text"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Red Hat Text"
    fontSize: 22px
    fontWeight: 700
    lineHeight: 28px
    letterSpacing: -0.15px
  title-lg:
    fontFamily: "Radio Canada Big"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  title-md:
    fontFamily: "Radio Canada Big"
    fontSize: 15px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0px
  body-md:
    fontFamily: "Radio Canada Big"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Radio Canada Big"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0.1px
  label-lg:
    fontFamily: "Radio Canada Big"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Radio Canada Big"
    fontSize: 11px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.8px
  mono-sm:
    fontFamily: "Source Code Pro"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
```

## Layout & Spacing

Desktop views use a centered container (max 1240px for auth split-cards and full-width fluid workspace with a 256px persistent sidebar for management views). Mobile and tablet viewports collapse multi-column grids into a single column and move the sidebar into a slide-over drawer. All spacing follows a 4px/8px grid.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 48px
  page-margin: 24px
```

## Elevation & Depth

Hierarchy relies on tonal surface stepping (`#0D0D0F` canvas → `#161618` cards → `#1F1F23` inputs) combined with crisp 1px low-contrast borders (`#2E2E32`) and subtle ember accents (`#FF7A28`) on active or selected elements. Heavy drop shadows are avoided; modals use a dark scrim overlay (`bg-surface/80`) and crisp 1px borders.

## Shapes

Cards and split containers use generous rounded corners (`16px`–`24px`), while form inputs, buttons, and role selector cards use `10px`–`12px` corners. Status badges and pills use full pill rounding (`9999px`).

```yaml
rounded:
  sm: 6px
  DEFAULT: 10px
  md: 12px
  lg: 16px
  xl: 20px
  full: 9999px
```

## Motion & Micro-interaction

Interactions are crisp and immediate. Button hovers, input focus rings, and role card selections transition in 150ms (`ease-out`). Modals and slide-over drawers enter smoothly in 200ms using `transform` and `opacity` only.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 200ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

All interface copy is in natural, warm, practical Spanish tailored to Colombian/Latin American neighborhood rotisseries ("asadero de barrio"). Use sentence case for headings and labels, concise action verbs on buttons ("Ingresar", "Registrarme", "Guardar cambios", "Eliminar usuario"), and clear inline validation messages when required fields are missing or invalid.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Modal** → `@components/modal.html` — `modal-standard`, `modal-alert`, `modal-drawer`
- **Table** → `@components/table.html` — `table-standard`, `table-interactive`, `table-selectable`
