# P.A.W.S. Agents Hub — build kit

Everything the builder needs to build the **P.A.W.S. Agents Hub**: the one-paste prompt, the 35 brand assets, the optional alternates, and the P.A.W.S. Brand Kit for reference.

## How to use this repo

1. This repository is **public** — give the builder its URL: https://github.com/IronLung1610/paws-agents-hub (no GitHub login needed to read it).
2. Tell the builder: "Read README.md and docs/ASSETS.md in this repository, then build the app described in prompt/PAWS_AGENT_HUB_PROMPT.md". Then paste the prompt from **`prompt/PAWS_AGENT_HUB_PROMPT.md`** as the build instruction.
3. The prompt already names this repo and points to the files: the assets are in `assets/core/` and `assets/icons/` (`assets/optional/` for alternates) and the Brand Kit documents are in `brand/`. `docs/ASSETS.md` says which file is used where.

## Folder layout

```
README.md                  this file
prompt/
  PAWS_AGENT_HUB_PROMPT.md            the lean one-paste prompt — paste this one
  optional/
    PAWS_AGENT_HUB_PROMPT_DETAILED.md longer detailed version of the same spec (reference only)
docs/
  ASSETS.md                           every asset file and where it is used
assets/
  core/      5 files                  logo, app icons, favicon, pattern tile
  icons/     30 files                 brand-matched interface icons
  optional/  6 files                  alternate logos, 1024 icon, pattern background
brand/       7 files                  P.A.W.S. Brand Kit for reference
```

## Locked brand rules — do not change

- **Name**: P.A.W.S. = Pet Awareness & Wellbeing System. Always **Wellbeing**, never "Wellness". App title: **P.A.W.S. Agents Hub**. No tagline.
- **Colours only**:
  - Teal Pulse `#0E8A9D` — primary
  - Deep Slate `#162A34` — text
  - Clinical Mist `#F4F7F8` — page
  - Crisp White `#FFFFFF` — cards
  - Signal Emerald `#22A884` — ok
  - Warm Amber `#F0A83C` — pending
- **Fonts**: Sora (headings), Manrope (body), JetBrains Mono (data/code).
- **Light theme only.** Calm plain English. No big blue headers, no gradients.
- **Reuse the files in this repo** for the logo, favicon, app icons, pattern and interface icons — never redraw or generate replacements.

Where the documents differ, the **26 December 2026 colour lock** (`brand/PAWS-Colour-Codes-2026-12-26.pdf`) is authoritative for colours and fonts. It supersedes the older *Complete Brand Identity Guide & Templates* (which names Plus Jakarta Sans / Inter) and the Base44 HSL blue tokens in *Unified Brand Kit V2.0*.

## Prompt

- `prompt/PAWS_AGENT_HUB_PROMPT.md` — **the prompt to paste** into the builder (lean, one paste).
- `prompt/optional/PAWS_AGENT_HUB_PROMPT_DETAILED.md` — the earlier, longer version of the same build spec, kept for reference; do not paste both.

## Assets

`docs/ASSETS.md` lists every file with its purpose:

- `assets/core/` (5): `PAWS_Primary_Logo_Light.svg`, `PAWS_Icon_192x192.png`, `PAWS_Icon_512x512.png`, `favicon.ico`, `PAWS_Brand_Pattern_Tile.png`
- `assets/icons/` (30): brand-matched 252×252 PNGs, named `PAWS_Icon_Pack{1-4}_{NN}_{slug}_BrandMatched.png`
- `assets/optional/` (6): horizontal and alternate logos, stacked logo, 1024×1024 icon, light pattern background

## Brand Kit — reference only

The prompt already carries the locked palette and fonts; these documents are for reference.

| File | What it is |
|---|---|
| `brand/00_READ_FIRST_NAMED_BRAND_KIT_POLICY.pdf` | Policy (23 Dec 2026): use the FINAL Unified Brand Kit V2.0 for every P.A.W.S. task. |
| `brand/P.A.W.S. - FINAL Unified Brand Kit V2.0 - 2026-12-22.pdf` | Canonical brand specification (approved 22 Dec 2026). Its Base44 HSL tokens (blue primary) are overridden by the 26 Dec hex palette. |
| `brand/P.A.W.S. Complete Brand Identity Guide & Templates.pdf` | Older identity guide and templates; its fonts (Plus Jakarta Sans / Inter) are superseded by Sora / Manrope / JetBrains Mono. |
| `brand/PAWS-Colour-Codes-2026-12-26.pdf` | Locked palette and fonts — authority for colour. |
| `brand/PAWS_Colour_Font_Specimen.html` | Colour and font specimen sheet (open in a browser). |
| `brand/PAWS_Canva_Brand_Kit_2026-12-26.pdf` | Canva brand kit export. |
| `brand/P.A.W.S - BRAND IDENTITY SYSTEM - LOGO & ICON SPECIFICATIONS.jpg` | Logo and icon usage specifications. |

## Not in this repo

The full 200-icon Brand-Matched pack and the wider brand folder stay in the private P.A.W.S. Google Drive (https://drive.google.com/drive/folders/1h_KBbTeD2l2_s8o3C6njoR80v7iu5mMy). The 35 files here are the ones the hub build uses.
