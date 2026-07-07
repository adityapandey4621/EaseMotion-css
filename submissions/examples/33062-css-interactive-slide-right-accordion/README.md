# CSS Interactive Interface Slide-Right Accordion

A pure CSS animated accordion component utilizing a dynamic "Slide-Right" horizontal translation technique synchronized with vertical grid expansion. Styled specifically for **Interactive Interface** layouts, this component focuses on glassmorphism, vibrant gradients, and highly responsive hover/active states ideal for modern web applications and dashboards.

## Features
- **Zero JavaScript:** Powered entirely by the CSS hidden radio state hack and `grid-template-rows` transitions.
- **Slide-Right Interaction:** When an item is selected, the internal content wrapper seamlessly slides in horizontally from the left (`transform: translateX()`) as the accordion expands vertically. Simultaneously, an accent border slides across the bottom of the header, and the title slightly shifts right to indicate active focus.
- **Interactive Aesthetics:** Features deep dark mode palettes, glowing linear gradients, blurred glassmorphic surfaces (`backdrop-filter`), and fully styled internal interface components (toggle switches, metric cards).
- **Accessible:** Includes clear `:focus-visible` outlines for keyboard navigation, distinct hover affordances, and ARIA-hidden structural attributes.

## CSS Custom Properties
```css
:root {
    --slide-timing: 0.6s;
    --slide-easing: cubic-bezier(0.2, 0.8, 0.2, 1); /* Snappy bouncy out */
    
    /* Interactive Interface Theme */
    --accent-gradient: linear-gradient(90deg, #38bdf8, #818cf8);
    --accent-glow: rgba(56, 189, 248, 0.5);
}
```
