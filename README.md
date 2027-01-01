# Figma Tokens Generator (W3C DTCG)

A **single-file, zero-build** design token editor that generates W3C DTCG–compliant JSON ready to drop into Figma Variables — complete with a live mini-page preview, 12 brand presets, and web style extraction.

- **Live App**: https://tokens.kevinx.cc
- **GitHub Pages Mirror**: https://designer-kevinxie.github.io/figma-tokens-generator/
- **Local Use**: Open `index.html` directly in any modern browser — no install or build step required.

## Features

- **Token Editor**: 31 built-in default tokens across `color`, `radius`, `spacing`, and `font` (`family`, `size`, `line-height`, `letter-spacing`). Edit group, name, type, and value inline with dot-nested groups (e.g., `color.brand`), native color picker ↔ Hex sync, search, group filters, add/duplicate/delete/undo, and automatic `localStorage` persistence.
- **Live Mini-Page Component Preview**: Real-time specimen wired to isolated `--pv-*` variables — navbar (with ellipsis-safe truncation for long brand names), hero, badges, product card, form controls, footer, type scale showing `Font · Size / Line-Height / Letter-Spacing` (including a Japanese CJK sample row), click-to-copy color swatches, spacing ruler, and radius previews.
- **12 One-Click Brand Presets**: `Default` plus 12 curated presets — Nike, Apple, Linear, Vercel, Stripe, Notion, Airbnb, Spotify, Figma, Shopify, Starbucks, and Saint Laurent — sourced from [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) (MIT).
- **Extract from Any Website (3 Pathways)**:
  1. **URL Extraction API**: Enter a URL to extract styles via `POST https://tokens.kevinx.cc/api/extract`.
  2. **Bookmarklet**: Zero-network, read-only DOM & stylesheet sampler that copies `DESIGN.md` to your clipboard and opens the editor with `#extract=` data.
  3. **Paste HTML / CSS**: Paste page HTML or CSS directly inside the Import dialog.
- **Import & Export**: Lossless round-trip for **W3C DTCG JSON** (`figma-tokens.json`, pretty or minified, copy or download) and **`DESIGN.md`** (YAML frontmatter + Markdown tables), plus HTML/CSS file or paste import (replace or append).
- **Live Font Preview (Google Fonts)**: Debounced loading via Google Fonts (`display=swap`), transparent open-source substitutes for proprietary brand fonts, and automatic system-font fallback when offline or unavailable.
- **Bilingual UI (EN Default + 中文 Toggle)**: Defaults to English with a header `EN / 中文` switcher persisted in `localStorage` (`figma-tokens-generator:lang`).

## Quick Start

### Use Online or Locally

Visit [https://tokens.kevinx.cc](https://tokens.kevinx.cc) (or the [GitHub Pages mirror](https://designer-kevinxie.github.io/figma-tokens-generator/)), or open `index.html` directly from this repository.

### Install the Bookmarklet

1. Click **Extract from URL** in the top bar.
2. Drag the bookmarklet link onto your browser's bookmarks bar (or click **Copy script** and save it as a new bookmark's URL).
3. Visit any webpage and click the bookmark to sample its styles, copy its `DESIGN.md`, and launch the live preview here.

### Import into Figma

1. Edit tokens, apply a brand preset, or extract from a website.
2. Click **Download .json** to save `figma-tokens.json`.
3. In Figma, open the **Variables** panel and drag and drop `figma-tokens.json` directly into it (or use the panel's import action / Tokens Studio). Colors, dimensions, unitless line-heights (`number`), and letter-spacing strings (`em`) map cleanly into your collection.

## Extraction Algorithm Overview

Both the bookmarklet and HTML/CSS paste importer share the same `extractPaletteAndTitle()` logic (kept in sync with the backend API):

- **CSS variable intent first**: Reads semantic custom properties (e.g., `--color-button`, `--color-primary`, `--color-background`, `--buttons-radius`, `--media-radius`, `--font-body-line-height`, `--letter-spacing-*`) before falling back to frequency analysis. Supports hex, bare RGB triplets (`50,55,73`), `var()` expansion, and safe `calc()`/`min()`/`max()` math.
- **Rare vivid color guard**: Vivid colors (`chroma >= 40`) appearing `<= 2` times (such as cart badges or notification dots) are excluded from becoming `accent`; high-frequency button/link colors are preferred.
- **Sharp-corner–aware radius**: Treats `0` (`0`, `0px`, `0rem`) as a valid radius, filters out pills/circles (`>= 100px`, `50%`, `100%`), and returns `0` when sharp corners are the majority.
- **Near-duplicate deduplication**: Merges RGB colors within `Δ <= 3` per channel while protecting subtle `bg` vs `bg-sub` differences.
- **Line-height & letter-spacing normalization**: Converts unitless multipliers, `%`, `px`, `rem`, and `font` shorthands into unitless `line-height` and `em` `letter-spacing`, bucketed into title / body / label roles with clean fallbacks (`1.3 / 1.8` and `0em / 0.02em / 0.12em`), plus HTML entity decoding and 40-character title cleanup.

See [DESIGN.md — Section 11: Extraction Algorithm](./DESIGN.md#11-提取算法) for the full specification and `dimba.net` regression case.

## Deployment & Sync

| Target | URL | How It Updates |
| :--- | :--- | :--- |
| **Primary Site (VPS)** | https://tokens.kevinx.cc | Static `index.html` served by **nginx**, auto-synced from `origin/main` every **15 minutes** via `git pull`. |
| **Mirror (GitHub Pages)** | https://designer-kevinxie.github.io/figma-tokens-generator/ | Auto-deployed directly from `main` on every push (~1 min). |
| **Extraction API** | `https://tokens.kevinx.cc/api/extract` | Deployed independently on the VPS. |

After making local edits, push to `main`:

```bash
git push origin main
```

GitHub Pages updates automatically within about a minute, and the VPS pulls the updated static site on the next 15-minute cycle. To sync the VPS immediately, run `git pull --ff-only` inside the VPS web root.

## Technical Notes

- **Architecture**: Single-file `index.html` with vanilla HTML, CSS, and JavaScript — no build tools, no bundler, no runtime npm dependencies (Google Fonts are fetched on demand only for live font preview).
- **Token Format**: W3C Design Tokens Community Group (DTCG) — `color`, `dimension`, `fontFamily`, `number` (unitless line-height multipliers for Figma Float compatibility), and `string` (`em` letter-spacing values). External `$type: "lineHeight"` / `"letterSpacing"` tokens are also accepted on import.

### Default Token Summary (31 Tokens)

| Group | Names | `$type` | Defaults |
| :--- | :--- | :--- | :--- |
| `color` | `bg`, `bg-sub`, `text`, `text-sub`, `line`, `accent`, `disabled` | `color` | `#FFFFFF`, `#F4F4F2`, `#111111`, `#6B6B6B`, `#E5E5E0`, `#FF4D00`, `#C9C9C4` |
| `radius` | `default`, `image` | `dimension` | `4px`, `8px` |
| `spacing` | `4`, `8`, `12`, `16`, `24`, `32`, `40`, `56`, `80` | `dimension` | `4px` – `80px` |
| `font` | `family-jp`, `family-en` | `fontFamily` | `Noto Sans JP`, `Inter` |
| `font` | `size-logo`, `size-product-name`, `size-price`, `size-body`, `size-small`, `size-button` | `dimension` | `20px`, `28px`, `24px`, `14px`, `12px`, `15px` |
| `font` | `line-height-title`, `line-height-body` | `number` | `1.3`, `1.8` |
| `font` | `letter-spacing-title`, `letter-spacing-body`, `letter-spacing-label` | `string` | `0em`, `0.02em`, `0.12em` |

### Sample DTCG Output

```json
{
  "color": {
    "accent": {
      "$type": "color",
      "$value": { "colorSpace": "srgb", "components": [1, 0.302, 0], "alpha": 1, "hex": "#FF4D00" }
    }
  },
  "radius": {
    "default": { "$type": "dimension", "$value": { "value": 4, "unit": "px" } }
  },
  "font": {
    "family-en": { "$type": "fontFamily", "$value": "Inter" },
    "line-height-body": { "$type": "number", "$value": 1.8 },
    "letter-spacing-label": { "$type": "string", "$value": "0.12em" }
  }
}
```

## License & Attribution

- Brand presets are curated from [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) (MIT License) for design reference only.
- All brand names, trademarks, and visual identities belong to their respective owners; no affiliation or endorsement is implied.
- Proprietary brand fonts are never bundled — the live preview maps them to open-source Google Fonts substitutes and notes the rendered font name.
