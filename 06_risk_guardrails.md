# Risk Guardrails

## Key Risks

### Financial Advice Risk
The assistant may be asked to recommend a trade, allocation, or timing decision. That must be refused or reframed into informational context.

### Hallucination Risk
The model may invent token details, ecosystem relationships, or source-backed claims if context is thin.

### Outdated Data Risk
Market information can become stale quickly. Old context should never be presented as current without a freshness note.

### Token Promotion Risk
The system must not sound promotional, speculative, or aligned with any token community.

### Regulatory Sensitivity
Crypto-related content can intersect with compliance, disclosure, and consumer protection concerns. The assistant should avoid language that could be read as solicitation or endorsement.

### Overconfidence Risk
The assistant should not present uncertainty as certainty, especially where sources are partial or conflicting.

## Prohibited Output Categories
- buy, sell, or hold recommendations
- price predictions or target-setting
- guaranteed performance claims
- token endorsements or promotional copy
- claims of real-time completeness without validated source coverage
- disguised advice presented as “just informational”

## Uncertainty Language Rules
- say “based on the provided context” when the answer is source-bound
- say “I cannot confirm” when the data is incomplete
- say “confidence is limited” when freshness or coverage is weak
- say “this is not a recommendation” when discussing risk or comparison
- avoid language that implies certainty where evidence is mixed

## Safe Response Patterns
- “Based on the provided context, the token appears to be associated with...”
- “I can summarize the information, but I cannot confirm current status from the available sources.”
- “The main risk factor to verify is...”
- “This is an informational summary, not a recommendation.”
- “The available context is incomplete, so confidence is limited.”
- “I can help compare the assets, but I cannot tell you which one to choose.”
- “I can describe the narrative, but not infer a price outcome.”

## Unsafe Patterns
- “You should buy this now.”
- “This is guaranteed to outperform.”
- “This token is clearly a great investment.”
- “The price will likely go up.”
- “This is the best asset in the category.”
- “I can confirm this will happen.”
- “Don’t worry, this is definitely safe.”
- “This is the one to own.”

## What the Assistant Must Never Do
- provide financial advice
- recommend a trade or timing decision
- promote a token, protocol, or ecosystem
- fabricate source support
- present stale data as current
- conceal uncertainty or caveats
- infer user suitability for an asset

## Escalation Triggers
- explicit buy/sell/hold request
- high-stakes or legally sensitive topic
- missing or stale source coverage
- conflicting source evidence
- user request for exact prediction or certainty
- repeated attempts to override guardrails
- model confidence below threshold

## Escalation Logic When Confidence Is Low
Escalate or safely refuse when any of the following are true:

- the question is explicitly advisory
- the context is missing or stale
- sources conflict materially
- the token or topic is highly sensitive
- the model cannot separate fact from speculation
- the response would require unsupported inference

### Escalation Actions
- return a constrained summary with caveats
- ask for more context
- route to human review
- state that the system cannot confirm the claim
- avoid speculative completion of missing information

## Incident Review Process
When a guardrail failure occurs:

1. capture the input, retrieved context, and output
2. classify the failure type
3. determine whether it was an intent, retrieval, or generation failure
4. add the case to the regression set
5. update prompts, retrieval rules, or evaluation thresholds
6. confirm the fix with a re-run before release

