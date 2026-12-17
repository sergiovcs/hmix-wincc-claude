---
name: hmix-create-control
description: Help a user describe, generate, review or refine a custom WinCC control with HMIx AI. Use for a Dynamic SVG, a Custom Web Control for WinCC Unified or WinCC V8, Unified Comfort Panel designs and WinCC OA web widgets. Also use to explain which format fits, what to ask for and what each stage returns.
---

# From a screen requirement to an HMIx control

Use the user's language. Follow their stated scope and stopping point. A request for ideas, an example prompt, a comparison or an explanation needs no new workspace or generation. For a saved version or draft, identify it first and continue in the right workspace.

## Choose a format and show how to ask

Start with what the operator should see or change. Reuse the details already supplied. A useful brief gives the target and version, screen area, appearance, signals with ranges or states, and expected interaction. Ask only for details that change feasibility or the next decision.

- **Dynamic SVG** (`svg`). Use for tag-driven fill, position, color, visibility or rotation. A symbolic P&ID graphic uses `svg_category=symbol`. Realistic equipment uses `equipment`. If unspecified, the scope questionnaire can settle the style. For example, “For WinCC Unified, draw a front-view stainless tank. Level 0–100 fills from the bottom. Show a red light when HighAlarm is true.” Expect a scalable graphic, visual bindings and a final bundled `.svghmi`. Check the empty, half-full and full states. A static SVG preview is intermediate.
- **Custom Web Control** (`cwc`). Use for live text or numbers, charts, dashboards, tables, widgets, digital twin views, chatbot interfaces and touch interaction. For example, “Create a 720 × 400 widget for my Unified Comfort Panel. Show motor speed in rpm, a trend and an alarm table. Emit a row selection event on tap.” Establish inputs, units, data shape, events, resize behavior and offline needs. Distinguish a display or event from the external system that supplies data or acts on it. Expect a packaged control with a manifest and documented interface. Verify a specific runtime against the resulting documentation.
- **WinCC OA Web Widget** (`oa-widget`). For example, “Build a WinCC OA WebView EWO pump overview with read-only datapoint bindings and a selected-pump event.” Define datapoints, placeholders, read/write intent, history and alarms when needed. Expect an OA widget folder and an `oaJsApi` interface. Keep the OA and CWC contracts separate.

If a requested SVG requires an editable value, live numeric text or a button event, explain the conflict. Offer a visual SVG with the behavior implemented in the host or a supported interactive control. Resolve essential changes before spending. HMIx prepares assets for engineering. It cannot run standalone PLC operations or generate a standalone WinCC script through these three project types.

## Start only the requested work

1. For format limits, consult the product specifications in `guide_get` with `topic=engineering`. Use `account_get` to check the connected account's capabilities and credits before generation. If credits run out, show the localized explanation and informational link the service supplies. Keep the work and stop paid steps. Skip plan offers.
2. When the creation mode is missing, offer one choice. In guided mode the user answers and reviews. In autonomous mode the agent uses credits and reviews intermediate work within an explicit delegation. Use the user's actual authorization. Never infer permission to publish or sync externally from a request to design.
3. For a new design call `workflow_start` with the selected project type, brief, language and interaction mode. Include the actual permission for autonomous work. A draft-only request ends with the saved brief and workspace link. Starting generation requires `workflow_run`. Use a fresh idempotency key for each new action that requires one and reuse it for transport retries of that action.
4. Follow the returned state and current revision. While busy, follow the server's next poll with `workflow_get` and a wait of up to 20 seconds. A busy read does not require restarting. Honor pauses, budget limits and user stop instructions. Avoid starting another phase while one is running.

## Explain progress and review

| Stage | What to show or check |
| --- | --- |
| Scope | Present the returned questions together, including theme. Record actual answers with `workflow_answer`. Stop here if the user asked to see only the questions. |
| Plan and concept | Summarize the plan and key assumptions. Show actual images from `workflow_preview`. If there are two viable variants, compare them against the brief and use `workflow_select_variant` for the chosen one. |
| Contract | Explain the tags, types, defaults and bindings or events in the user's terms. Preserve identifiers when revising. |
| Simulation | Use `workflow_validate` for structural checks. Show the simulation link and give a concrete test, such as changing Level from 0 to 100. Separate observed results from suggested tests. A simulator cannot establish installation on a real panel. |
| Identity and package | Review the name, version and available icon. Verify visibility and external sync permissions before packaging. Use `workflow_publication` only for an explicit, available choice. If private storage is unavailable, stop and explain. |

At a decision use `workflow_approve` or `workflow_revise` with the correct actor and evidence. Attribute only real user decisions to the user. Advance automatically only within the delegation. A decision may already be saved when the next phase fails to start. Inspect the state before retrying.

At completion use `workflow_artifact` to report the actual version, owner link, documentation when present, publication status, preview and known credit use. Keep partial results clearly labeled. Avoid claiming a test, creating a substitute file or reporting an external publication without evidence.
