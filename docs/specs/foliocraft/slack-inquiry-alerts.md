# Foliocraft spec — Slack alerts for portfolio contact-form submissions

- **Status:** Draft spec (not implemented). Implementation needs the Foliocraft product codebase, which is not in this repository.
- **Task:** `t_20261212T145501Z_foliocraft_8`
- **Source finding:** `f_20261209T022905Z_foliocraft_4_claude`. The finding record is no longer in `public/agent-data/research.json`; the task reason says "Webflow launched Slack alerts for form submissions." A search on 2026-12-21 found Webflow's own Slack integration page and a Webflow blog post on sending form leads to Slack ([Webflow — Slack integration](https://webflow.com/integrations/slack), [Webflow blog — How to send Webflow form leads straight into Slack](https://webflow.com/blog/build-automated-lead-notification-workflows)), plus many third-party Zapier/IFTTT recipes. Whether Webflow's alerts are native or rely on an automation tool, and when they launched, was not confirmed. Re-check before any public comparison.
- **Related:** the contact form itself, the proposed inquiry intake form (`t_20261217T022520Z_foliocraft_4_claude`) and the unified inbox (`t_20261219T023016Z_foliocraft_5_claude`). This spec covers only notifying the owner in Slack; the submission stays stored in Foliocraft either way.
- **Tier decision (proposed):** Premium, alongside other lead tools. Email notification of submissions stays available on every plan.
- **Approval:** Writing this spec needs no approval. Registering a Slack app, publishing it to the Slack Marketplace, deploying the feature, and setting its tier all need owner approval. Slack's current API terms, OAuth scopes and rate limits must be verified against Slack's own documentation before build (CLAUDE.md rule 11); nothing here assumes them beyond the general shape of an OAuth install and an incoming webhook.

## Problem
Freelancers live in Slack, not in a portfolio dashboard. A client inquiry that sits unread for a day may go to someone else. Email alerts get buried. Owners want a short ping in a channel they already watch, without setting up a third-party automation.

## Users
- **Owner:** a premium Foliocraft creator who receives inquiries through their portfolio contact form.
- **Visitor:** the person submitting the form. They never see or interact with Slack.

## Journeys
**Connect**
1. **Settings → Notifications → Slack** → **Connect Slack**. Off by default.
2. Slack's OAuth screen asks the owner to pick a workspace and one channel (incoming-webhook install). Foliocraft requests no other scope.
3. Back in Foliocraft the owner sees the workspace and channel names, chooses which forms trigger alerts (default: all contact forms on this portfolio), and the detail level (below).
4. **Send test alert** posts a clearly labelled test message. The connection is saved only after the owner confirms the test arrived (or skips with an explicit choice).

**Receive**
1. A visitor submits the form. The submission is saved first; the Slack post happens afterwards and never blocks or fails the visitor's submission.
2. The channel gets one message: portfolio name, form name, sender name, a subject or first line, submission time, and an **Open in Foliocraft** link. The link requires the owner to be signed in.

**Disconnect**
1. **Disconnect** in Settings deletes the stored webhook URL and stops alerts immediately. The owner is told they can also remove the app from Slack's side.
2. If Slack reports the webhook revoked or the channel archived, Foliocraft marks the connection **Broken**, stops retrying, and emails the owner once.

## Message content and privacy
- **Detail level** (owner choice):
  - `minimal` (default): "New inquiry on <portfolio> from <first name>", time, link. No message body, no email address.
  - `summary`: adds the sender email and the first 280 characters of the message.
- Slack is a third party, so the settings page states plainly what will be copied into Slack at each level.
- Spam-flagged submissions are never posted. Honeypot or rate-limited submissions never trigger an alert.
- Visitor-written text is posted as plain text with Slack formatting escaped, so a submission cannot inject mentions (`@channel`), links that look like buttons, or formatting.
- Attachments are never forwarded; the message says "1 attachment — open in Foliocraft".

## Delivery rules
- Post asynchronously from a queue after the submission is committed.
- Bounded retries: up to 3 attempts with backoff (e.g. 1 min, 5 min, 30 min) on network errors and Slack 429/5xx, respecting any `Retry-After`. A 4xx that means revoked/invalid stops retries and marks the connection **Broken**.
- At most one alert per submission (idempotency key = submission ID).
- A per-portfolio cap (proposal: 100 alerts/hour) protects the owner's channel during a spam burst; excess submissions are summarised in one "N more inquiries" message.
- Every attempt is logged (status, HTTP code, time), visible to the owner as delivery history.

## Data model (proposed)
```ts
interface SlackConnection {
  portfolioId: string;
  status: 'connected' | 'broken' | 'disconnected';
  workspaceName: string;
  channelName: string;
  webhookUrlRef: string;          // reference to the secret store; the URL itself is never sent to the client
  formIds: string[] | 'all';
  detailLevel: 'minimal' | 'summary';
  connectedAt: string;
  lastDeliveryAt?: string;
}

interface SlackDeliveryLog {
  portfolioId: string;
  submissionId: string;
  attempt: number;                // 1..3
  at: string;
  result: 'sent' | 'retrying' | 'failed' | 'skipped_spam' | 'skipped_cap';
  httpStatus?: number;
  error?: string;                 // human-readable, no secrets
}
```

## Security and isolation
- The incoming-webhook URL is a credential: stored encrypted server-side (env/secret manager), never returned to the browser, never logged.
- Each portfolio has its own connection; one portfolio's submissions can never post to another portfolio's channel.
- The OAuth `state` parameter is bound to the signed-in owner and portfolio to prevent connection hijacking.
- Removing a portfolio or downgrading below the tier disables alerts and deletes the stored webhook.

## In scope (MVP)
One Slack channel per portfolio; contact-form submissions; minimal/summary detail; test alert; disconnect; broken-connection detection; delivery history.

## Out of scope (later)
Replying to the visitor from Slack; interactive buttons (mark read, archive); multiple channels or routing rules; Microsoft Teams or Discord; alerts for other events (comments, purchases); DM delivery.

## Acceptance criteria
1. Alerts are off by default; nothing is posted until the owner connects Slack and saves the connection.
2. A valid submission produces exactly one Slack message within 1 minute under normal conditions, even if the submit request is retried by the browser.
3. With `minimal`, the Slack message contains no message body and no email address (test with unique markers in both fields).
4. A submission containing `@channel`, `<!here>`, or Slack link syntax is posted as literal text and notifies no one.
5. Spam-flagged and honeypot submissions produce no Slack message.
6. If Slack is down, the visitor's submission still succeeds and is stored; Foliocraft retries at most 3 times, then logs `failed`.
7. A revoked webhook marks the connection `broken`, stops further attempts, and sends the owner one email.
8. **Disconnect** deletes the webhook reference; a following submission produces no Slack call.
9. The webhook URL never appears in client bundles, API responses or logs.
10. Two portfolios connected to different channels never cross-post (test with unique markers).
11. Downgrading below the tier disables alerts and deletes the webhook; email notifications keep working.

## UX notes
- Settings copy names the exact workspace and channel, and shows a preview of the message at the chosen detail level.
- A **Broken** connection shows a clear banner with a **Reconnect** action; no silent failure.
- Keyboard accessible; no pressure wording.

## Open questions for the owner
1. Premium only, or offer `minimal` alerts on the free plan as a lead-capture hook?
2. Build a Foliocraft Slack app (needs registration and, for the Marketplace, Slack review) or start with owner-pasted incoming-webhook URLs (simpler, weaker UX)?
3. Default detail level: `minimal` proposed for privacy.
4. Delivery-history retention: 30 days proposed.
5. Should this share one notifications layer with the planned unified inbox, so Teams/Discord can be added later without a second design?
