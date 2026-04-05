# /copy-component

## Description

Accurately replicate a UI component from a live website by extracting its exact DOM structure, computed styles, and layout properties — then generating a faithful reproduction in this project's stack (React/Next.js + Tailwind CSS).

This skill eliminates the "vibe coding" problem where components are approximated from memory or screenshots, resulting in wrong margins, padding, font sizes, colors, and layout behavior.

## Usage

```
/copy-component <url> [selector-or-description]
```

**Examples:**
- `/copy-component https://stripe.com .hero-section`
- `/copy-component https://linear.app the navbar`
- `/copy-component https://vercel.com/home the pricing cards section`

## Arguments

- `url` (required): The full URL of the page containing the component
- `selector-or-description` (optional): A CSS selector (`.hero`, `#nav`, `section.pricing`) or a plain-English description ("the footer", "the testimonial carousel"). If omitted, prompt the user to describe which component they want.

## Instructions

When this skill is invoked, follow these three phases exactly:

---

### Phase 1: EXTRACT

**Step 1 — Fetch the page source**

Use the `WebFetch` tool to retrieve the full HTML of the provided URL.

**Step 2 — Identify the target component**

- If a CSS selector was given, locate that element in the HTML.
- If a plain-English description was given, scan the HTML structure and identify the most likely matching element based on semantic tags, class names, IDs, ARIA labels, and surrounding context.
- If no selector/description was given, use `AskUserQuestion` to ask: "Which component on this page do you want to copy? Describe it or give a CSS selector."

**Step 3 — Extract the component's DOM subtree**

Capture the full HTML subtree of the target element, including:
- All child elements and their nesting structure
- Text content
- Image/icon `src` attributes
- Links (`href` values)
- `data-*` attributes relevant to layout or state
- SVG content (inline SVGs)

**Step 4 — Extract styles**

From the page source, extract ALL styling information for the target component and its children. Check these sources in order:

1. **Inline styles** (`style="..."` attributes)
2. **`<style>` blocks** in the page `<head>` or body — match selectors to the target elements
3. **Linked stylesheets** — if a `<link rel="stylesheet">` is present and the styles aren't found inline or in `<style>` blocks, use `WebFetch` to retrieve the CSS file and extract relevant rules
4. **Tailwind/utility classes** — if the site uses Tailwind or similar utility frameworks, read the class names directly as they encode the styles
5. **CSS custom properties** (`var(--...)`) — resolve these by finding their definitions in `:root` or parent elements

For each element in the component, capture these **critical style properties**:

**Layout & Box Model:**
- `display`, `position`, `top/right/bottom/left`
- `width`, `height`, `min-width`, `min-height`, `max-width`, `max-height`
- `margin` (all sides), `padding` (all sides)
- `box-sizing`
- `overflow`, `z-index`

**Flexbox/Grid (if applicable):**
- `flex-direction`, `justify-content`, `align-items`, `align-self`
- `flex-wrap`, `flex-grow`, `flex-shrink`, `flex-basis`, `gap`
- `grid-template-columns`, `grid-template-rows`, `grid-column`, `grid-row`

**Typography:**
- `font-family`, `font-size`, `font-weight`, `line-height`
- `letter-spacing`, `text-align`, `text-transform`, `text-decoration`
- `color`

**Visual:**
- `background` (color, gradient, image)
- `border` (width, style, color, radius)
- `box-shadow`, `text-shadow`
- `opacity`
- `transition`, `transform`

**Responsive:**
- Look for `@media` queries that target the component's selectors
- Note breakpoints and what changes at each

**Step 5 — Extract assets**

Identify external dependencies:
- **Fonts**: Note any `@font-face` declarations or Google Fonts links
- **Images**: Capture `src` URLs and note dimensions/aspect ratios
- **Icons**: If using an icon library (Heroicons, Lucide, Font Awesome), note which icons are used
- **Colors**: Build a palette of all colors used in the component (hex, rgb, hsl)

---

### Phase 2: TRANSLATE

**Step 6 — Map to Tailwind CSS**

Convert every extracted CSS property to its Tailwind utility class equivalent:
- Use exact values: `margin: 24px` → `m-6`, `padding: 12px 16px` → `py-3 px-4`
- For non-standard values that don't match Tailwind's scale, use arbitrary values: `margin: 13px` → `m-[13px]`
- For colors, find the closest Tailwind color or use arbitrary hex: `color: #1a1a2e` → `text-[#1a1a2e]`
- Map responsive styles to Tailwind breakpoint prefixes: `md:`, `lg:`, `xl:`
- Map hover/focus states: `hover:`, `focus:`
- Map transitions: `transition-all duration-300 ease-in-out`

**Important accuracy rules:**
- NEVER round or approximate values. If the original is `padding: 18px`, use `p-[18px]`, not `p-4` (16px) or `p-5` (20px).
- NEVER substitute similar-looking colors. If the original is `#1e293b`, don't use `slate-800` unless it's an exact match.
- ALWAYS preserve the exact aspect ratio of images and containers.
- ALWAYS preserve the exact gap/spacing between elements.

**Step 7 — Generate clean JSX**

Build a React component that:
- Uses semantic HTML elements (`nav`, `section`, `article`, `footer`, etc.)
- Applies Tailwind classes for all styling
- Replaces hard-coded text with descriptive placeholder props or comments like `{/* Replace with your content */}`
- Replaces image sources with placeholder comments noting original dimensions
- Keeps the exact same nesting/structure as the original
- Uses TypeScript with a proper interface for any props
- Names the component clearly based on what it is (e.g., `HeroSection`, `PricingCard`, `NavBar`)

**Step 8 — Document deviations**

Create a brief comment block at the top of the file listing:
- Original source URL
- Any styles that couldn't be perfectly mapped (and what approximation was used)
- Required fonts or external dependencies
- Any interactive behaviors (animations, hover states, dropdowns) detected but not fully implemented

---

### Phase 3: INTEGRATE

**Step 9 — Write the component file**

- Place the component in `src/components/` (create subdirectories as appropriate, e.g., `src/components/ui/`, `src/components/sections/`)
- Use the naming convention: `PascalCase.tsx`
- Include any needed imports at the top

**Step 10 — Report dependencies**

Tell the user about any required setup:
- Fonts to add (Google Fonts link or `@font-face` declarations for `globals.css` or layout)
- Icon packages to install (`npm install lucide-react`, etc.)
- Images to replace (list them with original dimensions)
- Color values to add to `tailwind.config.ts` if creating custom theme colors

**Step 11 — Show the result**

After writing the file, summarize:
- What was extracted and from where
- The file path of the new component
- A quick usage example: `<ComponentName prop="value" />`
- Any manual follow-up needed (replacing images, installing fonts, etc.)

---

## Handling Edge Cases

**JavaScript-rendered content (SPAs):**
If the fetched HTML is mostly empty `<div id="root">` with no meaningful content, the site is client-rendered. In this case:
1. Tell the user the site is JS-rendered and the HTML source doesn't contain the component markup.
2. Ask the user to provide a screenshot of the component.
3. Use the screenshot as a visual reference + the page's CSS/JS bundles to reconstruct the component as accurately as possible.
4. Be explicit about which values are exact (from CSS files) vs estimated (from visual analysis).

**Sites blocking WebFetch:**
If the fetch fails (403, bot protection, etc.):
1. Tell the user the site blocked the request.
2. Ask them to either:
   - Provide the page source manually (View Source → paste)
   - Provide a screenshot
   - Try a different URL (e.g., cached version)

**Very large components:**
If the target component has more than ~200 elements, break it into sub-components:
- `HeroSection` → `HeroHeading`, `HeroImage`, `HeroCTA`
- `PricingSection` → `PricingCard`, `PricingToggle`, `PricingFeatureList`

**Animations and interactivity:**
- Note any CSS animations/transitions and reproduce them with Tailwind's animation utilities
- For JS-driven interactions (dropdowns, modals, carousels), generate the static structure and add a comment: `{/* TODO: Add interactivity — original uses [library/approach] */}`
- For simple hover/focus states, implement them directly with Tailwind

## Quality Checklist

Before delivering the component, verify:
- [ ] All spacing values (margin, padding, gap) match the original exactly
- [ ] Font sizes, weights, and line heights are correct
- [ ] Colors are exact hex/rgb matches, not approximations
- [ ] Border radii match exactly
- [ ] Flex/grid layout produces the same visual arrangement
- [ ] Responsive behavior is captured at all detected breakpoints
- [ ] Shadows and visual effects are reproduced
- [ ] The component is self-contained (no missing dependencies)
