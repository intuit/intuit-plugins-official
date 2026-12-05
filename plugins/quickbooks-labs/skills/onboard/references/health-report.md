# Business health report

Read before asking live or snapshot, loading `create-reports`, or calling a report tool, including
when the user picks the health report from the next steps and when they reply live or snapshot in
a later turn. It holds the question, the `args`, and onboarding's overrides for the report.

## Chat or file

Do not ask live or snapshot when Claude cannot create an Artifact in this host (Claude Code in a
terminal, or Artifacts turned off), or when the user asked for the report in chat or as a file.
The `kind` is `chat`, or `file` when they asked for a file: go to
[Load create-reports](#load-create-reports) in the same turn. Never stop because Artifacts are
unavailable.

## Live or snapshot

Otherwise, when the user has not chosen live or snapshot, ask that one question and end the turn,
before loading `create-reports` or calling a report tool. Ask even when a live Artifact may be
unavailable. Live first:

- Live — the page reruns the Profit & Loss and Balance Sheet through the Intuit QuickBooks connector each time it opens
- Snapshot — keeps this conversation's figures

A reply of live, always up to date, or dashboard chooses live. A reply of snapshot, freeze, or
public link chooses snapshot.

## Load create-reports

On that reply, or at once for chat or file, load the `create-reports` skill before calling any
report tool, and pass `reports: ["ProfitAndLoss", "BalanceSheet"]`, the `period`,
`artifact: "combined"`, `kind` (`live`, `snapshot`, `chat`, or `file`), and `notes`. The notes hold the imported period, the failed and
unconfirmed counts and the rows left for the user from a categorization hand-back, and the pending counts
from the latest feed read, because pending transactions are not in the figures yet. This report is
one step in onboarding, not a report request, so:

- Do not ask for a period. The Profit & Loss is the fiscal year to date and the Balance Sheet is
  as of today, from `company_get_context`'s `server_date` and fiscal year start. For a live
  Artifact, pass those as `ThisFiscalYearToDate` and `Today`, so the page stays current. For a
  snapshot, chat, or file, pass the explicit dates. Omit `basis`, so QuickBooks uses the company's default, and
  show the returned basis.
- Build one Artifact. Title a snapshot `Intuit QuickBooks Financial Snapshot — <company> — <as-of date>`.
  Title a live Artifact `Intuit QuickBooks Financial Report — <company> — fiscal year to date`. Include
  the period and basis, the Profit & Loss, the Balance Sheet, the "What stands out" section, the
  data-quality notes, and the generated-at time. Leave out graphs unless the user asks. When a
  report has no data, build the Artifact anyway and mark that section empty.
- For chat or file, the same contents go in one reply or one file under the snapshot title, and
  nothing is published. A report with no data is a line that says so, in place of its table.
- When the user picks live and a live Artifact is unavailable before the page is built,
  `create-reports` explains why and builds the snapshot. When a published live page does not
  work, the choice of live stands: `create-reports` diagnoses and fixes the page, and builds a
  snapshot only if the user asks for one.
- Skip the report follow-up and scheduled-update offers; the end of onboarding handles recurring
  work.
- When a report fails or comes back summary-only, `create-reports` allows one immediate rerun.
  After that, do not follow the tool's `next_action` yourself: show the section as partial or
  blocked with the returned figures and error, keep the other report complete, and offer the retry
  to the user.

## After the report

Each report is generated, partial, empty or blocked. After showing the Artifact, the chat report,
or the file's name, ask the user to review it and say `done` or describe changes, and end the turn. On `done`, return to the next-step
offer in `/onboard`. Offer `/categorize-transactions`, not this report again. This done is not the
recurring check.
