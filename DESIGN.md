---
name: Cybersecurity Portfolio Design System
colors:
  surface: '#131313'
  surface-dim: '#131313'
  surface-bright: '#3a3939'
  surface-container-lowest: '#0e0e0e'
  surface-container-low: '#1c1b1b'
  surface-container: '#201f1f'
  surface-container-high: '#2a2a2a'
  surface-container-highest: '#353534'
  on-surface: '#e5e2e1'
  on-surface-variant: '#e5beb7'
  inverse-surface: '#e5e2e1'
  inverse-on-surface: '#313030'
  outline: '#ab8983'
  outline-variant: '#5c403c'
  surface-tint: '#ffb4a8'
  primary: '#ffb4a8'
  on-primary: '#690000'
  primary-container: '#a30000'
  on-primary-container: '#ffac9f'
  inverse-primary: '#ba1a0f'
  secondary: '#bac8da'
  on-secondary: '#243240'
  secondary-container: '#3d4a5a'
  on-secondary-container: '#acbacc'
  tertiary: '#bcc3ff'
  on-tertiary: '#001a98'
  tertiary-container: '#002dea'
  on-tertiary-container: '#b5bdff'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#ffdad4'
  primary-fixed-dim: '#ffb4a8'
  on-primary-fixed: '#410000'
  on-primary-fixed-variant: '#930000'
  secondary-fixed: '#d6e4f7'
  secondary-fixed-dim: '#bac8da'
  on-secondary-fixed: '#0f1d2a'
  on-secondary-fixed-variant: '#3b4857'
  tertiary-fixed: '#dfe0ff'
  tertiary-fixed-dim: '#bcc3ff'
  on-tertiary-fixed: '#000d60'
  on-tertiary-fixed-variant: '#0028d4'
  background: '#131313'
  on-background: '#e5e2e1'
  surface-variant: '#353534'
typography:
  display-lg:
    fontFamily: Inter
    fontSize: 64px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Inter
    fontSize: 40px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
  headline-sm:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  code-sm:
    fontFamily: JetBrains Mono
    fontSize: 14px
    fontWeight: '500'
    lineHeight: '1.5'
    letterSpacing: 0.05em
  label-caps:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1'
    letterSpacing: 0.1em
spacing:
  unit: 4px
  container-max: 1440px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 64px
---

## Brand & Style
This design system is engineered to evoke a sense of absolute security, technical mastery, and elite precision. It is tailored for the high-stakes world of cybersecurity, where the interface must reflect the reliability and rigor of the underlying technology. 

The aesthetic is a fusion of **Tactical Minimalism** and **High-Tech Brutalism**. By utilizing a "Dark Mode First" approach, we create a high-contrast environment that prioritizes focus and reduces visual noise. The style leverages sharp geometry, thin line work, and subtle glowing accents to mimic a sophisticated defense terminal or a high-end SOC (Security Operations Center) dashboard. The emotional response is one of calm authority and uncompromising professional standards.

## Colors
The palette is intentionally restricted to maintain a premium, focused atmosphere. 

*   **Primary Accent (Crimson Red):** Used sparingly for critical paths, interactive borders, and state indicators. It represents "threat detection" and "active defense."
*   **Background (Deep Charcoal):** A near-black base that provides the canvas for high-contrast data visualization and prevents eye strain during long technical reviews.
*   **Typography:** We use pure white for headings to ensure maximum legibility, while body text uses a soft slate grey to create a clear visual hierarchy and avoid the vibrating contrast of pure white-on-black.

## Typography
The typography strategy balances modern accessibility with technical flair. 

**Inter** provides the backbone for all narrative and structural content. It is chosen for its geometric clarity and exceptional readability in dark environments. **JetBrains Mono** is utilized for all UI labels, metadata, and technical data points. This monospaced secondary font acts as a "visual code," signaling to the user that the information is technical, precise, and data-driven.

All headings should favor tight letter spacing and a heavy weight, while monospaced labels should use increased letter spacing for a "scanned" look.

## Layout & Spacing
This design system utilizes a **Fixed Grid** on desktop and a **Fluid Grid** on mobile. The layout is based on an 8px rhythmic grid system to ensure all components align to a mathematical standard, reinforcing the "precision" brand pillar.

*   **Desktop:** 12-column grid with a 1440px max-width.
*   **Tablet:** 8-column grid with 24px gutters.
*   **Mobile:** 4-column grid with 16px margins.

Section transitions should be spacious to allow the content to breathe, emphasizing the "Premium" nature of the portfolio. Elements should prioritize vertical alignment to maintain the architectural feel of a high-end dashboard.

## Elevation & Depth
In this design system, depth is communicated through **Tonal Layering** and **Glassmorphism** rather than traditional drop shadows.

*   **Base Layer:** The deepest level, #0D0D0D.
*   **Surface Layer:** Interactive cards use a 3% white overlay with a `backdrop-filter: blur(12px)`. This creates a sophisticated "glass" look that suggests complexity and depth.
*   **Borders:** All surfaces are defined by a 1px Crimson Red border (at varying opacities: 10% for static, 100% for active).
*   **Active State:** Hovered elements emit a subtle `0px 0px 15px rgba(163, 0, 0, 0.3)` outer glow, simulating a powered-on terminal interface.

## Shapes
The shape language is strictly **Sharp (0px)**. Rounded corners are prohibited to maintain a tactical, industrial aesthetic. Every button, input field, card, and image container must utilize 90-degree angles. This visual rigidity reinforces the feeling of structural integrity and "unhackable" security.

## Components

### Buttons
*   **Primary:** Solid #A30000 background, white text (Inter Bold). On hover, shift vertical position -4px and add a red glow.
*   **Secondary:** 1px #A30000 border, no background. JetBrains Mono text. On hover, background fills with 10% red opacity.

### Cards
*   **Portfolio Card:** 1px border (#A30000 at 20% opacity), glass backdrop. On hover, border opacity increases to 100%, and the card translates -4px vertically with a smooth 300ms transition.

### Input Fields
*   **Style:** 1px border (#A0AEC0 at 30% opacity), JetBrains Mono text. Upon focus, the border turns Crimson Red and a subtle red inner glow is applied.

### Chips & Tags
*   **Technical Tags:** Used for skill sets (e.g., "Penetration Testing"). Small JetBrains Mono text in uppercase, wrapped in a 1px grey border. No background.

### Lists
*   **Audit Logs:** Use a list style that mimics a terminal log. Left-aligned timestamps in JetBrains Mono (Slate Grey), followed by the event description in white. Separated by subtle 1px horizontal lines.

### Interactive Transitions
*   **Scrolling:** Implement smooth, momentum-based scrolling.
*   **Hover States:** All interactive elements must respond with a subtle upward movement (-4px) to provide tactile feedback without breaking the rigid grid.