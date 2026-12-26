---
name: "BTMS Design System"
description: "Practical, clean, and restrained web application design system for the Bangladesh Intercity Bus Ticket Management System (BTMS) university software engineering project."
---

## Overview

The **BTMS Design System** is built for a realistic, functional intercity Bus Ticket Management System in Bangladesh. It serves five distinct user roles—Customers, Counter Staff, Operations Managers, Accounts Officers, and System Administrators—within a unified, beginner-friendly web interface.

The design philosophy pairs **frosted glassmorphism** with **atmospheric Bangladesh transit photography** while preserving clarity, familiarity, and operational reliability. Full-viewport background images sit behind a warm cream scrim (`#FEFCDF`), while cards, tables, modals, and navigation shells use translucent frosted surfaces (`backdrop-blur-md` / `backdrop-blur-lg`), crisp black outlines (`#000000`) and subtle dividers (`#E5E5E5`), high-contrast `#000000` typography, and electric lime (`#DDFD00`) primary actions.

## Colors

The color system pairs **Electric Lime** (`#DDFD00`) primary actions and **Black** (`#000000`) structural anchors with a **Warm Cream** (`#FEFCDF`) tinted background, crisp **White** (`#FFFFFF`) surfaces, and soft pastel accents (**Soft Lime** `#F8FDB3`, **Soft Yellow** `#FFE7AD`, **Soft Pink** `#FFADDE`, **Soft Blue** `#A5E8FF`).

- **Brand Primary (`#DDFD00`) & Primary (`#000000`):** Electric lime (`#DDFD00`) drives primary action buttons, active navigation items, and selected states paired with `#000000` text; `#000000` anchors navigation shells, headings, and strong outlines.
- **Background (`#FEFCDF`) & Surface (`#FFFFFF` / `#F5F5F5`):** Warm cream (`#FEFCDF`) canvas tint with `#FFFFFF` cards/tables and `#F5F5F5` muted panels, separated by `#E5E5E5` subtle borders and `#000000` strong borders.
- **Soft Accents (`#F8FDB3`, `#FFE7AD`, `#FFADDE`, `#A5E8FF`):** Soft lime for selected rows/emphasis, soft yellow for informational accents, soft pink for decorative/popover accents, and soft blue for secondary highlights.
- **Text Hierarchy:** Pure Black (`#000000`) for primary content and Zinc Gray (`#52525B`) for secondary labels and metadata.
- **Semantic Status:** Green (`#1E874B`) for confirmed/paid/available states and Red (`#EB5757`) for errors, cancelled, and destructive states.

```yaml
colors:
  primary: "#000000"
  on-primary: "#FFFFFF"
  primary-tint: "#F8FDB3"
  on-primary-tint: "#000000"
  secondary: "#DDFD00"
  on-secondary: "#000000"
  secondary-tint: "#A5E8FF"
  on-secondary-tint: "#000000"
  brand-primary: "#DDFD00"
  brand-background: "#FEFCDF"
  brand-soft-lime: "#F8FDB3"
  brand-soft-yellow: "#FFE7AD"
  brand-soft-pink: "#FFADDE"
  brand-soft-blue: "#A5E8FF"
  background: "#FEFCDF"
  on-background: "#000000"
  surface: "#FFFFFF"
  on-surface: "#000000"
  surface-muted: "#F5F5F5"
  on-surface-muted: "#000000"
  secondary-text: "#52525B"
  outline: "#E5E5E5"
  outline-strong: "#000000"
  success: "#1E874B"
  success-bg: "#DCFCE7"
  on-success-bg: "#14532D"
  warning: "#A56A07"
  warning-bg: "#FFE7AD"
  on-warning-bg: "#000000"
  danger: "#EB5757"
  on-danger: "#000000"
  danger-bg: "#FEE2E2"
  on-danger-bg: "#7F1D1D"
```

## Typography

All UI text uses **Inter** for clean, neutral readability across forms, tables, and navigation. **JetBrains Mono** is used sparingly for booking IDs (e.g., `BTMS-1001`), bus registration numbers, and transaction references. Font sizes remain practical and restrained—avoiding oversized display headings—with `tabular-nums` applied to all BDT (`৳`) fares, seat counts, dates, and times.

```yaml
typography:
  headline-lg:
    fontFamily: "Inter"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 32px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Inter"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: -0.15px
  headline-sm:
    fontFamily: "Inter"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: 0px
  title-md:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  title-sm:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0px
  label-md:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.2px
  mono-md:
    fontFamily: "JetBrains Mono"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
```

## Layout & Spacing

The application uses two clear structural shells:
1. **Customer Portal Shell:** Top navigation bar (`BTMS` logo, Home, My Bookings, Contact, Login), centered max-width `1120px` content container, and a simple contact footer.
2. **Internal Operations Shell (Staff, Manager, Accounts, Admin):** Persistent `240px` left sidebar in Black (`#000000`) with Electric Lime (`#DDFD00`) active items, a `64px` top bar with page title, breadcrumb, notification bell, and user profile dropdown, and a fluid main content area on Warm Cream (`#FEFCDF`) with `24px` page padding.

On smaller viewports (`< 1024px`), multi-column grids collapse to a single column and the sidebar collapses behind a menu toggle.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 24px
  page-margin: 24px
```

## Elevation & Depth

Hierarchy is established through **frosted glassmorphism** and **retro push** surfaces layered over a fixed full-viewport background image (`btms_bg_highway.jpg` for the Customer Portal; `btms_bg_terminal.jpg` for Internal Operations) with a warm cream scrim (`rgba(254, 252, 223, 0.55)` to `rgba(254, 252, 223, 0.65)`):
- **Retro Push Cards & Panels:** `border-2 border-outline-strong rounded-none shadow-none` (no hard offset shadow), using distinct palette fills (`bg-brand-soft-lime/85`, `bg-brand-soft-blue/85`, `bg-brand-soft-yellow/85`, `bg-brand-soft-pink/85`, `bg-surface/85`) with `backdrop-blur-md`.
- **Retro Push Buttons:** `border-2 border-outline-strong rounded-none shadow-none active:translate-y-0.5 transition-all duration-state-change`, using palette fills (`bg-brand-primary`, `bg-brand-soft-blue`, `bg-brand-soft-yellow`, `bg-brand-soft-pink`, `bg-brand-soft-lime`, `bg-danger`).
- **Muted / Nested Panels:** `bg-surface-muted/85 backdrop-blur-sm border-2 border-outline-strong rounded-none`
- **Navigation Shells (Sidebar & Customer Header):** `bg-primary/90 backdrop-blur-lg border-white/15`
- **Top Utility Bar:** `bg-surface/80 backdrop-blur-md border-b-2 border-outline-strong`
- **Dialogs & Overlays:** `bg-surface/95 backdrop-blur-xl border-2 border-outline-strong rounded-none shadow-none` with a dimmed blurred backdrop (`backdrop:bg-primary/40 backdrop:backdrop-blur-sm`)

## Shapes

Cards, buttons, tables, and modal containers use **0px sharp corners (`rounded-none`)** with a **2px solid black border (`border-2 border-outline-strong`)** and **no hard offset shadow**. Status badges and compact tags may use `rounded-sm` (`6px`) or `rounded-none`.

```yaml
rounded:
  none: 0px
  sm: 6px
  DEFAULT: 0px
  md: 0px
  lg: 0px
  full: 9999px
```

## Motion & Micro-interaction

Transitions are crisp and understated—`100ms–150ms` color and border transitions on buttons, table rows, and seat selectors. No decorative animations, pulsing dots, or layout-shifting transitions are used.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 180ms
    delay: 0ms
    timingFunction: ease-out
```

## Voice & Content Strategy

- **Tone:** Practical, polite, and straightforward—written for everyday passengers and bus counter staff in Bangladesh.
- **Capitalisation:** Title Case for page headings, navigation items, and button labels (`Search Buses`, `Sell New Ticket`, `Approve Refund`); Sentence case for helper text, validation messages, and confirmation dialogs.
- **Formats:**
  - Currency: BDT with `৳` prefix (e.g., `৳1,200`).
  - Dates: `DD MMM YYYY` (e.g., `25 Dec 2026`).
  - Times: 12-hour format (`08:30 AM`, `10:15 PM`).
  - Phone numbers: Bangladesh mobile format (`01712-345678`).
  - IDs: `BTMS-1001`, `TXN-88421`, `DHK-METRO-BA-11-4520`.
- **Do's and Don'ts:**
  - **Do** keep tables scannable with clear column headers, uniform padding, and `tabular-nums`.
  - **Do** include realistic validation hints and confirmation dialogs for destructive actions.
  - **Do** maintain high-contrast black text (`#000000`) on translucent frosted surfaces (`bg-surface/85`+) so all data remains WCAG AA legible over the background image.
  - **Don't** use oversized marketing typography or sacrifice text contrast for overly transparent glass.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Modal** → `@components/modal.html` — `modal-standard`, `modal-alert`, `modal-drawer`
- **Table** → `@components/table.html` — `table-standard`, `table-interactive`, `table-selectable`
