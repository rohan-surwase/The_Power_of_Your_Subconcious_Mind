# The Power of Your Subconscious Mind — Interactive Summary

A single-page, self-contained HTML site that summarizes *The Power of Your Subconscious Mind* by Joseph Murphy, with a couple of small interactive pieces built in for engagement and review.

## File

- `subconscious-mind.html` — the entire site (HTML, CSS, and JavaScript in one file, no build step, no dependencies except Google Fonts). Just double-click it or open it in any browser.

## What's inside

**Hero**
One-sentence framing of the book plus its chain of cause and effect: Thought → Belief → Habit → Action → Life. An iceberg illustration — the small conscious tip above the waterline, the much larger subconscious mass below — is the page's signature visual.

**Core Principles**
Each of Murphy's ten ideas (Repeated Beliefs, Positive Thinking, Visualization, Affirmations, Faith, Forgiveness, Gratitude, Habit Formation, Goal Focus, Take Action) is a flip card. Click or tap a card, or focus it and press Enter/Space, to reveal a plain-language explanation.

**Plant the Seeds Below (mini game)**
A checklist of the book's ten one-line lessons. Checking items off grows a small plant on screen — the stem rises, leaves unfold, and a flower opens at the top — ending in an "In Full Bloom" stamp once all ten are checked. Progress resets if you uncheck items — nothing is saved between visits (no local storage is used).

**Memorable Quotes**
An auto-advancing carousel of five quotes from the book. Clicking a dot pauses the auto-advance and jumps to that quote.

**Important Keywords**
A cloud of the book's recurring vocabulary (Subconscious Mind, Belief, Faith, Visualization, Gratitude, etc.) shown as simple tags.

**The Book in One Sentence**
A pull-quote banner summarizing the whole book in a single line.

**A note on the science**
A short, honest caveat that affirmations and visualization are widely used in self-help but not proven on their own, while goal-setting, practice, habits, and persistent action are better supported.

## Light / dark mode

A toggle in the top-right corner ("Go beneath the surface" / "Rise to the surface") switches between a soft daylight theme and a deep, dark night theme. The choice is not saved between sessions — it resets to the light theme each time the page loads.

## Tech notes

- No frameworks — plain HTML/CSS/JS.
- Fonts: Fraunces (display), Source Serif 4 (body), IBM Plex Mono (labels/UI), loaded from Google Fonts.
- The plant illustration is a single SVG; the stem, leaves, and flower are positioned in JavaScript relative to the stem's current tip, so they always stay connected as it grows.
- Respects `prefers-reduced-motion` (disables animations for users who request it).
- Fully responsive down to mobile width.
- No external data, no analytics, no tracking — nothing is stored or transmitted anywhere.

## Customizing

Everything content-related lives in two places inside the `<script>` tag near the bottom of the HTML file:

- `principles` array — the 10 core principles and their descriptions
- `lessons` array — the 10 checklist items in the game
- `captions` array — the growth-stage messages shown under the plant
- The five `.quote-card` blocks in the HTML body — the quotes themselves
- `keywords` array — the keyword chips

Colors and fonts are controlled by CSS custom properties at the top of the `<style>` block (`:root` for light mode, `html.dark` for dark mode), so a full re-theme only requires editing those variables. The plant's growth thresholds (when leaves and the flower appear) are set by the `checked >= 3` and `checked >= 7` conditions inside the `updateGarden()` function.
