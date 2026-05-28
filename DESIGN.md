---
name: Luminous Portfolio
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
  on-surface-variant: '#464554'
  inverse-surface: '#213145'
  inverse-on-surface: '#eaf1ff'
  outline: '#767586'
  outline-variant: '#c7c4d7'
  surface-tint: '#494bd6'
  primary: '#4648d4'
  on-primary: '#ffffff'
  primary-container: '#6063ee'
  on-primary-container: '#fffbff'
  inverse-primary: '#c0c1ff'
  secondary: '#5c5f61'
  on-secondary: '#ffffff'
  secondary-container: '#e0e3e5'
  on-secondary-container: '#626567'
  tertiary: '#515c71'
  on-tertiary: '#ffffff'
  tertiary-container: '#6a758a'
  on-tertiary-container: '#fefcff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#e1e0ff'
  primary-fixed-dim: '#c0c1ff'
  on-primary-fixed: '#07006c'
  on-primary-fixed-variant: '#2f2ebe'
  secondary-fixed: '#e0e3e5'
  secondary-fixed-dim: '#c4c7c9'
  on-secondary-fixed: '#191c1e'
  on-secondary-fixed-variant: '#444749'
  tertiary-fixed: '#d8e3fb'
  tertiary-fixed-dim: '#bcc7de'
  on-tertiary-fixed: '#111c2d'
  on-tertiary-fixed-variant: '#3c475a'
  background: '#f8f9ff'
  on-background: '#0b1c30'
  surface-variant: '#d3e4fe'
typography:
  display-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 64px
    fontWeight: '800'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 40px
    fontWeight: '800'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 36px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 24px
    fontWeight: '700'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.4'
    letterSpacing: 0.05em
  caption:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '400'
    lineHeight: '1.4'
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  container-max: 1280px
  gutter: 24px
  margin-desktop: 64px
  margin-mobile: 20px
  stack-sm: 8px
  stack-md: 16px
  stack-lg: 32px
  section-gap: 120px
---

## Brand & Style

The design system is engineered to project a professional, high-fidelity aesthetic for a junior UI/UX designer. It balances technical proficiency with creative sensibility.

The style is **Modern Minimalism** with a focus on precision and intentionality. It utilizes significant whitespace to allow portfolio work to remain the focal point. The emotional response is one of clarity, reliability, and modern sophistication. Interaction design should feel fluid and lightweight, utilizing subtle transitions to reinforce a high-quality user experience.

## Colors

This design system uses a focused, high-contrast palette to establish clear hierarchy.

- **Primary (Electric Indigo):** Reserved for primary actions, active states, and brand accents.
- **Backgrounds:** Pure white (#FFFFFF) is the base for maximum clarity. The secondary light slate (#F8FAFC) is used to define section containers and card backgrounds to provide subtle separation without visual noise.
- **Typography:** Deep charcoal (#1E293B) ensures AAA accessibility for body and headings. Secondary slate (#64748B) is used for metadata, captions, and placeholders.

## Typography

The typography system relies on the pairing of **Plus Jakarta Sans** for expressive, personality-driven headings and **Inter** for functional, neutral body text.

Headings utilize tighter letter-spacing and heavier weights to create a strong visual anchor. Body text is set with generous line heights to ensure readability across long-form case studies. Mobile typography scales down display sizes significantly to maintain a comfortable reading rhythm on smaller viewports.

## Layout & Spacing

The layout follows a **Fixed Grid** model on desktop, centering content within a 1280px container to maintain control over line lengths and image presentation.

A 12-column system is used for layout flexibility. For spacing, a base-8 scale is implemented.
- **Section Gaps:** High-impact breathing room (120px) between major case studies or homepage sections.
- **Responsive Behavior:** On mobile, margins reduce to 20px, and column structures typically collapse to a single-stack layout. 
- **Grids:** Use 24px gutters consistently for card grids and galleries.

## Elevation & Depth

Visual hierarchy is achieved through **Tonal Layers** and **Ambient Shadows**.

- **Surface Levels:** The primary background is Level 0 (White). Level 1 (Slate-50) is used for background sections. Level 2 (White Cards) sits on top of Level 1.
- **Shadow Profile:** Shadows are extremely soft and diffused. Use a large blur radius (30px+) with low opacity (4-8%) Indigo-tinted grays. This avoids a "dirty" look and maintains the clean, minimalist aesthetic.
- **Interactions:** On hover, cards should subtly lift by increasing shadow spread and reducing Y-offset to simulate a physical rise.

## Shapes

The design system adopts a **Rounded** shape language to evoke friendliness and modern quality.

- **Standard Elements:** Buttons and small input fields use `rounded-md` (0.5rem).
- **Featured Elements:** Project cards, image containers, and decorative sections use `rounded-xl` (1.5rem / 24px) to create a soft, high-fidelity "app-like" feel.
- **Pill Shapes:** Labels and tags should use a fully rounded pill shape to distinguish them from interactive buttons.

## Components

### Buttons
- **Primary:** Electric Indigo background, white text, bold font-weight. Subtle 2px lift on hover.
- **Secondary:** Transparent background with a light slate border or ghost style.

### Cards
- Portfolio cards feature a 24px corner radius.
- Imagery inside cards should bleed to the top and sides, with content padding of 24px at the bottom.
- Use a 1px border (#F1F5F9) combined with an ambient shadow to define the card edge.

### Chips & Tags
- Used for skill sets or project categories.
- Light slate background with secondary text (#64748B) and a pill-shaped radius.

### Input Fields
- Subtle 1px border (#E2E8F0) that transitions to Electric Indigo on focus.
- High-contrast labels positioned above the field.

### Case Study Elements
- **Lists:** Unordered lists should use custom Indigo bullets or icons rather than standard dots.
- **Images:** All project images must include a subtle 1px inner stroke to prevent "bleeding" into the white background.