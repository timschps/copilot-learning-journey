# ROI Methodology

This document explains the assumptions behind the Learning Journey ROI estimate.

## Philosophy

The ROI calculation is an **illustrative estimate**, not an audit. We optimize for:
- Transparency over precision
- Ranges over single numbers
- User trust over impressive-looking savings

## Session Classification

Each session is classified into exactly ONE dominant type (no stacking):

| Type | Detection Rule | Rationale |
|------|---------------|-----------|
| **Quick Q&A** | ≤2 turns AND 0 files touched | Simple lookup, explanation, or brainstorm |
| **Code Generation** | 1–5 files touched | Active coding with AI assistance |
| **Deep Build** | 5+ files OR 10+ turns with files | Complex implementation session |
| **Workflow/Automation** | Has refs (commits/PRs) OR uses skills/plugins/MCP | Orchestration-level work |

Priority: Workflow > Deep Build > Code Generation > Quick Q&A

## Time-Saved Multipliers

These are based on developer productivity research and conservative real-world estimates:

### Quick Q&A (2 / 5 / 8 minutes)
- **What it replaces:** Searching Stack Overflow, reading docs, asking a colleague
- **Conservative (2 min):** The question was simple, they'd have found it fast
- **Moderate (5 min):** Typical search-read-understand cycle
- **Aggressive (8 min):** Complex question that would require multiple sources

### Code Generation (10 / 20 / 35 minutes)
- **What it replaces:** Writing boilerplate, implementing standard patterns, debugging typos
- **Conservative (10 min):** Simple scaffolding they could type quickly
- **Moderate (20 min):** Standard implementation with some thinking required
- **Aggressive (35 min):** Non-trivial logic they'd need to design and test

### Deep Build (30 / 60 / 120 minutes)
- **What it replaces:** Multi-file feature implementation, refactoring, architecture work
- **Conservative (30 min):** They had a clear plan, AI just accelerated execution
- **Moderate (60 min):** AI helped with both design and implementation
- **Aggressive (120 min):** Complex task that would take half a day manually

### Workflow/Automation (20 / 45 / 90 minutes)
- **What it replaces:** Manual PR creation, multi-step processes, cross-service orchestration
- **Conservative (20 min):** Simple automation of a known process
- **Moderate (45 min):** Process that requires context switching and coordination
- **Aggressive (90 min):** Complex workflow spanning multiple tools/repos

## Cost Baseline

| Plan | Monthly | Annual |
|------|---------|--------|
| Individual (Copilot Pro) | $19 | $228 |
| Business | $39 | $468 |
| Enterprise | $39 | $468 |

## Break-Even Calculation

Break-even = Monthly cost ÷ (working days × hourly rate equivalent)

At moderate estimate, if you save 20+ min/day on average, the tool pays for itself
many times over at any professional hourly rate.

## What's NOT Counted

- Reduced cognitive load and context-switching cost
- Learning acceleration (getting up to speed in new domains)
- Quality improvements (fewer bugs from AI-assisted review)
- Creative ideation and brainstorming value
- Confidence boost from having an "always available" collaborator

These are real but hard to quantify — we note them qualitatively only.
