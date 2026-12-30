## 1. Site configuration layer

- [x] 1.1 Add `backend/app/browser/site_config.py` defining a `SiteConfig` model (`id`, `start_url`, `orientation`, `workflows`, `policies`) plus a registry dict and an `active_site()` resolver (default `shopadmin`, overridable via setting/env)
- [x] 1.2 Add the `shopadmin` `SiteConfig` entry at intent altitude: `orientation` as user-facing landmarks, `workflows` (order lookup, refund, escalation) as goals, and `policies` as business rules — re-expressed from the current prompts with NO selectors, `data-testid`s, or `/admin` routes (those are dropped, not migrated)
- [x] 1.3 Add an `active_site` setting to `app/config.py` (default `shopadmin`) and wire `active_site()` to read it

## 2. Generic perception (accessibility snapshot)

- [x] 2.1 Rewrite `backend/app/browser/actions.py`: implement a `snapshot(page)` that walks the DOM in-page, stamps a transient `data-agent-ref="N"` on each interactive/salient element, and returns a numbered list of `[N] <role> "<name>" (state)` lines
- [x] 2.2 Implement the accessible-name fallback chain (`aria-label` → `<label>` → `innerText` → `placeholder` → `value` → `title`) and element-state capture (disabled, checked, current value)
- [x] 2.3 Cap the element count and truncate long text to bound token cost; list interactive elements ahead of bulk page text
- [x] 2.4 Add `resolve_ref(page, n)` / action helpers that act via the `[data-agent-ref="N"]` selector; remove `click_by_test_id` / `fill_by_test_id`

## 3. Generalized browser sub-agent

- [x] 3.1 Rewrite `BROWSER_SYSTEM` in `backend/app/browser/agent.py` to be site-agnostic: describe only the snapshot format and the reference-based action vocabulary, with no routes or selector names
- [x] 3.2 Open the active site's `start_url` from config (not a hardcoded URL) and inject the site `orientation` into the initial task context
- [x] 3.3 Implement the new action dispatcher: `click(ref)`, `fill(ref,value)`, `navigate(url)`, `scroll(direction)`, `go_back()`, `read_page()`, `done(result)`; remove `click_testid` / `fill_testid`
- [x] 3.4 Re-snapshot the page after every action and reassign refs; on an unresolved ref return a `"reference [N] not found"` observation plus a fresh snapshot instead of acting
- [x] 3.5 Return a recoverable error observation for unknown/failed actions; keep the bounded step limit and step-limit termination message

## 4. Main agent prompt de-coupling

- [x] 4.1 Strip the ShopAdmin portal map from `agent/prompts.py`; reduce `SYSTEM_PROMPT` to generic role, tool description, and the `[ESCALATE]` + JSON handoff format
- [x] 4.2 In `agent/loop.py::run_agent`, compose the active site's `orientation` / `workflows` / `policies` from config into the system prompt at runtime (alongside the existing RAG context concatenation)
- [x] 4.3 Ensure the agent escalates for requests outside the configured workflows

## 5. Action-log payload + UI

- [x] 5.1 Update `browser/agent.py` event logging so `browser_action` payloads use the generalized shape (`{action, details:{ref,value|url|direction}}`) per the action-log spec
- [x] 5.2 Update `frontend/src/components/admin/ActionLogTimeline.tsx` label/icon logic for `click`, `fill`, `scroll`, `go_back`, `read_page`, keeping `*_testid` cases as legacy fallback
- [x] 5.3 Update `frontend/src/components/chat/AgentActivityPanel.tsx` labels the same way

## 6. Verification

- [x] 6.1 Run ShopAdmin order lookup end-to-end through the generic engine (no test-id reliance) and confirm correct result
- [x] 6.2 Run the hero refund flow (order #1042) end-to-end and confirm the refund is issued and `order.status` becomes `refunded`
- [x] 6.3 Trigger an out-of-scope / human request and confirm escalation with a populated handoff card
- [x] 6.4 Confirm the chat activity panel and admin timeline render the new reference-based actions correctly
- [x] 6.5 Grep the codebase to confirm no `data-testid`, `_testid`, or `/admin` route literals remain in `agent/prompts.py` or `browser/agent.py`