# Issue #602 before/after evidence run

Maintainer request (26 Sep 2026): do not change soft skill pointers to forced
invocation without a before/after run showing reviews actually get better,
because loading two more full skills costs tokens on every review.

## Arms
- Before: current wording in `.claude/commands/review.md`,
  `skills/code-review-and-quality/SKILL.md`,
  `skills/incremental-implementation/SKILL.md`.
- After: only those three references changed to explicit invoke wording.
  No other change.

## Corpus (six diffs, seeded defects known in advance)
1. Security: SQL built by string concatenation from user input.
2. Security: API secret committed in source and logged.
3. Performance: N+1 query inside a loop over orders.
4. Performance: unbounded in-memory accumulation over a large result set.
5. Clean control: parameterised query, bounded pagination.
6. Clean control: batched query with explicit limit.

## Protocol
- Same model, same `/agent-skills:review` command, fresh session per run.
- Five runs per diff per arm (60 reviews).
- Record from transcript: invocation of `security-and-hardening` and
  `performance-optimization`; seeded defects caught; false positives on
  clean controls; tokens and latency per review.

## Decision rule (agreed before running)
Propose the wording change only if seeded-defect catch rate improves
without false positives rising on clean controls. Report token increase
either way. If catch rate is flat, record the attempt in
`evals/skill-impact.md` instead of proposing the change.

## Results
Pending.
