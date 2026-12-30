# Capability: Action Log

## Purpose

Provides persistent, per-session logging of every agent action (tool calls, browser actions, escalations) to a database, exposes those events via an admin API endpoint, renders them as a timeline in the admin panel, and streams real-time progress to the chat UI while the agent is working.

## Requirements

### Requirement: Backend logs every agent action to persistent store
The backend SHALL append an event record to the `agent_events` table for every tool call invocation and every browser action executed within a session. Each record MUST include: conversation ID, timestamp (UTC), event type, and a JSONB payload appropriate to the event type.

Event types and their minimum payload fields:
- `tool_call`: `{tool_name, input}`
- `tool_result`: `{tool_name, result_summary}` (truncated to 500 chars)
- `browser_action`: `{action, details}` where `action` is a generalized, reference-based action (`click`, `fill`, `navigate`, `scroll`, `go_back`, `read_page`) and `details` carries the action's parameters (e.g. `{action: "fill", details: {ref: 3, value: "Alice Chen"}}`, `{action: "click", details: {ref: 7}}`, `{action: "navigate", details: {url: "orders/1042"}}`)
- `browser_done`: `{result}` — emitted when browser agent calls `done`
- `agent_escalate`: `{reason}` — emitted when `[ESCALATE]` is detected

#### Scenario: Browser action is logged before execution
- **WHEN** the browser agent selects an action (navigate, click, fill, scroll, etc.)
- **THEN** a `browser_action` event is written to `agent_events` before the action executes

#### Scenario: Reference-based action records its target
- **WHEN** the browser agent issues a `click` or `fill` against an element reference
- **THEN** the logged `browser_action` payload includes the reference index (and value for `fill`) under `details`

#### Scenario: Tool call is logged at invocation
- **WHEN** the main agent loop calls `execute_browser_task`
- **THEN** a `tool_call` event is written to `agent_events` with the task string as input

#### Scenario: Tool result is logged after browser agent returns
- **WHEN** the browser agent returns a result string to the main agent loop
- **THEN** a `tool_result` event is written with the result summary

#### Scenario: Escalation is logged
- **WHEN** `[ESCALATE]` is detected in the agent response
- **THEN** an `agent_escalate` event is written with the escalation reason extracted from the handoff card (or "unspecified" if unavailable)

### Requirement: Action log is retrievable per conversation
The backend SHALL expose a `GET /admin/api/conversations/:id/events` endpoint that returns all `agent_events` for a given conversation ID, ordered by timestamp ascending.

#### Scenario: Events returned in chronological order
- **WHEN** the admin panel requests events for a conversation
- **THEN** the response is a JSON array of event objects sorted by `timestamp` ascending

#### Scenario: Empty conversation returns empty array
- **WHEN** a conversation ID has no events (e.g., the agent never used a tool)
- **THEN** the endpoint returns `[]` with status 200

### Requirement: Admin panel shows action log timeline
The admin order/conversation detail view SHALL include an "Agent Activity" timeline panel that renders the action log for that conversation in chronological order with human-readable labels. Labels MUST render the generalized, reference-based browser actions.

#### Scenario: Timeline renders browser actions
- **WHEN** the admin views a conversation timeline
- **THEN** each `browser_action` event renders as a timeline entry with an icon, action-type label, and key detail (e.g., "Navigated to: orders/1042", "Filled field [3]: Alice Chen", "Clicked element [7]")

#### Scenario: Timeline renders tool calls
- **WHEN** the admin views a conversation timeline
- **THEN** each `tool_call` event renders as "Called browser agent: <task>"

#### Scenario: Escalation renders as final timeline entry
- **WHEN** the conversation ended in escalation
- **THEN** the last timeline entry renders as "Escalated to human agent" with timestamp

### Requirement: Action log events are streamed to chat UI in real time
The backend SHALL emit `action_log` SSE events to the chat frontend as actions occur, so the user can see a "Agent working..." progress indicator while the agent is operating.

#### Scenario: User sees agent activity while waiting
- **WHEN** the main agent invokes the browser tool
- **THEN** the chat UI displays a collapsible "Agent working..." panel that updates as each browser action is logged

#### Scenario: Panel collapses when agent responds
- **WHEN** the agent finishes tool use and begins streaming its text response
- **THEN** the "Agent working..." panel collapses or moves to a summary state
