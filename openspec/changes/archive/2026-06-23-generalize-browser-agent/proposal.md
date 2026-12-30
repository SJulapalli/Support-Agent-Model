## Why

The browser agent only works because the portal's exact structure is hand-fed to it: base URLs, page routes, and specific `data-testid` selectors are hardcoded into both `SYSTEM_PROMPT` and `BROWSER_SYSTEM`. That contradicts GigaML's actual value proposition — that you can operate an existing legacy support portal *through its UI* without building an API integration or annotating its DOM. (Research note: Giga is **not** zero-config autonomous discovery — humans still define workflows and policies in its "Agent Canvas" and validate them before deploy. What Giga removes is *backend integration and DOM annotation*, not the workflow/policy layer.) Our agent today can only touch a site whose every selector was pre-baked into code. We need to operate an arbitrary support site's UI generically, while moving the site's workflow/policy knowledge out of code and into declarative, per-site configuration.

## What Changes

- **Generalize how the agent perceives a page.** Replace `get_page_text` with a structured accessibility-style snapshot that assigns every interactive element a stable per-step **element reference** (e.g. `[7]`) with role, accessible name, and state — instead of relying on author-supplied `data-testid`s.
- **Generalize the action space.** Browser actions target elements by reference index rather than test ID: `click(ref)`, `fill(ref, value)`, plus primitives needed to operate an unfamiliar site — `scroll`, `go_back`, and `read_page`. `click_testid` / `fill_testid` are **removed**. **BREAKING** for the browser action vocabulary.
- **Remove hardcoded site knowledge from the prompts.** `BROWSER_SYSTEM` no longer enumerates `/admin` routes or named selectors; `SYSTEM_PROMPT` no longer contains the ShopAdmin portal map. The agent learns the page by observing the snapshot.
- **Introduce a declarative per-site configuration layer** (the "Agent Canvas"-lite). A target site is described by data, not code: start URL, login/orientation notes, and the workflows + policies the agent may perform. This config is injected into the agent at runtime, decoupling site/business knowledge from the engine.
- **Keep working against the existing ShopAdmin portal** as the first configured site — proving the agent operates it through generic perception (ignoring the test IDs it used to depend on).

## Capabilities

### New Capabilities
- `generalized-browser-agent`: A browser sub-agent that operates an arbitrary support website's UI with no hardcoded selectors or routes — perceiving the page through a generic accessibility snapshot and acting on elements by reference index.
- `site-workflow-config`: A declarative, per-site configuration (start URL, orientation/login notes, allowed workflows, and policies) that supplies site and business knowledge to the agent at runtime instead of hardcoding it in prompts or code.

### Modified Capabilities
- `action-log`: The `browser_action` event payload changes from test-id-based actions (`{action: "fill_testid", details: {testid, value}}`) to reference-based actions (`{action: "fill", details: {ref, value}}`), and the action vocabulary expands (`scroll`, `go_back`, `read_page`). Timeline and activity-panel labels must render the generalized actions.

## Impact

- **Backend**: Rewrite `browser/agent.py` (generic observe/act loop, new action dispatch) and `browser/actions.py` (accessibility snapshot + ref→element resolution). Strip site knowledge from `agent/prompts.py`. New `browser/site_config.py` (config schema + loader) consumed by both the main loop and the browser sub-agent.
- **Frontend**: Update `ActionLogTimeline` and `AgentActivityPanel` label logic for the new `browser_action` payloads.
- **API**: No customer-facing API breaks; the internal `action_log` SSE payload shape for browser actions changes (contract between backend and the admin/chat UIs).
- **Dependencies**: No new required packages — Playwright already exposes accessibility/snapshot access.

## Non-goals (deferred)

- **Performance evaluation / simulation harness** (scored task suite, success criteria, metrics) and a **second differently-built portal skin** to prove generalization across markup — proposed as a **separate follow-up change** so this one stays focused on the generalized engine and config layer.
