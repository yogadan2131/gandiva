# GANDIVA — Visual Design System v1.0

Companion to the GDD. The interactive reference is `gandiva-style-guide.html` — open it in a browser to see every token and component rendered.

---

## 1. Art direction

**One sentence:** Link's Awakening's soft toy-diorama world, repainted with the palette of Indian miniature painting and South Indian temple murals.

- **Rendering:** tilt-shift diorama camera, rounded "vinyl toy" characters, glossy specular highlights, soft depth-of-field at top/bottom of screen. No outlines on world objects; thin warm outlines on characters only.
- **Color logic:** the *world* is naturalistic-soft (forest greens, river teals); the *sacred* is saturated (saffron, gold, lotus pink). Anything spiritual — shrines, astras, Krishna, prana UI — pulls from the sacred ramp, so the player reads "this is holy" by color alone.
- **Light:** golden-hour default. Act 1 = bright morning; Act 2 = deep green afternoon; Virata = lamplit interiors; Kurukshetra = dawn steel-blue broken by saffron.
- **Motifs:** lotus (prana/dharma), mandala rings (practices), peacock feather (Krishna), conch spiral (Grace), bow curve (Arjuna). Every UI shape derives from one of these five.

## 2. Color tokens

### Sacred ramp (UI, spiritual effects)
| Token | Hex | Use |
|-------|-----|-----|
| `sacred/saffron` | `#F4A226` | Primary accent, prana fill, shrine glow |
| `sacred/gold` | `#FFD56A` | Highlights, perfect-cycle feedback, Grace |
| `sacred/lotus` | `#F08FB0` | Dharma lotus, gentle positive feedback |
| `sacred/krishna` | `#3D5AC8` | Krishna's blue — reserved for him and Grace VFX only |
| `sacred/peacock` | `#1D9E8F` | Secondary accent, mantra UI |
| `sacred/ash` | `#8E7CC3` | Shiva/tapas content, meditation UI |

### World ramp (environment)
| Token | Hex | Use |
|-------|-----|-----|
| `world/leaf` | `#6FBF5A` | Forest base |
| `world/leaf-deep` | `#3E8A4C` | Canopy shadow |
| `world/earth` | `#C99A5B` | Paths, soil |
| `world/river` | `#54B8D4` | Water |
| `world/stone` | `#A9A39B` | Rock, ruins |
| `world/night` | `#2B3A5C` | Dusk scenes, gandharva illusion zones |

### Feedback ramp
| Token | Hex | Use |
|-------|-----|-----|
| `feedback/heart` | `#E5484D` | Health only |
| `feedback/adharma` | `#7A2E2E` | Dharma loss vignette |
| `feedback/calm` | `#EAF6EE` | Breath-pulse overlay tint |

Rule: `sacred/krishna` blue never appears in environment or enemy art. When the player sees that blue, it means one thing.

## 3. Typography

| Token | Face (or closest free equivalent) | Use |
|-------|-----------------------------------|-----|
| `type/display` | Rozha One (Devanagari-influenced serif) | Title, chapter cards, boss names |
| `type/ui` | Quicksand / rounded geometric sans, 500 | HUD labels, menus |
| `type/dialogue` | Quicksand 400, 18px equiv, 1.6 line height | Dialogue box |
| `type/verse` | Rozha One italic styling, centered | Gita verses, yaksha riddles — always set apart, never in plain dialogue style |

Scripture is always typeset in `type/verse` with translator credit. Sanskrit terms get a one-line gloss on first use via tooltip.

## 4. Spacing, shape, motion

- **Grid:** 8px base unit; HUD margins 24px from screen edge.
- **Shape:** UI corners fully rounded (pill/circle) — the toy world has no sharp UI. Panels = 16px radius, parchment-warm fill `#FBF3E4` at 92% opacity, 2px `sacred/saffron` border.
- **Motion:** ease-in-out everywhere, 200ms standard, 400ms for sacred reveals; practices animate at breath tempo (4s in / 4s hold / 8s out — nothing in a practice screen moves faster than the breath). Screen shake is reserved for adharma moments only.

## 5. HUD components

Rendered live in the style guide. Layout: hearts top-left; prana lotus-meter directly beneath; dharma lotus top-right; astra radial on demand (bottom-right); breath pulse is a faint ring around the player character at all times.

### Prana meter — "the thousand petals"
A horizontal bar styled as an unfolding lotus stem: each prana-ceiling upgrade adds a petal segment. Fill = `sacred/saffron` → `sacred/gold` gradient pulse at full. At full + dharma open, the meter blooms and emits the Grace prompt (conch icon).

### Dharma lotus
Top-right, 8-petal lotus in `sacred/lotus`. Petals open/close with standing — never a number. Closed-bud state desaturates the whole HUD slightly.

### Hearts
Classic Zelda hearts, `feedback/heart`, diamond-lozenge shape echoing temple kolam patterns.

### Breath pulse
A soft ring around Arjuna expanding/contracting on a 4-4-8 cycle, `feedback/calm` at 25% opacity. Firing on exhale flashes it `sacred/gold` — the steady-breath shot teach is purely visual/audio, no text.

### Dialogue box
Bottom panel, parchment fill, speaker name in `type/display`, portrait left. Krishna's dialogue box alone has a `sacred/krishna` border and a faint peacock-feather watermark.

### Practice screens
Full-screen takeover, world blurred behind. Breath Wheel = concentric mandala; Japa = bead arc with pulse marker; Still Flame = single diya flame, distraction-images at 30% opacity drifting in from edges. Shared "practice complete" stinger: lotus bloom + single bansuri note.

## 6. Iconography

Outline style, 2.5px stroke, rounded caps, drawn on the lotus/mandala/conch/bow/feather motif set. Astra icons: flame, water-drop, wind-spiral, light-burst, trident (Pashupatastra). Never use generic fantasy iconography (skulls, pentagrams) anywhere.

## 7. Accessibility tokens

- Minimum text 16px-equivalent at 1080p; dialogue 18px.
- Color-blind safe: prana (saffron) vs hearts (red) differ in shape and position, not just hue; dharma is shape-coded (petal count).
- All practice timing windows scale via a single `practice/tolerance` token (0.5×–2×).
- Flash suppression mode replaces the Vishvarupa burst with a slow bloom.
