# HMIx for WinCC Unified & V8

Describe what an operator needs to see or do on a screen. HMIx can find a ready-made control, compare its inputs with your tags, or generate a new design with AI. You can also return to a draft or retrieve an earlier version.

![HMIx controls for WinCC, including a dashboard, a digital twin, a motor and a valve](assets/overview.png)

## Get started in Claude

1. Add **HMIx for WinCC Unified & V8**. Open its **HMIx** connector and sign in on the HMIx website. Use the same account you use for your existing controls. The connection uses OAuth and needs no API key.
2. Ask in your own language. Include your WinCC version, target device and screen size when you know them. You can start with a comparison and choose what to download later.
3. Check the preview and documented interface. Verify support for your runtime, panel, resolution and touch requirements before using a control on a machine.

## Try it on your screen

### Find and compare Dynamic SVGs

> Find a tank, a butterfly valve and a motor for WinCC V8. Show their previews and which inputs control level, opening and running state. Compare only.

You get catalog matches, available previews, properties and compatibility information. Dynamic SVGs are useful for fill levels, state colors, movement and visibility. Ask to download the one you choose.

![Dynamic SVG examples for tanks, valves, motors and pumps](assets/dynamic-svg.png)

### Create a Custom Web Control with AI

> Draft a guided 720 × 400 dashboard for my Unified Comfort Panel. Show motor speed in rpm and an alarm table. Emit the row ID when I tap a row. Save just the brief.

This creates a workspace with a link. When you choose to generate, review the questions, design, tag and event definitions, simulation and final package. You can delegate intermediate reviews if you prefer. Publication and external synchronization are separate choices.

Custom Web Controls (CWCs) can include charts, widgets, tables, digital twin views and chatbot interfaces. You supply any external data or service an interface needs. WinCC OA uses its own Web Widget format.

![Custom Web Controls for dashboards, data tables, digital twins and widgets](assets/web-controls.png)

### Return to a saved project

> Open my latest tank design, explain its Level input and show the last completed step. Leave the project unchanged.

HMIx checks your library or workspaces. If several versions match, choose by name, date and version. Ask for the original download, a revision or a continuation when ready.

## Credits and downloads

Browsing and previews use no credits. Catalog files are free to download. The first successful file delivery for each resource on your account uses HMIx credits. The current rate through Claude is **2 credits**. Check the live quote before confirming. Repeat downloads of the same acquisition across HMIx and MCP cost **0 credits**.

An unused link reserves a slot for ten minutes. The MCP catalog limit is ten downloads per rolling 24 hours. Generation has a separate credit cost. If the balance runs low, check [how to get more credits](https://ai.hmix.tech/claude/credits?lang=en) and continue from the same workspace.

## Data and access

The plugin contains three skills and one remote connection to [HMIx](https://hmix.tech/). It runs no local code. Claude sends the arguments of requested actions to HMIx, such as search terms, selected IDs, specifications, tags, answers and review decisions. The service can return catalog images, account information, balances, saved versions, project history, previews and private links within your permissions.

HMIx stores the connection, workspaces and saved versions. Generation uses HMIx's AI providers. Preview images expire after 15 days. A preconfigured publication or GitHub sync can share a finished version if you authorize it. Keep private links and plant information confidential. HMIx creates screen assets and cannot operate your PLC. Test generated controls in a safe environment before deployment.

## If something stops

- **Missing tools** — Check that HMIx is connected and that the granted access covers the task. Reconnect through Claude if the authorization has expired. Never paste passwords or tokens into chat.
- **Expired link** — Ask for a new link to the same item. If the limit has been reached, check when a slot becomes available.
- **Interrupted generation** — Ask HMIx to check the saved step before retrying. An operation may have finished while the conversation was disconnected.

[Privacy policy](https://ai.hmix.tech/claude/privacy) · [Terms of use](https://ai.hmix.tech/claude/terms) · [Support](https://hmix.tech/contact-us)

HMIx is an independent product. WinCC and Unified Comfort Panel are Siemens product names used to identify the intended engineering platforms.
