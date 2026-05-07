# WellNest — Feature Sections Prompt

## Overview
Add 4 full-height feature sections below the hero. Each section shows one WellNest feature — Journal, Mood, Meditation, Insights. They alternate layout (text left / UI right, then text right / UI left). All share a moving blue fluid gradient background. The embedded UI is the actual `wellnest_app.html` loaded as an iframe srcdoc, with a script injected to force the correct tab active and crop to just that feature area.

---

## Shared Background — Animated Blue Fluid Gradient
Apply this to all 4 sections as a shared `position: fixed` layer behind the sections (or per-section, either works):

```css
@keyframes fluidShift {
  0%   { background-position: 0% 50%; }
  50%  { background-position: 100% 50%; }
  100% { background-position: 0% 50%; }
}

.fluid-bg {
  background: linear-gradient(
    135deg,
    #c8e6f5,
    #b8d4e8,
    #d4e8f0,
    #a8c8e0,
    #c0d8ec,
    #b0cce0,
    #d8eaf5
  );
  background-size: 400% 400%;
  animation: fluidShift 12s ease infinite;
}
```

Soft, calm, watery. Not electric blue — more like light through shallow water.

---

## Scroll Animations
Use `IntersectionObserver` (threshold: 0.2) on each section. When a section enters the viewport:

**Text side:**
- Headline: types itself out character by character, 40ms per character, cursor blinks at end then disappears after 1s
- Subtext: fades up from `opacity: 0; translateY(16px)` → `opacity: 1; translateY(0)`, 0.6s ease, starts after headline finishes typing
- The glass card UI: slides in from the opposite side — `translateX(60px) opacity 0` → `translateX(0) opacity 1`, 0.8s ease

**Typewriter implementation:**
```javascript
function typewrite(element, text, speed = 40) {
  element.textContent = '';
  const cursor = document.createElement('span');
  cursor.style.cssText = 'border-right: 2px solid white; animation: blink 0.7s infinite;';
  element.appendChild(cursor);
  let i = 0;
  const interval = setInterval(() => {
    cursor.before(text[i]);
    i++;
    if (i >= text.length) {
      clearInterval(interval);
      setTimeout(() => cursor.remove(), 1000);
    }
  }, speed);
}
```

---

## Glass Card (UI container)
Each embedded UI sits inside this floating glass card:

```css
.feature-card {
  background: rgba(255, 255, 255, 0.15);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border: 1px solid rgba(255, 255, 255, 0.35);
  border-radius: 24px;
  box-shadow:
    inset 0 1px 1px rgba(255,255,255,0.3),
    0 20px 60px rgba(0,0,0,0.12),
    0 4px 16px rgba(0,0,0,0.08);
  overflow: hidden;
  width: 520px;
  height: 480px;
}
```

Inside the card, the iframe:
```css
.feature-iframe {
  width: 182%;
  height: 182%;
  transform: scale(0.55);
  transform-origin: top left;
  border: none;
  pointer-events: all;
  overflow: hidden;
}
```

---

## Text Side styles
```css
.feature-text {
  max-width: 420px;
}
.feature-headline {
  font-family: 'Playfair Display', serif;
  font-style: italic;
  font-size: clamp(2rem, 3.5vw, 3rem);
  color: #0d1410;
  letter-spacing: -0.02em;
  line-height: 1.15;
  margin-bottom: 16px;
  min-height: 3.5rem; /* reserve space while typing */
}
.feature-subtext {
  font-family: 'DM Sans', sans-serif;
  font-weight: 300;
  font-size: 1rem;
  color: rgba(13, 20, 16, 0.65);
  line-height: 1.6;
  font-style: italic; /* for the quote sections */
}
.feature-subtext-label {
  font-family: 'Geist Mono', monospace;
  font-size: 0.72rem;
  color: rgba(13, 20, 16, 0.45);
  letter-spacing: 0.06em;
  margin-top: 8px;
}
```

---

## Section Layout
Each section: `min-height: 100vh; display: flex; align-items: center; padding: 80px;`
Alternates between:
- **Odd sections** (1, 3): text left, card right — `justify-content: space-between; flex-direction: row`
- **Even sections** (2, 4): text right, card left — `flex-direction: row-reverse`

Gap between text and card: `80px`

---

## Section 1 — Journal (text left, card right)

**Text:**
- Headline (typewriter): `"Write your quick thoughts of what happened today."`
- Subtext: `"Go ahead, try it."` — DM Sans, not italic
- No subtext label

**iframe srcdoc:** Full `wellnest_app.html` content with this script injected just before `</body>`:
```html
<script>
  window.addEventListener('load', () => {
    // force Journal tab
    const tabs = document.querySelectorAll('.nav-tab');
    tabs.forEach(t => {
      t.classList.remove('active');
      if(t.textContent.includes('Journal')) t.classList.add('active');
    });
    document.querySelectorAll('.view').forEach(v => v.classList.remove('active'));
    const journal = document.getElementById('view-journal');
    if(journal) journal.classList.add('active');
    
    // hide topbar and nav-tabs to maximize journal area
    const topbar = document.querySelector('.topbar');
    const greeting = document.querySelector('.greeting');
    if(topbar) topbar.style.display = 'none';
    if(greeting) greeting.style.marginBottom = '16px';
  });
</script>
```

---

## Section 2 — Mood (text right, card left)

**Text:**
- Headline (typewriter): `"Let's track how you feel."`
- No subtext

**iframe srcdoc:** Full `wellnest_app.html` with this injected:
```html
<script>
  window.addEventListener('load', () => {
    const tabs = document.querySelectorAll('.nav-tab');
    tabs.forEach(t => {
      t.classList.remove('active');
      if(t.textContent.includes('Mood')) t.classList.add('active');
    });
    document.querySelectorAll('.view').forEach(v => v.classList.remove('active'));
    const mood = document.getElementById('view-mood');
    if(mood) mood.classList.add('active');

    const topbar = document.querySelector('.topbar');
    if(topbar) topbar.style.display = 'none';
  });
</script>
```

---

## Section 3 — Meditation (text left, card right)

**Text:**
- Headline (typewriter, slower — 55ms per char): `"Meditate. Live purely. Be quiet. Do your work with mastery. Like the moon, come out from behind the clouds! Shine."`
- Subtext (italic): `"Meditate. Live purely. Be quiet."` — wait, use the full quote as the headline, then:
- Subtext label: `"— Gautama Buddha"`

**iframe srcdoc:** Full `wellnest_app.html` with this injected:
```html
<script>
  window.addEventListener('load', () => {
    const tabs = document.querySelectorAll('.nav-tab');
    tabs.forEach(t => {
      t.classList.remove('active');
      if(t.textContent.includes('Meditat')) t.classList.add('active');
    });
    document.querySelectorAll('.view').forEach(v => v.classList.remove('active'));
    const med = document.getElementById('view-meditate');
    if(med) med.classList.add('active');

    const topbar = document.querySelector('.topbar');
    if(topbar) topbar.style.display = 'none';
  });
</script>
```

---

## Section 4 — AI Insights (text right, card left)

**Text:**
- Headline (typewriter): `"Get a snapshot of your mental health."`
- Subtext: `"From the start to now, all in one place."`

**iframe srcdoc:** Full `wellnest_app.html` with fake pre-filled data AND insights tab forced. Inject this:
```html
<script>
  window.addEventListener('load', () => {
    // pre-fill fake state so insights look lived-in
    const fakeState = {
      entries: [
        { id: 1, date: new Date(Date.now() - 864e5 * 0).toISOString(), text: "Felt really calm today after my morning walk. The weather helped a lot.", prompt: "" },
        { id: 2, date: new Date(Date.now() - 864e5 * 1).toISOString(), text: "Bit anxious about the week ahead but journaling helps me slow down.", prompt: "" },
        { id: 3, date: new Date(Date.now() - 864e5 * 2).toISOString(), text: "Had a great conversation with an old friend. Reminded me what matters.", prompt: "" }
      ],
      moodLogs: [
        { id: 1, date: new Date(Date.now() - 864e5 * 0).toISOString(), emotion: "Calm", emoji: "😌", energy: 7, note: "Morning walk helped" },
        { id: 2, date: new Date(Date.now() - 864e5 * 1).toISOString(), emotion: "Anxious", emoji: "😟", energy: 4, note: "Big week ahead" },
        { id: 3, date: new Date(Date.now() - 864e5 * 2).toISOString(), emotion: "Grateful", emoji: "🙏", energy: 8, note: "Good conversation" },
        { id: 4, date: new Date(Date.now() - 864e5 * 3).toISOString(), emotion: "Tired", emoji: "😴", energy: 3, note: "" },
        { id: 5, date: new Date(Date.now() - 864e5 * 4).toISOString(), emotion: "Happy", emoji: "😊", energy: 9, note: "Productive day" }
      ],
      streak: 5,
      meditationMins: 42
    };
    localStorage.setItem('wellnest', JSON.stringify(fakeState));

    // force insights tab
    const tabs = document.querySelectorAll('.nav-tab');
    tabs.forEach(t => {
      t.classList.remove('active');
      if(t.textContent.includes('Insight')) t.classList.add('active');
    });
    document.querySelectorAll('.view').forEach(v => v.classList.remove('active'));
    const ins = document.getElementById('view-insights');
    if(ins) ins.classList.add('active');

    const topbar = document.querySelector('.topbar');
    if(topbar) topbar.style.display = 'none';

    // re-render insight stats with fake data
    if(typeof renderInsightStats === 'function') renderInsightStats();
  });
</script>
```

---

## Section spacing & transitions
- Between hero and section 1: no hard line, the fluid blue gradient fades in naturally as you scroll — achieve this with a `linear-gradient(to bottom, transparent, #c8e6f5)` div that's `height: 200px` positioned at the bottom of the hero
- Between sections: `padding: 0` — they flow directly into each other, same background
- The alternating layout + scroll animations create enough visual rhythm

---

## Do NOT
- Add section titles or labels above each section (the headline IS the section)
- Add dividers or horizontal rules between sections
- Make the iframes non-interactive — users should be able to type in the journal, click moods, start meditation
- Show the WellNest nav tabs inside the iframe — hide them via the injected script
- Add any new fonts — use Playfair Display, DM Sans, Geist Mono already loaded
