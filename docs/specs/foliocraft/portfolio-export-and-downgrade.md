# Foliocraft spec — Full portfolio export and downgrade behaviour

- **Status:** Draft spec (not implemented). Implementation needs the Foliocraft product codebase, which is not in this repository.
- **Task:** `t_20261104T023002Z_foliocraft_4_claude`
- **Source finding:** `f_20261104T023002Z_foliocraft_4_claude` — a third-party guide says Squarespace, Wix, Format and Readymag do not keep a portfolio live on the user's own domain after they stop paying, and their exports are partial ([Fast Web](https://www.fast-web.es/en/blog/portfolio-what-happens-when-you-stop-paying), retrieved 2026-11-04, confidence: medium). This is one source and was not re-verified for this spec; check each competitor's own terms before making any public comparison.
- **Tier decision (proposed):** Static-site export is premium. Anyone can always download their own original content, and a user who was premium can still run the full export during grace and retention, because an export you lose when you stop paying is not portability.
- **Approval:** Writing this spec needs no approval. Deploying it, changing plan terms or pricing, emailing users, and enabling any automatic deletion all need owner approval.

## Problem
A creator puts years of work and their own domain into a portfolio. They cannot tell in advance what happens when they stop paying, and a partial export means rebuilding from scratch. That makes paying feel risky.

## User
A creator on, or considering, the paid plan who wants to know they can leave with a working site and will not lose content without warning.

## Journeys
**Export**
1. The user opens **Settings → Export** and picks **Full site** (premium) or **My content** (everyone).
2. Foliocraft builds a ZIP in the background from the last *published* version, or from the draft if the user chooses it.
3. The user gets a private download link valid for 7 days, and a report listing anything that could not be included.

**Downgrade**
1. Before the user confirms cancelling, they see the exact end date, which of their own features change, and an **Export first** button.
2. Cancelling takes effect at the end of the paid period. A failed payment enters the same states through `grace`.
3. The site moves through the states below. Resubscribing before deletion restores the previous setup.

## Export contents
| Item | My content | Full site |
|------|:---:|:---:|
| `content.json` (pages, projects, text, settings; versioned schema) | yes | yes |
| Original uploaded media at original resolution | yes | yes |
| `export-report.json` (included counts, omissions and reasons) | yes | yes |
| Static HTML/CSS/JS for every public page, relative links | – | yes |
| `sitemap.xml`, page titles, descriptions and alt text | – | yes |
| `README.txt` with hosting and domain steps | – | yes |

- **Portable:** pages work on any static host with no request to Foliocraft servers.
- **Honest limits:** contact forms, third-party embeds and fonts whose licence forbids redistribution cannot be fully portable. Forms become a `mailto:` link only if the user supplied a public email (otherwise removed), fonts fall back to a system font, embeds remain as links. Each is listed in the report.
- **Never exported:** passwords, tokens, billing data, visitor or form-submission personal data, or anything from another portfolio. Password-protected pages are left out of the static site unless the user explicitly opts in after a warning that the copy will be unprotected.

## Downgrade states (durations are proposals)
| State | When | Public site | Editing | Export |
|-------|------|-------------|---------|--------|
| `active` | Paid | Custom domain, all features | Full | Both |
| `cancelling` | Cancelled, period not over | Unchanged | Full | Both |
| `grace` | Payment failed, 14 days | Unchanged | Full | Both |
| `retained` | Period or grace ended, 90 days | Foliocraft subdomain; custom domain redirects there while the user's DNS still points to us; premium sections hidden, not deleted | Free-plan features; premium sections read-only | Both |
| `free` | After `retained` | Subdomain, free-plan features | Free-plan features | My content |

- `cancelling` → `retained`; `grace` → `active` if paid, else `retained`; `retained`/`free` → `active` on resubscribing.
- Content over free-plan limits is **hidden, never deleted**, on entering `free`. The user chooses what stays visible; the default is the most recently updated items. No automatic deletion exists in the MVP.
- A domain the user registered elsewhere stays theirs. Foliocraft never blocks its removal or transfer.
- Notices go out on entering each state, and 14 and 3 days before `retained` ends. They state dates and effects with no pressure wording.

## Data model (proposed)
```ts
type PlanState = 'active' | 'cancelling' | 'grace' | 'retained' | 'free';

interface PlanStatus {
  accountId: string;
  state: PlanState;
  stateEndsAt?: string;    // absent for active and free
  history: { from: PlanState; to: PlanState; at: string; reason: string }[];
}

interface ExportJob {
  id: string;
  portfolioId: string;     // a job reads one portfolio only
  requestedBy: string;     // must own the portfolio
  kind: 'content' | 'full_site';
  source: 'published' | 'draft';
  status: 'queued' | 'running' | 'completed' | 'completed_with_omissions' | 'failed';
  attempts: number;        // max 3
  downloadExpiresAt?: string;
  omissions: { item: string; reason: string }[];
  error?: string;          // real error when failed
}
```

## In scope (MVP)
- Both export kinds, background jobs (one running per portfolio, 3 attempts), private expiring links, omission report.
- Plan states and transitions with audit history, pre-cancel summary, notices.

## Out of scope (later)
- Re-importing an export, scheduled backups, export to a named competitor's format.
- Keeping a custom domain live for free indefinitely.
- Automatic deletion of inactive content; refunds and pricing changes.

## Acceptance criteria
1. A full-site ZIP served from a plain static server renders every public page with no broken internal links and no requests to Foliocraft hosts.
2. Every original upload in the portfolio is byte-identical in the ZIP, or is listed in `omissions` with a reason.
3. Any omission sets `completed_with_omissions`; the UI never shows it as a plain success.
4. A free user who was never premium can run **My content**, and sees an upgrade notice for **Full site**.
5. A user in `grace` or `retained` can run a full-site export.
6. Password-protected pages are absent from a default full-site export.
7. A user cannot start or download an export of a portfolio they do not own, and an expired link fails.
8. The pre-cancel screen shows the end date and effects before cancellation is confirmed, and cancelling never requires contacting support.
9. With a test clock, each transition happens at the stated time and is written to `history`.
10. Moving to `free` with content over the limit deletes nothing; resubscribing makes all of it visible again.
11. After 3 failed attempts a job is `failed` with the real error and a retry button.

## UX notes (for the UX spec)
- Export states: none yet, queued, running, completed, completed with omissions, failed, link expired.
- Plan state is a dismissible banner with the date in text, not colour alone; "Cancel plan" and "Keep plan" get equal prominence.
- Mobile: the pre-cancel summary is a single-column list.

## Open questions for the owner
- Where does the Foliocraft product code live, so this can be implemented as a PR?
- Are 14 days' grace and 90 days' retention acceptable given hosting cost?
- What are the free-plan limits? They are not defined in this repository.
