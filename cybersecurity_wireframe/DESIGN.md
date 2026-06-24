---
name: Cybersecurity Wireframe
colors:
  surface: '#f9f9fa'
  surface-dim: '#dadadb'
  surface-bright: '#f9f9fa'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f3f4'
  surface-container: '#eeeeef'
  surface-container-high: '#e8e8e9'
  surface-container-highest: '#e2e2e3'
  on-surface: '#1a1c1d'
  on-surface-variant: '#47464b'
  inverse-surface: '#2f3132'
  inverse-on-surface: '#f0f1f2'
  outline: '#77767b'
  outline-variant: '#c8c5cb'
  surface-tint: '#5f5e61'
  primary: '#000000'
  on-primary: '#ffffff'
  primary-container: '#1b1b1e'
  on-primary-container: '#858387'
  inverse-primary: '#c8c5ca'
  secondary: '#5d5e66'
  on-secondary: '#ffffff'
  secondary-container: '#e3e1ec'
  on-secondary-container: '#63646c'
  tertiary: '#000000'
  on-tertiary: '#ffffff'
  tertiary-container: '#1a1c1e'
  on-tertiary-container: '#838487'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#e4e1e6'
  primary-fixed-dim: '#c8c5ca'
  on-primary-fixed: '#1b1b1e'
  on-primary-fixed-variant: '#47464a'
  secondary-fixed: '#e3e1ec'
  secondary-fixed-dim: '#c6c5cf'
  on-secondary-fixed: '#1a1b22'
  on-secondary-fixed-variant: '#46464e'
  tertiary-fixed: '#e2e2e5'
  tertiary-fixed-dim: '#c6c6c9'
  on-tertiary-fixed: '#1a1c1e'
  on-tertiary-fixed-variant: '#454749'
  background: '#f9f9fa'
  on-background: '#1a1c1d'
  surface-variant: '#e2e2e3'
typography:
  headline-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  headline-sm:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '600'
    lineHeight: 24px
  body-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-md:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
  mono-label:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '400'
    lineHeight: 16px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 4px
  gutter: 24px
  margin-desktop: 40px
  margin-mobile: 16px
  stack-sm: 8px
  stack-md: 16px
  stack-lg: 32px
---

## Brand & Style
The design system is engineered for a high-stakes cybersecurity environment, prioritizing structural clarity and information hierarchy over visual polish. The target audience includes security analysts and engineers who require rapid comprehension of complex data. 

The style is **Low-Fidelity Minimalism**. It utilizes a "draft-first" aesthetic to focus stakeholders on functional UX and data flow rather than final UI skinning. The UI relies on structured outlines, monochromatic fills, and significant whitespace to create a sense of professional urgency and technical precision.

## Colors
This design system operates on a strictly grayscale palette to eliminate color-bias during the wireframing phase.

- **Primary:** Black (#18181B) is reserved for primary actions and high-level headings.
- **Secondary:** Medium Gray (#71717A) is used for secondary text, icons, and inactive states.
- **Tertiary:** Light Gray (#E4E4E7) serves as the standard border color for all wireframe elements.
- **Neutral:** Off-White/Pale Gray (#F4F4F5) provides background containment for cards and sections to differentiate them from the base canvas.

## Typography
Inter is used across all levels for its exceptional legibility in technical contexts. 

Headlines use a tighter letter-spacing and semi-bold weights to command attention. Body text is kept clean with generous line-height for readability in data-heavy screens. A specific `mono-label` style is utilized for IP addresses, hashes, and system paths, ensuring technical strings are easily distinguishable even within the sans-serif family.

## Layout & Spacing
The layout follows a **Fluid Grid** model based on a 4px baseline unit. 

- **Desktop:** A 12-column grid with 24px gutters. Elements should span increments of 2 or 3 columns to maintain a structured, "blocky" wireframe appearance.
- **Mobile:** A 4-column grid with 16px gutters and margins. 
- **Rhythm:** Vertical spacing should strictly follow the `stack` variables to ensure consistent white-space distribution between sections, cards, and input groups.

## Elevation & Depth
This design system avoids shadows to maintain its low-fidelity wireframe identity. 

Depth is conveyed through **Tonal Layers** and **Outlines**:
- **Level 0 (Canvas):** Pure White (#FFFFFF).
- **Level 1 (Sections/Sidebars):** Neutral Gray (#F4F4F5) fill, no border.
- **Level 2 (Cards/Modals):** Pure White fill with a 1px Tertiary Gray (#E4E4E7) border.
- **Level 3 (Popovers):** Pure White fill with a 2px Primary Black border to indicate focus and priority.

## Shapes
The shape language is rigid and precise. All interactive elements (buttons, inputs, cards) use a 4px corner radius (`rounded-sm`). This subtle rounding prevents the UI from feeling aggressive while maintaining the "drafted" look. Container elements like large sections remain sharp (0px) to anchor the layout.

## Components
- **Buttons:** 
  - *Primary:* Solid Black (#18181B) fill with White text.
  - *Secondary:* Transparent fill with 1px Tertiary Gray border and Black text.
  - *Ghost:* Transparent fill, no border, Secondary Gray text.
- **Input Fields:** 1px Tertiary Gray border, White background. Placeholder text should be Secondary Gray. For focus states, increase border thickness to 2px Black.
- **Chips/Tags:** Neutral Gray fill with no border; used for status indicators like "Medium Risk" or "In Progress."
- **Lists:** Simple horizontal 1px Tertiary Gray dividers. Use no alternating row colors; rely on spacing for separation.
- **Placeholders:** For images or charts, use a Light Gray box with a diagonal "X" across it to clearly denote missing visual assets.
- **Data Tables:** High-density layout with 1px horizontal lines only. Header text should use the `label-md` style for clear categorization.