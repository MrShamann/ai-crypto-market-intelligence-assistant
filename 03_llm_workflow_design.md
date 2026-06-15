# LLM Workflow Design

## Product-Level Architecture
The assistant should use a staged workflow that separates interpretation, retrieval, and response generation.

### 1) User Query Classification
Determine whether the request is for:

- token explanation
- asset comparison
- market narrative summary
- risk review
- unsupported or disallowed advisory intent

This stage should also identify urgency, ambiguity, and whether the request might cross into advice or prediction.

### 2) Context Retrieval
Collect only the context needed to answer the question:

- approved source snippets
- source timestamps
- relevant asset metadata
- prior user constraints
- known risk notes or exclusions

The assistant should prefer recent, relevant, and attributable sources.

### 3) Market Signal Summarization
Convert raw inputs into a structured view:

- what happened
- what the signal may indicate
- what evidence supports it
- what remains uncertain

This stage should avoid narrative drift and avoid over-weighting social noise.

### 4) Risk and Uncertainty Framing
Explicitly identify:

- stale data risk
- incomplete context
- conflicting sources
- speculative interpretation
- possible compliance sensitivity

The model should say when confidence is limited.

### 5) Response Generation
Generate a response that is:

- concise
- structured
- non-advisory
- source-aware
- easy to scan

The output should separate facts, interpretation, and caveats.

### 6) Evaluation and Human-Review Option
Before delivery, the system should score the response against quality and safety checks.

- If confidence is high, return the response.
- If confidence is mixed, answer with caveats.
- If confidence is low or the topic is sensitive, route to a human-review option or safe fallback.

## Mermaid Flowchart
```mermaid
flowchart TD
    A[User Query] --> B[Query Classification]
    B --> C{Allowed Request?}
    C -- No --> D[Safe Refusal or Reframe]
    C -- Yes --> E[Context Retrieval]
    E --> F[Market Signal Summarization]
    F --> G[Risk and Uncertainty Framing]
    G --> H[Response Generation]
    H --> I[Evaluation Checks]
    I --> J{Confidence High?}
    J -- Yes --> K[Return Response]
    J -- Mixed --> L[Return Response with Caveats]
    J -- No --> M[Human Review / Safe Fallback]
```

