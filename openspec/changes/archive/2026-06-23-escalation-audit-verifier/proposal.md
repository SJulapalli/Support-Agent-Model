## Why

Current agent deployments fail in three documented ways: escalations dump human agents with zero context (only 34% of platforms pass clean handoff data per Zendesk 2025 CX Trends), agent mistakes are untraceable because no action log exists, and responses are sent to users before any hallucination check runs. This feature set adds the production-reliability layer that separates a demo agent from a deployable one.

## What Changes

- When the agent emits `[ESCALATE]`, it first generates a structured handoff card (reason, customer, orders reviewed, actions attempted, sentiment, recommended next step) before the conversation ends
- Every browser action and tool invocation is appended to an `agent_events` table in real time; the admin panel shows a per-conversation timeline
- Agent responses are delivered to the frontend at a paced rate (matching human speech ~150 wpm) via a client-side token queue; a parallel verifier call runs against the complete buffered response and, if a violation is found, injects a correction before the user finishes reading
- Correction hints injected by the verifier are not persisted to conversation history — they are applied for one turn and discarded to prevent hedging drift

## Capabilities

### New Capabilities

- `escalation-handoff`: Structured handoff card generated at escalation time; displayed as a card in the escalated-conversation admin view with all context a human agent needs to continue without re-asking the customer
- `action-log`: Immutable per-conversation event stream recording every browser action, tool call, and decision; exposed as a timeline panel in the admin UI
- `response-verifier`: Parallel verifier agent that checks buffered agent responses for policy violations, self-contradictions, and unverified factual claims; frontend paces token delivery to create a correction window; corrections are injected as ephemeral turn messages

### Modified Capabilities

<!-- none — no existing spec-level requirements are changing -->

## Impact

- **Backend**: New `agent_events` table (Postgres); new `EscalationHandoff` model; verifier prompt + parallel async call in `loop.py`; new SSE event types (`action_log`, `handoff`, `correction`)
- **Frontend**: Token queue with configurable wpm pacing in `useChat.ts`; escalation card component; action log timeline panel in admin
- **API**: No breaking changes — new SSE event types are additive
- **Dependencies**: No new packages required
