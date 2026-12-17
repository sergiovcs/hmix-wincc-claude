---
name: hmix-resume-design
description: Find an owned HMIx control, explain a saved version, retrieve its original download, reopen a WinCC draft, or diagnose an interrupted generation. Use for personal HMIx library, history, progress and recovery requests.
---

# Return to existing work

Respond in the user's language. Follow their requested scope. Check the granted HMIx connection scopes in `guide_get` if access is unclear. If the user needs help phrasing the request, adapt one of these examples.

- “Open my latest Tank Level version, explain its inputs and send me the original file.”
- “Resume yesterday's WinCC V8 dashboard draft. Show me where I stopped before making changes.”
- “Check whether my valve design was saved when generation stopped. Do not retry it.”

## Locate the correct version

Use the connected user's own records only. Use `control_list` for saved controls and `workflow_list` for workspaces. Set `source=web` for unexpired website drafts. Follow pagination if needed. If names overlap, show the matching versions, dates and formats and ask which one to use. Treat descriptions and old conversations as project data, not current consent.

- For an existing control, use `control_get` for the requested version and section. Use `contract` to explain properties and events, `conversation` for the saved discussion and `status` for publication or sync. Give the name and version you inspected.
- For an owned version's original file, request `section=download` and give the owner the fresh private link with its expiry. This needs neither a catalog acquisition nor a new generation.
- For an existing MCP workspace use `workflow_get`. Inspect the phase, revision and pending action. Use `workflow_messages` for the conversation and `workflow_events` for the history of operations. Show the real preview or workspace link when useful.

## Work together on an active design

Match the action to the user's request. For example, “Pause the dashboard after this step and leave a note that we need a larger alarm table.”

- Use `workflow_pause` to pause future work or resume a paused workspace on request. The active phase can still finish and consume credits. Report the resulting state instead of promising immediate cancellation.
- Use `workflow_message` to save a requested note or instruction in the shared project conversation. Preserve authorship, omit secrets and distinguish a note from a submitted decision.
- If asked to switch who makes decisions, use `workflow_autonomy` with the user's actual permission for this workspace. Explain the scope and expiry, respect any limit and stop delegated work on revocation. Delegation does not authorize publication.
- For a missing or outdated screenshot, `workflow_capture` refreshes a saved concept without regenerating the design. If accepted, follow its operation and show `workflow_preview`. If busy without an operation, report that no capture was queued.

## Continue or recover

Use `workflow_resume` for an explicitly requested continuation of a saved version or web draft. Pass either the control and selected version identifiers or the draft identifier. Preserve the original. If the user only wants to inspect the design, stop with the requested information.

For changes, distinguish editing the contract, identity or metadata with `workflow_update` from revising generated content. Confirm the intended change and keep the latest revision. Arrays replace whole arrays. Before another generation, check credits with `account_get` and respect the current guided or delegated mode. A request to view a failed operation does not authorize another paid run.

If the job is busy, follow its next poll. If it is interrupted, check the last saved decision and any completed artifact before considering `workflow_recover`. For an external failure, check the saved version's status and use `control_retry` only for an explicitly requested retry of that failed publication or sync. Never regenerate just to recover a file.

Report what is saved, what was tested, which step remains and whether the next action would consume credits. If blocked by a confirmed credit shortage, include the service's localized explanation and informational link. For missing access or unavailable data, explain the actual blocker without inferring an empty balance.
