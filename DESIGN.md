---
name: Ethos Academy
colors:
  surface: '#fcf9f8'
  surface-dim: '#dcd9d9'
  surface-bright: '#fcf9f8'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f6f3f2'
  surface-container: '#f0eded'
  surface-container-high: '#eae7e7'
  surface-container-highest: '#e5e2e1'
  on-surface: '#1c1b1b'
  on-surface-variant: '#514534'
  inverse-surface: '#313030'
  inverse-on-surface: '#f3f0ef'
  outline: '#847562'
  outline-variant: '#d6c4ae'
  surface-tint: '#815500'
  primary: '#815500'
  on-primary: '#ffffff'
  primary-container: '#e8a020'
  on-primary-container: '#5b3b00'
  inverse-primary: '#ffb94c'
  secondary: '#1b6c42'
  on-secondary: '#ffffff'
  secondary-container: '#a5f4bf'
  on-secondary-container: '#237248'
  tertiary: '#b02d21'
  on-tertiary: '#ffffff'
  tertiary-container: '#ff8f7f'
  on-tertiary-container: '#870c07'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffddb2'
  primary-fixed-dim: '#ffb94c'
  on-primary-fixed: '#291800'
  on-primary-fixed-variant: '#624000'
  secondary-fixed: '#a5f4bf'
  secondary-fixed-dim: '#8ad7a4'
  on-secondary-fixed: '#00210f'
  on-secondary-fixed-variant: '#00522e'
  tertiary-fixed: '#ffdad5'
  tertiary-fixed-dim: '#ffb4a9'
  on-tertiary-fixed: '#410000'
  on-tertiary-fixed-variant: '#8e130c'
  background: '#fcf9f8'
  on-background: '#1c1b1b'
  surface-variant: '#e5e2e1'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 64px
    fontWeight: '700'
    lineHeight: 72px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 40px
    fontWeight: '700'
    lineHeight: 48px
  headline-lg:
    fontFamily: Playfair Display
    fontSize: 48px
    fontWeight: '600'
    lineHeight: 56px
  headline-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  headline-md:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  body-lg:
    fontFamily: DM Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: DM Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: DM Sans
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
    letterSpacing: 0.05em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  max-width: 1200px
  section-padding: 80px
  gutter: 24px
  margin-mobile: 20px
  stack-sm: 8px
  stack-md: 16px
  stack-lg: 32px
---

## Brand & Style

The design system is built upon an **Editorial & Organic** narrative, specifically crafted to evoke feelings of warmth, academic prestige, and community growth. It avoids the clinical coldness of traditional institutional sites in favor of a "living scrapbook" aesthetic—professional yet deeply human.

The target audience includes prospective parents seeking a nurturing environment and students looking for a place of inspiration. The UI balances structured academic layouts with soft, fluid organic shapes that suggest creativity and natural development. 

The style utilizes **Modern Minimalism** with **Tactile / Organic** influences. High-quality whitespace is treated as a premium asset, allowing the rich typography and decorative "blob" elements to breathe. Visual interest is generated through the interplay of rigid grids and fluid, asymmetrical decorative accents.

## Colors

The palette is grounded in a warm, parchment-like off-white (`#FAF8F5`) to reduce eye strain and provide a welcoming foundation. 

- **Primary Amber (`#E8A020`)**: Used for call-to-action elements, highlighting achievements, and energetic accents.
- **Secondary Forest (`#2D7A4F`)**: Represents growth, stability, and the campus environment; used for academic sections and trust-building elements.
- **Tertiary Crimson (`#C0392B`)**: Reserved for small decorative "dots" and critical alerts to provide a classic collegiate touch.
- **Neutral/Text**: Headings use a deep charcoal (`#1A1A1A`) for high authority, while body text uses a softer slate (`#4A4A4A`) to maintain the warm, organic feel.

Decorative blobs should be used behind imagery or as floating background elements at low opacity to create depth without distracting from content.

## Typography

This design system employs a classic high-contrast pairing. **Playfair Display** provides an authoritative, editorial voice for storytelling and section headers. Its serif nature conveys tradition and excellence. 

**DM Sans** acts as the functional workhorse for body copy and UI elements. It is chosen for its high legibility and contemporary geometric construction, which keeps the school feeling modern and accessible.

For mobile devices, display and large headline sizes scale down significantly to ensure readability and prevent awkward word breaks in the narrow viewport.

## Layout & Spacing

The layout follows a **Fixed Grid** philosophy on desktop, centered within a 1200px container. This creates a focused, book-like reading experience. 

- **Desktop (1200px+)**: 12-column grid with 24px gutters. Section vertical padding is a consistent 80px to maintain a rhythmic "breathing" space between content blocks.
- **Tablet (768px - 1199px)**: The grid becomes fluid with 40px side margins. 
- **Mobile (< 767px)**: Transitions to a single-column stack with 20px side margins. Section padding reduces to 48px to accommodate shorter attention spans and smaller vertical real estate.

Spacing follows a base-8 scale (8, 16, 24, 32, 48, 64, 80) to ensure mathematical harmony across the UI.

## Elevation & Depth

Hierarchy is established through **Tonal Layers** and **Ambient Shadows**. Surfaces do not appear to "float" high above the background; instead, they sit just above it, like paper layered on a desk.

- **Shadows**: Use extremely soft, diffused shadows (Blur: 24px, Y: 8px) with a very low opacity (4-6%) using the text color as the shadow base rather than pure black.
- **Organic Depth**: Depth is also created by layering "blob" shapes behind cards or images. These shapes should appear "sub-surface," acting as a textural base for the interactive elements above them.
- **Outlines**: Use 1px borders in a slightly darker shade of the background color (`#EDEAE6`) for subtle definition without adding visual weight.

## Shapes

The shape language is a mix of geometric discipline and organic fluidity. 

- **Cards**: Use a `1rem` (16px) radius to feel substantial and friendly.
- **Buttons**: Are strictly **Pill-shaped** (9999px) to provide a soft, tactile touchpoint that contrasts with the serif typography.
- **Imagery**: Follows two distinct treatments:
    1. **Stadium-shaped**: 48px corner radius for hero images and large features.
    2. **Circular**: 50% radius for faculty portraits and student testimonials.
- **Decorative**: Randomly generated organic blobs provide a "hand-drawn" counterpoint to the rigid grid.

## Components

- **Buttons**: Primary buttons are solid Amber (`#E8A020`) with white text. Secondary buttons are Forest Green (`#2D7A4F`) with white text. Both use pill shapes and `label-md` typography.
- **Cards**: Backgrounds are pure white or very light cream (`#FAF0E0`). They feature a 16px radius and the signature soft ambient shadow.
- **Input Fields**: Soft rounded corners (8px), using the warm off-white background and a 1px border. Focus state uses a Forest Green border.
- **Chips/Labels**: Small pill-shaped tags used for "News" or "Event" categories, utilizing the secondary or tertiary colors at 10% opacity with full-strength text color.
- **Lists**: Featured lists should use the "colored dots" as bullet points, alternating between Amber, Crimson, and Forest Green to create a playful, academic rhythm.
- **Navigation**: Minimalist top bar with `label-md` links. The "Apply" button should always be a primary pill-shaped button for high visibility.