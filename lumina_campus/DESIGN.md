---
name: Lumina Campus
colors:
  surface: '#f7f9fb'
  surface-dim: '#d8dadc'
  surface-bright: '#f7f9fb'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f2f4f6'
  surface-container: '#eceef0'
  surface-container-high: '#e6e8ea'
  surface-container-highest: '#e0e3e5'
  on-surface: '#191c1e'
  on-surface-variant: '#424656'
  inverse-surface: '#2d3133'
  inverse-on-surface: '#eff1f3'
  outline: '#727687'
  outline-variant: '#c2c6d8'
  surface-tint: '#0054d6'
  primary: '#0050cb'
  on-primary: '#ffffff'
  primary-container: '#0066ff'
  on-primary-container: '#f8f7ff'
  inverse-primary: '#b3c5ff'
  secondary: '#555f6c'
  on-secondary: '#ffffff'
  secondary-container: '#d9e3f2'
  on-secondary-container: '#5b6572'
  tertiary: '#006278'
  on-tertiary: '#ffffff'
  tertiary-container: '#007c98'
  on-tertiary-container: '#effaff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dae1ff'
  primary-fixed-dim: '#b3c5ff'
  on-primary-fixed: '#001849'
  on-primary-fixed-variant: '#003fa4'
  secondary-fixed: '#d9e3f2'
  secondary-fixed-dim: '#bdc7d6'
  on-secondary-fixed: '#131c27'
  on-secondary-fixed-variant: '#3e4853'
  tertiary-fixed: '#b7eaff'
  tertiary-fixed-dim: '#4cd6ff'
  on-tertiary-fixed: '#001f28'
  on-tertiary-fixed-variant: '#004e60'
  background: '#f7f9fb'
  on-background: '#191c1e'
  surface-variant: '#e0e3e5'
typography:
  display-lg:
    fontFamily: Inter
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.01em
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
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
    letterSpacing: 0.01em
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.05em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  xs: 4px
  sm: 12px
  md: 16px
  lg: 24px
  xl: 40px
  container-max: 1280px
  gutter: 16px
  margin-mobile: 16px
  margin-desktop: 32px
---

## Brand & Style
The design system focuses on a **Modern Corporate** aesthetic tailored for the academic environment. It balances professionalism with the approachability required for a student-centric platform. The primary goal is to reduce cognitive load for beginners by utilizing high-quality whitespace, a clear visual hierarchy, and a welcoming, soft geometry.

The interface leverages a "Soft Minimalist" approach. By combining large radii with subtle depth, the UI feels organic and friendly rather than rigid. The emotional response should be one of confidence, clarity, and ease of use, ensuring that navigating complex campus schedules feels effortless.

## Colors
The palette is rooted in a "Clean Collegiate Blue" theme. 

- **Primary (#0066FF):** Used for core actions, active states, and primary branding elements. It provides the necessary "anchor" for the professional look.
- **Secondary (#E6F0FF):** A soft tint used for large surface areas, background sections, and subtle highlights. It reduces the harshness of pure white while maintaining high legibility.
- **Accent (#00D1FF):** Reserved for high-energy callouts, success states, or interactive highlights that require immediate attention.
- **Neutral (#F8FAFC):** Used for background scaffolding to create a sense of depth against pure white containers.

Gradients should be applied sparingly, primarily using a subtle linear flow from Primary to Accent (135 degrees) to denote momentum or featured events.

## Typography
This design system utilizes **Inter** exclusively to ensure a systematic, utilitarian, and highly readable experience across all devices. 

- **Headlines:** Use a tighter letter-spacing and heavier weights to create a strong visual anchor.
- **Body Text:** Standard weight (400) with generous line-height to ensure long event descriptions remain legible on mobile screens.
- **Labels:** Uppercase styling is recommended for `label-sm` when used in tags or category chips to differentiate them from body text.

## Layout & Spacing
The layout follows a **Fluid Grid** model with a mobile-first priority. 

- **Mobile (up to 768px):** Uses a 4-column grid with 16px margins. Content is primarily stacked vertically.
- **Tablet (768px - 1024px):** Transitions to an 8-column grid. Horizontal scrolling is permitted for event categories.
- **Desktop (1024px+):** A 12-column grid with a maximum width of 1280px. 

Spacing follows an 8px rhythmic scale. Use "xl" (40px) spacing to separate major logical sections (e.g., "Trending Now" vs "Your Calendar") to maintain the minimal, airy feel of the brand.

## Elevation & Depth
Elevation in this design system is achieved through **Ambient Shadows** and tonal layering. 

- **Level 0 (Base):** Neutral (#F8FAFC) background.
- **Level 1 (Cards/Surface):** White (#FFFFFF) surfaces with a very soft, diffused shadow: `0px 4px 20px rgba(0, 102, 255, 0.05)`. Note the subtle blue tint in the shadow to maintain color harmony.
- **Level 2 (Hover/Active):** Increased shadow spread and slight vertical lift (2px) to provide tactile feedback: `0px 8px 30px rgba(0, 102, 255, 0.12)`.
- **Level 3 (Navigation/Modals):** High-contrast depth for sticky elements. Use a backdrop blur (12px) on the sticky navigation bar to create a "glass" effect that lets content scroll underneath without losing legibility.

## Shapes
The shape language is defined by **Rounded-2XL** geometry. 

- **Standard Elements:** Buttons and input fields use a 0.5rem (8px) radius.
- **Large Elements:** Cards and containers use the `rounded-2xl` (1.5rem / 24px) setting to create a friendly, modern "bubble" appearance.
- **Interactive States:** When a card is hovered, the radius remains constant, but the border-weight or shadow intensity shifts to indicate focus.

## Components
- **Sticky Navigation:** A top bar with a glassmorphism effect (blur: 15px, white at 80% opacity). It should feature a clear "Search Events" input with 24px rounded corners.
- **CTA Buttons:** Primary buttons use a linear gradient (#0066FF to #00D1FF) with white text. Buttons must have a minimum height of 48px for mobile tap-targets.
- **Event Cards:** Must feature a `rounded-2xl` image at the top, followed by 16px of internal padding for text. Include a "Save" icon (heart) in the top right corner with a semi-transparent circular background.
- **Chips/Tags:** Use Secondary (#E6F0FF) as the background with Primary (#0066FF) text in `label-sm` weight.
- **Input Fields:** Use a subtle 1px border (#E2E8F0) that transitions to Primary (#0066FF) on focus. Avoid harsh black borders.
- **Footer:** A clean, minimal area using Neutral (#F8FAFC) to distinguish it from the main content. Links should be grouped by "Discover", "Manage", and "Support".