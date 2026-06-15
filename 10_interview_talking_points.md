# Interview Talking Points

## 10 Talking Points for Interviews
1. I designed this as an information product, not a trading tool, because the core user problem is interpretation rather than execution.
2. The hardest product challenge is not generation. It is grounding, freshness, and intent classification.
3. I treated trust as a product requirement, not just a policy issue.
4. I separated workflow design into retrieval, reasoning, guardrails, and evaluation so the system is easier to build and safer to scale.
5. I intentionally designed the assistant to be useful even when it cannot fully answer the question.
6. I used non-advisory language because crypto users are highly exposed to overconfident claims.
7. The evaluation framework is built around regression testing and red-team prompts, not just subjective review.
8. The handoff document is written so engineering can estimate, implement, and test the product without guessing at intent.
9. The roadmap moves from static examples to retrieval, then to workspace features and professional surfaces.
10. The project shows how I translate a messy, ambiguous AI concept into product logic that can actually be shipped.

## 5 Likely Interview Questions and Strong Answers
### 1) Why focus on crypto?
Crypto is a high-noise, high-ambiguity domain where users need context, not just information. It is a strong test case for AI product design because trust, freshness, and interpretation matter.

### 2) Why not build a trading assistant?
Trading introduces a different risk profile and changes the product from interpretation to execution. This case study is intentionally centered on understanding, which is the cleaner and more defensible product wedge.

### 3) How do you keep the system safe?
By combining intent classification, retrieval constraints, explicit uncertainty language, advice refusal patterns, evaluation gates, and human-review escalation for sensitive cases.

### 4) What makes this commercially credible?
It solves a real workflow problem: helping users and analysts reduce research time and navigate fragmented market context. The design is structured enough to support product development, but narrow enough to be credible.

### 5) How would you measure success?
I would measure factual grounding, non-advisory compliance, usefulness, user intent alignment, and regression performance on risky prompts. The goal is trustable understanding, not market prediction.

## 5 Tradeoffs in This Product
- breadth versus depth of source coverage
- concise summaries versus richer analysis
- strong safety filtering versus answer completeness
- generic experiences versus personalized research workflows
- rapid iteration versus stricter review for sensitive content

## Why This Project Is Relevant to AI Product Manager Roles
This project covers the full AI PM surface area:

- problem framing
- user journey definition
- workflow architecture
- prompt and context design
- evaluation and QA design
- risk and compliance guardrails
- engineering handoff
- roadmap thinking

## Why This Is Relevant to CoinMarketCap-Like Companies
Products in this category live at the intersection of market data, content, and user trust. A market intelligence assistant is relevant because it can sit above raw data to help users interpret tokens, narratives, comparisons, and risk signals at scale.

This kind of experience is especially useful for companies that need to turn complex market information into accessible, structured, and trustworthy product surfaces.

