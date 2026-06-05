---
name: Solcito
colors:
  surface: '#131410'
  surface-dim: '#131410'
  surface-bright: '#3a3935'
  surface-container-lowest: '#0e0e0b'
  surface-container-low: '#1c1c18'
  surface-container: '#20201c'
  surface-container-high: '#2a2a26'
  surface-container-highest: '#353531'
  on-surface: '#e5e2dc'
  on-surface-variant: '#c4c7c7'
  inverse-surface: '#e5e2dc'
  inverse-on-surface: '#31312d'
  outline: '#8e9192'
  outline-variant: '#444748'
  surface-tint: '#c9c6c5'
  primary: '#c9c6c5'
  on-primary: '#313030'
  primary-container: '#0d0d0d'
  on-primary-container: '#7c7a7a'
  inverse-primary: '#5f5e5e'
  secondary: '#b9c6eb'
  on-secondary: '#23304d'
  secondary-container: '#3a4665'
  on-secondary-container: '#a8b5d9'
  tertiary: '#cac6c3'
  on-tertiary: '#32302f'
  tertiary-container: '#0e0d0c'
  on-tertiary-container: '#7d7a78'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#e5e2e1'
  primary-fixed-dim: '#c9c6c5'
  on-primary-fixed: '#1c1b1b'
  on-primary-fixed-variant: '#474646'
  secondary-fixed: '#d9e2ff'
  secondary-fixed-dim: '#b9c6eb'
  on-secondary-fixed: '#0d1b37'
  on-secondary-fixed-variant: '#3a4665'
  tertiary-fixed: '#e6e1df'
  tertiary-fixed-dim: '#cac6c3'
  on-tertiary-fixed: '#1d1b1a'
  on-tertiary-fixed-variant: '#484645'
  background: '#131410'
  on-background: '#e5e2dc'
  surface-variant: '#353531'
typography:
  display-xl:
    fontFamily: Bebas Neue
    fontSize: 120px
    fontWeight: '700'
    lineHeight: 100%
    letterSpacing: 0.05em
  headline-lg:
    fontFamily: Bebas Neue
    fontSize: 64px
    fontWeight: '700'
    lineHeight: 110%
    letterSpacing: 0.08em
  headline-lg-mobile:
    fontFamily: Bebas Neue
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 110%
    letterSpacing: 0.08em
  headline-md:
    fontFamily: Bebas Neue
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 120%
    letterSpacing: 0.1em
  body-lg:
    fontFamily: DM Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 160%
    letterSpacing: 0.01em
  body-md:
    fontFamily: DM Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 160%
  price-md:
    fontFamily: DM Sans
    fontSize: 16px
    fontWeight: '500'
    lineHeight: 100%
    letterSpacing: 0.05em
  label-sm:
    fontFamily: DM Sans
    fontSize: 12px
    fontWeight: '700'
    lineHeight: 100%
    letterSpacing: 0.15em
spacing:
  base: 8px
  section-gap-desktop: 160px
  section-gap-mobile: 80px
  grid-margin: 40px
  grid-gutter: 20px
---

## Brand & Style

The design system embodies a high-end streetwear aesthetic that bridges Latin American vibrancy with gritty, urban editorialism. The brand personality is "Sophisticated Rebel"—authoritative and luxurious, yet deeply rooted in street culture.

The visual style is **Dark Editorial Minimalism**. It utilizes high-contrast typography and vast negative space to create a "gallery" feel where the product photography acts as the primary texture. The interface should feel like a premium digital lookbook, using a "Midnight and Gold" palette to evoke late-night cityscape energy and sun-drenched Latin gold.

Key stylistic pillars:
- **Sharp Precision:** No corner radii; every element is cut with architectural exactness.
- **Cinematic Scale:** Large-scale imagery and oversized typography to command attention.
- **Controlled Luxury:** Golden accents are used sparingly as "jewelry" for the interface, highlighting high-intent actions.

## Colors

The palette is strictly dark-mode to allow product colors and golden accents to vibrate against the background.

- **Primary (#0D0D0D):** The foundation. Used for the global background to create infinite depth.
- **Secondary (#1A2744):** Used for subtle depth, such as secondary backgrounds, hover states on dark elements, or section dividers that need a hint of cool tone.
- **Accent (#D4A017):** Reserved for primary calls to action, active states, and critical branding moments. It represents the "Sol" (Sun).
- **Surface (#1F1F1F):** Used for cards, input fields, and UI containers to provide a slight lift from the primary black.
- **Text/Ivory (#F7F4EE):** Replaces pure white to reduce eye strain and add a touch of "paper" quality to the editorial feel.

## Typography

Typography is the primary structural element of the design system. 

- **Headings:** Utilize **Bebas Neue**. It must always be uppercase with generous letter spacing (tracking) to emphasize the high-end streetwear aesthetic. For display sizes, tracking should be slightly tighter, while smaller headings should have wider tracking for legibility.
- **Body & Functional Text:** Utilize **DM Sans**. It provides a clean, geometric contrast to the condensed headers. Use "Medium" (500) weight for pricing and "Bold" (700) for labels and navigation items to maintain a strong visual hierarchy.

## Layout & Spacing

This design system uses a **Fluid 12-Column Grid** for desktop and a **4-Column Grid** for mobile.

- **Negative Space:** Use aggressive vertical spacing (160px+) between sections to allow the product photography "room to breathe."
- **Alignment:** Content should predominantly follow a strict left-aligned or center-aligned axis. 
- **The Ticker:** A specialized layout element that spans the full viewport width, moving horizontally to break the verticality of the editorial scroll.
- **Margins:** Large 40px margins on desktop ensure that content never feels cramped against the edge of the display.

## Elevation & Depth

Depth is conveyed through **Tonal Layering** rather than traditional shadows.

- **Level 0 (Base):** Primary Black (#0D0D0D) for the main canvas.
- **Level 1 (Surfaces):** Dark Gray (#1F1F1F) for cards and modular elements. These do not have shadows, appearing flush with the layout.
- **Level 2 (Overlays):** Side drawers and modals use the Surface color but are separated by a subtle 1px border of Midnight Blue (#1A2744) or a 10% opacity Ivory White outline.
- **Glassmorphism:** The Navigation bar and Quick-View triggers use a backdrop blur (20px) with a semi-transparent Midnight Blue tint to maintain context of the imagery underneath.

## Shapes

The shape language is strictly **Rectilinear**. All buttons, cards, input fields, and images must have a 0px border radius. This "sharp" approach communicates a modern, aggressive, and architectural tone consistent with high-end streetwear.

## Components

### Buttons
- **Primary:** Solid Ivory White (#F7F4EE) with Black text. Sharp corners. On hover, background shifts to Golden Yellow (#D4A017).
- **Secondary:** Ghost style with 1px Ivory White border. On hover, fills with Ivory White.
- **Text Link:** Bold, uppercase, with a 1px underline that expands on hover.

### Product Cards
- **Visuals:** High-contrast imagery. On hover, the primary image crossfades (400ms) to a lifestyle/detail shot.
- **Details:** Price displayed in DM Sans Medium. Product name in Bebas Neue Small.

### Navigation & Ticker
- **Navbar:** Transparent base with a heavy backdrop blur. Links are uppercase labels with wide tracking.
- **Ticker Bar:** Midnight Blue background with Ivory White text scrolling at a constant speed. Used for "New Season" or "Free Worldwide Shipping" alerts.

### Interactive Elements
- **Side Cart Drawer:** Slides from the right. Sharp-edged, using Surface (#1F1F1F) background.
- **Quick View:** A centered modal that utilizes a 1px Golden Yellow top-border to signify its "premium" interaction status.
- **Input Fields:** Bottom-border only (1px Ivory) to maintain the minimalist editorial look.