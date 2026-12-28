# Vespera

> **“Even the quietest night deserves a dramatic stage.”**

Couture condensed display typeface featuring pinstripe inline stems, elongated diamond accents, 13° fashion italic, and 12 styles (Light–Heavy).

[![Live Preview](https://img.shields.io/badge/Live%20Preview-Try%20Vespera-9A6E22?style=for-the-badge)](https://krish-cs.github.io/Krish-Type-Foundry/#vespera)

> **Live Preview:** Try **Vespera** live in your browser (custom typing, weights 300–900, italics, bullets, punctuation, glyph map & embed codes) → **[https://krish-cs.github.io/Krish-Type-Foundry/#vespera](https://krish-cs.github.io/Krish-Type-Foundry/#vespera)**

![Vespera — Model & Specimen Card](preview.png)

## Quick Stats

| Property | Value |
| :--- | :--- |
| **Family Name** | `Vespera` |
| **Collection** | Signature Collection · Vol. 01 |
| **Classification** | Couture Pinstripe Inline Display |
| **Styles** | **12** (6 weights: `300`–`900` × Upright & Italic) |
| **Glyphs** | **229** (`228` mapped Unicode codepoints) |
| **Units Per Em (UPM)** | `1000` |
| **Ascender / Descender** | `768` / `-208` |
| **Formats Included** | `OTF` · `TTF` · `WOFF2` |
| **Encoding** | Unicode (UTF-8) — see [`encoding.json`](encoding.json) |
| **License** | SIL Open Font License 1.1 |

## Design Highlights

- Dramatic pinstripe inline stems cut through condensed luxury proportions
- Elongated diamond diacritics and punctuation geometry
- 6 weights (Light 300 to Heavy 900) plus a sleek 13° fashion italic
- 199 mapped Unicode glyphs including Euro (`€`), smart quotes, and Latin-1 accents

---

## Character Set & Unicode Encoding

| Category | Characters |
| :--- | :--- |
| **Uppercase** | `ABCDEFGHIJKLMNOPQRSTUVWXYZ` |
| **Lowercase** | `abcdefghijklmnopqrstuvwxyz` |
| **Digits** | `0123456789` |
| **Currency** | <code>$¢£¤¥€₹</code> |
| **Punctuation & Symbols** | <code>!"#%&amp;'()*+,-./:;&lt;=&gt;?@[\]^_`{&#124;}~¡§«¶·»¿‐‑–—‘’‚“”„†‡•…‰′″‹›</code> |
| **Extended Latin** | <code>ÀÁÂÃÄÅÆÇÈÉÊËÌÍÎÏÐÑÒÓÔÕÖØÙÚÛÜÝÞßàáâãäåæçèéêëìíîïðñòóôõöøùúûüýþÿŒœŞşŠšŸŽžƒ</code> |

### CSS `unicode-range` Encoding

```css
unicode-range: U+0020-007E, U+00A0-00FF, U+0152-0153, U+015E-0161, U+0178, U+017D-017E, U+0192, U+02C6, U+02DC, U+2009, U+2010-2011, U+2013-2014, U+2018-201A, U+201C-201E, U+2020-2022, U+2026, U+202F-2030, U+2032-2033, U+2039-203A, U+20AC, U+20B9, U+2122, U+2212;
```

> Full machine-readable codepoint map (`U+XXXX` → glyph name) is stored in [`encoding.json`](encoding.json).

---

## Embed / Encode Codes

### 1. Instant CDN Embed (HTML `<link>`)

Paste this into your `<head>`:

```html
<meta charset="UTF-8">
<link rel="preload" href="https://cdn.jsdelivr.net/gh/Krish-CS/Vespera@main/WOFF2/Vespera-Regular.woff2" as="font" type="font/woff2" crossorigin>
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/Krish-CS/Vespera@main/css/vespera.css">
```

### 2. CSS `@font-face` (Self-Hosted or Direct CDN)

```css
/* Full 12-style family stylesheet */
@import url('https://cdn.jsdelivr.net/gh/Krish-CS/Vespera@main/css/vespera.css');

/* Or declare Regular & Italic directly */
@font-face {
  font-family: 'Vespera';
  src: url('https://cdn.jsdelivr.net/gh/Krish-CS/Vespera@main/WOFF2/Vespera-Regular.woff2') format('woff2'),
       url('https://cdn.jsdelivr.net/gh/Krish-CS/Vespera@main/OTF/Vespera-Regular.otf') format('opentype'),
       url('https://cdn.jsdelivr.net/gh/Krish-CS/Vespera@main/TTF/Vespera-Regular.ttf') format('truetype');
  font-weight: 400;
  font-style: normal;
  font-display: swap;
}

@font-face {
  font-family: 'Vespera';
  src: url('https://cdn.jsdelivr.net/gh/Krish-CS/Vespera@main/WOFF2/Vespera-Italic.woff2') format('woff2'),
       url('https://cdn.jsdelivr.net/gh/Krish-CS/Vespera@main/OTF/Vespera-Italic.otf') format('opentype'),
       url('https://cdn.jsdelivr.net/gh/Krish-CS/Vespera@main/TTF/Vespera-Italic.ttf') format('truetype');
  font-weight: 400;
  font-style: italic;
  font-display: swap;
}
```

### 3. Apply in CSS

```css
body {
  font-family: 'Vespera', sans-serif;
  font-weight: 400;
}

h1 {
  font-family: 'Vespera', sans-serif;
  font-weight: 700;
}

em {
  font-style: italic;
}
```

### 4. React / Next.js Usage

```jsx
// In app/layout.jsx or index.html, link the stylesheet:
// <link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/Krish-CS/Vespera@main/css/vespera.css" />

export default function Hero() {
  return (
    <h1 style={{ fontFamily: "'Vespera', sans-serif", fontWeight: 600 }}>
      Vespera
    </h1>
  );
}
```

---

## How to Install & Use

### Desktop Installation
- **Windows:** Open the `TTF/` or `OTF/` folder → select all `.ttf` (or `.otf`) files → right-click → **Install for all users** (or double-click each file and click **Install**).
- **macOS:** Select all files in `OTF/` or `TTF/` → double-click to open **Font Book** → click **Install Font**.
- **Linux:** Copy the files to `~/.local/share/fonts/` and run `fc-cache -f -v`.

### Design Tools (Figma, Canva, Photoshop, Illustrator)
- After installing locally, restart the app and search for **`Vespera`** in the font picker.
- For **Canva**, upload the `OTF/` or `TTF/` files under **Brand → Fonts → Upload a font**.

### Local Web Testing
Open [`specimen.html`](specimen.html) in a browser (via any local server such as `python -m http.server`) to live-type and preview all 12 weights and italics.

---

## Available Styles & Files

| Style | Weight | Posture | Downloads |
| :--- | :---: | :---: | :--- |
| **Light** | `300` | `normal` | [OTF](OTF/Vespera-Light.otf) · [TTF](TTF/Vespera-Light.ttf) · [WOFF2](WOFF2/Vespera-Light.woff2) |
| **Light Italic** | `300` | `italic` | [OTF](OTF/Vespera-LightItalic.otf) · [TTF](TTF/Vespera-LightItalic.ttf) · [WOFF2](WOFF2/Vespera-LightItalic.woff2) |
| **Regular** | `400` | `normal` | [OTF](OTF/Vespera-Regular.otf) · [TTF](TTF/Vespera-Regular.ttf) · [WOFF2](WOFF2/Vespera-Regular.woff2) |
| **Italic** | `400` | `italic` | [OTF](OTF/Vespera-Italic.otf) · [TTF](TTF/Vespera-Italic.ttf) · [WOFF2](WOFF2/Vespera-Italic.woff2) |
| **Medium** | `500` | `normal` | [OTF](OTF/Vespera-Medium.otf) · [TTF](TTF/Vespera-Medium.ttf) · [WOFF2](WOFF2/Vespera-Medium.woff2) |
| **Medium Italic** | `500` | `italic` | [OTF](OTF/Vespera-MediumItalic.otf) · [TTF](TTF/Vespera-MediumItalic.ttf) · [WOFF2](WOFF2/Vespera-MediumItalic.woff2) |
| **SemiBold** | `600` | `normal` | [OTF](OTF/Vespera-SemiBold.otf) · [TTF](TTF/Vespera-SemiBold.ttf) · [WOFF2](WOFF2/Vespera-SemiBold.woff2) |
| **SemiBold Italic** | `600` | `italic` | [OTF](OTF/Vespera-SemiBoldItalic.otf) · [TTF](TTF/Vespera-SemiBoldItalic.ttf) · [WOFF2](WOFF2/Vespera-SemiBoldItalic.woff2) |
| **Bold** | `700` | `normal` | [OTF](OTF/Vespera-Bold.otf) · [TTF](TTF/Vespera-Bold.ttf) · [WOFF2](WOFF2/Vespera-Bold.woff2) |
| **Bold Italic** | `700` | `italic` | [OTF](OTF/Vespera-BoldItalic.otf) · [TTF](TTF/Vespera-BoldItalic.ttf) · [WOFF2](WOFF2/Vespera-BoldItalic.woff2) |
| **Heavy** | `900` | `normal` | [OTF](OTF/Vespera-Heavy.otf) · [TTF](TTF/Vespera-Heavy.ttf) · [WOFF2](WOFF2/Vespera-Heavy.woff2) |
| **Heavy Italic** | `900` | `italic` | [OTF](OTF/Vespera-HeavyItalic.otf) · [TTF](TTF/Vespera-HeavyItalic.ttf) · [WOFF2](WOFF2/Vespera-HeavyItalic.woff2) |

## Repository Structure

```text
Vespera/
├── OTF/                 # 12 OpenType CFF font files (best for print & design apps)
├── TTF/                 # 12 TrueType font files (best for Windows & Office)
├── WOFF2/               # 12 compressed webfont files (best for websites)
├── css/
│   └── vespera.css
├── encoding.json        # Full Unicode codepoint & glyph map
├── preview.png          # Specimen / model card image
├── specimen.html        # Interactive live-type preview page
├── LICENSE              # SIL Open Font License 1.1
└── README.md
```

## License

Released under the **SIL Open Font License 1.1** — see [`LICENSE`](LICENSE).  
Designed & crafted by **Krishkanth** (`@Krish-CS`) · 2026.
