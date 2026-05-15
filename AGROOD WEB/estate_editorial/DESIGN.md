---
name: Estate Editorial
colors:
  surface: '#fbf9f4'
  surface-dim: '#dbdad5'
  surface-bright: '#fbf9f4'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f5f3ee'
  surface-container: '#f0eee9'
  surface-container-high: '#eae8e3'
  surface-container-highest: '#e4e2de'
  on-surface: '#1b1c19'
  on-surface-variant: '#444651'
  inverse-surface: '#30312e'
  inverse-on-surface: '#f2f1ec'
  outline: '#757683'
  outline-variant: '#c5c5d3'
  surface-tint: '#4059ac'
  primary: '#002371'
  on-primary: '#ffffff'
  primary-container: '#1e3a8c'
  on-primary-container: '#91a9ff'
  inverse-primary: '#b6c4ff'
  secondary: '#725c00'
  on-secondary: '#ffffff'
  secondary-container: '#fed74e'
  on-secondary-container: '#735d00'
  tertiary: '#113028'
  on-tertiary: '#ffffff'
  tertiary-container: '#28463e'
  on-tertiary-container: '#93b3a8'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dce1ff'
  primary-fixed-dim: '#b6c4ff'
  on-primary-fixed: '#00164f'
  on-primary-fixed-variant: '#264193'
  secondary-fixed: '#ffe081'
  secondary-fixed-dim: '#e9c33c'
  on-secondary-fixed: '#231b00'
  on-secondary-fixed-variant: '#564500'
  tertiary-fixed: '#c8eade'
  tertiary-fixed-dim: '#adcec2'
  on-tertiary-fixed: '#012019'
  on-tertiary-fixed-variant: '#2e4c44'
  background: '#fbf9f4'
  on-background: '#1b1c19'
  surface-variant: '#e4e2de'
typography:
  headline-xl:
    fontFamily: Noto Serif
    fontSize: 48px
    fontWeight: '400'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Noto Serif
    fontSize: 32px
    fontWeight: '400'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Noto Serif
    fontSize: 24px
    fontWeight: '500'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Work Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Work Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-caps:
    fontFamily: Work Sans
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1.0'
    letterSpacing: 0.15em
spacing:
  unit: 4px
  container-max: 1280px
  gutter: 32px
  margin: 64px
  section-gap: 120px
---

## Brand & Style

This design system is built upon the principles of high-end editorial curation, blending the rugged heritage of premium agriculture with the refined atmosphere of a luxury estate. It evokes a sense of "quiet confidence"—where quality speaks through restraint rather than noise. 

The visual style is strictly **Minimalist**, characterized by generous white space that allows photography to serve as the narrative centerpiece. It utilizes a structural framework of thin, architectural lines to organize content, creating a digital experience that feels as tactile and intentional as a boutique broadsheet or a heritage property prospectus. The target audience is discerning and values legacy, seeking a professional yet deeply sophisticated interface that prioritizes clarity and prestige.

## Colors

The color palette is anchored by the **Deep Agrood Blue**, used for primary text and core brand elements to convey stability and authority. This is balanced against a **Warm Off-White** canvas, which provides a softer, more organic foundation than a sterile pure white. 

**Subtle Gold** is utilized sparingly as a highlight color for high-priority calls to action or refined accents, while a secondary **Forest Green** (derived from the brand profile) serves as a tonal bridge for nature-inspired content. Very light gray borders are used to define the grid without interrupting the visual flow, ensuring the interface remains airy and open.

## Typography

Typography in this design system creates a high-contrast hierarchy that mirrors premium print journalism. 

**Noto Serif** is used for headlines to establish an authoritative, elegant tone. It should be typeset with tight tracking for larger sizes to emphasize its sophisticated letterforms. **Work Sans** provides a functional counterpoint; it is used for all UI elements, micro-labels, and body copy. To maintain the editorial feel, labels and utility text should utilize wide letter spacing (tracking) and uppercase styling, creating a clean, modern aesthetic that remains highly legible.

## Layout & Spacing

This design system employs a **Fixed Grid** model on desktop to maintain a composed, book-like appearance regardless of screen width. The layout is built on a 12-column grid with exceptionally wide margins and gutters, emphasizing the "premium" nature of the content by refusing to crowd the page.

Vertical rhythm is governed by large section gaps, ensuring that every piece of information has room to breathe. Horizontal 1px dividers are used to separate logical sections, acting as delicate "anchors" for the eye. Use spacing to create asymmetrical balance, placing imagery off-center to drive engagement and visual interest.

## Elevation & Depth

To maintain a minimalist and high-end aesthetic, this design system avoids traditional shadows and heavy gradients. Instead, it utilizes **Tonal Layers** and **Low-contrast outlines**. 

Depth is achieved through the layering of photography and the use of the Warm Off-White background against slightly lighter or darker containers. 1px borders in a soft gray define structural elements like cards or input fields. When an element must appear "above" the main surface, a very subtle, large-radius ambient shadow with low opacity (3-5%) may be used, though flat, bordered containers are preferred to keep the "estate" feel grounded and permanent.

## Shapes

The shape language is strictly **Sharp (0px)**. All containers, buttons, and image frames utilize right angles to reflect the architectural precision and heritage of estate management. This lack of rounding reinforces the sophisticated, "un-trendy" nature of the brand, leaning into a timeless aesthetic that favors structural integrity over casual softness.

## Components

### Buttons
Primary buttons use a solid Deep Agrood Blue background with white Work Sans labels in all-caps. Secondary buttons are "Ghost" style, featuring a 1px Agrood Blue border and matching text. All buttons are sharp-edged.

### Input Fields
Inputs are defined by a bottom-only 1px border or a full 1px light gray border. Placeholders use Work Sans in a muted tone. Labels should be small, all-caps, and positioned above the field for an architectural look.

### Cards & Imagery
Photography is the centerpiece. Images should be displayed in sharp containers, often spanning multiple columns. Cards use the Warm Off-White background with 1px light gray borders to define the edges. Titles within cards use Noto Serif.

### Chips & Tags
Used sparingly for categorization, chips are rectangular with 1px borders and uppercase Work Sans labels. They should never be brightly colored, maintaining the muted, sophisticated palette.

### Dividers
Use 1px horizontal lines (Hex: #E5E7EB) to separate content sections. These lines should extend to the edge of the grid container to provide a sense of structure.

### Navigation
The navigation should be sparse, using widely-spaced Work Sans labels. The logo (La Perla) acts as the central anchor, typically centered or left-aligned to mirror editorial mastheads.