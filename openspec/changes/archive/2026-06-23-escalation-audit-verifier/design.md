## Context

The NorthShop support agent currently handles escalations by appending `[ESCALATE]` to its final message and emitting a `status: escalated` SSE event. The human agent receiving the ticket has no structured context — they see only the raw chat transcript. There is no audit trail of what the browser agent did during a session, and agent responses are streamed directly to the user without any verification step.

The three features in this change are architecturally independent but share a common theme: making the agent's behavior observable and correctable before it causes user-facing errors.

Current relevant files:
- `backend/app/agent/loop.py` — SSE streaming loop, `[ESCALATE]` detection
- `backend/app/browser/agent.py` — browser action executor
- `backend/app/routers/admin.py` — order/refund API
- `frontend/src/hooks/useChat.ts` — SSE consumer, currently missing escalation UI
- `frontend/src/components/admin/` — admin panel components

## Goals / Non-Goals

**Goals:**
- Structured escalation handoff card generated at escalation time, shown in admin UI
- Immutable per-conversation action log stored in Postgres, shown as timeline in admin
- Paced text delivery in frontend (≈150 wpm) creating a correction window
- Parallel verifier call that checks buffered response; injects ephemeral correction if needed
- Correction messages are NOT persisted to conversation history

**Non-Goals:**
- Voice/TTS integration (future work)
- Real-time human agent chat interface (escalation card is display-only in this change)
- Multi-tenant or auth-gated admin panel
- Verifier running on every streaming chunk (too expensive — runs once on complete buffer)

## Decisions

### 1. Escalation handoff: agent-generated JSON card, not post-hoc extraction

**Decision**: The main agent generates the handoff card as a structured JSON block in its final message before `[ESCALATE]`. The backend extracts and persists it. The agent is prompted to produce it using a specific format.

**Why not extract from transcript**: Post-hoc NLP extraction from transcript text is fragile and non-deterministic. Prompting the agent to produce a structured card at escalation time is more reliable and allows the agent to include intent that may not be explicit in the transcript.

**Alternative considered**: A separate "summarizer" call after `[ESCALATE]` is detected. Rejected because it adds latency at the worst moment (customer is already frustrated) and duplicates work the agent can do in the same turn.

### 2. Action log: append-only Postgres table, not in-memory or file log

**Decision**: Each browser action and tool call is logged to an `agent_events` table: `(id, conversation_id, timestamp, event_type, payload JSONB)`. The admin panel fetches this via a new `GET /admin/api/conversations/:id/events` endpoint.

**Why Postgres**: Already the project's persistence layer; no new dependency. JSONB payload allows flexible schema per event type without migrations for new event types. Append-only ensures auditability.

**Alternative considered**: Writing to a log file per conversation. Rejected because it doesn't integrate with the admin UI and isn't queryable.

### 3. Paced delivery: client-side token queue, not server-side throttling

**Decision**: The frontend maintains a token queue. Tokens arrive from SSE at full LLM speed and are dequeued at ≈150 wpm (≈12-13 characters/second). The queue drains visually while the verifier runs in parallel on the server.

**Why client-side**: Server-side throttling would require holding the SSE connection open longer and complicates the streaming loop. Client-side pacing is stateless and trivially reversible. The server still streams at full speed — the client just displays slower.

**150 wpm rationale**: Average adult reading speed is 200-250 wpm; 150 wpm is slightly below comfortable reading speed, creating a natural correction window without feeling like a loading animation.

### 4. Verifier: parallel async call on complete response, ephemeral system injection

**Decision**: After the main agent finishes streaming its response (on `stop_reason == "end_turn"`, before `[ESCALATE]` check), `loop.py` fires a parallel verifier call with the complete response text. If the verifier returns a correction, the backend emits a `correction` SSE event. The frontend, still in the middle of paced playback, replaces the remaining queued tokens with the corrected text. The correction is injected as a temporary system note for the *next* agent turn and then discarded from history.

**Why not stream verifier in parallel with main agent**: The verifier needs the complete response to check for self-contradictions and unverified claims. Chunk-level checking would produce false positives.

**Why discard from history**: Per Giga's published finding: persisting correction hints to context causes 2x hedging rate on subsequent turns. The correction resolves the immediate issue; the permanent fix is re-prompting or RAG update.

**Verifier prompt scope**: Check only three things — (1) policy violations per system prompt, (2) self-contradictions with earlier turns, (3) factual claims about specific orders/customers that the browser agent never verified. Anything else risks over-correction.

### 5. SSE event types: additive, no breaking changes

New events emitted by the backend:
- `action_log` — `{event_type, payload}` — fired after each browser action
- `handoff` — `{reason, customer, orders_reviewed, actions_attempted, sentiment, recommended_next_step}` — fired once at escalation
- `correction` — `{corrected_text}` — fired if verifier catches an issue

Existing `text`, `status`, `done` events are unchanged.

## Risks / Trade-offs

**[Verifier latency] The verifier call adds 1-3 seconds after the main agent finishes** → Mitigated by paced delivery: the client is still displaying tokens from the queue during this window. With a 200-token response at 150 wpm ≈ 8 seconds of playback; a parallel verifier call takes 1-3 seconds. In most cases the correction arrives before the user finishes reading.

**[Verifier false positives] Verifier may flag valid responses as hallucinations** → Mitigation: prompt the verifier to only flag high-confidence violations (explicit policy contradictions, explicit unverified order claims). Include a `"no_correction_needed"` path as the default.

**[Action log volume] Long sessions produce many events** → Not a concern at demo scale. At production scale, add a TTL or partition by date.

**[Handoff card prompt compliance] Agent may not produce valid JSON in its handoff** → Backend falls back to a plain-text summary if JSON parsing fails. The handoff card is best-effort, not required for escalation to complete.

## Open Questions

- Should the paced delivery have a "skip to end" button for impatient users? (UX decision — default yes, add a skip control)
- Should action log events be emitted to the frontend in real time (so the user sees the agent working) or only visible post-session in admin? (Current plan: both — stream `action_log` events to chat UI as a collapsible "Agent working..." panel, and persist to admin timeline)
