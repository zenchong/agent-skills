# Run sheet — #602 evidence

## Setup once
```bash
git clone https://github.com/zenchong/agent-skills.git
cd agent-skills
git checkout evidence-602
```
Install the plugin from this local clone in Claude Code:
`/plugin marketplace add ./` then install agent-skills, or run
`claude --plugin-dir .` per upstream README local/development path.
Record model name and Claude Code version in results.

## Before arm (current wording, branch evidence-602 as-is)
For each diff 1-6 in corpus.md, five times:
1. Fresh Claude Code session.
2. Paste only the code block, ask: `Review this change with /agent-skills:review`
   Do not paste the seeded-defect line.
3. Record: security-and-hardening invoked? performance-optimization
   invoked? seeded defect caught? false positives? tokens, latency.

## After arm (invoke wording)
Apply only the three wording changes, commit on a scratch branch
`evidence-602-after`, reinstall/reload plugin, repeat identical runs.

Wording changes:
- `.claude/commands/review.md` lines 4-5: `(Use X skill)` ->
  `Invoke the agent-skills:X skill for this axis.`
- `skills/code-review-and-quality/SKILL.md`: `see X` -> `Invoke the X skill ...`
- `skills/incremental-implementation/SKILL.md` commit step likewise.

## Results table
| Arm | Diff | Run | Sec invoked | Perf invoked | Defect caught | False positives | Tokens | Latency |
|---|---|---:|---|---|---|---|---:|---:|
| before | 1 | 1 |  |  |  |  |  |  |

Fill 60 rows. Summarise invocation rate, catch rate, false-positive
rate, mean tokens and latency per arm. Apply decision rule in README.
