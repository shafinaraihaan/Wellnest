# WellNest — Hero Updates

## Background
- Replace the current background image with `Screenshot_2026-05-07_at_9_49_32_AM_upscaled.png`
- Set `object-position: center bottom` — keeps the pond and frog visible, no sky crop
- Remove the iframe completely — the UI is already baked into the background image
- No dark overlay, keep it bright

## Text Animations
Replace all current text fade-ins with this sequence:

**1. "WellNest" — SVG stroke trace (runs first, 1.2s)**
- Render "WellNest" as an SVG text element, Playfair Display italic
- Animate using `stroke-dashoffset` trick so the letters draw themselves like a signature
- White stroke, no fill until trace completes then fill fades in

**2. Headline — typewriter (starts after WellNest finishes, 0.3s pause)**
- `"Your Mental Health — All in One Place."`
- Characters appear one at a time with a blinking cursor `|`
- After it finishes, cursor blinks twice then disappears
- Duration: ~2s total

**3. Subheadline — word by word blur in (starts after headline finishes)**
- `"Journal it. Track it. Meditate on it. WellNest brings AI-powered insight to the life you're actually living."`
- Each word animates from `filter: blur(8px); opacity: 0` → `filter: blur(0); opacity: 1`
- 80ms stagger between each word
- Duration per word: 0.6s

**4. CTA button — fades up after subheadline finishes**

## Text Legibility
- Add `text-shadow: 0 2px 40px rgba(0,0,0,0.65), 0 1px 8px rgba(0,0,0,0.4)` to headline and subheadline
- Same shadow on the WellNest SVG trace

## Clouds
- Replace any existing cloud animation with divs drifting **left to right**
- Keyframe: `translateX(-200px)` → `translateX(110vw)`
- 4 clouds, durations 60s / 80s / 70s / 90s
- Negative delays so they're already mid-flight on load: `-10s`, `-30s`, `-50s`, `-20s`
- White, heavy border-radius, `filter: blur(12px)`, opacity 0.75
- `animation-timing-function: linear; animation-iteration-count: infinite`

## Wind Wave Through Grass
Add a subtle wind wave effect over the lower-middle portion of the screen (the flower/grass hills area):
- A tall thin transparent `<div>` overlay across the full width, positioned over the hills
- Inside it, animate a `background: linear-gradient(90deg, transparent, rgba(255,255,255,0.04), transparent)` sweeping left to right
- Keyframe: `translateX(-100%)` → `translateX(100vw)`, duration 4s, infinite, ease-in-out
- Run 2–3 of these with staggered delays (0s, 1.5s, 3s) so it feels like multiple wind gusts rolling through
- Very subtle — should feel like light bending through moving grass, not a bright sweep

## Floating Petals
- 8 tiny divs, 5–9px, `border-radius: 50%`
- Colors: soft yellow `#f5e090` and pink `#f5c0c0`, opacity 0.55
- Drift left to right (match cloud direction)
- Keyframe: start off left edge, end off right edge
- Durations 14s–24s, staggered negative delays, varying vertical positions
- Gentle opacity pulse as they travel

## Scroll Reveal Feature Cards (below hero)
Add a section below the hero with 4 floating feature cards that rise up as the user scrolls into view. Use `IntersectionObserver` to trigger the animation.

Each card:
- Liquid-glass style (see existing liquid-glass CSS)
- `border-radius: 20px`, padding `28px`
- Enters from `opacity: 0; transform: translateY(40px)` → `opacity: 1; transform: translateY(0)`, ease-out 0.6s
- Stagger: 0.1s between each card

Card content:
1. **Journal** — icon: 📓 — `"Write freely. Your entries are private, searchable, and reflected back to you with AI insight."`
2. **Mood Tracker** — icon: 🌿 — `"Log how you feel in seconds. Track energy, emotion, and patterns over time."`
3. **Meditate** — icon: 🧘 — `"Guided sessions from 5 to 30 minutes. Start a session and let the breathing ring guide you."`
4. **AI Insights** — icon: ✦ — `"WellNest reads your week and reflects it back — warm, specific, and actionable."`

Section background: very light sage `#f0f4f0`, full width, `padding: 120px 80px`
Section headline above cards: Playfair Display italic, `#0d1410`, `2.5rem` — `"Everything you need. Nothing you don't."`
