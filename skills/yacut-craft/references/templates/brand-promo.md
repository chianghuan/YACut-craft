# Industry Template: Brand & Product Promo (品牌/产品宣传片)

Best for product launches, SaaS/app demos, hardware showcases, commercials, and hero brand films where **clear value proposition, visual polish, brand consistency, and a decisive CTA** drive conversion.

---

## 1. Deliverable Spec
- **Aspect Ratio**: `16:9` (`1920x1080` / `3840x2160`) for web hero / launch keynotes / YouTube; `9:16` (`1080x1920`) for paid social ads (use 3-Zone Framing if adapting horizontal hero footage to vertical).
- **FPS**: `24 fps` (cinematic brand film) or `30 / 60 fps` (crisp UI/software & hardware product demos).
- **Typical Duration**: `15–30 s` (performance ad / teaser) or `45–90 s` (launch film / product overview).
- **Loudness Target**: `-14 LUFS` (web/social), True Peak `<= -1.0 dBTP`.

---

## 2. Structure & Pacing Breakdown (Problem → Solution → Proof → CTA)

| Section | Time Share | Editorial Goal & Execution |
| :--- | :--- | :--- |
| **1. Hook / Tension (开篇悬念)** | `0 – 3 s` | Open on the real-world tension, an iconic product silhouette, or a bold 1-line benefit statement—**never** waste the first 3 seconds on a slow spinning company logo. |
| **2. Product Reveal (核心亮相)** | `3 – 10 s` | Introduce the product/brand cleanly with a hero shot (`2–3.5 s`) and crisp product name + one-sentence positioning. |
| **3. Feature / Benefit Arc (卖点递进)** | `10 – 75%` | Present **at most 3 core pillars** (more than 3 blurs retention). For each pillar: show the product in action (`2–4 s`) + concise 2–5 word callout title in a clean safe zone. Escalate pacing slightly across pillars. |
| **4. Social Proof / Impact (信任背书)** | `75% – 88%` | Optional quick proof beat (real user result, key metric, or wide lifestyle payoff shot). |
| **5. Hero End Card & CTA (收尾转化)** | Final `4–6 s` | Clean brand lockup + **single clear CTA** (e.g., URL, QR/handle, or "Try Free Today"). Hold steady for at least `2.5–3.5 s` so viewers can actually read and act on it. |

---

## 3. Framing, Typography & Brand Discipline
- **Hero Subject Protection**: Never obscure the product, UI screen, or spokesperson's face with callout badges or subtitles. Place text in negative space or structured safe bands.
- **Strict Brand Palette**:
  - **1 primary neutral** (`#FFFFFFFF` on dark or `#111111FF` on light) + **1 exact brand accent color** (never invent unrelated neon accents).
  - Consistent font weight hierarchy: bold short headline (`3–6 words max`) + lighter sub-label only when strictly needed.
- **UI / Screen-Recording Clarity**:
  - When showing software interfaces, avoid zooming past `1.8x` on 1080p recordings (text turns fuzzy). If highlighting a small UI control, record/crop from high-res source or use a clean framed callout box.
- **Motion Polish**:
  - Every title/callout uses `ease_out` (`250–400 ms`) on entrance and `ease_in` (`200–300 ms`) on exit.
  - Fade feature callouts out **before** cutting or transitioning to the next pillar so graphics never collide.

---

## 4. Cut Grammar & Transitions
- **Precision Hard Cuts & Action Cuts**: Cut cleanly on product reveals, UI interactions, and musical downbeats.
- **Restrained Transitions**: Use `cross_dissolve` (`300–500 ms`) for lifestyle/mood shifts or clean wipe/reveal transitions **only** when motivated by brand visual language. Never mix 4 different transition styles in one promo.
- **Color Consistency**: Unify footage across shots (neutral white balance, clean highlight roll-off, proper Log/HDR conversion) so the entire film feels shot by one team for one brand.

---

## 5. Audio & Sound Design
- **Voiceover + Music Balance**:
  - Crisp, confident voiceover (`-14 LUFS` target) with clean `40–80 ms` breath spacing and `20 ms` micro-fades.
  - Modern, cohesive BGM ducked cleanly to **`-24` to `-28 dB`** under voiceover, lifting to **`-14` to `-16 dB`** during visual reveals and the final end card.
- **Tactile Micro-SFX**: Subtle, high-taste sound design (soft click on UI button, gentle low-pass swell into the hero reveal) at `-18` to `-24 dB`. Never use loud, cheesy stock-explosion or cartoon boing effects.

---

## 6. Genre-Specific Anti-Patterns (Avoid)
- ❌ Opening with a 4-second silent logo animation (viewers swipe away before the product appears).
- ❌ Cramming 7 bullet points or paragraph-length sentences onto a 3-second shot.
- ❌ Flashing the final CTA / URL for only `0.8 s` so nobody can read it.
- ❌ Stacking glow filters, heavy outlines, and flashy `.yafx` transitions over clean product photography.

---

## 7. Edit Script Skeleton & Checkpoints

| # | Timeline `[start, end)` ms | Asset | Source `in` ms | Framing | Beat / Purpose | Overlay & Transition |
|---|---|---|---|---|---|---|
| 1 | `0 – 3000` | `hook_tension.mp4` | `1500` | `1.0x` | Hook: visual tension + 4-word headline (`300–2600 ms`) | Hard cut on beat |
| 2 | `3000 – 7500` | `product_hero.mp4` | `2000` | `1.0x` | Hero reveal: product silhouette → clear view | Product name (`ease_out`); hard cut |
| 3 | `7500 – 13000` | `feature_1.mp4` | `500` | `1.0x` | Pillar 1 demo in action | Clean negative-space callout; hard cut |
| 4 | `13000 – 18500` | `feature_2.mp4` | `3200` | `1.0x` | Pillar 2 demo in action | Clean negative-space callout; hard cut |
| 5 | `18500 – 24000` | `lifestyle_payoff.mp4` | `4000` | `1.0x` | Emotional / user payoff shot | `cross_dissolve` 450ms to end card |
| 6 | `24000 – 29000` | `end_card_bg.mp4` | `0` | `1.0x` | Brand lockup + single CTA (held `3.5 s` steady) | BGM resolves & fades `1200 ms` |

**Step 6 Checkpoints**:
1. `1500 ms` — Hook headline contrast, brand palette accuracy, and safe-zone margin.
2. `5000 ms` — Hero product readability (unobstructed, sharp, accurate color/exposure).
3. `10500 ms` — Feature callout placement vs. product/UI focal area (no overlap, crisp text).
4. `26500 ms` — Final CTA end card legibility, alignment, and hold duration.
