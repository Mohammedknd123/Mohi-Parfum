---
name: Desi Luxury
colors:
  surface: '#faf9f9'
  surface-dim: '#dbdad9'
  surface-bright: '#faf9f9'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f4f3f3'
  surface-container: '#efeded'
  surface-container-high: '#e9e8e8'
  surface-container-highest: '#e3e2e2'
  on-surface: '#1b1c1c'
  on-surface-variant: '#5b403d'
  inverse-surface: '#2f3031'
  inverse-on-surface: '#f2f0f0'
  outline: '#8f706c'
  outline-variant: '#e3beb9'
  surface-tint: '#b7211e'
  primary: '#b41e1c'
  on-primary: '#ffffff'
  primary-container: '#d73932'
  on-primary-container: '#fffbff'
  inverse-primary: '#ffb4ab'
  secondary: '#5f5e5e'
  on-secondary: '#ffffff'
  secondary-container: '#e2dfde'
  on-secondary-container: '#636262'
  tertiary: '#00666f'
  on-tertiary: '#ffffff'
  tertiary-container: '#00818c'
  on-tertiary-container: '#f6feff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdad6'
  primary-fixed-dim: '#ffb4ab'
  on-primary-fixed: '#410002'
  on-primary-fixed-variant: '#93000a'
  secondary-fixed: '#e5e2e1'
  secondary-fixed-dim: '#c8c6c5'
  on-secondary-fixed: '#1c1b1b'
  on-secondary-fixed-variant: '#474746'
  tertiary-fixed: '#8bf2ff'
  tertiary-fixed-dim: '#6dd6e2'
  on-tertiary-fixed: '#001f23'
  on-tertiary-fixed-variant: '#004f56'
  background: '#faf9f9'
  on-background: '#1b1c1c'
  surface-variant: '#e3e2e2'
typography:
  display-lg:
    fontFamily: Noto Serif
    fontSize: 64px
    fontWeight: '400'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Noto Serif
    fontSize: 40px
    fontWeight: '400'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Noto Serif
    fontSize: 32px
    fontWeight: '400'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Manrope
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Manrope
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  label-sm:
    fontFamily: Manrope
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: 0.1em
spacing:
  container-max: 1440px
  gutter: 24px
  margin-edge: 64px
  section-gap: 128px
  stack-sm: 8px
  stack-md: 24px
  stack-lg: 48px
---

## Brand & Style

The design system is rooted in the concept of "Scent as Literature"—a narrative-driven approach to luxury eCommerce. It targets a sophisticated, design-conscious audience that values artisanal quality and minimalist aesthetics. 

The UI style is a fusion of **Minimalist Luxury** and **Modern Editorial**. It prioritizes a high ratio of negative space to evoke a sense of calm and exclusivity. To prevent the layout from feeling sterile, the design system employs "Floating 3D Elements"—high-fidelity product photography with soft, directional shadows that break the 2D plane—and playful geometric accents. These red geometric shapes (circles, triangles, and wavy lines) act as punctuation marks throughout the digital experience, guiding the eye and adding a contemporary, artistic layer to the traditional luxury foundation.

## Colors

The palette is intentionally restrained to allow the coral red accent to signify high-intent actions and brand personality. 

- **Primary Coral Red (#E8453C):** Used for primary buttons, price points, and decorative geometric accents. It represents passion and the vibrant notes of the fragrance.
- **Warm Off-White (#FAF8F5):** The foundational canvas. This cream tone feels more organic and premium than a stark digital white, providing a "paper-like" editorial quality.
- **Dark Charcoal (#1A1A1A):** Used for primary typography and navigation to ensure high readability and a grounded, authoritative feel.
- **Soft Neutral (#8C8C8C):** Utilized for secondary information, such as breadcrumbs and inactive states, maintaining hierarchy without cluttering the visual field.

## Typography

This design system utilizes a high-contrast typographic pairing to balance heritage and modernity.

**Headings (Noto Serif):** Elegant and authoritative. Larger display sizes should use tighter letter spacing to mimic high-end magazine mastheads. It is the primary voice for storytelling and product titles.

**Body & Navigation (Manrope):** A clean, geometric sans-serif that ensures clarity in functional areas. It provides a technical counterpoint to the romantic serif, ideal for product descriptions, navigation menus, and form labels. 

**Hierarchy Note:** Use the "Label-SM" style for category tags and small UI metadata, always in uppercase with increased letter spacing to maintain a "luxury label" aesthetic.

## Layout & Spacing

The layout follows a **Fixed Grid** model within a wide 1440px container, utilizing a 12-column structure. 

Luxury is defined here by "breathing room." Section gaps are intentionally large (128px+) to separate distinct narratives and product collections. Elements should frequently "break the grid"—for instance, decorative circles or 3D product bottles may overlap column gutters to create a sense of depth and organic movement. Vertical spacing follows a strict 8px base unit, though component-level padding should lean toward the larger end of the scale to maintain the minimalist aesthetic.

## Elevation & Depth

Depth is a critical differentiator for this design system. Rather than traditional material tiers, it uses:

- **Floating 3D Effects:** Hero images and featured products use high-offset, soft-blur shadows (e.g., `box-shadow: 0 30px 60px rgba(26, 26, 26, 0.1)`). This makes the perfume bottles appear as if they are resting on a surface just above the screen.
- **Tonal Layering:** Very subtle, large-scale blobs of cream (#F3F0EC) are used behind product groups to create a "stage" effect without the need for hard borders.
- **Decorative Overlays:** Geometric accents (red wavy lines, triangles) are placed on a Z-index between the background and the foreground elements, adding a layered, collage-like complexity.

## Shapes

The design system adopts a **Sharp (0)** roundedness strategy. Luxury in this context is expressed through crisp, architectural lines. 

Rectangular forms (buttons, image containers, input fields) use 0px border-radii to maintain a high-fashion, premium feel. The only exception to this "sharp" rule is the decorative geometric language: the "Circles" must be perfect 1:1 ratios with 100% border-radius to provide a soft, organic contrast to the rigid structural grid.

## Components

### Buttons
Primary buttons are solid coral red (#E8453C) with white text, sharp corners, and a slight vertical lift on hover. Secondary buttons use a "Ghost" style with a 1px charcoal border or a simple underlined text link for a more discreet editorial look.

### Cards
Product cards are borderless. The product image sits at the top with generous internal padding. Text (Title, Price) is center-aligned beneath. Ratings use small, sharp 5-star icons in coral red.

### Navigation
The header is transparent or matches the warm off-white background. Links are Manrope 14px, uppercase. A subtle red dot is used as a notification badge for the "Cart" icon to maintain consistency with the geometric accents.

### Decorative Accents
These are non-functional but vital. 
- **Wavy Lines:** Used to bridge the gap between text blocks and images.
- **Small Triangles/Squares:** Used as "anchors" in the corners of sections.
- **Large Circles:** Used behind hero imagery to draw focus.

### Input Fields
Minimalist 1px bottom-border only ("Underline style") to reduce visual noise in checkouts and contact forms, using the charcoal color for the border and Noto Serif for the input text.