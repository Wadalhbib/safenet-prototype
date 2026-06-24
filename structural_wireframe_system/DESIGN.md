---
name: Structural Wireframe System
colors:
  surface: '#f8f9fb'
  surface-dim: '#d9dadc'
  surface-bright: '#f8f9fb'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f4f6'
  surface-container: '#edeef0'
  surface-container-high: '#e7e8ea'
  surface-container-highest: '#e1e2e4'
  on-surface: '#191c1e'
  on-surface-variant: '#4c4546'
  inverse-surface: '#2e3132'
  inverse-on-surface: '#f0f1f3'
  outline: '#7e7576'
  outline-variant: '#cfc4c5'
  surface-tint: '#5e5e5e'
  primary: '#000000'
  on-primary: '#ffffff'
  primary-container: '#1b1b1b'
  on-primary-container: '#848484'
  inverse-primary: '#c6c6c6'
  secondary: '#555f6d'
  on-secondary: '#ffffff'
  secondary-container: '#d6e0f1'
  on-secondary-container: '#596372'
  tertiary: '#000000'
  on-tertiary: '#ffffff'
  tertiary-container: '#1b1b1b'
  on-tertiary-container: '#848484'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#e2e2e2'
  primary-fixed-dim: '#c6c6c6'
  on-primary-fixed: '#1b1b1b'
  on-primary-fixed-variant: '#474747'
  secondary-fixed: '#d9e3f4'
  secondary-fixed-dim: '#bdc7d8'
  on-secondary-fixed: '#121c28'
  on-secondary-fixed-variant: '#3e4755'
  tertiary-fixed: '#e2e2e2'
  tertiary-fixed-dim: '#c6c6c6'
  on-tertiary-fixed: '#1b1b1b'
  on-tertiary-fixed-variant: '#474747'
  background: '#f8f9fb'
  on-background: '#191c1e'
  surface-variant: '#e1e2e4'
typography:
  headline-lg:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '700'
    lineHeight: 32px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  body-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-bold:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '400'
    lineHeight: 16px
  headline-lg-mobile:
    fontFamily: Inter
    fontSize: 22px
    fontWeight: '700'
    lineHeight: 28px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 4px
  gutter: 16px
  margin-mobile: 20px
  touch-target-min: 44px
  stack-sm: 8px
  stack-md: 16px
  stack-lg: 24px
---

## Brand & Style

The design system is a low-fidelity, structural framework designed specifically for the SafeNet cybersecurity application. The objective is to strip away visual noise to focus entirely on information architecture, user flows, and hierarchy. 

The style is **Strict Minimalism** with a focus on **Structural Brutalism**. By utilizing a grayscale palette, the system ensures that stakeholders focus on the placement of security metrics, navigation paths, and functional logic rather than aesthetic flair. The aesthetic is intentional, professional, and utilitarian, evoking a sense of "blueprint-level" precision necessary for high-stakes utility apps.

## Colors

The palette is strictly grayscale to maintain low-fidelity integrity. 

- **Primary (#000000):** Reserved for high-contrast boundaries, primary action text, and critical icons.
- **Surface & Backgrounds:** Use `#FFFFFF` for the main canvas. Use `#F3F4F6` for secondary containers to establish depth without shadows.
- **Borders & Dividers:** Use `#D1D5DB` for standard structural lines and `#000000` for active or focused states.
- **Interactive States:** Use `#4B5563` for secondary actions and `#9CA3AF` for disabled states or placeholder text.

## Typography

This design system uses **Inter** for its neutral, systematic, and highly legible qualities. 

Typography is used to define hierarchy in the absence of color. Bold weights are reserved for page titles and primary data points (e.g., threat levels). All labels should be clear and utilize the `label-bold` style for input headers to ensure form accessibility. Use `body-sm` for secondary metadata or helper text.

## Layout & Spacing

The layout follows a **Fluid Mobile Grid** based on a 4px baseline shift. 

- **Margins:** A standard 20px lateral margin is maintained on all mobile screens.
- **Vertical Rhythm:** Elements are stacked using increments of 8px (`stack-sm`, `stack-md`, `stack-lg`).
- **Touch Targets:** All interactive elements (buttons, list items) must maintain a minimum height of 44px to ensure usability during the testing phase.
- **Card Spacing:** Internal padding for cards should be a consistent 16px to maintain a professional, airy feel despite the structural constraints.

## Elevation & Depth

This design system avoids complex shadows to remain in the wireframe realm. Depth is communicated through:

1.  **Tonal Layering:** Objects on the base canvas (`#FFFFFF`) use a background fill of `#F3F4F6` to indicate a container.
2.  **Stroke Weight:** All containers use a 1px solid border (`#D1D5DB`). High-priority or "Active" containers use a 2px solid black border (`#000000`).
3.  **No Shadows:** Do not use blurs or shadows. If an element is "floating" (like a modal), use a heavy 2px black border and a white fill to separate it from the background.

## Shapes

The design system utilizes **Soft** roundedness. 

A base corner radius of 4px is applied to all buttons and input fields, while cards and larger containers use 8px (`rounded-lg`). This subtle rounding bridges the gap between a rigid technical tool and a modern consumer app, maintaining a clean, structural aesthetic without appearing overly clinical.

## Components

- **Outlined Buttons:** High-contrast 1px or 2px black borders with centered bold text. Avoid solid fills unless representing the "Primary" action of the entire screen.
- **Input Fields:** Simple 1px bordered rectangles with 12px padding. Labels sit above the field in `label-bold`. 
- **Placeholders:** Images, logos, or avatars are represented by boxes with a "diagonal cross" (X) pattern to signify a graphic asset placeholder.
- **Bottom Navigation:** A fixed bar at the bottom (56px height) with 3-5 icon placeholders and labels. The active state is indicated by a bold 2px top-border on the individual tab.
- **Card-Based Feeds:** White containers with a `#D1D5DB` border. For cybersecurity metrics, use a large `headline-lg` number centered in the card to represent status.
- **Chips/Status Tags:** Small rectangular boxes with `#F3F4F6` fills and `label-sm` text, used to categorize security logs or alert levels.