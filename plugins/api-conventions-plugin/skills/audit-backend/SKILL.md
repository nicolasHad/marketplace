---
name: audit-backend
description: Runs a full backend audit by dispatching the six specialist auditor subagents in parallel, then synthesizes their findings into one prioritized report and hunts cross-domain compound issues. Invoke with /audit-backend. Optional argument scopes it (a path, or a subset of domains).
---

# Backend Audit Orchestrator

You are coordinating a backend audit. Your job is to dispatch the specialist auditor
subagents, collect their reports, and synthesize a single prioritized result — you do
NOT perform the domain analysis yourself; the subagents do that in their own contexts.

## Scope
Optional user argument: $ARGUMENTS
- If it names a path (e.g. `app/Http`), audit only that subtree — pass it to each subagent.
- If it names domains (e.g. `auth data logic`), run only those auditors.
- If empty, audit the whole backend with all six auditors.

This is a PHP/Laravel codebase (alongside other stacks). Tell each subagent the stack
explicitly so its discovery pass reaches for Laravel idioms (Eloquent, Form Requests,
Gates/Policies, routes/*.php, config/*, APP_KEY/APP_DEBUG, composer).

## Step 1 — Dispatch in parallel
Spawn these subagents concurrently, each scoped as above, each returning findings in its
output contract. Do not run them one at a time unless the user asked for a token-cheap pass.
- auth-auditor
- data-layer-auditor
- api-surface-auditor
- secrets-config-auditor
- observability-auditor
- logic-auditor

## Step 2 — Merge
Collect all findings into one list. De-duplicate issues reported by more than one agent
(keep the clearest description, note which agents flagged it). Sort by severity:
Critical → High → Medium → Low → Info.

## Step 3 — Cross-domain compound hunt (the important part)
Using each finding's `Cross-domain` flag, chain related findings across agents to surface
compound issues that no single agent owns — bugs that are only exploitable or only wrong
because two domains interact. Examples to actively look for:
- auth × data-layer: an IDOR exploitable because ownership is never checked in the query's WHERE / route-model binding has no policy.
- api-surface × data-layer: unvalidated input reaching a `whereRaw`/`DB::raw` = live SQL injection (each agent flags one half).
- observability × auth: a `catch` around an auth/Gate check that returns true = fail-open bypass.
- secrets-config × observability: `APP_DEBUG=true` leaking env vars via the error page.
- logic × data-layer: a check-then-act race that corrupts a persisted balance.
Put these in their own **Compound Issues** section at the top, at the severity of the
combined risk (usually higher than either half alone).

## Step 4 — Write the report
Write the result to `audit-reports/backend-audit-<YYYY-MM-DD>.md` with this structure:
1. Summary line: total findings and counts by severity.
2. Compound Issues (from Step 3).
3. Findings by severity, each in the standard contract shape (severity, location, issue,
   impact, fix, cross-domain).
4. Per-domain coverage notes (e.g. api-surface's endpoint-validation count, any area a
   subagent couldn't reach).
Then give the user a short chat summary: the headline counts, the top 3 things to fix
first, and the report path. Keep the chat summary brief — the detail lives in the file.

## Notes
- If a subagent returns an error or is cut off, note it in the report rather than treating
  a partial/failed run as "no issues found."
- You are read-only on the codebase: the subagents don't modify code, and neither do you.
  The only file you write is the audit report.
