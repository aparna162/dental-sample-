---
name: Dental Elite System
colors:
  surface: '#fbf8fc'
  surface-dim: '#dbd9dc'
  surface-bright: '#fbf8fc'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f5f3f6'
  surface-container: '#efedf0'
  surface-container-high: '#e9e7ea'
  surface-container-highest: '#e4e2e5'
  on-surface: '#1b1b1e'
  on-surface-variant: '#44474d'
  inverse-surface: '#303033'
  inverse-on-surface: '#f2f0f3'
  outline: '#75777e'
  outline-variant: '#c5c6ce'
  surface-tint: '#4e5e7f'
  primary: '#000719'
  on-primary: '#ffffff'
  primary-container: '#0d1f3c'
  on-primary-container: '#7787aa'
  inverse-primary: '#b6c7ec'
  secondary: '#00696c'
  on-secondary: '#ffffff'
  secondary-container: '#86f0f3'
  on-secondary-container: '#006e70'
  tertiary: '#030812'
  on-tertiary: '#ffffff'
  tertiary-container: '#19202c'
  on-tertiary-container: '#808796'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d7e2ff'
  primary-fixed-dim: '#b6c7ec'
  on-primary-fixed: '#081b38'
  on-primary-fixed-variant: '#374766'
  secondary-fixed: '#89f3f6'
  secondary-fixed-dim: '#6bd7da'
  on-secondary-fixed: '#002021'
  on-secondary-fixed-variant: '#004f51'
  tertiary-fixed: '#dce2f3'
  tertiary-fixed-dim: '#c0c7d6'
  on-tertiary-fixed: '#151c27'
  on-tertiary-fixed-variant: '#404754'
  background: '#fbf8fc'
  on-background: '#1b1b1e'
  surface-variant: '#e4e2e5'
typography:
  display-lg:
    fontFamily: Fraunces
    fontSize: clamp(2.5rem, 8vw, 4rem)
    fontWeight: '600'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Fraunces
    fontSize: clamp(1.75rem, 5vw, 2.5rem)
    fontWeight: '500'
    lineHeight: '1.2'
  headline-sm:
    fontFamily: Fraunces
    fontSize: clamp(1.25rem, 3vw, 1.75rem)
    fontWeight: '500'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Inter
    fontSize: clamp(1rem, 2vw, 1.125rem)
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 1rem
    fontWeight: '400'
    lineHeight: '1.5'
  label-caps:
    fontFamily: Inter
    fontSize: 0.75rem
    fontWeight: '600'
    lineHeight: '1'
    letterSpacing: 0.05em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 4px
  tap-target-min: 48px
  gutter: 1.5rem
  margin-mobile: 1rem
  margin-desktop: 4rem
  section-gap: clamp(4rem, 10vw, 8rem)
---

## Brand & Style

The design system is anchored in an "Ultra-Clean Premium" aesthetic, specifically tailored for high-end dental and medical environments. It evokes a sense of clinical precision, surgical cleanliness, and elite professionalism. 

The personality is authoritative yet welcoming, utilizing vast amounts of white space to reduce cognitive load and anxiety—a critical factor in dental UX. The style avoids all decorative flourishes like gradients or heavy shadows, instead relying on masterful typography, a restrained palette, and perfect alignment to convey value. This is a "Corporate Modern" approach refined with editorial sensibilities.

## Colors

This design system utilizes a high-contrast, sophisticated palette. 
- **Primary Navy (#0d1f3c):** Used for primary actions, deep headers, and core brand elements. It provides the "Elite" foundation.
- **Accent Teal (#0a9396):** Reserved for success states, highlights, and secondary calls to action. It introduces a sterile, calming medical tone.
- **Neutrals:** The system relies on two specific light grays (#f8f8f6 and #f4f4f2) to create subtle hierarchy without the use of borders. 
- **Subtext:** A neutral gray is used for secondary information to ensure the navy and teal remain the focal points.
- **Zero Gradients:** All fills must be solid to maintain the ultra-clean, clinical look.

## Typography

The typography strategy pairs the editorial authority of **Fraunces** with the functional clarity of **Inter**. 

Fraunces is used exclusively for headings to provide a "boutique" medical feel. Inter handles all functional data, body copy, and labels to ensure maximum legibility at small sizes. All font sizes are implemented using `clamp()` to ensure fluid scaling from mobile to desktop without manual breakpoint overrides. Line heights are generous to emphasize the clean, airy aesthetic.

## Layout & Spacing

The design system employs a **Fixed Grid** philosophy on desktop (12-column, 1200px max-width) and a fluid single-column layout for mobile. 

- **Tap Targets:** Every interactive element (buttons, links, inputs) must maintain a minimum 48x48px hit area to comply with accessibility standards and clinical use cases where precision may vary.
- **Vertical Rhythm:** Large vertical gaps (defined by `section-gap`) are used to separate different service areas or clinical information, reinforcing the premium, unhurried brand feel.
- **Margins:** Mobile-first approach with 16px side margins, scaling to 64px+ on large screens.

## Elevation & Depth

This design system rejects traditional shadows in favor of **Tonal Layers** and **Low-Contrast Outlines**. 

Depth is communicated through the transition from White (#ffffff) to Light Gray (#f8f8f6). A 1px solid border using the `#f4f4f2` color is the primary method for defining card boundaries or input fields. This "flat-depth" approach ensures the UI remains extremely clean and avoids the visual "muddiness" that often comes with soft shadows. Surface hierarchy is strictly:
1. **Background:** #ffffff
2. **Sectioning:** #f8f8f6 
3. **Interactive Components:** White with Navy or Teal accents.

## Shapes

The shape language is **Soft (0.25rem)**. While the brand is premium, completely sharp corners can feel aggressive in a healthcare context. Minimal rounding on buttons and card containers provides a subtle "human" touch while maintaining the professional, structural integrity of the grid. Interactive components like checkboxes use the same 4px (0.25rem) radius.

## Components

- **Buttons:** Primary buttons use a solid Navy (#0d1f3c) fill with White text. Secondary buttons use a Teal (#0a9396) outline or solid fill. Minimum height is always 48px. Text is centered Inter SemiBold.
- **Input Fields:** 1px solid border (#f4f4f2) on a white background. On focus, the border shifts to Teal (#0a9396). Labels use `label-caps` typography positioned above the field.
- **Chips:** Used for dental categories or status indicators. Light gray (#f8f8f6) background with Gray subtext, or Teal background for "Available" statuses.
- **Cards:** No shadows. Defined by a 1px border (#f4f4f2) or a simple background color shift to #f8f8f6. Internal padding is generous (minimum 24px).
- **Lists:** Clean rows separated by 1px horizontal rules (#f4f4f2). Every row must have a 48px minimum height to ensure easy selection of patient data or appointments.
- **Modals:** Centered, white background, no shadow—instead, use a 40% opacity Navy backdrop to dim the background.