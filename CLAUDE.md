# CLAUDE.md — Viral $1 Wall

## Project Overview

**The Viral $1 Wall** is a single-page novelty internet art project inspired by the original Million Dollar Homepage. Users can hover over, select, and purchase individual pixels on a 1000×1000 grid for $1 each. After payment via Stripe, the owner manually places the buyer's image/logo across the purchased pixels within 24–48 hours.

The entire application lives in **one file: `index.html`**. There is no build system, no package manager, no framework, and no server-side code. Everything — HTML structure, embedded CSS, and embedded JavaScript — is in that single file.

---

## Repository Structure

```
viral-wall/
└── index.html      # The entire application (HTML + CSS + JS, ~395 lines)
```

No other files exist in the project root. There is no:
- `package.json` / `node_modules`
- Build config (Webpack, Vite, etc.)
- Test suite
- CI/CD configuration
- `.gitignore`, `.editorconfig`
- Backend or API layer

---

## Architecture

### Single-File Design

`index.html` is organized in three logical sections:

1. **`<head>` / `<style>`** (lines 1–102) — All CSS, using embedded `<style>` tags
2. **`<body>`** (lines 104–210) — HTML structure: nav, hero, wall section, FAQ, checkout bar, modal
3. **`<script>`** (lines 211–393) — All JavaScript, embedded in a `<script>` tag at the bottom of `<body>`

### Key JavaScript Constants (config block, lines 212–221)

```js
const STRIPE_CHECKOUT_URL = "https://buy.stripe.com/..."; // Stripe Payment Link (quantity must be enabled)
const CLAIM_FORM_URL      = "https://example.com/your-claim-form"; // Post-payment claim form URL
const CONTACT_EMAIL       = "vulkoshishkov87@gmail.com";
const PIXELS_PER_SIDE     = 1000;   // Grid is 1000×1000
const TOTAL_PIXELS        = 1_000_000;
const PRICE_PER_PIXEL     = 1;      // USD
```

**These three constants are the primary configuration points.** All payment and claim flow depends on `STRIPE_CHECKOUT_URL` and `CLAIM_FORM_URL`.

### Data Structures

```js
const claimedPixels = new Set();  // pixel IDs that are already sold/taken
const selectedPixels = new Set(); // pixel IDs the current user has selected
const pixelData = {};             // id -> { title, url, image } for sold pixels
```

Pixel IDs are 1-based integers: `id = y * 1000 + x + 1`.

### Canvas Rendering

- The `<canvas id="pixelCanvas">` is set to `1000×1000` logical pixels via `canvas.width/height`
- CSS scales it to `min(900px, 100%)` with `image-rendering: pixelated`
- A faint 10-pixel grid is drawn with `rgba(255,255,255,.03)` for orientation
- Selected pixels are drawn cyan (`#00bcd4`) at 0.9 alpha
- `initCanvas()` repaints the entire canvas on each selection change (acceptable given the lightweight grid)

### Interaction Flow

1. **Hover** → `mousemove` on canvas → `showTooltip()` — shows pixel ID and Free/Taken status
2. **Single click** → `toggleSelect(id)` — adds/removes pixel from `selectedPixels`, redraws canvas
3. **Double click** → `openSinglePixelModal(id)` — opens quick-buy modal for a single pixel
4. **Checkout bar** appears when `selectedPixels.size > 0`; "Checkout" opens Stripe URL with `?quantity=N`
5. Selected pixel IDs are saved to `sessionStorage` key `viralwall_selection` before redirect

---

## Development Workflow

### Running Locally

Open `index.html` directly in a browser. No server is required for basic functionality.

For a local HTTP server (useful for testing sessionStorage behavior across navigations):

```bash
# Python
python3 -m http.server 8080

# Node (if npx available)
npx serve .
```

### Making Changes

All changes go into `index.html`. The file has three clearly delimited sections:

- **CSS changes**: edit inside `<style>` in `<head>`
- **HTML structure changes**: edit inside `<body>` before `<script>`
- **JavaScript / logic changes**: edit inside the `<script>` at the bottom

### Deploying

The file can be served from any static host:
- GitHub Pages (drop `index.html` into the repo root)
- Netlify / Vercel (point to the repo root)
- AWS S3 + CloudFront static website
- Any basic HTTP server

No build step is needed. Just serve `index.html`.

---

## Key Conventions

### CSS Conventions

- All styles are in a single embedded `<style>` block, minified/compact style (no newlines in rule bodies)
- CSS custom property: `--bg-gradient` (the pink-yellow-green-cyan gradient used throughout)
- Common utility classes: `.btn`, `.btn-primary`, `.btn-ghost`, `.btn-sm`, `.btn-danger`, `.section`, `.grid-wrapper`, `.grid-inner`
- Glassmorphism style: `backdrop-filter: blur(...)`, `rgba(...)` backgrounds, subtle `border: 1px solid rgba(255,255,255,.N)`
- Responsive via `min()` and `clamp()` — no media query breakpoints currently

### JavaScript Conventions

- Vanilla ES6+ JavaScript — no libraries or frameworks
- DOM references are collected at module top-level after `<script>` opens, before any function definitions
- Functions are short and single-purpose: `initCanvas`, `getMousePixel`, `drawPixel`, `drawSelectedOverlay`, `refreshSelectionBar`, `toggleSelect`, `showTooltip`, `hideTooltip`, `openSinglePixelModal`
- Event listeners are attached directly to DOM elements using `addEventListener`
- No module system; all code is in a single global scope

### Pixel ID System

- Pixel IDs are **1-based**: pixel at grid position `(x, y)` has `id = y * 1000 + x + 1`
- `(0,0)` → ID 1 (top-left), `(999,999)` → ID 1,000,000 (bottom-right)
- IDs are stored in `Set<number>` for O(1) lookup

---

## Integration Points

### Stripe

- `STRIPE_CHECKOUT_URL` must be a Stripe Payment Link with **quantity enabled**
- Checkout appends `?quantity=N` to the URL
- For a single-pixel modal buy, it uses `?quantity=1`

### Claim Form

- `CLAIM_FORM_URL` is the post-payment destination where buyers submit pixel IDs + their logo/link
- The selected pixel IDs are saved to `sessionStorage` (`viralwall_selection`) before Stripe redirect so a return page (or custom claim form) can read them
- A commented-out line shows how to pass IDs as a query parameter to a Google Form

### Twitter / Social

- Nav bar links to `https://twitter.com/viralwall` (hardcoded)

---

## What Does Not Exist (intentionally)

- **No backend**: Claimed pixel data (`claimedPixels`) is empty by default and must be populated by editing the JS or fetching from an external source
- **No persistence**: Selections are lost on page reload (only saved to `sessionStorage` before checkout)
- **No admin panel**: Pixel fulfillment is manual
- **No tests**: No test framework is set up
- **No linter/formatter**: No ESLint, Prettier, or similar tooling

---

## Common Tasks

### Mark pixels as claimed

Add pixel IDs to the `claimedPixels` Set in the JS config section, or fetch them from an API and populate the Set before calling `initCanvas()`:

```js
// Static list
[42, 101, 5000].forEach(id => claimedPixels.add(id));

// Or fetch from API
fetch('/api/claimed').then(r => r.json()).then(ids => {
  ids.forEach(id => claimedPixels.add(id));
  initCanvas();
});
```

### Change the pixel color for claimed pixels

In `drawSelectedOverlay()`, add a branch for `claimedPixels` with a different color (e.g., red `#ff3b6b`).

### Update contact or payment info

Edit the constants at the top of the `<script>` block:
- `STRIPE_CHECKOUT_URL` — line ~214
- `CLAIM_FORM_URL` — line ~216
- `CONTACT_EMAIL` — line ~217
- Nav contact `mailto:` — line ~119

### Change the gradient color scheme

Edit `--bg-gradient` in `:root` (line 10).
