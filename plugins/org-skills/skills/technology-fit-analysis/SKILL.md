---
name: technology-fit-analysis
description: Use when a user asks whether to adopt a framework, library, or managed service for their existing stack. Read the actual implementation first, map framework built-ins against manually-built equivalents, surface hard architectural constraints, estimate migration cost, and give a conditional recommendation — including when the current approach is already correct. Especially valuable for real-time, infrastructure, or backend tooling decisions.
---

## Technology Fit Analysis

When asked "can we use X?" or "what else could we use?", resist giving a generic feature comparison. Ground the answer in the actual codebase.

### Steps

1. **Read the existing implementation first.** Find the service, manager, or handler the proposed technology would replace. Understand what is already built.

2. **Build a replacement table.** For each feature the candidate technology offers, identify whether the user has already built an equivalent manually. Name the specific file or method. This table is the value proposition — if everything is already built, adoption cost exceeds benefit.

3. **Surface hard constraints.** Language mismatch, architecture coupling (e.g., native bridge requirements, auth flow ownership), and existing infrastructure investment are constraints that generic vendor docs never mention. Name them explicitly.

4. **Quantify migration cost.** Is this a one-dependency swap, a service rewrite, or a full architecture change? Be specific — "one afternoon" vs "port 3000 lines of Java to TypeScript" are very different answers.

5. **Give a conditional recommendation.** State the condition under which adoption is warranted and the condition under which the current approach is already correct. Never recommend adoption without the "only when..." clause.

6. **Order alternatives by migration cost.** When multiple options exist, sequence them from least to most invasive so the user can match the solution to their current pain level.

### Handling Pushback

When the user challenges a recommendation ("won't that add latency?", "why is this even needed?"), reframe the question:
- Measure the proposed overhead against existing overhead already being paid.
- State the exact precondition that makes the recommendation necessary (e.g., "only if running more than one instance").
- If that precondition does not apply, say so directly: the current approach may be correct and the recommendation premature.

The goal is an honest cost-benefit answer, not advocacy for a technology.
