---
name: Voyage Immersive
colors:
  surface: '#f9f9fc'
  surface-dim: '#dadadc'
  surface-bright: '#f9f9fc'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f3f6'
  surface-container: '#eeeef0'
  surface-container-high: '#e8e8ea'
  surface-container-highest: '#e2e2e5'
  on-surface: '#1a1c1e'
  on-surface-variant: '#43474f'
  inverse-surface: '#2f3133'
  inverse-on-surface: '#f0f0f3'
  outline: '#737780'
  outline-variant: '#c3c6d1'
  surface-tint: '#3a5f94'
  primary: '#001e40'
  on-primary: '#ffffff'
  primary-container: '#003366'
  on-primary-container: '#799dd6'
  inverse-primary: '#a7c8ff'
  secondary: '#9b4500'
  on-secondary: '#ffffff'
  secondary-container: '#fc8a40'
  on-secondary-container: '#672c00'
  tertiary: '#1b1f21'
  on-tertiary: '#ffffff'
  tertiary-container: '#303436'
  on-tertiary-container: '#999c9e'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d5e3ff'
  primary-fixed-dim: '#a7c8ff'
  on-primary-fixed: '#001b3c'
  on-primary-fixed-variant: '#1f477b'
  secondary-fixed: '#ffdbc9'
  secondary-fixed-dim: '#ffb68d'
  on-secondary-fixed: '#331200'
  on-secondary-fixed-variant: '#763300'
  tertiary-fixed: '#e0e3e5'
  tertiary-fixed-dim: '#c4c7c9'
  on-tertiary-fixed: '#181c1e'
  on-tertiary-fixed-variant: '#434749'
  background: '#f9f9fc'
  on-background: '#1a1c1e'
  surface-variant: '#e2e2e5'
typography:
  display-lg:
    fontFamily: Noto Serif
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Noto Serif
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Noto Serif
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
  headline-md-mobile:
    fontFamily: Noto Serif
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
  title-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 20px
    fontWeight: '600'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  label-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: '500'
    lineHeight: '1.2'
    letterSpacing: 0.05em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1280px
  gutter: 24px
  margin-desktop: 64px
  margin-mobile: 20px
---

## Brand & Style
The design system centers on the concept of "Digital Cartography"—blending the tactile feel of a high-end travel journal with the fluid, immersive nature of modern digital interfaces. The target audience consists of discerning travelers and storytellers who value authenticity over artifice.

The aesthetic utilizes **Glassmorphism** to ensure that interface elements never fully obscure the primary content: high-resolution photography. By using translucent layers, the UI feels like a lens through which the user views the world. The emotional response is one of expansive wonder, high-end sophistication, and adventurous spirit. Large whitespace, refined editorial layouts, and smooth transitions create a premium, calm environment for long-form consumption.

## Colors
The palette is inspired by the transition from day to night. 
- **Primary (Deep Ocean Blue):** Used for core branding, navigation anchors, and grounding elements. It provides a sense of reliability and depth.
- **Secondary (Sunset Orange):** An energetic accent reserved for primary actions, progress indicators, and "moments of discovery."
- **Tertiary (Clean White / Cloud):** The foundation for glass surfaces and background containers.
- **Neutrals:** A range of cool-toned grays and deep charcoals to maintain legibility without the harshness of pure black.

Glass surfaces use a 60-80% opacity version of the Tertiary color with a 20px background blur to maintain contrast against vibrant imagery.

## Typography
The typographic system establishes a clear hierarchy between storytelling and utility. **Noto Serif** is used for narrative titles and editorial headlines, evoking the timeless feel of luxury travel magazines. It uses tighter letter-spacing for large displays to maintain a cohesive visual weight.

**Plus Jakarta Sans** handles all functional text. Its soft, rounded terminals complement the glassmorphic UI, ensuring that even dense travel data remains approachable and highly legible. Use `body-lg` for story descriptions and `label-md` for metadata like timestamps, location tags, and technical specs.

## Layout & Spacing
The system utilizes a **fluid grid** with generous margins to allow imagery to breathe. 
- **Desktop:** 12-column grid with 64px outside margins. Content "islands" (glass containers) often span 8 columns, centered, to keep line lengths readable.
- **Mobile:** 4-column grid with 20px margins. Full-bleed imagery is encouraged for immersive headers.

Spacing follows an 8px incremental scale. Vertical rhythm is expansive; use larger gaps (64px+) between distinct narrative sections to signify a change in the story's pace.

## Elevation & Depth
Depth is achieved through **Tonal Layering** and **Ambient Shadows**.
- **Level 0 (Base):** Full-screen imagery or video background.
- **Level 1 (Glass):** Semi-transparent white surfaces (`#FFFFFFCC`) with a `backdrop-filter: blur(24px)`. A 1px inside border (white, 20% opacity) simulates a glass edge.
- **Level 2 (Floating):** Used for primary buttons and active media controls. These feature soft, extra-diffused shadows (`y: 8, blur: 24, spread: -4`) tinted with the Primary Ocean Blue at 10% opacity to prevent the UI from feeling "muddy."
- **Level 3 (Overlays):** Modals and full-screen menus. High-intensity blur on the background to focus the user entirely on the interaction.

## Shapes
The shape language is sophisticated and approachable. A `rounded-md` (0.5rem) base is used for standard inputs and small cards. Larger containers and glass panes use `rounded-xl` (1.5rem) to soften the overall composition and frame photography like modern device screens. Buttons use the "pill" style (Level 3) to contrast against the structured grid and indicate interactivity.

## Components
- **Primary Buttons:** Pill-shaped, Sunset Orange background, white text. Use a subtle inner glow to enhance the tactile feel.
- **Glass Cards:** Used for story previews. Features a 1px stroke, background blur, and a subtle "shadow lift" on hover.
- **Media Controls:** Floating glass bar at the bottom of the viewport. Icons are 24px, using the Deep Ocean Blue. Sliders for audio/video use the Sunset Orange for the progress track.
- **Story Chips:** Small, semi-transparent capsules for tags (e.g., "Hiking," "Italy"). Use Noto Serif for the tag text if it denotes a location.
- **Input Fields:** Bottom-border only or very light glass fills. Focused states should highlight the Sunset Orange accent.
- **Interactive Map Pins:** Pulse animation in Sunset Orange; when clicked, they expand into a mini Glass Card preview.