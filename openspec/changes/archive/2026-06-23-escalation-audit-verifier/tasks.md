## 1. Database — New Tables

- [x] 1.1 Add Alembic migration: create `agent_events` table with columns `id SERIAL PK`, `conversation_id TEXT NOT NULL`, `timestamp TIMESTAMPTZ NOT NULL DEFAULT now()`, `event_type TEXT NOT NULL`, `payload JSONB NOT NULL DEFAULT '{}'`
- [x] 1.2 Add Alembic migration: create `escalation_handoffs` table with columns `id SERIAL PK`, `conversation_id TEXT NOT NULL UNIQUE`, `reason TEXT`, `customer TEXT`, `orders_reviewed JSONB`, `actions_attempted JSONB`, `sentiment TEXT`, `recommended_next_step TEXT`, `raw_summary TEXT`, `created_at TIMESTAMPTZ NOT NULL DEFAULT now()`
- [x] 1.3 Create `backend/app/models/agent_event.py` — SQLAlchemy model for `agent_events`
- [x] 1.4 Create `backend/app/models/escalation_handoff.py` — SQLAlchemy model for `escalation_handoffs`
- [x] 1.5 Run `uv run alembic upgrade head` and verify both tables exist

## 2. Action Log — Backend Logging

- [x] 2.1 Create `backend/app/agent/events.py` with an async `log_event(conversation_id, event_type, payload)` helper that writes to `agent_events` using a short-lived DB session
- [x] 2.2 In `loop.py`, call `log_event(conversation_id, "tool_call", {tool_name, input})` before dispatching to `run_browser_task`
- [x] 2.3 In `loop.py`, call `log_event(conversation_id, "tool_result", {tool_name, result_summary})` after `run_browser_task` returns
- [x] 2.4 In `browser/agent.py`, call `log_event(conversation_id, "browser_action", {action, details})` after parsing each action JSON (pass `conversation_id` as a new param to `run_browser_task`)
- [x] 2.5 In `browser/agent.py`, call `log_event(conversation_id, "browser_done", {result})` when the `done` action is reached
- [x] 2.6 In `loop.py`, emit an `action_log` SSE event (with the same payload) alongside each `log_event` call so the frontend receives it in real time

## 3. Action Log — API Endpoint

- [x] 3.1 In `backend/app/routers/admin.py`, add `GET /conversations/{conversation_id}/events` endpoint that queries `agent_events` for the given conversation ordered by `timestamp ASC` and returns a JSON array
- [x] 3.2 Verify the endpoint returns `[]` for unknown conversation IDs

## 4. Escalation Handoff — Backend

- [x] 4.1 Update `prompts.py` system prompt: add instructions for the agent to produce a fenced JSON block (with keys `reason`, `customer`, `orders_reviewed`, `actions_attempted`, `sentiment`, `recommended_next_step`) immediately before `[ESCALATE]`
- [x] 4.2 In `loop.py`, when `[ESCALATE]` is detected, extract the JSON block from the response using a regex that finds ` ```json ... ``` ` patterns; fall back to `raw_summary` if parsing fails
- [x] 4.3 Write the parsed (or fallback) handoff record to `escalation_handoffs` via `log_event`-style helper
- [x] 4.4 After writing the handoff, emit a `handoff` SSE event with the structured card payload as JSON
- [x] 4.5 Emit `log_event(conversation_id, "agent_escalate", {reason})` so escalation appears in the action log timeline

## 5. Response Verifier — Backend

- [x] 5.1 Create `backend/app/agent/verifier.py` with an async `verify_response(response_text, conversation_history, system_prompt) -> str | None` function; returns corrected text if a violation is found, `None` otherwise
- [x] 5.2 Write the verifier system prompt in `verifier.py`: instruct the model to check exactly three things (policy violations, self-contradictions, unverified factual claims) and default to returning `{"result": "ok"}` unless high-confidence violation found; format: `{"result": "ok"}` or `{"result": "correction", "text": "<corrected response>"}`
- [x] 5.3 In `loop.py`, after streaming the main agent response and before appending it to history, fire `verify_response` as a concurrent `asyncio.create_task`; do NOT await it before streaming `done` to the frontend — instead await it after `done` and emit `correction` SSE if needed
- [x] 5.4 Ensure the correction hint is NOT appended to `history` — only the original (or corrected) display text is stored

## 6. Frontend — Paced Token Delivery

- [x] 6.1 In `frontend/src/hooks/useChat.ts`, add a token queue: incoming `text` SSE events push tokens onto a queue; a `setInterval` at ~13 chars/second dequeues them into the displayed message
- [x] 6.2 When a `correction` SSE event arrives, clear the current queue and push the corrected text as the new queue to pace through
- [x] 6.3 `action_log` and `status` SSE events are NOT paced — display them immediately

## 7. Frontend — Escalation UI

- [x] 7.1 In `useChat.ts`, handle the `status: escalated` SSE event by setting an `isEscalated` state flag
- [x] 7.2 In `useChat.ts`, handle the `handoff` SSE event by storing the handoff card payload in state
- [x] 7.3 In the chat UI component, render an escalation banner ("Connecting you to a human agent...") when `isEscalated` is true
- [x] 7.4 Create `frontend/src/components/chat/AgentActivityPanel.tsx` — collapsible panel that renders `action_log` events as they arrive with short human-readable labels; collapses when the agent begins streaming its text response

## 8. Frontend — Admin Action Log Timeline

- [x] 8.1 Create `frontend/src/components/admin/ActionLogTimeline.tsx` — fetches `GET /admin/api/conversations/:id/events` and renders a vertical timeline with icon, label, and timestamp per event
- [x] 8.2 Wire `ActionLogTimeline` into the order detail page (`OrderDetail.tsx`) — show it in a collapsible "Agent Activity" section below order details
- [x] 8.3 Create `frontend/src/components/admin/EscalationHandoffCard.tsx` — renders the handoff card fields (reason, customer, sentiment badge, orders reviewed, actions attempted, recommended next step); displayed above the transcript on escalated conversations

## 9. Verification

- [x] 9.1 Seed the DB and run the hero demo (refund on order #1042): verify action log events appear in admin timeline
- [x] 9.2 Trigger an escalation: verify handoff card appears in admin panel with all fields populated
- [x] 9.3 Verify paced delivery in the chat UI — tokens should appear gradually, not all at once
- [ ] 9.4 Manually test a response that would violate the 30-day refund policy: verify verifier fires and correction is applied before pacing completes
- [ ] 9.5 Verify conversation history after a correction turn does NOT contain the correction hint text
