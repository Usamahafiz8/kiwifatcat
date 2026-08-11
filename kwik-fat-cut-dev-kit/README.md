# Kwik Fat Cut — Developer Handoff Kit

A free education platform — *education before instruction.* This kit is the single
source of truth for the site's look: the reusable chrome (nav, hero, footer), a
finished sample page, the logo assets, and every colour code and measurement
needed to build the rest **pixel-perfect and fully responsive**.

> Brand name is **always** written in full — **Kwik Fat Cut**. Never "KFC".

---

## 1. What's in this kit

```
kwik-fat-cut-dev-kit/
├── README.md                  ← this file (spec + colour codes)
├── templates/
│   └── kfc-chrome.html        ← reusable nav + hero + footer (center & left modes)
├── pages/
│   └── kfc-ackee.html         ← finished Foods Hub article (left layout) as the model
└── assets/
    ├── shield.png             ← production shield, transparent, web-optimized (256×329)
    ├── shield-master.png      ← full-resolution transparent master (316×406)
    └── favicon.png            ← 128×128 favicon
```

The two HTML files embed the shield inline (as a data URI) **only so they preview
standalone**. For production, see §8.

---

## 2. Brand colours (the colour codes)

Set these as CSS variables (already wired in both HTML files):

| Token           | Value                          | Used for |
|-----------------|--------------------------------|----------|
| `--ink`         | `#0C0D0A`                      | page background base |
| `--panel`       | `rgba(12,13,10,0.74)`          | nav bar fill (over backdrop-blur) |
| `--gold`        | `#C79A3A`                      | rim, dividers, breadcrumb separators, section marks |
| `--gold-bright` | `#E7C56F`                      | wordmark, links + hover, current breadcrumb, accents |
| `--gold-soft`   | `rgba(199,154,58,0.22)`        | hairline borders, glow, card edges |
| `--green`       | `#82B22C`                      | sign-off "A suh wi stay", top of Pot Talk rule |
| `--red`         | `#D23B2A`                      | bottom of Pot Talk rule (echoes the emblem) |
| `--cream`       | `#F1E9D6`                      | primary headings + wordmark on dark |
| `--read`        | `rgba(241,233,214,0.84)`       | body / reading text |
| `--cream-mute`  | `rgba(241,233,214,0.60)`       | secondary text, breadcrumb trail, nav links |

**Page background gradient:**
`radial-gradient(120% 90% at 50% -10%, #1A1B12 0%, #0C0D0A 55%)`

**Raw emblem accents** (sampled from the artwork, for matching art, not UI):
leaf green `#9DC010`, ember red `#E60305`, gold highlight `#F9EBA6`.

---

## 3. Typography

- **Display / wordmark / headings:** **Fraunces** (serif, optical size axis).
  Weights 400–700; italic used for the essence line, tagline, and Pot Talk.
- **UI / body:** **Hanken Grotesk.** Weights 400–600.

Load (already in both files):

```html
<link href="https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz,wght@0,9..144,400;0,9..144,500;0,9..144,600;0,9..144,700;1,9..144,400;1,9..144,500;1,9..144,600&family=Hanken+Grotesk:wght@400;500;600&display=swap" rel="stylesheet">
```

---

## 4. The logo (shield) — assets & sizing

- Use `assets/shield.png` everywhere on the live site (transparent PNG).
- **Aspect ratio = 0.778 (width ÷ height).** Always size by **height**;
  set `width = height × 0.778`, `background-size: contain` — never distort it.
- Sizes (locked):

| Placement      | Height | Notes |
|----------------|--------|-------|
| Nav (left)     | 36px   | beside the wordmark |
| Hero emblem    | 96px   | 80px ≤1024px · 72px ≤640px · gold glow + drop-shadow |
| Footer         | 34px   | beside the wordmark |

### THE LOGO RULE (non-negotiable)
**Every page shows the logo** — the small shield on the **LEFT** in the nav,
the **big emblem** in the hero, and the **shield** again in the footer. It lives
in the shared chrome, so no page can ship without it.

---

## 5. Site chrome

**Top nav** — `position: sticky; top:0`, height 64px, fill `--panel`,
`backdrop-filter: blur(14px) saturate(140%)`, `border-bottom: 1px solid --gold-soft`.
Brand (shield + wordmark) left; links right, uppercase, `letter-spacing:.08em`,
gold underline grows on hover. **Wordmark `display:none` under 640px** (shield stays).

**Footer** — `border-top: 1px solid --gold-soft`, fill `rgba(8,9,6,.6)`, centered.
Shield 34px + wordmark, then italic tagline **"Committed to culinary peace."**,
green sign-off **"A suh wi stay 🌿"**, then uppercase copyright.

---

## 6. Hero modes (center vs left) — one class

The hero/page-header has **two modes** off a single class:

- **Left (house default)** — `<header class="kfc-hero kfc-hero--left">` —
  emblem flush-left above the heading, squared to the content column. Use for
  articles and content pages.
- **Centered** — `<header class="kfc-hero">` — emblem dead-center in an open
  band. Reserved for cover / landing pages.

Switch per page by adding or removing `kfc-hero--left`. Content column width:
**680px** (articles) / **620px** (generic). Breadcrumb sits beneath the emblem;
change only the breadcrumb trail per page.

---

## 7. Pot Talk convention (Foods Hub)

Every Foods Hub food entry opens with a **Pot Talk** card:
**Yard name → Aroma → Flavor**, in yard-forward Patois, with an em dash at the
sensory turn — then the teaching body returns to plain, clear English.
Patois breathes in Pot Talk **only**; warm and dignified, never caricature.

Card style: subtle gold-tint gradient fill, `1px solid --gold-soft`, `radius:14px`,
and a thin vertical rule down the left edge running **green → gold → red**
(straight from the emblem's leaves and sun). See `pages/kfc-ackee.html` for the model.

---

## 8. Production notes

1. **Swap the inline shield for the asset.** Both HTML files embed the shield as a
   data URI in the `--shield` variable so they preview on their own. For the live
   site, place `assets/shield.png` at `/assets/shield.png` and replace that one line:
   ```css
   --shield: url("/assets/shield.png");
   ```
   That single change updates the nav, hero, and footer at once.
2. **Favicon:** `<link rel="icon" type="image/png" href="/assets/favicon.png">`.
3. **Responsive:** breakpoints at **1024px** and **640px** (already in the CSS).
4. **No browser storage** is used or needed.

---

## 9. Keep one source of truth

- Brand name **always** "Kwik Fat Cut" in full — never "KFC".
- Primary call-to-action wording: **"Begin Free"** → links to `foods-hub.html`
  and `learn.html`. *(A separate draft used "Start Free" — please pick one;
  this spec uses "Begin Free.")*
- **No** App Store / Google Play buttons. Future app = "App coming soon" only.
- Hero subtitle: *"free education platform grounded in education before instruction."*
- Voice: calm, warm, direct — no diet / coaching / transformation pitches.

---

## 10. Build list

**Home (`index.html`)** section order:
Hero → Core Declaration → Mission (We row. You steer.) → The Problem (4 questions)
→ Pull quote → Why Free → Body Identity → What You'll Find Here → Begin Free →
Social Strip → Footer.

**Hubs:** `foods-hub.html`, `learn.html`.

**Foods Hub articles:** Ackee *(done — see this kit)*, Sweet Potato, Garlic,
Jamaican Foods A–Z, Ancient Oral Wisdom, Blood Cleansing Herbs; coming soon:
Ancestral Grains, Plants as Medicine, Legumes & Longevity, Fermentation,
Seasonal/Local Eating, Ital & Rastafari philosophy.

---

*We row. You steer. — A suh wi stay 🌿*
