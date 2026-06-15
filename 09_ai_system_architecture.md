# AI System Architecture

## Product-Level Architecture
The system is organized as a layered product architecture so that interpretation, safety, and delivery can be evaluated independently.

### 1) User Input Layer
Captures the user’s request, the intended task, and any explicit constraints such as asset names, comparison pairs, time ranges, or desired level of detail.

### 2) Intent Classification Layer
Determines whether the request is a token explanation, asset comparison, narrative summary, risk review, or an unsupported advisory request.

### 3) Context Retrieval Layer
Pulls approved source snippets, timestamps, asset metadata, and relevant notes needed to answer the query with grounding.

### 4) LLM Reasoning Layer
Transforms retrieved context into a structured interpretation while keeping facts, interpretation, and uncertainty separate.

### 5) Risk and Compliance Guardrail Layer
Checks for advice language, promotional tone, unsupported claims, stale context, and regulated or sensitive phrasing.

### 6) Evaluation Layer
Scores the response against factual grounding, clarity, safety, and intent fit before output is returned.

### 7) UX Output Layer
Presents the result in a readable format such as a summary card, comparison table, or risk brief with explicit caveats.

### 8) Logging and Feedback Loop
Captures intent classification, source usage, safety outcomes, and user feedback to support regression testing and product iteration.

## Mermaid Architecture Diagram
```mermaid
flowchart LR
    A[User Input Layer] --> B[Intent Classification Layer]
    B --> C[Context Retrieval Layer]
    C --> D[LLM Reasoning Layer]
    D --> E[Risk and Compliance Guardrail Layer]
    E --> F[Evaluation Layer]
    F --> G[UX Output Layer]
    G --> H[Logging and Feedback Loop]
    H --> C

    E --> I{High Risk or Low Confidence?}
    I -- Yes --> J[Human Review / Safe Fallback]
    I -- No --> F
```

## Layer Responsibilities
- The input layer captures intent without assuming it.
- The retrieval layer only supplies approved context.
- The reasoning layer produces explanations, not recommendations.
- The guardrail layer blocks unsafe or unsupported output.
- The evaluation layer enforces quality before the user sees the response.
- The logging loop creates a foundation for iteration and auditability.

