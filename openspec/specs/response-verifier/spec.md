# Capability: Response Verifier

## Purpose

Improves response quality and policy compliance by running a parallel verifier agent after every main agent text response. The verifier checks for policy violations, self-contradictions, and unverified factual claims, and can inject an ephemeral correction that the frontend displays in place of the original — without polluting future conversation history. Pairs with token-pacing in the chat frontend to give the verifier time to act before the user reads the full response.

## Requirements

### Requirement: Frontend paces token delivery at human reading speed
The chat frontend SHALL buffer incoming SSE `text` tokens into a queue and dequeue them for display at approximately 150 words per minute (≈12-13 characters per second), rather than rendering tokens immediately as they arrive from the server.

#### Scenario: Tokens are displayed at paced rate
- **WHEN** the backend streams text tokens via SSE
- **THEN** the frontend renders them progressively at ≈150 wpm instead of all at once

#### Scenario: Pacing stops when correction is received
- **WHEN** a `correction` SSE event arrives while tokens are still queued
- **THEN** the remaining queued tokens are discarded and replaced with the corrected text, which then paces from the correction point

#### Scenario: Pacing only applies to agent text messages
- **WHEN** the agent uses tools and the frontend shows "Agent working..." status
- **THEN** no pacing applies to status messages — only to final text responses

### Requirement: Verifier agent checks complete response for hallucinations
After the main agent finishes streaming a text response (before the session ends), the backend SHALL invoke a parallel verifier agent that checks the complete response text against three criteria: (1) policy violations per the system prompt, (2) self-contradictions with earlier conversation turns, (3) factual claims about specific orders or customers that were never verified via a browser tool call.

The verifier MUST default to `no_correction_needed` — it SHALL only return a correction when it has high confidence that one of the three criteria is clearly violated.

#### Scenario: Verifier runs after every non-tool agent response
- **WHEN** the main agent produces a text response with `stop_reason == "end_turn"` (not a tool call)
- **THEN** the backend fires a verifier call with the complete response and conversation history

#### Scenario: Verifier finds no issue — response is unchanged
- **WHEN** the verifier determines the response is accurate and policy-compliant
- **THEN** no `correction` SSE event is emitted and the frontend plays out the paced response normally

#### Scenario: Verifier detects policy violation and emits correction
- **WHEN** the verifier identifies that the agent promised a refund outside the 30-day window
- **THEN** the backend emits a `correction` SSE event with corrected text that does not make the invalid promise

#### Scenario: Verifier detects unverified order claim and emits correction
- **WHEN** the agent states order details (e.g., status, total, items) that it never retrieved via the browser tool
- **THEN** the backend emits a `correction` SSE event instructing the agent to look up the order first

#### Scenario: Verifier detects self-contradiction and emits correction
- **WHEN** the agent states something that directly contradicts what it said earlier in the same conversation
- **THEN** the backend emits a `correction` SSE event with a response consistent with the prior statement

### Requirement: Correction hints are ephemeral and not persisted to conversation history
Correction text injected by the verifier SHALL be applied as a temporary system-level note for the current turn and MUST NOT be appended to the persistent conversation history that future turns see.

#### Scenario: Correction does not affect next turn
- **WHEN** a correction is applied in turn N
- **THEN** the conversation history passed to the model in turn N+1 does NOT contain the correction hint — only the original agent response (or the corrected response displayed to the user)

#### Scenario: Corrected text is what the user sees, not the original
- **WHEN** a correction is emitted mid-pacing
- **THEN** the frontend displays the corrected text as the final agent message in the conversation thread
