---
name: Institutional Excellence System
colors:
  surface: '#f9f9ff'
  surface-dim: '#d7dae4'
  surface-bright: '#f9f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f1f3fe'
  surface-container: '#ebeef8'
  surface-container-high: '#e5e8f3'
  surface-container-highest: '#dfe2ed'
  on-surface: '#181c23'
  on-surface-variant: '#44474f'
  inverse-surface: '#2c3038'
  inverse-on-surface: '#eef0fb'
  outline: '#747780'
  outline-variant: '#c4c6d0'
  surface-tint: '#445e92'
  primary: '#00204f'
  on-primary: '#ffffff'
  primary-container: '#1a3668'
  on-primary-container: '#87a0d9'
  inverse-primary: '#aec6ff'
  secondary: '#b8121e'
  on-secondary: '#ffffff'
  secondary-container: '#db3133'
  on-secondary-container: '#fffbff'
  tertiary: '#1f2326'
  on-tertiary: '#ffffff'
  tertiary-container: '#34383c'
  on-tertiary-container: '#9da1a6'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d8e2ff'
  primary-fixed-dim: '#aec6ff'
  on-primary-fixed: '#001a42'
  on-primary-fixed-variant: '#2c4678'
  secondary-fixed: '#ffdad6'
  secondary-fixed-dim: '#ffb3ad'
  on-secondary-fixed: '#410003'
  on-secondary-fixed-variant: '#930012'
  tertiary-fixed: '#dfe3e8'
  tertiary-fixed-dim: '#c3c7cc'
  on-tertiary-fixed: '#181c20'
  on-tertiary-fixed-variant: '#43474b'
  background: '#f9f9ff'
  on-background: '#181c23'
  surface-variant: '#dfe2ed'
typography:
  display-lg:
    fontFamily: Montserrat
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Montserrat
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
  headline-lg-mobile:
    fontFamily: Montserrat
    fontSize: 28px
    fontWeight: '700'
    lineHeight: 36px
  headline-md:
    fontFamily: Montserrat
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Source Sans Three
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Source Sans Three
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: Montserrat
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
  caption:
    fontFamily: Source Sans Three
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
  base: 8px
  xs: 4px
  sm: 12px
  md: 24px
  lg: 48px
  xl: 80px
  gutter: 24px
  margin-mobile: 16px
  container-max: 1200px
---

## Brand & Style

The design system is anchored in the values of academic excellence, reliability, and bilingual heritage. It adopts a **Corporate Modern** aesthetic that balances the traditional weight of a prestigious educational institution with the clean efficiency of contemporary digital interfaces.

The visual language focuses on clarity and structure, ensuring that students, parents, and faculty can navigate complex information—such as academic calendars and enrollment portals—with ease. The atmosphere is professional yet welcoming, utilizing expansive white space to denote a "pure" and focused learning environment. By combining strong geometric forms with a classic collegiate color palette, the system evokes a sense of institutional pride and modern pedagogical innovation.

## Colors

The palette is derived directly from the institutional identity to reinforce brand recognition and trust.

- **Primary Blue (#1A3668):** A deep, authoritative navy used for headers, primary navigation, and core brand elements. It represents stability and the "English Institute" heritage.
- **Secondary Red (#D62D30):** A vibrant, high-energy crimson used sparingly for calls-to-action (CTAs), alerts, and highlighting key interactive elements.
- **Tertiary Blue-Grey (#F1F4F9):** A soft, cool neutral used for section backgrounds and surface-level differentiation without adding visual clutter.
- **Pure White (#FFFFFF):** The essential background color, maintaining a "clean slate" feel that promotes readability and focus.
- **Neutral Grey (#2D3139):** Used for primary body text to ensure optimal contrast while appearing more sophisticated than pure black.

## Typography

This design system utilizes a dual-font strategy to balance character and legibility.

**Montserrat** is the primary display face. Its geometric construction provides a modern, confident feel for headings and navigation. Bold weights should be used for hierarchy to mimic the impactful nature of academic crests.

**Source Sans Three** serves as the body typeface. It is a highly legible, humanist sans-serif designed for long-form reading, making it ideal for educational content, newsletters, and administrative documentation. 

A strict vertical rhythm is maintained by adhering to a 4px baseline grid. Headlines are given generous top margins to separate sections clearly, while body text uses a comfortable line height (1.5x) to prevent eye fatigue during reading.

## Layout & Spacing

The design system employs a **Fixed Grid** model for desktop to maintain a structured, organized feel typical of high-end institutions.

- **Desktop (1440px+):** A 12-column grid with a 1200px max-width container. 24px gutters provide ample "breathing room" between content blocks.
- **Tablet (768px - 1024px):** An 8-column fluid grid with 24px side margins.
- **Mobile (Under 768px):** A 4-column fluid grid with 16px side margins.

The spacing rhythm is built on an **8px base unit**. Component-level spacing (internal padding) typically uses smaller increments (8px, 12px, 16px), while layout-level spacing (section gaps) utilizes larger increments (48px, 80px) to clearly define the content hierarchy.

## Elevation & Depth

To maintain a professional and "flat" modern aesthetic, the design system avoids heavy shadows and skeuomorphism. Instead, it uses **Tonal Layers** and **Low-Contrast Outlines** to communicate depth.

- **Level 0 (Background):** Pure White (#FFFFFF).
- **Level 1 (Cards/Sections):** Tertiary Blue-Grey (#F1F4F9) or White with a 1px border (#E2E8F0).
- **Level 2 (Interactive/Floating):** A very subtle, ultra-diffused shadow (0px 4px 12px rgba(26, 54, 104, 0.08)) is used only for active dropdowns, modals, and hovered cards to provide a "lifted" affordance.

This approach ensures the UI feels lightweight and fast, echoing the efficiency of a modern learning environment.

## Shapes

The shape language is **Soft (Level 1)**. 

Elements use a consistent **4px (0.25rem)** corner radius for standard components like buttons and inputs. This provides a subtle softening of the interface—making it feel approachable—without sacrificing the professional, structured appearance of a formal institution.

Larger containers, such as feature cards or hero image masks, may use a **rounded-lg (8px)** radius to create a distinct visual container. Buttons and chips never use pill shapes; they remain rectangular with soft corners to maintain the "Corporate" alignment.

## Components

### Buttons
- **Primary:** Navy Blue (#1A3668) background, White text. High-contrast and authoritative.
- **Secondary:** Vibrant Red (#D62D30) background, White text. Used for "Enroll Now" or urgent actions.
- **Ghost:** Transparent background with a Navy Blue border and text. Used for secondary actions like "View More."

### Input Fields
- White background with a 1px Grey (#CBD5E1) border. On focus, the border changes to Primary Blue (#1A3668) with a subtle 2px glow. Labels are always Montserrat Semibold, 12px, placed above the field.

### Cards
- White background with a 1px Tertiary border. Cards should have a generous 24px internal padding. Title text is Montserrat Bold (#1A3668).

### Chips & Tags
- Used for "Bilingual," "Science," or "Arts" categories. These use the Tertiary Blue-Grey (#F1F4F9) background with Primary Blue text to stay legible but understated.

### List Items
- Divided by subtle 1px horizontal lines (#F1F4F9). Hover states use a very light tint of the Primary Blue to indicate selection without overwhelming the content.