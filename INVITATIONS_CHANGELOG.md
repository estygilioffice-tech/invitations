# Invitations changelog

## 2026-10-11 · first version
Created:
- `editor.html`, `engine.js`, `templates.js`, `index.html`, `README.md`, `CLAUDE.md`, `.nojekyll`
- `bg/chateau.jpg`, `bg/como.jpg`, `bg/jerusalem.jpg`, `bg/tuscany.jpg` (540×960 previews)
- `brand/logo.png`

Catalog: 4 event types (wedding, barbat, birthday, brit), 8 styles (4 live, 4 waiting for backgrounds).
Checks: 40/40 pass (10 style × background pairs, 4 states each).
Modified: none (new repository). Shopix: nothing saved yet.
To undo: delete the repository or revert this commit.

## 2026-10-11 · opening verse and בס״ד
Modified:
- `templates.js`: every event type gets an "opening verse or line" field with ready verses (wedding: עוד ישמע, אני לדודי, שימני כחותם, מצאתי את שאהבה נפשי; bar/bat and brit: זה היום עשה ה׳ and more) plus free text, and a בס״ד option for Hebrew. Opening line may take 3 lines. Jerusalem text zone 54%→56% wide, bottom 53%→56%.
- `engine.js`: draws בס״ד above the text; the whole block may shrink to 60% (was 70%) before asking the customer to shorten.
- `editor.html`: verse picker (chips + own text) and a בס״ד checkbox.
Checks: 40/40 pass. To undo: revert this commit.

## 2026-11-29 · pilot: 22 new backgrounds, 11 styles
Created (540×960 previews only; the 2160×3840 MASTER files stay private on Gili's computer):
- `bg/wed-classic-gold.jpg`, `bg/wed-classic-vellum.jpg`, `bg/wed-floral-roses.jpg`, `bg/wed-floral-hydrangea.jpg`, `bg/wed-arch-desert.jpg`
- `bg/bm-jlm-walls.jpg`, `bg/bm-jlm-alley.jpg`, `bg/bm-festive-gold.jpg`, `bg/bm-festive-navy.jpg`, `bg/bm-festive-blush.jpg`
- `bg/bd-sunset-vineyard.jpg`, `bg/bd-sunset-table.jpg`, `bg/bd-glam-cheers.jpg`, `bg/bd-glam-sparkle.jpg`, `bg/bd-kids-circus.jpg`, `bg/bd-kids-balloons.jpg`
- `bg/br-soft-sky-{blue,pink}.jpg`, `bg/br-pastel-balloons-{blue,pink}.jpg`, `bg/br-trad-pomegranate-{blue,pink}.jpg`

Chosen from the 52 Codex backgrounds. Left out: WED_003 magnolia and WED_004 terracotta arch (full wedding text does not fit without touching the flowers / tree), BD_002 under-the-sea (fish resemble a known animated character), and the weaker or busier ones.

Modified:
- `templates.js`: 22 backgrounds with text zones; new styles wed-classic, wed-floral, wed-arch, bm-festive, bd-glam, br-tradition; bm-jerusalem, bd-sunset, bd-kids, br-soft, br-pastel now use their own backgrounds (no more "demo" / "soon"). wed-minimal and bm-modern slots replaced by wed-classic and bm-festive. Fonts from the approved list only. New font stacks: David Libre, Heebo, Rubik, Suez One, Secular One, Bodoni Moda.
- `engine.js`: a background may carry its own colors (blue / pink versions); the soft veil may take a color; the preview watermark is light on dark styles.
- `editor.html`: loads the new font families.
- wed-watercolor is unchanged.

Checks: 104/104 pass (26 style × background pairs, 4 states each: Hebrew, English, long names, empty optional fields). Contrast 4.98–10.8:1.
To undo: revert this commit.
