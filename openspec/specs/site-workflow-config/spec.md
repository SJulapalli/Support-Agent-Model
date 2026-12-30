# Capability: Site Workflow Config

## Purpose

TBD — A declarative configuration layer that describes each operable support site (start URL, orientation notes, allowed workflows, and policies) so that adding or changing a site requires only configuration edits, not changes to the browser engine or its prompts.

## Requirements

### Requirement: A target site is described by declarative configuration, not code
The system SHALL represent each operable support site as a declarative configuration value containing at least: a unique site id, a start URL, optional orientation/login notes (free text), and the set of workflows and policies the agent may apply. Adding or changing a site MUST be possible by editing configuration only, without modifying the browser engine or its prompts.

#### Scenario: Site is defined by configuration
- **WHEN** a new support site is onboarded
- **THEN** it is expressed as a configuration entry (start URL, orientation notes, workflows, policies) with no changes to `browser/agent.py` or the browser system prompt

#### Scenario: Configuration omits low-level selectors
- **WHEN** a site configuration is authored
- **THEN** it contains business/workflow knowledge and a start URL but no element selectors, routes, or `data-testid`s — those are discovered at runtime by the generalized agent

### Requirement: Site configuration is injected into the agent at runtime
The main agent loop and the browser sub-agent SHALL receive the active site's configuration at runtime and use it as the source of site orientation, allowed workflows, and policies, replacing any hardcoded portal description previously embedded in `SYSTEM_PROMPT` or `BROWSER_SYSTEM`.

#### Scenario: Agent start URL comes from configuration
- **WHEN** a browser task begins for the active site
- **THEN** the browser sub-agent opens the start URL defined in that site's configuration

#### Scenario: Orientation notes guide the agent
- **WHEN** the site configuration includes orientation/login notes
- **THEN** those notes are supplied to the agent as context for the task

#### Scenario: Removing config knowledge does not break operation
- **WHEN** the hardcoded ShopAdmin portal map is removed from the prompts
- **THEN** the agent still operates because the equivalent orientation is provided by the site configuration

### Requirement: Existing ShopAdmin portal is represented as a configured site
The existing ShopAdmin portal SHALL be expressed as one site configuration entry and MUST remain fully operable (order lookup, refund, escalation) through the generalized agent driven by that configuration.

#### Scenario: ShopAdmin works via configuration and generic perception
- **WHEN** a customer asks for an action on a ShopAdmin order
- **THEN** the agent completes it using the ShopAdmin site configuration and the generic accessibility snapshot, not the previously hardcoded test-id selectors

### Requirement: Agent operates within the configured workflows and policies
The agent SHALL treat the configured workflows and policies as the authoritative definition of what it may do on a site, and SHALL escalate rather than improvise actions outside the configured workflows.

#### Scenario: Out-of-scope request is escalated
- **WHEN** a customer requests an action not covered by any configured workflow for the active site
- **THEN** the agent escalates instead of attempting an undefined action

### Requirement: Configuration is expressed at intent altitude in user-facing terms
Site configuration SHALL describe *what* the agent may do and *roughly where* things are, not *which* concrete element to operate. The `orientation`, `workflows`, and `policies` fields MUST be written in user-facing language (the way one would brief a new human support rep) and MUST NOT contain element selectors, `data-testid` values, CSS/XPath, URL routes/paths, or click-by-click element scripts. Identifying the specific element to act on is the runtime responsibility of the generalized browser agent, not the configuration.

#### Scenario: Orientation uses user-facing landmarks, not DOM nouns
- **WHEN** a site's `orientation` is authored
- **THEN** it refers to things a person would recognize ("the order list", "the search box", "the refund action") rather than selectors, test IDs, or routes

#### Scenario: Workflows are intent-level, not element scripts
- **WHEN** a workflow is authored (e.g. "issue a refund on an eligible order")
- **THEN** it states the goal and any business rules, and does NOT enumerate the sequence of specific buttons/inputs to click

#### Scenario: Configuration containing low-level locators is rejected as invalid
- **WHEN** a configuration entry includes a `data-testid`, CSS/XPath selector, or URL route/path in its `orientation`/`workflows`/`policies`
- **THEN** it is treated as malformed configuration (the knowledge belongs in the runtime snapshot, not the config)