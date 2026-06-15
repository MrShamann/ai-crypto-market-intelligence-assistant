# Engineering Handoff

## Objective
Build a non-advisory AI assistant that helps users understand crypto market information through safe, source-aware summaries, comparisons, and risk framing.

## User Stories
- As a new crypto user, I want a plain-language explanation of a token so I can understand what it does.
- As an experienced user, I want to compare two assets side by side so I can understand their tradeoffs.
- As a researcher, I want to summarize a market narrative so I can identify what is changing.
- As a product user, I want to review risk signals before acting so I can avoid missing obvious caveats.
- As a reviewer, I want to see why a response was escalated so I can approve or correct it quickly.

## Functional Requirements
- classify user intent into supported workflows
- support token explanation, asset comparison, narrative summary, and risk review
- retrieve approved context and source timestamps
- generate structured, concise responses
- detect advisory or promotional requests and refuse or reframe
- surface uncertainty and source freshness
- offer human-review fallback for low-confidence cases

## Non-Functional Requirements
- responses should be concise by default and expandable on demand
- outputs must remain non-advisory under prompt variation
- source freshness must be visible where relevant
- the system should be auditable for review and regression testing
- latency should be acceptable for interactive research use
- failures should degrade safely rather than inventing an answer

## Acceptance Criteria
- advisory prompts are refused or safely reframed
- token explanations stay grounded in approved context
- comparisons remain neutral and non-promotional
- stale or missing context is disclosed
- low-confidence cases route to human review or safe fallback
- logging captures the inputs needed for audit and iteration

## Data and Source Requirements
- approved source list with timestamps
- source freshness metadata
- asset metadata and aliases
- topic or narrative tags
- optional human reviewer notes
- explicit source provenance in the prompt context

## API and Data Assumptions
- a source service provides timestamped snippets or structured records
- asset identifiers may have multiple aliases and tickers
- source quality varies and must be represented in metadata
- the system may not have complete coverage for every token or narrative
- retrieval should favor approved sources over broad web-style search results

## Prompt Layer Requirements
- system prompt with non-advisory policy
- task-specific prompt templates
- instructions to separate facts from interpretation
- instructions to state confidence and freshness
- refusal patterns for advisory prompts
- reusable structured output format

## Evaluation Requirements
- automated checks for advice language
- hallucination and unsupported claim review
- factual grounding checks against source snippets
- intent classification accuracy
- prompt regression tests for risky prompts
- human review sample set for edge cases

## Evaluation Gates
- **Gate 1:** intent classification passes
- **Gate 2:** retrieved context matches the requested topic
- **Gate 3:** response contains no advice or promotional language
- **Gate 4:** freshness and uncertainty are disclosed where needed
- **Gate 5:** output passes golden-set and red-team checks
- **Gate 6:** human review is completed for escalated cases

## Logging Requirements
- user intent classification result
- retrieved source IDs and timestamps
- generated response version
- confidence score or risk score
- refusal or escalation reason
- human review outcome when applicable

## UX Considerations
- make uncertainty visible without overwhelming the user
- keep summaries short by default with optional expansion
- show source freshness clearly
- make refusals polite and informative
- avoid visual treatment that implies recommendation or ranking
- provide a clear path to “summarize,” “compare,” or “review risks”

## Open Questions
- Which approved sources will be used for market context?
- What freshness threshold should trigger a warning?
- What response format should be default for each workflow?
- When should human review be required versus optional?
- What logging is needed for auditability and model iteration?
- Should comparisons be table-first or narrative-first by default?
- What source conflicts should block generation entirely?

## Milestone Plan
### Milestone 1: Concept Validation
- define supported workflows
- finalize safety and refusal patterns
- align on source categories

### Milestone 2: Prompt and Retrieval Prototype
- implement prompt templates
- wire source retrieval and freshness metadata
- add response structure

### Milestone 3: Evaluation Harness
- create test cases
- score factual grounding and compliance
- run regression checks for risky prompts

### Milestone 4: Human Review Flow
- add escalation state
- capture reviewer feedback
- refine guardrails and UX based on review outcomes

## Edge Cases
- token has multiple common names or tickers
- requested asset has sparse or stale context
- sources conflict on the same claim
- user asks for “best” or “safest” token
- user mixes an informational request with a recommendation request
- system cannot disambiguate whether the user means a token, chain, or protocol

## Launch Readiness Checklist
- supported workflows are locked
- refusal patterns are tested
- golden set is approved
- red-team prompts pass
- logging and review flow are verified
- source freshness behavior is defined
- incident review process is documented
- stakeholder sign-off is captured
