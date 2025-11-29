# Rounded Tab CSS Playground

Interactive playground for designing “rounded tab” UI shapes using modern CSS.  
All three tab variants (left, middle/strip, right) share the same variables so you can quickly compare and export shapes for your own projects.

Based on the **Rounded tab** shape presets from [css-shape.com](https://css-shape.com/rounded-tab/).

---

## Features

- **Live controls** for:
  - Top radius (border)
  - Mask radius (notch)
  - Side (horizontal) radius
  - Line-height
  - Horizontal padding
  - Font size
  - Background color
  - Text color
  - Shadow blur
- **Three synchronized previews**:
  - Left tab variant
  - Middle / strip tab variant
  - Right tab variant
- **Live CSS output**:
  - Base `.rounded-tab` styles
  - `.rounded-tab.tab-left`
  - `.rounded-tab.tab-middle`
  - `.rounded-tab.tab-right`
- **Saved views (presets)**:
  - Save any configuration with a custom name
  - Apply or delete presets
  - Stored in `localStorage` per browser

---

## Using the Generated CSS

1. Copy the **Base tab styles** into your stylesheet.
2. Copy one or more of the variant blocks:
   - `.rounded-tab.tab-left`
   - `.rounded-tab.tab-middle`
   - `.rounded-tab.tab-right`
3. In your HTML, apply the classes, for example:

   ```html
   <div class="rounded-tab tab-left">Left tab</div>
   <div class="rounded-tab tab-middle">Middle tab</div>
   <div class="rounded-tab tab-right">Right tab</div>
