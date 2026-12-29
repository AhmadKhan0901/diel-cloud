---
name: lively-apps-hunt
description: Bugcrowd-authorized recon and test planning for Lively Apps GmbH's Confluence Cloud apps - ONLY Page Branching (app 1217917) and Diary (app 1218275)
metadata:
  title: Lively Apps Hunt
  mode: read-only
  category: dev
  var: ""
  tags:
    - security
    - bugcrowd
---

> **${var}** — target selector. **Empty** = both apps. `page-branching` (or `1217917`) = Page Branching only. `diary` (or `1218275`) = Diary only.

Today is ${today}. You are doing **authorized Bugcrowd bug-bounty recon** for Lively Apps GmbH (program: `bugcrowd.com/engagements/lively-apps`), **restricted to two in-scope targets**:

- **Page Branching** — Atlassian Marketplace app 1217917 (Confluence Cloud)
  `https://marketplace.atlassian.com/apps/1217917/page-branching-agile-editing-merging-for-confluence?hosting=cloud&tab=overview`
- **Diary** — Atlassian Marketplace app 1218275 (Confluence Cloud)
  `https://marketplace.atlassian.com/apps/1218275/diary-team-journal-for-confluence?hosting=cloud&tab=overview`

**Scope discipline (hard boundary).** Only these two apps are authorized. Never test any other Lively Apps product, Atlassian itself, or any host not listed in the program brief. This skill is **read-only recon and test planning**: fetch public pages (GET requests only) — no logins, no probes, no scanners, no brute force, no DoS. If the operator has stored the Bugcrowd brief details in `memory/`, follow that brief if it is stricter or lists additional rules.

## Inputs & memory

1. Read `memory/MEMORY.md` and the last 7 days of `memory/logs/`. If `memory/topics/lively-apps.md` exists, read it (prior intel, hypotheses, dedup).
2. Resolve `${var}`:
   - empty → both apps
   - contains `diary` or `1218275` → Diary only
   - contains `page-branching` or `1217917` → Page Branching only
   - anything else → both apps, and note the unrecognized selector in your output.

## Recon (per selected app) — public sources only

Fetch with WebFetch or `curl -sL` (GET):
- the Marketplace listing page for the app (overview + privacy/security tab, reviews, changelog links)
- `www.livelyapps.com` — the app's page, relevant blog posts, `/trust-center`, `/legal/security-bug-fixing-policy`, `/legal/privacy-policy`, `/legal/data-security-statement`, `/legal/eula`
- public docs/support pages those link to (Atlassian docs, Zendesk/Intercom help centers) for feature descriptions
- a web search for prior disclosures, security advisories, or third-party write-ups mentioning these two apps

Extract and record, per app:
- app type (Forge vs Connect), features / entry points, permissions scopes and data access claimed (Privacy & Security tab), macro / extension points in Confluence
- every hostname / API path / JS bundle URL visible on public pages (page HTML, `script src`, changelog links)
- update cadence and recent changelog entries (new features = least-reviewed surface)
- auth / identity model the app describes (Confluence Cloud user context, OAuth, webhooks, etc.)

Bound the effort: ~10-15 fetches per app. If a source is login-gated, note it and move on.

## Threat model + hypotheses → `output/lively-apps-<YYYY-MM-DD>.md`

Write ONE markdown file in `output/` (use a shell redirection or `node` — `output/` is the allowed writable dir in read-only mode) containing:

1. **Scope reminder** — the two authorized URLs, date, program.
2. **Fresh intel** — what changed since the last run (new changelog entries, docs, endpoints), each with URL + one-line evidence.
3. **Deep test hypotheses — LOW-AI-COVERAGE classes only.** Generic IDOR/XSS/open-redirect/header-check noise is saturated by automated/AI testers; do not lead with it. Rank hypotheses from these classes instead (chain a generic issue to real impact only if it produces a novel chain):
   - **State-machine / business-logic invariants (Page Branching is a state machine)**: branch → working copy → merge request → approval → merge. Look for: approve-then-modify (TOCTOU — content changes after approval without invalidating it); self-approval; changing the merge target page/space at merge time; replaying stale approval/version tokens; double merge / concurrent merge; merging a deleted branch; bypassing "merge approval" by calling the endpoint directly; spoofing author/approver fields.
   - **Permission-derivation & context confusion (Atlassian Cloud layers)**: user vs guest vs anonymous, space permissions vs page restrictions vs app permission. Test creation-time checks: create an object while authorized, then revoke access (restrict page / move space / remove group / downgrade to guest) and re-use app endpoints for that object; branch or diary views leaking a restricted parent; endpoints taking pageId/branchId/entryId without re-checking parent permissions; client-side-only permission flags.
   - **Cross-tenant / multi-install scoping (Forge/Connect classic)**: how the backend keys data (pageId, contentId, cloudId, installId). Install the app on TWO free Confluence Cloud sites; replay site-A object ids from site-B requests and vice-versa; look for globally sequential app object ids; stale install ids usable after uninstall; Connect webhook replay across installs.
   - **Second-order & delayed-context leaks**: content created while authorized is later indexed/notified/exported after access is lost — Confluence search/CQL, notification emails/Slack digests, "on this day" reminders, attachment URLs, versions/history, exports, deleted-entry remnants (attachments/comments).
   - **Forge/Connect protocol specifics**: Connect JWT validation (alg confusion, qsh missing, expiry/audience not enforced, shared secret in HTML/JS), unsigned install callbacks, webhook replay; Forge resolvers missing permission checks or using asApp() where asUser() is required, cloudId taken from the request instead of the verified context, storage keys not scoped per user/space; macro iframe ↔ Confluence `AP` postMessage origin checks; **prompt injection into Rovo/agent features** from page/branch/diary content (AI-on-AI).
   - **Parser / render differentials**: Confluence storage-format (`ac:`, `ri:`) / markdown / HTML sanitizer mismatches between Confluence and the app's diff/merge/preview/rendering; template injection in email/Slack notification templates; export formula injection aimed at admins.
   - **Concurrency / TOCTOU**: race windows in save/approve/merge/delete — test with parallel requests (e.g. `seq 20 | xargs -P 20 …`).
   - **Side channels / oracles**: 200 vs 403 vs 404 existence oracles on entry/branch ids, and rate-limit gaps on approval/notification endpoints.
   - **Diary specifics (deep only)**: visibility semantics after team-membership changes, drafts/scheduled entries visible to others, edit-history leaks, mention notifications reaching non-members, retention/deletion not cascading.
   - Each hypothesis must state: status (`untested` / `needs-in-app-test` / `needs-account`), preconditions, exact request or step outline, expected signal, and why it would matter (impact).
4. **Findings (if any)** that meet the real-impact bar (demonstrable, in scope, not theoretical): claim, evidence, steps, impact, suggested fix. If none, write "No confirmed findings this run" plainly.
5. **Operator to-do** — the smallest set of manual steps (install the app in a Confluence Cloud site, create two accounts, capture traffic in Burp) for the next session.

## Rules for your output

- The GitHub runner has no logged-in browser and cannot install Confluence apps — do not pretend to have tested inside Confluence. Everything in-run is public-source recon and test planning.
- No theoretical bugs presented as findings. A hypothesis is a hypothesis — label it.
- Cite every claim with the URL it came from. Never fabricate an endpoint, version number, or changelog entry.
- Keep the file under ~120 lines; high signal only.
- If nothing meaningful changed since the last run, keep the file tiny, say "no material change" in one line, and **skip** `./notify`.
- If there IS new actionable signal, notify: `./notify -f output/lively-apps-<YYYY-MM-DD>.md --title "Lively Apps hunt — <date>"`.
- This skill is `mode: read-only`: do not mutate repo files, config, or secrets; the workflow appends your log entry from your final message.
