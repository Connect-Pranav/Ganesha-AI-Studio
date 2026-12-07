# Foliocraft spec — AI answer visibility check (premium)

- **Status:** Draft spec (not implemented). Implementation needs the Foliocraft product codebase, which is not in this repository.
- **Task:** `t_20261027T022703Z_foliocraft_6_claude`
- **Source finding:** `f_20261027T022703Z_foliocraft_4_claude` — Webflow's MCP server is usable from the Gemini app and exposes SEO/accessibility audits plus analytics on how AI systems cite a site; martech launches the same month centre on AI-search visibility ([CMSWire](https://www.cmswire.com/the-wire/webflow-and-google-gemini-announce-new-agentic-integration/), [MarTech](https://martech.org/the-latest-ai-powered-martech-news-and-releases/), retrieved 2026-10-27, confidence: medium).
- **Tier decision:** Premium (paid plan). Each check costs real model/API calls, so it is not offered on the free plan.
- **Approval:** Writing this spec needs no approval. Choosing and paying for an AI provider, and deploying the feature, both need owner approval. No provider is assumed to be available: the provider, endpoint, model ID and terms of use must be verified before build (CLAUDE.md rule 11).
- **Related:** Complements the SEO health check spec (`t_20261026T023211Z_foliocraft_6_claude`, PR #4), which covers classic search indexability. This spec covers only AI-generated answers.

## Problem
Recruiters and clients increasingly ask an AI assistant ("who is a good motion designer in Pune?", "what has <name> built?") instead of a search engine. A creator has no way to know whether those answers mention or link to their Foliocraft portfolio, or whether they describe them correctly.

## User
A creator on a paid plan with a published portfolio who wants to know if AI answers about their name or specialty cite their portfolio, and what they could change to be cited more often.

## Journey
1. The user opens **Settings → Search visibility → AI answers**.
2. Foliocraft proposes up to 5 prompts from the portfolio (e.g. "<display name> portfolio", "<specialty> designer in <city>"). The user edits, removes or adds prompts (max 5). Nothing runs yet.
3. The screen shows which provider(s) will be queried and how many checks remain in this month's allowance. The user clicks **Run check**.
4. Foliocraft sends each prompt to each enabled provider once and stores the raw answer and any cited URLs.
5. The report shows, per prompt and provider: **Cited** (a portfolio URL appears in citations), **Mentioned** (name appears, no portfolio link), or **Not found**, plus the answer excerpt and cited sources.
6. Each result offers neutral, draft-only suggestions (e.g. "Add your city to your About page", "Your project pages have no descriptions") that link to the editor field. Nothing is published automatically.
7. The user can re-run later; past runs are kept so they can compare.

## Detection rules
| Result | Rule |
|--------|------|
| `cited` | A returned citation/source URL resolves to the portfolio's primary domain or Foliocraft subdomain (after normalising `www`, scheme and trailing slash). |
| `mentioned` | No citation matches, but the answer text contains the portfolio's display name (case-insensitive, exact phrase). |
| `not_found` | Neither of the above. |
| `unavailable` | The provider returned an error, refused, timed out, or returned no citations field; shown as unavailable, never as `not_found`. |

AI answers vary between runs. The report must say so plainly and show the run date; it must not present a single run as a stable ranking or a score.

## Data model (proposed)
```ts
type AiVisibilityResult = 'cited' | 'mentioned' | 'not_found' | 'unavailable';

interface AiVisibilityPrompt {
  id: string;
  text: string;            // user-approved, max 200 chars
  source: 'suggested' | 'user';
}

interface AiVisibilityAnswer {
  promptId: string;
  provider: string;        // configured provider ID, e.g. "provider_a"
  model: string;           // exact model ID used, recorded for audit
  result: AiVisibilityResult;
  excerpt?: string;        // up to 500 chars of the answer
  citedUrls: string[];
  error?: string;          // real provider error text when unavailable
}

interface AiVisibilityRun {
  id: string;
  portfolioId: string;     // runs never cross portfolios
  startedAt: string;
  finishedAt?: string;
  status: 'running' | 'completed' | 'partial' | 'failed';
  prompts: AiVisibilityPrompt[];
  answers: AiVisibilityAnswer[];
  callsUsed: number;       // counted against the monthly allowance
}
```
`partial` means at least one answer is `unavailable`; the UI says which.

## Provider integration
- Providers are configured server-side only; keys live in environment variables or a secret manager, never in frontend code.
- Only providers whose API returns source citations and whose terms allow this use are eligible. Verification is an implementation prerequisite, not an assumption.
- Each call: one attempt plus at most one retry on timeout/5xx, 30 s timeout, no retry on 4xx.
- Per-portfolio monthly allowance (proposed: 20 calls) and a global daily cap; when either is reached, **Run check** is disabled with the reason shown.
- Prompts are sent without any portfolio content or user personal data beyond what the user typed into the prompt.

## In scope (MVP)
- Up to 5 user-approved prompts per run, one or more configured providers.
- `cited` / `mentioned` / `not_found` / `unavailable` per prompt and provider, with excerpt and cited URLs.
- Draft-only, rule-based suggestions linking to editor fields (reusing SEO health check field refs where available).
- History of the last 10 runs per portfolio.
- Usage allowance, caps and audit log (provider, model, timestamp, calls used).

## Out of scope (later)
- Scheduled/automatic runs and alerts.
- Scores, rankings or competitor comparisons.
- Automatic content rewriting to "optimise" for AI answers.
- Scraping consumer AI chat apps (only official APIs with permitted terms).
- Free-tier access.

## Acceptance criteria
1. On a paid plan, a run with 3 prompts and 1 provider stores 3 answers and `callsUsed` equals 3 (plus retries, if any, counted separately in the audit log).
2. An answer whose citations include the portfolio domain (with or without `www`/trailing slash) is `cited`.
3. An answer naming the user but citing other sites is `mentioned`.
4. A provider error or timeout yields `unavailable` with the real error text, the run status is `partial`, and it is never shown as `not_found`.
5. No call is made until the user clicks **Run check**; suggested prompts alone trigger nothing.
6. When the monthly allowance is used up, **Run check** is disabled and no call is sent.
7. Suggestions change only the draft; the published site is unchanged until the user republishes.
8. A run for one portfolio can never read prompts or results of another portfolio (isolation test).
9. Provider keys never appear in client bundles or responses (checked in build output).
10. The report shows the run date and a note that AI answers vary between runs; no numeric score is displayed.
11. On the free plan the feature shows an upgrade notice and makes no provider calls.

## UX notes (for the UX spec)
- States: never run, editing prompts, running (per prompt progress), completed, partial, failed, allowance used up, free-plan upsell.
- Result conveyed by text and icon, not colour alone.
- Mobile: one card per prompt with provider results stacked.

## Open questions for the owner
- Where does the Foliocraft product code live, so this can be implemented as a PR?
- Which AI provider(s), if any, should be evaluated and budgeted for this? (Needs approval before any paid API use.)
- Is 20 calls per month per portfolio an acceptable allowance for the premium plan's margin?
