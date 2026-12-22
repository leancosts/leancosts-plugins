---
name: remediate
description: Take ONE leancosts savings opportunity from the register to executed, from the terminal — triage it, file and approve its change request, hand the user its page in leancosts to download, review and run the script there with their own cloud credentials, and confirm the receipt landed. Use when the user says "fix the top leancosts opportunity", "remediate a leancosts finding", "apply a leancosts saving", "run a leancosts change request", or passes an opportunity id.
---

# Remediate one leancosts opportunity

In this flow leancosts **does not change the cloud itself**. It renders a script; the user downloads it from
the change request's page in leancosts and runs it with their own credentials; a scoped receipt proves it ran.
You orchestrate the leancosts MCP tools; you do not fetch, save or run the script, and you never handle the
receipt token. **One opportunity per invocation.** Any refusal or failure: stop, show where the change request
stands (`get_change_request`), and end. Never loop to the next one.

## 1. Pick the opportunity

- With an id from the user, use it.
- Without one, call `list_opportunities` (view `register`, open rows) and show the **top 5 by monthly
  value**: title, resource, estimate. Ask which one. Wait.

Then call `get_opportunity` and show the claim and what to run, as the tool returns them. Do not reconstruct or print a formula: a paid tenant gets the calculation from the tool, and a free-band tenant gets none.

## 2. First confirmation: "Accept and file a change request?"

Ask exactly that and wait for a literal yes. If the answer is no, offer to record the decision and end:
`defer_opportunity` with a return date they give ("not now": the row returns on that date, or earlier if the
cost changes materially; `resume_opportunity` brings it back sooner). Use `reject_opportunity`
only if they say it should never come back: it records a decision about this type of finding, so ask whether
it covers this resource, this account or the whole organization (`scope`), and whether the finding does not apply (a DR replica, a compliance hold, a false positive: send "not_applicable") or is valid and the cost is accepted (send "valid"). Never choose the `verdict` yourself. Say that `withdraw_wont_fix_decision` undoes it.

On a yes, stopping at the first error:

1. `accept_opportunity` — only if the row is `surfaced` or `deferred`; skip it if already `accepted`.
2. `draft_change_request` — for a size-up row, ask the user for the target SKU; never invent one.
3. `submit_change_request`
4. `approve_change_request` — if it is refused because the author cannot approve their own request, **stop**:
   tell the user self-approval is off for their organization (Admin → Workspace → Approvals) or a second
   person must approve. Never work around dual control.

## 3. Check whose cloud this is

Show which identity the user's cloud CLI will use and ask them to confirm it is the right account. These fixed
commands are the only ones you run yourself:

- `provider: "azure"` → `az account show --query "{name:name, id:id, tenant:tenantId}"`
- `provider: "aws"` → `aws sts get-caller-identity`
- `provider: "gcp"` → `gcloud config list account project`

## 4. Hand the change to the user

Give the user the change request's `webUrl` (from `approve_change_request` or `get_change_request`) and tell
them what they will find on that page:

- **A script:** they download it there, read it, run its dry run first (the `--dry-run` flag), then run it.
  To have the run report back, they generate the report-back token on the same page and set it as
  `LEANCOSTS_RECEIPT_TOKEN` in their own terminal. Do not ask them to paste the token or the script here.
- **Guidance only:** they apply it as the page describes. When they say it is done, ask before you call
  `record_change_request_execution`.

Wait until they say the run finished.

## 5. Confirm it landed

- `get_change_request` — the status must read `executed`. If it does not, the report-back did not land: tell
  the user, and that they can mark it executed on the change request's page; then stop.
- `list_ledger_entries` — show the draft impact entry this change created. Its saving is measured later from
  the bill, not claimed now.

End with one line: what changed, where, and the estimate the bill will now confirm or correct.
