# Foliocraft spec — premium portfolio themes aligned to 2027 web design trends

- **Status:** Draft spec (not implemented). Implementation needs the Foliocraft product codebase, which is not in this repository.
- **Task:** `t_20261216T115559Z_foliocraft_2`
- **Source finding:** `f_20261216T115505Z_foliocraft_2` (Gemini engine, confidence medium). Its only evidence is a Google News redirect. The underlying article was checked on 2026-12-28: [Designmodo — Top Web Design Trends for 2027](https://designmodo.com/web-design-trends/) by Andrian Valeanu and Nataly Birch, published 25 Nov 2026, updated 22 Dec 2026. The trend list below is taken from that page's section headings; the summaries are ours. Designmodo is one editorial source, not market data: nothing here claims these trends are measured adoption.
- **Related open tasks (not duplicated here):** bento-grid section component (`t_20261219T052452Z_foliocraft_4`), type-led minimalist theme with semantic headers (`t_20261218T053648Z_foliocraft_9`), audit of text baked into images (`t_20261217T022520Z_foliocraft_6_claude`), accessible swipe carousel (`t_20261225T022433Z_foliocraft_6_claude`). This spec defines the premium theme *set* and the rules every theme in it must meet; those tasks define individual components it can reuse.
- **Tier decision (proposed):** the themes below are Premium. Every theme, free or premium, must still meet the baseline rules in "Rules for every theme".
- **Approval:** Writing this spec needs no approval. Commissioning paid fonts, illustrations or 3D assets, shipping the themes, and setting their tier all need owner approval (CLAUDE.md rule 9).

## Problem
Foliocraft's premium themes are a reason to upgrade. If they look dated next to rival builders, they stop being one. Trend-chasing has a cost, though: heavy effects hurt load time, accessibility and how well search engines and AI assistants can read a portfolio. Owners need themes that look current and still load fast, stay readable and keep their content in real HTML.

## Trends considered (Designmodo, 2027)
| # | Trend (Designmodo heading) | Use in Foliocraft premium themes |
|---|---|---|
| 1 | Websites designed for AI search and AI agents | **Rule for all themes:** real text headings, one `h1`, structured project metadata (below). |
| 2 | Mobile-first design and Core Web Vitals | **Rule for all themes:** mobile-first layouts and a performance budget. |
| 3 | Ethical, sustainable and accessible design | **Rule for all themes:** WCAG 2.2 AA target, no third-party trackers in the theme, light page weight. |
| 4 | Meaningful interactions | Optional micro-interactions, off under reduced motion. |
| 5 | Glass, depth and tactile interfaces | Theme **"Lumen"** (below), with readability guardrails. |
| 6 | Expressive typography and bento layouts | Themes **"Monotype Story"** and **"Grid Studio"** (below). |
| 7 | Playful, entertaining websites | Theme **"Playroom"** (below), as a later phase. |
| 8 | AI-powered web projects | Out of scope here; covered by other Foliocraft AI tasks. |
| 9 | Complex, striking hero areas | A shared hero pattern (below), text always live HTML. |
| 10 | Spatial web, VR and AR | Out of scope for MVP; at most a later optional 3D model block. |

## Proposed theme set
Names are working names; final naming needs owner approval.

1. **Monotype Story** (trend 6, typography). Type-led layout: large display headline, generous whitespace, project list as text. Reuses the type-led theme task's work. Images are secondary and lazy-loaded.
2. **Grid Studio** (trend 6, bento). Home page is a bento grid of mixed tiles: featured project, short bio, client logos, a stat or quote, contact. Uses the bento-grid component; collapses to a single column on mobile in source order.
3. **Lumen** (trend 5, glass and depth). Layered translucent panels over a soft background, with subtle depth. Guardrails: text on glass must keep AA contrast against the worst-case background behind it; `backdrop-filter` is an enhancement with a solid fallback; blur is off on low-power devices and under `prefers-reduced-transparency` where supported.
4. **Playroom** (trend 7, playful) — **phase 2.** Illustrated, animated accents for illustrators and motion designers. Ships only after the first three meet the budgets below in production.

Each theme offers a light and dark palette and lets the owner set one accent colour. The theme checks the accent against AA contrast and warns if it fails.

### Shared hero pattern (trend 9)
- Headline, one-line role, primary call to action (default "Get in touch") and an optional visual.
- The headline and role are live HTML text, never part of an image.
- The hero visual has explicit width and height so it causes no layout shift. Optional entrance animation runs once and is skipped under `prefers-reduced-motion`.

### Interactions (trend 4)
Allowed: hover and focus states on project cards, a subtle cursor accent on pointer devices, native CSS scroll-driven reveals and view transitions where the browser supports them. Not allowed: scroll-jacking, animations that delay content becoming readable, effects that only work with a mouse. Every effect has a no-motion fallback, and the owner can turn effects off per site.

## Rules for every theme
**Readable by people, search engines and AI assistants (trend 1)**
- Exactly one `h1` per page; headings in order; landmarks (`header`, `main`, `nav`, `footer`).
- Project pages expose title, role, year, client (if public) and summary as text, and as `CreativeWork` structured data (JSON-LD) generated from the owner's content.
- No key text in images. Every content image needs alt text or an explicit "decorative" mark.

**Mobile-first and fast (trend 2)**
- Designed at 360 px wide first, then scaled up.
- Targets at the 75th percentile on mobile, using Google's published "good" thresholds for Core Web Vitals: LCP ≤ 2.5 s, INP ≤ 200 ms, CLS ≤ 0.1. Re-check these thresholds against Google's current documentation before build.
- Theme budget, excluding the owner's own images: ≤ 100 KB compressed JS and ≤ 50 KB compressed CSS on first load (proposed; to be confirmed with real measurements). At most two web-font families, subset, `font-display: swap`.
- Images served responsive (`srcset`) in modern formats; below-the-fold images lazy-loaded.

**Accessible and responsible (trend 3)**
- WCAG 2.2 AA target: contrast, visible focus, keyboard reachability, touch targets, `prefers-reduced-motion`.
- No analytics, ads or third-party trackers bundled in the theme. Any embed the owner adds (video, map) loads only after a click.
- Fonts and illustrations must be licensed for use on customer sites; licences are recorded per asset. Paid licences need owner approval.

## Data model (proposed)
```ts
interface PremiumTheme {
  id: 'monotype_story' | 'grid_studio' | 'lumen' | 'playroom';
  tier: 'premium';
  phase: 1 | 2;
  palettes: { light: ThemePalette; dark: ThemePalette };
  fonts: { family: string; licenceRef: string }[];   // at most 2
  effects: { motion: boolean; glass: boolean };        // owner-toggleable defaults
  budgets: { jsKb: number; cssKb: number };            // checked in CI
}

interface ThemePalette { background: string; surface: string; text: string; accent: string }

interface SiteThemeSettings {
  portfolioId: string;
  themeId: PremiumTheme['id'];
  mode: 'light' | 'dark' | 'system';
  accent?: string;                // validated for AA contrast before save
  effectsEnabled: boolean;
}
```

## In scope (MVP)
- Monotype Story, Grid Studio and Lumen, each with light/dark palettes, the shared hero, home, project and contact pages.
- Theme switching without content loss: switching themes never edits or deletes the owner's content.
- A CI check per theme: budget sizes, Lighthouse accessibility and performance runs on a demo portfolio clearly labelled as demo data, and an automated heading/landmark check.

## Out of scope
- Playroom (phase 2), AR/VR and 3D blocks, AI-generated layouts or copy.
- Selling or listing themes in any outside marketplace.

## Acceptance criteria
1. Each MVP theme renders the demo portfolio with one `h1`, ordered headings and all landmarks; the automated check passes.
2. No hero or project title text is rendered as an image in any theme.
3. Each theme stays within its JS and CSS budgets in CI; a budget breach fails the build.
4. On the labelled demo portfolio, lab measurements on a mid-range mobile profile meet LCP ≤ 2.5 s and CLS ≤ 0.1; INP is confirmed with field data after launch, not claimed from lab runs.
5. Automated accessibility checks report no AA failures; a manual keyboard-only pass completes the home → project → contact journey.
6. With `prefers-reduced-motion: reduce`, no entrance, scroll or cursor animation runs.
7. Lumen text keeps ≥ 4.5:1 contrast (≥ 3:1 for large text) in both palettes, including with `backdrop-filter` unsupported.
8. Choosing an accent colour that fails AA contrast shows a warning and a suggested accessible alternative.
9. Project pages output valid `CreativeWork` JSON-LD built only from the owner's own content.
10. Switching between any two themes and back leaves every page's content unchanged.
11. A free-plan site cannot apply a premium theme; downgrading keeps content and falls back to a free theme after a clear notice.
12. Every font and illustration in a shipped theme has a recorded licence allowing use on customer sites.

## Open questions
- Should premium themes be one bundle or individually unlockable?
- Is a 100 KB JS / 50 KB CSS budget realistic for Lumen? Needs a prototype measurement.
- Do we need Playroom at all, or does Grid Studio with illustrated tiles cover illustrators?
- Which competitors' premium themes should we compare against before launch? Any public comparison needs fresh, sourced evidence.
