# Capability: Escalation Handoff

## Purpose

Ensures that when the agent cannot resolve a customer issue it produces a structured handoff card containing context for the human agent, persists that card to the database, displays it prominently in the admin panel, and surfaces a visible escalation banner to the customer in the chat UI.

## Requirements

### Requirement: Agent generates structured handoff card at escalation
When the agent decides to escalate, it SHALL produce a JSON handoff card as part of its final message before emitting `[ESCALATE]`. The card MUST include: escalation reason, customer name/email, list of order IDs reviewed, list of actions attempted, inferred customer sentiment, and recommended next step for the human agent.

#### Scenario: Agent escalates with valid handoff card
- **WHEN** the agent decides it cannot resolve the issue and appends `[ESCALATE]`
- **THEN** the final message contains a fenced JSON block with keys: `reason`, `customer`, `orders_reviewed`, `actions_attempted`, `sentiment`, `recommended_next_step`

#### Scenario: Handoff card is persisted to database
- **WHEN** the backend detects `[ESCALATE]` in the agent response
- **THEN** it parses the JSON handoff card and writes it to the `escalation_handoffs` table linked to the conversation ID

#### Scenario: Malformed JSON falls back gracefully
- **WHEN** the agent produces `[ESCALATE]` but the JSON block is malformed or missing
- **THEN** the backend persists a fallback record with `raw_summary` set to the full agent message and all structured fields set to null

### Requirement: Handoff card is displayed in admin panel
The admin panel SHALL display the handoff card for any escalated conversation. The card MUST show all structured fields in a human-readable format before the conversation transcript.

#### Scenario: Admin views escalated conversation
- **WHEN** an admin navigates to an escalated conversation in the admin panel
- **THEN** a handoff card component renders above the transcript showing reason, customer, orders reviewed, actions attempted, sentiment badge, and recommended next step

#### Scenario: Conversations without escalation show no handoff card
- **WHEN** an admin views a conversation that was resolved by the agent (not escalated)
- **THEN** no handoff card is rendered

### Requirement: Frontend displays escalation banner
When a conversation is escalated, the chat UI SHALL show a visible escalation banner indicating the customer that they are being connected to a human agent.

#### Scenario: Escalation SSE event triggers banner
- **WHEN** the frontend receives a `status: escalated` SSE event
- **THEN** a banner appears in the chat UI reading "Connecting you to a human agent..."

#### Scenario: Handoff SSE event provides card data to frontend
- **WHEN** the backend emits a `handoff` SSE event with the structured card payload
- **THEN** the frontend stores the handoff data (for display in admin; not shown to customer)
