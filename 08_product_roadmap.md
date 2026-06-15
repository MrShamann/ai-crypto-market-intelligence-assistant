# Product Roadmap

## Phase 0: Concept and Workflow Definition
### Objective
Define the product problem, scope, user journeys, and safety boundaries before any implementation work begins.

### Features
- workflow map
- user journey definitions
- prompt and guardrail framework
- evaluation criteria

### Risks
- over-scoping the product
- drifting into advice or prediction
- under-defining source requirements

### Success Metrics
- clear approval of product scope
- no unresolved safety ambiguities
- engineering can estimate the next phase

### Engineering Dependencies
- product requirements document
- approved source list
- safety policy definition

## Phase 1: Static Prototype Using Curated Market Examples
### Objective
Demonstrate the user experience with manually curated examples and controlled outputs.

### Features
- sample token explanations
- sample comparisons
- sample narrative summaries
- sample risk reviews

### Risks
- prototype may look richer than the underlying logic
- limited realism if examples are too polished

### Success Metrics
- users understand the product concept quickly
- stakeholders see the output format and workflow clearly
- feedback identifies which responses are most valuable

### Engineering Dependencies
- content authoring workflow
- markdown or lightweight UI shell
- review process for sample outputs

## Phase 2: Retrieval-Augmented Assistant with Trusted Sources
### Objective
Connect the assistant to approved source material so responses are grounded in retrievable context.

### Features
- source retrieval
- freshness metadata
- context snippets
- confidence-aware response generation

### Risks
- poor source quality
- stale retrieval
- source conflicts

### Success Metrics
- improved factual grounding
- lower hallucination rate
- better user trust in citations and caveats

### Engineering Dependencies
- retrieval pipeline
- source schema
- timestamped provenance
- evaluation harness

## Phase 3: Personalized Research Workspace
### Objective
Support recurring user workflows such as watchlists, saved themes, and preferred comparison frames.

### Features
- saved assets
- saved narratives
- follow-up questions
- comparison templates
- user-specific summary preferences

### Risks
- personalization bias
- unintentional overconfidence from repeated exposure
- increased privacy and logging sensitivity

### Success Metrics
- repeated usage
- faster completion of recurring research tasks
- higher satisfaction with tailored summaries

### Engineering Dependencies
- user profile storage
- preference management
- audit logging
- notification or workspace model

## Phase 4: API / Dashboard / Professional Analyst Features
### Objective
Expose the assistant through more flexible interfaces for internal teams or advanced users.

### Features
- API access for structured queries
- dashboard views for narratives and comparisons
- exportable summaries
- analyst-oriented filters and review notes

### Risks
- feature sprawl
- higher compliance burden
- stronger expectations around reliability and source coverage

### Success Metrics
- analyst adoption
- reusable output across channels
- clear business case for continued investment

### Engineering Dependencies
- API design
- auth and access control
- dashboard components
- observability and usage analytics

