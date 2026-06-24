---
name: SafeNet
colors:
  surface: '#f8f9ff'
  surface-dim: '#cbdbf5'
  surface-bright: '#f8f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#eff4ff'
  surface-container: '#e5eeff'
  surface-container-high: '#dce9ff'
  surface-container-highest: '#d3e4fe'
  on-surface: '#0b1c30'
  on-surface-variant: '#434653'
  inverse-surface: '#213145'
  inverse-on-surface: '#eaf1ff'
  outline: '#737784'
  outline-variant: '#c3c6d5'
  surface-tint: '#2559bd'
  primary: '#00327d'
  on-primary: '#ffffff'
  primary-container: '#0047ab'
  on-primary-container: '#a5bdff'
  inverse-primary: '#b1c5ff'
  secondary: '#0058be'
  on-secondary: '#ffffff'
  secondary-container: '#2170e4'
  on-secondary-container: '#fefcff'
  tertiary: '#740007'
  on-tertiary: '#ffffff'
  tertiary-container: '#9f000d'
  on-tertiary-container: '#ffa79e'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dae2ff'
  primary-fixed-dim: '#b1c5ff'
  on-primary-fixed: '#001946'
  on-primary-fixed-variant: '#00419e'
  secondary-fixed: '#d8e2ff'
  secondary-fixed-dim: '#adc6ff'
  on-secondary-fixed: '#001a42'
  on-secondary-fixed-variant: '#004395'
  tertiary-fixed: '#ffdad6'
  tertiary-fixed-dim: '#ffb4ab'
  on-tertiary-fixed: '#410002'
  on-tertiary-fixed-variant: '#93000b'
  background: '#f8f9ff'
  on-background: '#0b1c30'
  surface-variant: '#d3e4fe'
typography:
  headline-xl:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-md:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.05em
  headline-xl-mobile:
    fontFamily: Inter
    fontSize: 28px
    fontWeight: '700'
    lineHeight: 36px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 4px
  xs: 8px
  sm: 12px
  md: 16px
  lg: 24px
  xl: 32px
  gutter: 16px
  margin-mobile: 20px
---

## Brand & Style
The design system is engineered to project an aura of impenetrable security, technical precision, and user-centric reliability. The brand personality is "The Vigilant Guardian"—always active, highly intelligent, yet calm and reassuring. 

The visual style blends **Corporate Modern** with **Glassmorphism** accents. It utilizes a structured flat design foundation, punctuated by subtle depth markers like soft shadows and micro-gradients to signify interactive layers. The interface prioritizes clarity and speed of comprehension, ensuring that complex security data feels accessible and actionable for both enterprise users and privacy-conscious consumers. The emotional response should be one of absolute confidence and "digital peace of mind."

## Colors
The palette is rooted in a spectrum of blues to establish trust and professional authority. 

- **Primary (#0047AB):** Used for key brand moments, primary actions, and "Secure" states.
- **Secondary (#3B82F6):** A lighter, more vibrant blue used for interactive elements, progress indicators, and link text to ensure high visibility.
- **Warning/Error (#DC2626):** Reserved strictly for alerts, vulnerabilities, and critical system failures. It must contrast sharply against the blue and neutral tones.
- **Neutrals:** A range of Slate grays provides a sophisticated backdrop. Backgrounds use a soft off-white/gray (#F8FAFC) to reduce eye strain, while cards and modals use pure white (#FFFFFF) to pop forward.
- **Success:** A deep emerald green (#059669) should be used for "Protected" or "Scan Complete" status indicators.

## Typography
This design system employs **Inter** exclusively to ensure maximum legibility across varied pixel densities. The typographic scale is optimized for information density, using weight (SemiBold/Bold) rather than size to establish hierarchy in technical readouts.

- **Headlines:** Use tighter letter spacing for a compact, "high-tech" look.
- **Body Text:** Generous line heights are maintained to ensure scanability of logs and notification lists.
- **Labels:** Small caps or all-caps with increased letter spacing are used for secondary metadata (e.g., timestamps, IP addresses) to differentiate from instructional text.

## Layout & Spacing
The layout follows a **Fluid Grid** model with a focus on mobile-first constraints. 

- **Mobile:** Uses a 4-column grid with 20px side margins. Interactive elements (buttons, inputs) must have a minimum height of 48px to accommodate touch accessibility.
- **Spacing Rhythm:** Based on a 4px baseline. Most component spacing should use the `md` (16px) or `lg` (24px) tokens to create a spacious, premium feel that avoids the "claustrophobic" look of legacy security software.
- **Alignment:** Consistent left-alignment for all data points to facilitate rapid vertical scanning.

## Elevation & Depth
Depth is signaled through **Tonal Layers** and **Ambient Shadows**. 

- **Surface Levels:** The base background is Level 0. Cards and primary containers are Level 1 (White). Floating action buttons or active modals are Level 2.
- **Shadows:** Use a "Security Glow" style—highly diffused, low-opacity shadows. For example, a 15% opacity shadow of the Primary Blue can be used on active buttons to make them feel "energized."
- **Gradients:** Subtle linear gradients (Primary to Secondary blue) are used on high-level status surfaces (like a dashboard hero card) to provide a modern, energetic feel without sacrificing professional tone.

## Shapes
The shape language is defined by **2xl roundedness**. This choice softens the "cold" nature of cybersecurity, making the app feel approachable and modern.

- **Standard Elements:** 8px (0.5rem) for input fields and small cards.
- **Large Containers:** 16px (1rem) for main dashboard cards and bottom sheets.
- **Extra Large:** 24px (1.5rem) for hero sections and prominent call-to-action cards.
- **Pill Shapes:** Always used for status chips (e.g., "Active", "Encrypted") and search bars.

## Components
- **Buttons:** Primary buttons use a solid Primary Blue fill with white text. Secondary buttons use a subtle Secondary Blue outline or a light blue ghost style.
- **Input Fields:** Large 48px-56px height with a soft gray border (#E2E8F0) that turns Primary Blue on focus. Error states trigger a 2px red border.
- **Status Chips:** Use a light tint of the status color (e.g., Light Red background for "Alert") with dark bold text of the same hue for maximum readability.
- **Cards:** White surfaces with a 1px border (#F1F5F9) and a soft ambient shadow. Cards are used to group related security metrics.
- **Icons:** Use a 24px grid. Use "Outlined" icons for inactive states and "Solid" icons for active/selected navigation or critical alerts (e.g., a solid red shield for a breach).
- **Progress Rings:** Used for system scans. Incorporate a subtle pulse animation to indicate "active monitoring."