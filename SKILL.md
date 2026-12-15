---
name: editorial-deck
description: Create gallery-grade, high-impact PPT / Keynote / HTML slide decks fusing Apple minimalist spatial discipline with 4A full-bleed editorial tension. Enforces oversized typography, zero-card layouts, edge-to-edge photography, and strict word budgets. Use whenever designing pitch decks, product launches, brand credentials, executive keynotes, or redesigning cluttered slides.
---

# Editorial Deck · Apple Minimalism × 4A Full-Bleed Slide Skill

> High-end visual authority never comes from tiny labels, thin divider lines, icon circles, or nested cards. It comes from **overwhelming full-bleed imagery, unmistakable oversized typography, and disciplined pure-color space** that commands a room in one second.
>
> *Origin: Distilled from the Z/TZO (集之互动) Editorial Brand System v2.0, generalized for any brand.*

---

## 0. Brand Customization (Defaults)

Before generating slides, bind these variables to the user's brand (or keep the signature defaults):

| Variable | Default | Notes |
| :--- | :--- | :--- |
| `accent_color` | `#F05B26` *(Signal Orange)* | Single punchline color only. Swap to any single high-contrast brand accent if requested. |
| `light_canvas` | `#FFFFFF` *(Pure Gallery)* | Clean white for strategy, insights, and 50/50 editorial splits. |
| `dark_canvas` | `#111111` *(Space Obsidian)* | Deep charcoal-black for manifesto slides, metrics, and filmic visuals (`#000000` for seamless dark video/photo transitions). |
| `ink_primary` | `#1D1D1F` *(Apple Ink)* | Primary typography on light canvas (richer than pure `#000000`). |
| `ink_secondary` | `#4D4D4D` *(Graphite)* | Thin supporting lines on light canvas. |
| `ink_muted` | `#86868B` *(Muted Grey)* | Apple-style dim lead-in text paired with bright white/black punchlines. |
| `font_cjk` | `Noto Sans SC` / `Source Han Sans` | 100% free for commercial use (SIL OFL). Alternatives: `HarmonyOS Sans SC` or `MiSans` (pick one, never mix). |
| `font_latin` | `Inter` | Clean geometric sans with sharp `200 ExtraLight` and authoritative `700 Bold` tabular figures. |
| `brand_logo` | Optional | Never force a logo onto every slide. Pure visual showcase slides stay logo-free. If used, place a single transparent mark quietly in the bottom-right corner (`110–130px` on 1920×1080). |

---

## 1. The Four Non-Negotiable Red Lines (Instant Veto)

Any slide violating **even one** of the four rules below must be rewritten before delivery:

1. **No tiny text or micro-descriptions**: Never use body copy or grey sub-descriptions below `22pt` (on a `1920×1080` canvas). All narrative copy and bullet phrases must be `≥ 24pt`. Never hang three lines of small grey explanation beneath a large headline.
2. **Zero UI clutter & micro-chrome**: Eliminate top eyebrow tags (e.g., `02 / SOLUTION`), persistent footer bars, repeated slogans, slide numbers (`01 / 08`), tiny colored numbers (`01 02 03`), pill badges, and decorative horizontal rules.
3. **Zero "box inside a box"**: `0` nested cards, `0` bordered frames, `0` rounded icon badges, `0` drop-shadow containers. Build hierarchy strictly through **whitespace, scale, weight, and luminance contrast**.
4. **100% full-bleed imagery**: Every photograph must touch the canvas edges edge-to-edge. Single photos bleed to 3 or 4 edges; multi-image showcases use **0px-gap seamless full-bleed collages**. Never float a photo inside black margins or white frames.

---

## 2. Color Discipline (De-Fragmenting the Accent Color)

- **Allowed uses of `accent_color` (`#F05B26`)**:
  - Full-sentence punchline headlines (`≥ 56pt`)
  - Monumental hero figures (`≥ 96pt`)
  - Rare full-bleed transition color bands paired with oversized ultra-thin white type
- **Strictly forbidden**:
  - Fragmenting the accent color into tiny eyebrows, small list numbers, colored pills, multi-color charts, or thin accent lines.

---

## 3. Three-Tier Oversized Typography System (`1920 × 1080`)

Do **not** use `12pt–18pt` text tiers. Limit every deck to three unmistakable scales:

| Tier | Size (`1920×1080`) | Weight Strategy | Line Height / Tracking | Role |
| :--- | :--- | :--- | :--- | :--- |
| **L1 · Monumental Display** | **`84 – 132 pt`** | `ExtraLight (200)` or `Bold (700)`, or mixed-weight in one sentence | `1.08 – 1.18` / `-0.02em` | Absolute visual protagonist spanning 45%–75% of the frame (cover, chapter opener, hero metric). |
| **L2 · Editorial Headline** | **`56 – 78 pt`** | `Bold (700)` or `Light (300)`; punchline clause in `accent_color` | `1.15 – 1.25` / `-0.02em` | Core insight or thesis on split/manifesto slides; typography itself is the graphic. |
| **L3 · Airy Large Narrative** | **`24 – 36 pt`** | `ExtraLight (200)` or `Light (300)` | `1.55 – 1.75` / `0` | Replaces traditional small body text. Large enough to read effortlessly, thin enough to breathe like poetry. |

> **Hard floor**: `≥ 22pt` everywhere (except rare unavoidable photo credits at `16–18pt`). **Cut half the words to keep type huge — never shrink type to fit more words.**

### Three Signature Typography Grammars

#### Grammar 1 · Single-Sentence Weight Contrast (Zero Borders, Strong Rhythm)
Inside a `76–96pt` headline, set only the anchor words to `Bold (700)` while keeping the rest `ExtraLight (200)`. Pair with 3–4 short `26–32pt ExtraLight` lines beside it — no bullets, no numbers, no sub-paragraphs.

```text
  **AI**重构内容                电影级 AIGC 创意直出
  **增长**规模复制              全员内容自动化生产网络
                                合规审核后本人真实发布
```

#### Grammar 2 · Quiet Setup → Heavy + Accent Punchline (Insight Powerhouse)
One half full-bleed image, the other half open pure canvas with only two text blocks:
1. Top: 1–2 calm lines in `26–30pt ExtraLight` (`#4D4D4D`) stating the reality.
2. Bottom: `64–76pt Bold` redefining the problem in `#1D1D1F` + `accent_color`.

```text
  员工号人人都有，
  却常卡在没人发、怕违规、被限流。

  不是多开账号
  而是把一线员工                ← 68pt Bold (#F05B26)
  变成品牌内容网络              ← 68pt Bold (#F05B26)
```

#### Grammar 3 · Apple Luminance-Fade Statement (Complex Thesis Without Small Text)
When explaining a nuanced strategy in 2–3 clauses, keep the entire sentence at `34–42pt Light/Medium`: set context clauses in `#86868B` (Muted Grey) and shift key conclusions directly into `#1D1D1F` (on white), `#FFFFFF` (on dark), or `accent_color`.

---

## 4. Word Budgets & Four Official Full-Bleed Layouts

### Area & Copy Budgets

| Slide Type | Image Area | Pure Whitespace | Copy Ceiling | Visual Impression |
| :--- | :---: | :---: | :---: | :--- |
| **Cover / Chapter Opener** | `100%` full-bleed | `≥ 40%` clean area inside photo | **≤ 15 CJK chars** (or ≤ 8 English words) | Cinema opening title |
| **Insight / Story Split** | `45% – 55%` (3-edge bleed) | `≥ 45%` on text side | **≤ 45 CJK chars** | Luxury art-book spread |
| **Pure Typography / Metrics** | `0%` (`#FFFFFF` or `#111111`) | `≥ 55%` | **≤ 50 CJK chars** | Apple keynote conviction |
| **Multi-Case / Matrix Showcase** | `70% – 100%` (0px seamless) | Clean display overlay | **≤ 25–40 CJK chars** | Work speaks for itself |

### The Four Layouts (0 Frames · 0 Nesting · 0 Floating Margins)

```text
[ A. Full-Bleed Hero ]   [ B. 50/50 Edge Split ]  [ C. 0px Seamless Collage ] [ D. Dual-Band Bleed ]
+-------------------+    +---------+---------+    +------+------+------+      +-------------------+
|                   |    |         |/////////|    |//////|//////|//////|      |///////////////////|
|  100% Full-Bleed  |    | Huge    |//Photo//|    |//P1//|//P2//|//P3//|      |/// Upper Bleed ///|
|                   |    | Display |//3-Edge/|    |//////|//////|//////|      +-------------------+
| Oversized Display |    | Light   |//Bleed//|    | Oversized Display  |      | Huge Punchline    |
+-------------------+    +---------+---------+    +------+------+------+      +-------------------+
```

- **Layout A · 100% Full-Bleed Cinematic**: One editorial photograph touching all 4 edges. Oversized display type floats over a quiet natural dark/clean region; if needed, add an invisible subtle linear scrim — **never** put text inside a translucent box.
- **Layout B · 50/50 Edge-to-Edge Split**: One side (`45%–55%`) is a single crisp photograph bleeding flush to top, bottom, and outer edge (zero border, zero radius, zero shadow). The opposite side is pure `#FFFFFF` or `#111111` with generous whitespace.
- **Layout C · 0px Seamless Multi-Image Collage**: Eliminate "postage-stamp" grids. Images touch edge-to-edge with `0px` gap and bleed to the canvas edges:
  - *3-Column Full-Bleed Triptych*: three 9:16 vertical editorial photos spanning 100% width & height with oversized white display typography anchored cleanly at the bottom.
  - *Half-Screen 2×2 Grid* or *1 Large + 3 Small Asymmetric Bleed*: 50% canvas seamlessly tiled, 50% pure white/black typography.
- **Layout D · Dual-Band Full-Bleed**: Top `55%–60%` full-bleed wide visual; bottom `40%–45%` solid color band (`#111111`, `#FFFFFF`, or rare `accent_color`) carrying 1–2 lines of `60–84pt` display type.

---

## 5. Photography, Metrics & Logo Wall Standards

1. **Tactile Realism Over Generic Sci-Fi**:
   - Prefer natural-light human portraits, physical product macro textures (glass, brushed metal, fabric, stone), real architectural spaces, and cohesive campaign stills.
   - Avoid glowing blue cyber grids, floating neon particles, stock abstract 3D waves, or blurred photo backgrounds with sharp inset photos on top.
2. **Intentional Negative Space & Tone Cohesion**:
   - Every full-bleed image behind text must have a calm, uncluttered luminance zone.
   - Multi-image collages (Layout C) must match in lighting mood, grain, and color grading.
3. **Metrics & Logo Walls**:
   - **Metrics**: Max `1–3` monumental numbers per slide (`96–140pt Inter SemiBold/Bold`, `tabular-nums`) with **one** `24–28pt ExtraLight` line beneath each. Zero KPI cards, zero radar charts, zero rainbow bars.
   - **Logo Walls**: Monochrome white (on dark) or graphite (on light), optically centered — never placed inside white rectangular tiles.

---

## 6. Execution Workflow for Agents

When asked to build or redesign a deck using this skill:

1. **Cut Copy First**: Condense raw source documents by 60%–80% before choosing layouts. Each slide carries **one single thesis**.
2. **Compose Pacing**: Alternate dark (`#111111`), light (`#FFFFFF`), and full-bleed photo slides so consecutive pages feel like a curated keynote rhythm.
3. **Generate / Source Clean Visuals**: Never embed text inside generated images. Render crisp vector typography in HTML/CSS, Keynote, or PPTX on top of pure full-bleed visuals.
4. **Run the 5-Second Self-Check** on every slide before finalizing:
   - **Scale**: From two meters away, does the display title visually dominate (`64–130pt`)?
   - **Purity**: Are all `< 22pt` micro-descriptions, eyebrow tags, small colored numbers, and footers gone?
   - **Zero Boxes**: Are there `0` nested cards, `0` pill badges, `0` icon circles, and minimal/zero divider lines?
   - **Full Bleed**: Does every single image flush-bleed to the canvas edge (or 0px-gap seamlessly with neighbors)?
   - **Restraint**: Is the canvas strictly monochrome + one disciplined accent color with generous breathing room?
