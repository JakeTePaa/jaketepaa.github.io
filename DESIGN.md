---
name: Jake's Space & Co.
description: Premium, minimalist, Swiss-influenced marketing agency site. Matte black and warm ivory, Helvetica Neue, thin lines, square corners.
colors:
  matte-black: "#0B0B0B"
  warm-ivory: "#F5F1E6"
  charcoal: "#2E2E2E"
  soft-stone: "#D6D0C5"
  muted-grey: "#8C8C8C"
  pure-white: "#FFFFFF"
  border-dark: "#292929"
  border-light: "#DAD6CE"
  success: "#2F6B4F"
  warning: "#9A6A12"
  error: "#A33A2B"
typography:
  family: '"Helvetica Neue", "Neue Haas Grotesk Text", "Helvetica Now Text", Helvetica, Inter, Arial, sans-serif'
  display: "500, clamp(2.6rem, 5.2vw, 4.8rem), line-height 1.03, letter-spacing -0.03em"
  headline: "500, clamp(2rem, 4.2vw, 3.4rem), line-height 1.04, letter-spacing -0.022em"
  label: "500, 0.72rem, uppercase, letter-spacing 0.24em"
  body: "400, 1.0625rem, line-height 1.6"
shape:
  radius: "2px (cards, buttons, chips); 4px (tiles, panels)"
  borders: "1px, #292929 on dark, #DAD6CE on light"
  shadows: "none"
motion:
  duration: "200ms"
  easing: "cubic-bezier(.2, 0, 0, 1)"
---

# Design System: Jake's Space & Co.

## Brand
- **Name:** Jake's Space & Co. (always with the apostrophe; in HTML write `Jake&#8217;s`).
- **Secondary wordmark:** JS&Co.
- **Monogram:** JS (`images/logo-mark.png`, always shown flat: white on dark with `filter: brightness(0) invert(1)`, black on light with `filter: brightness(0)`).
- **Tagline:** Creating Space for Growth.

## Colours
Matte black and warm ivory carry the page. Dark sections use ivory text and muted grey for supporting text; the Work section and the contact panel flip to ivory with black text and charcoal for supporting text. Soft stone is a quiet light accent (a project window, active button state). Status colours are for states only, never decoration. No gradients, no glow, no neon.

## Typography
Helvetica Neue (Neue Haas Grotesk / Helvetica Now where licensed), falling back to Inter, then Arial. Headings at weight 500 with slightly tightened tracking. Supporting labels in small widely spaced capitals, each led by a short hairline. Body text plain and readable.

## Components
- **Buttons:** flat, 2px corners. Ivory on dark, black on light. Hover lightens or darkens one step; no lift, no shadow.
- **Cards and plates:** flat surfaces, 1px borders, 2px corners. Service cards share one ruled grid; the featured card is ivory.
- **Chips and tags:** outlined, 2px corners; the "Coming soon" status tag is solid black with spaced capitals.
- **Lines and curves:** thin 1px rules and the occasional restrained arc (hero tile, portrait arch, contact panel) for an architectural feel.
- **Focus:** 2px solid outline, ivory on dark and black on light, offset 4px.

## Files
All tokens live in the `:root` block at the top of the `<style>` in `index.html`. `images/icon.png` and `images/logo-lockup.png` are from the earlier indigo brand; the lockup is no longer used, and the icon (favicon and share image) should be replaced with a monochrome JS&Co. version when one is available.
