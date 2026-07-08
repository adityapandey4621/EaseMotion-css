# CSS Cyberpunk Neon Pulse-Active Accordion

A pure CSS animated accordion component utilizing a highly requested "Pulse-Active" interaction transition synchronized with vertical grid expansion. Styled specifically for **Cyberpunk Neon** layouts, this component focuses on high-contrast gritty tech aesthetics, harsh angles (`clip-path`), and continuous looping keyframe animations indicating active system states.

## Features
- **Zero JavaScript:** Powered entirely by the CSS hidden radio state hack and `grid-template-rows` transitions.
- **Pulse-Active Interaction:** When an accordion panel is expanded (checked), continuous CSS keyframe animations (`@keyframes cyber-pulse` and `bar-pulse`) are triggered on the panel's indicators and internal accents. This creates a "live system" or "transmitting" visual effect while the panel is active.
- **Cyberpunk Aesthetics:** Features a terminal-style monospace font stack, dark void backgrounds, harsh chamfered corners using `clip-path: polygon(...)`, and distinct neon color themes (Yellow, Cyan, Magenta) with text and box shadows for glow effects.
- **Accessible:** Includes clear `:focus-visible` dashed outlines for keyboard navigation, distinct hover affordances, and aria attributes.

## CSS Custom Properties
```css
:root {
    /* Pulse Animation Parameters */
    --pulse-duration: 1.5s;
    --pulse-easing: ease-in-out;
    
    /* Layout Expand Parameters */
    --expand-timing: 0.3s;
    --expand-easing: cubic-bezier(0.1, 0.9, 0.2, 1); /* Snappy tech curve */
    
    /* Cyberpunk Neons */
    --neon-yellow: #fcee0a;
    --neon-cyan: #00f0ff;
    --neon-magenta: #ff003c;
}
```
