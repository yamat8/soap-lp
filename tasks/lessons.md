
### Pattern: Sparse Layouts with SVGs
- **Issue**: Hand-drawn SVG illustrations with thin strokes (1.0-1.5px) can appear too faint and create a "sparse" (スカスカ) feel, especially when their bounding box introduces unwanted whitespace.
- **Rule**: When using SVG illustrations in list items, use CSS attribute selectors to dynamically thicken strokes (`stroke-width: 2.0 !important;`), scale them slightly if needed (`transform: scale(1.15)`), and use negative margins to compensate for natural SVG whitespace padding. Typography should also be sized up to match the visual weight.

### Pattern: High-Energy CTA Design
- **Issue**: Standard colored buttons can look "flat" (のっぺり) to users expecting aggressive direct-response marketing (DRM) LPs.
- **Rule**: When tasked with making CTAs "stand out" or adding "energy" based on DRM references:
  1. Add inner and outer drop shadows to buttons to create depth, plus a thick contrasting border (e.g., green button with white border).
  2. Implement an animated "shine" overlay using a skewed linear gradient moving repeatedly across the button.
  3. Include decorative "sparkles" (✦) bouncing around the edges.
  4. Use an attention-grabbing contrasting sub-ribbon (e.g., gold/yellow badge on top of the button text).
  5. Scale up the price text massively compared to the surrounding text, and use high-contrast drop shadows.
