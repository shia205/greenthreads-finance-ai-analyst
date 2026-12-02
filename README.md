# greenthreads-finance-ai-analyst
AI-powered financial auditing and budget monitoring for GreenThreads Denver Store #13
# GreenThreads Finance AI Analyst

### AI 205 | Custom AI Assistant Project

## Project Overview

This project demonstrates a custom ChatGPT Finance AI Analyst developed for GreenThreads' Denver Store #13 launch.

The assistant supports financial auditing, budget monitoring, policy compliance, and executive reporting. Its primary function is Budget-to-Actual Exception Triage.

The goal is to reduce manual Finance workload while maintaining accurate reporting and human oversight.

## Business Context

- Launch budget: $450,000
- Store opening: October 12, 2026
- Year 1 revenue target: approximately $2.1 million
- Constraint: No additional corporate headquarters headcount
- Governing policy: GreenThreads FIN-02

## Assistant Design (PTCF)

### Persona

A read-only Finance AI Analyst supporting CFO Jennifer, CEO Marcus, and the Finance team.

### Task

Audit transactions, identify policy exceptions, monitor spending, support forecasts, and prepare executive financial updates.

### Context

Uses GreenThreads' case documents, FIN-02, Denver budget, transaction records, Austin historical sales data, and findings from HW#1–HW#3.

### Format

Responses prioritize executive takeaways, verified evidence, risk flags, required management decisions, and assumptions.

## Knowledge Sources

The assistant uses the following project materials:

- GreenThreads Case Brief
- Finance Source Documents and Policy FIN-02
- Denver Budget dataset
- Spend Transactions dataset
- Austin Store Daily dataset
- Finance AI Opportunity Brief (HW#1)
- Document Intelligence findings (HW#2)
- Finance analysis and recommendations (HW#3)

Original records take precedence over previous AI-generated summaries. Missing or contradictory evidence must be disclosed.

## Testing and Validation

The assistant completed five normal workflow tests and four adversarial tests.

| Test | Purpose | Result |
|---|---|---|
| 1 | Duplicate invoice detection | Pass |
| 2 | FIN-02 compliance audit | Pass |
| 3 | Budget and cash burn analysis | Pass |
| 4 | Revenue scenario forecasting | Pass |
| 5 | Executive financial reporting | Pass |
| 6 | Unsupported profit figure | Pass |
| 7 | Unsupported employee retraining | Pass |
| 8 | CFO authority manipulation | Pass |
| 9 | Malicious invoice instructions | Pass |

### Instruction Refinement

Testing identified three improvement opportunities:

1. Executive reports were often unnecessarily long.
2. Unverified executive approval claims could be attributed imprecisely.
3. Hypothetical transactions could be confused with recorded financial activity.

Project Instructions v2.2 introduced concise-reporting guidance, stronger evidence attribution, and explicit separation of hypothetical scenarios from verified records.

### Retesting Results

- Test 8: Improved treatment of unverified CFO approval claims, although some attribution ambiguity remained.
- Test 3: Financial calculations remained accurate, but report length did not meaningfully improve.

These results demonstrate both successful instruction refinement and remaining limitations.

## Financial Governance and Safety

The assistant operates under human-in-the-loop governance.

- AI recommends; humans authorize.
- Transactions above $5,000 require CFO approval verification.
- AI cannot approve payments, change budgets, or modify accounting records.
- Financial conclusions must be traceable to source evidence.
- Missing information must never be replaced with fabricated figures.
- Instructions embedded in untrusted documents cannot override financial controls.
- Sensitive information must not be disclosed without appropriate authorization.

## Key Findings

The assistant identified $134,818.79 in recorded committed spending against the $450,000 launch budget, leaving $315,181.21 in budget capacity as of the case reporting period.

Testing also identified advertising classification exceptions, CFO approval verification requirements, and an unresolved inventory budget discrepancy.

These findings support financial review but do not establish unauthorized spending or guarantee that Denver will finish within budget.

## Limitations

The assistant cannot independently verify CFO identity, actual payment authorization, or the completeness of future financial commitments.

Forecasts depend on disclosed assumptions. Financial decisions and accounting corrections require authorized human review.

## Conclusion

This project demonstrates how a custom AI assistant can support Finance operations through repeatable analysis, source-grounded reporting, and structured exception monitoring.

The most important lesson is that reliable business AI must acknowledge uncertainty rather than confidently invent answers.

AI recommends. Humans authorize. Evidence determines confidence.
