# Capability: Generalized Browser Agent

## Purpose

TBD — A generic browser sub-agent that perceives pages through an accessibility snapshot and acts via a reference-based action vocabulary, without relying on site-specific selectors or hardcoded knowledge.

## Requirements

### Requirement: Agent perceives pages through a generic accessibility snapshot
The browser sub-agent SHALL build its understanding of the current page from a generic structured snapshot derived from the page's accessibility tree and interactive elements, WITHOUT relying on author-supplied `data-testid` attributes. Each interactive or salient element in the snapshot MUST be assigned a stable per-snapshot **reference index** and MUST include its role, accessible name (or visible text), and relevant state (e.g. disabled, checked, value).

#### Scenario: Snapshot assigns a reference to every interactive element
- **WHEN** the agent observes a page
- **THEN** every clickable, fillable, or selectable element in the snapshot is listed with a numeric reference index, its role, and its accessible name

#### Scenario: Snapshot does not depend on test IDs
- **WHEN** a page exposes no `data-testid` attributes
- **THEN** the snapshot still enumerates every interactive element with a usable reference, role, and accessible name

#### Scenario: Snapshot reflects element state
- **WHEN** an element is disabled or already filled
- **THEN** the snapshot records that state so the agent can reason about it

### Requirement: Agent acts on elements by reference index
The browser sub-agent SHALL operate the page through a generic action vocabulary that targets elements by reference index rather than by test ID. The vocabulary MUST include `click(ref)`, `fill(ref, value)`, `navigate(url)`, `scroll(direction)`, `go_back()`, `read_page()`, and `done(result)`. The legacy `click_testid` and `fill_testid` actions MUST NOT exist.

#### Scenario: Agent clicks an element by reference
- **WHEN** the agent decides to click the element shown as reference `[5]`
- **THEN** the dispatcher resolves reference `[5]` from the current snapshot to a concrete element and clicks it

#### Scenario: Agent fills an input by reference
- **WHEN** the agent issues `fill` against reference `[3]` with a value
- **THEN** the dispatcher resolves reference `[3]` to the input and enters the value

#### Scenario: Agent can scroll to reveal more of the page
- **WHEN** the needed content is not present in the current snapshot
- **THEN** the agent can issue `scroll` and receive an updated snapshot covering newly visible content

#### Scenario: Unknown action is rejected without crashing
- **WHEN** the agent emits an action that is not in the vocabulary
- **THEN** the loop returns an error observation to the agent and continues rather than terminating

### Requirement: References are re-resolved against a fresh snapshot each step
The agent SHALL re-snapshot the page after every action so that reference indices always correspond to the current DOM. A reference from a prior snapshot MUST NOT be assumed valid after the page changes.

#### Scenario: Stale reference is reported, not silently mis-clicked
- **WHEN** the agent issues an action against a reference that no longer resolves on the current page
- **THEN** the dispatcher returns a "reference not found" observation and a fresh snapshot rather than clicking an unintended element

#### Scenario: Snapshot refreshes after navigation
- **WHEN** an action causes navigation or a DOM update
- **THEN** the next observation given to the agent is a freshly built snapshot of the resulting page

### Requirement: No hardcoded site knowledge in the engine or prompts
The browser sub-agent's system prompt and code SHALL NOT contain site-specific routes, page maps, or named selectors. Any knowledge of a particular site MUST arrive at runtime from the site configuration layer.

#### Scenario: Browser prompt contains no portal-specific selectors
- **WHEN** the browser sub-agent system prompt is inspected
- **THEN** it describes only the generic snapshot format and action vocabulary, with no `/admin` routes or named `data-testid`s

#### Scenario: Agent operates a page it was never briefed on
- **WHEN** the agent is given a goal on a page whose structure is not described anywhere in code
- **THEN** it completes the task using only the snapshot and the generic action vocabulary

### Requirement: Bounded execution with failure feedback
The browser sub-agent SHALL bound its run by a maximum step count and SHALL feed the outcome of each action (including failures) back to the model as the next observation.

#### Scenario: Failed action returns a recoverable observation
- **WHEN** an action raises an error (e.g. element not interactable)
- **THEN** the agent receives an error observation and may try a different action

#### Scenario: Step limit terminates the run
- **WHEN** the agent reaches the maximum number of steps without calling `done`
- **THEN** the run ends and returns a result indicating the task did not complete within the step limit