# WellNest Landing Page — Build Prompt

## Overview
Build a single-page marketing landing page for **WellNest** — a wellness app combining journaling, mood tracking, meditation, and AI insights. The page is cinematic and alive. The hero is a Ghibli-style meadow scene where the WellNest app UI literally sits in a pond, toes in the water, with mossy rocks in the foreground. Text is left-aligned. The page scrolls through a hero, a few feature sections (TBD placeholders for now), and a pricing/download section at the bottom.

---

## Tech Stack
- React (single component file or however Lovable structures it)
- Tailwind CSS for utility classes
- Google Fonts:
  - `Playfair Display` italic, weights 400 & 500 — headings
  - `DM Sans` weights 300, 400, 500 — body
  - `Geist Mono` weights 300, 400 — small labels/chips
- Stripe — a simple payment link button at the bottom (placeholder URL for now, replace with real Stripe link)

---

## Assets (uploaded)
1. **Background**: `put_the_frog_in_the_202605070948.jpeg` — the Ghibli-style meadow with pond, rolling flower hills, clouds, and a small frog. This is the full-screen hero background.
2. **Rocks PNG**: `Screenshot_2026-05-07_at_12_10_27_PM-removebg-preview.png` — watercolor mossy rocks, already transparent background. Sits in the foreground at the bottom of the hero, in front of the app UI.
3. **App HTML**: `wellnest_app.html` — the full WellNest app. Embed it as an `<iframe srcdoc={...}>` inside the hero scene.

---

## Section 1 — Hero (100vh, full screen)

### Background
- The meadow JPEG covers the full viewport: `position: fixed; inset: 0; object-fit: cover; z-index: 0`
- **Animate it to feel alive** with pure CSS layers on top (no video):

  **Clouds** — 3 absolutely-positioned `<div>` elements, white, heavy border-radius, `filter: blur(10px)`, opacity 0.8, in the top 35% of the screen. Each drifts slowly left with a CSS keyframe animation (`translateX` from right edge to left edge), different durations (40s, 55s, 48s) and negative `animation-delay` so they're already mid-flight on load. `animation-iteration-count: infinite; animation-timing-function: linear`.

  **Water shimmer** — a `<div>` covering the bottom 30% of the viewport (the pond area). Inside, a repeating linear-gradient of near-transparent white diagonal stripes, animated to slowly translate diagonally. Opacity 0.04. Creates a subtle light-on-water feel.

  **Floating petals** — 7 tiny `<div>` circles, 5–9px, soft yellow (`#f5e090`) and pink (`#f5c0c0`), `border-radius: 50%`, opacity 0.55, drifting from right to left at varying heights using CSS keyframes. Each has a slightly different duration (12s–22s) and negative delay so they're scattered across the screen on load.

  **Meadow light shift** — apply a slow CSS `filter` animation on the background image itself: `hue-rotate(0deg) brightness(1)` → `hue-rotate(6deg) brightness(1.03)` → back. Duration 18s, infinite, ease-in-out. Very subtle — just makes the scene feel like light is moving.

### Layer Stack (z-index, bottom to top)
- `z-0` Background image
- `z-1` Water shimmer div
- `z-2` Floating petals
- `z-3` Cloud divs
- `z-10` App UI iframe (the WellNest UI sitting in the water)
- `z-20` Rocks PNG (in front of everything, foreground)
- `z-30` Text content (headline, subheadline, CTA)

### App UI in the Water
- Embed `wellnest_app.html` as an `<iframe>` using `srcdoc` with the full HTML content
- The iframe has NO border, NO border-radius, NO box shadow — raw rectangle
- Position: `absolute`, horizontally centered (slightly right of center to balance the left-side text), vertically positioned so the bottom ~80px of the iframe is "below" the visible pond line — like the app is standing in shallow water with just its toes submerged
- The iframe is sized to show the full app UI without scrolling. Recommended: `width: 900px; height: 620px` then scaled down with `transform: scale(0.72); transform-origin: top center` so it fits comfortably in the scene without dominating
- After scaling, compensate width/height so it doesn't collapse: `width: calc(900px * (1/0.72))` approach or just set fixed pixel values that work
- `pointer-events: none` — it's decorative, not interactive
- Very subtle drop shadow: `filter: drop-shadow(0 20px 60px rgba(0,0,0,0.25))`
- The iframe should show the **Journal tab** by default (it already does on load)

### Rocks PNG
- `<img>` absolutely positioned, `bottom: -10px`, `left: 50%`, `transform: translateX(-20%)` — slightly right of center so they overlap the bottom-left corner of the app UI
- Width: `380px` on desktop
- `z-index: 20` — in front of the iframe
- No additional shadow or filter needed — the watercolor already has painterly depth

### Left-Side Text Content
Position the text in the left ~42% of the viewport, vertically centered, with padding-left ~80px on desktop.

**Logo chip** (topmost, entrance animation delay 0s):
- Small pill, liquid-glass style (see CSS spec below)
- Contains: 8px green dot (`#4d9b6f`, slow pulse animation `scale 1→1.5→1`, 3s infinite) + "WellNest" in Playfair Display italic, white, 1rem
- Fade up from `opacity: 0, translateY(12px)` → `opacity: 1, translateY(0)`, 0.6s ease-out

**Headline** (delay 0.15s):
- Font: Playfair Display, italic, `clamp(2.8rem, 4vw, 4rem)`, color white
- Text: `"Your Mental Health —`
  `All in One Place."`
- Line break after the em dash so it's two lines
- `text-shadow: 0 2px 20px rgba(0,0,0,0.3)` for legibility over the bright meadow
- `letter-spacing: -0.02em`
- Max width: 480px
- Entrance: fade up, 0.6s ease-out

**Subheadline** (delay 0.3s):
- Font: DM Sans, weight 300, `1rem`, `rgba(255,255,255,0.88)`
- Text: `"Journal it. Track it. Meditate on it. WellNest brings AI-powered insight to the life you're actually living."`
- Max width: 400px
- `line-height: 1.65`
- Entrance: fade up, 0.6s ease-out

**CTA Button** (delay 0.45s):
- Text: "Download Free Trial"
- Style: liquid-glass pill (see CSS spec below)
- Small down-arrow SVG icon to the right (16×16, stroke white, strokeWidth 2)
- Entrance: fade up, 0.6s ease-out
- Hover: `background: rgba(255,255,255,0.2); transform: scale(1.03)`, transition 0.2s

**Small pricing note** below the button (delay 0.55s):
- Font: Geist Mono, 0.72rem, `rgba(255,255,255,0.55)`
- Text: `"7-day free trial · then $2.99 one-time"`
- No animation needed, just fades in with the button

---

## Liquid-Glass CSS Utility
```css
.liquid-glass {
  background: rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(16px);
  -webkit-backdrop-filter: blur(16px);
  border: 1px solid rgba(255, 255, 255, 0.25);
  box-shadow:
    inset 0 1px 1px rgba(255, 255, 255, 0.2),
    0 8px 32px rgba(0, 0, 0, 0.12);
  position: relative;
  overflow: hidden;
}
.liquid-glass::before {
  content: "";
  position: absolute;
  inset: 0;
  border-radius: inherit;
  padding: 1px;
  background: linear-gradient(
    180deg,
    rgba(255,255,255,0.35) 0%,
    rgba(255,255,255,0) 50%,
    rgba(255,255,255,0.15) 100%
  );
  -webkit-mask: linear-gradient(#fff 0 0) content-box,
                linear-gradient(#fff 0 0);
  -webkit-mask-composite: xor;
  mask-composite: exclude;
  pointer-events: none;
}

.cta-btn {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 13px 26px;
  border-radius: 9999px;
  font-family: 'DM Sans', sans-serif;
  font-size: 0.95rem;
  font-weight: 500;
  color: white;
  cursor: pointer;
  text-decoration: none;
  transition: all 0.2s ease;
}
.cta-btn:hover {
  background: rgba(255, 255, 255, 0.2);
  transform: scale(1.03);
}
```

---

## Entrance Animations
All hero text elements animate in on page load using this pattern:
```css
@keyframes fadeUp {
  from { opacity: 0; transform: translateY(18px); }
  to   { opacity: 1; transform: translateY(0); }
}
```
Apply with staggered `animation-delay` as noted above. `animation-fill-mode: both` so elements stay hidden before animating.

---

## Section 2, 3, 4 — Feature Sections (Placeholder)
Add 3 placeholder sections below the hero, each `min-height: 100vh`, with:
- White or very light sage background (`#f5f7f4`)
- Centered text: `"Feature Section — Coming Soon"` in Playfair Display italic, `#4d9b6f`, 2rem
- These will be replaced later with real content

---

## Section 5 — Pricing & Download
Background: dark forest green `#0d1410` (matches the WellNest app palette)

Content (centered, max-width 560px):
- **Kicker**: Geist Mono, uppercase, `0.72rem`, `#4d9b6f`, letter-spacing 0.1em → `"// Start your wellness journey"`
- **Headline**: Playfair Display italic, white, `2.8rem` → `"Try WellNest Free for 7 Days"`
- **Subheadline**: DM Sans 300, `rgba(255,255,255,0.7)`, `1rem` → `"After your trial, keep everything for a single one-time payment. No subscription. No catch."`
- **Price display**: Large white number `$2.99` in Playfair Display, `4rem`, with a small `"one-time"` label in Geist Mono below it
- **Stripe CTA button**: Same liquid-glass style as hero CTA. Text: `"Start Free Trial"`. `href` points to `#` placeholder — add real Stripe payment link here
- **Fine print**: Geist Mono, `0.7rem`, `rgba(255,255,255,0.4)` → `"Download link sent after checkout · macOS, iOS & Android"`

---

## Do NOT
- Add a navbar or any navigation
- Put any frame, bezel, phone outline, or MacBook around the app UI
- Add a dark overlay on the hero background — keep it bright and airy
- Make the app UI interactive (pointer-events: none)
- Use any external icon library — inline SVGs only
- Add moss, vines, or CSS effects on the app UI itself — the rocks handle the overgrown feel
