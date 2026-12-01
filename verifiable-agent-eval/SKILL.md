---
name: verifiable-agent-eval
description: Run verifiable evaluations of AI agents with deterministic-first grading, a hash-chain ledger and judge/subject separation, using the open-source agent-eval-engine. Use when evaluation results must be auditable, reproducible and tamper-evident.
---

# Verifiable Agent Eval

Run agent evaluations whose scores can be audited and recomputed by anyone, using [agent-eval-engine](https://github.com/tanbopiao/agent-eval-engine) — a single-file, zero-dependency Python engine (PyPI: `agent-eval-engine`).

## When to Use This Skill

- You need evaluation results that a third party can verify, not just trust.
- You are comparing agent versions and want tamper-evident score records.
- You want to separate the judge from the judged so scores cannot be gamed.
- You are building an internal eval harness and want a verifiable core instead of a spreadsheet.

## What This Skill Does

1. **Deterministic-first grading**: items that can be graded by rules (exact match, contains, numeric, regex) never go through a semantic judge.
2. **Hash-chain ledger**: every grading step is chained — any later edit to a record breaks verification.
3. **Report root hash**: the final report is anchored by a content hash you can recompute.
4. **Separation discipline**: the engine refuses to grade when judge and subject come from the same source, or when the subject was never registered.
5. **Honest pendings**: items needing semantic judgment are held as `PENDING_SEMANTIC` (or marked `UNCERTAIN` when two judges disagree) instead of guessing a score.

## How to Use

### Basic Usage

Install and smoke-test:

```bash
pip install agent-eval-engine
# from a source checkout you can also run:
python3 评测引擎.py selftest   # 23-check self test
python3 评测引擎.py demo       # end-to-end demo with deterministic items
```

### Advanced Usage

Run the engine as an MCP server (STDIO) and register it with your Claude client, so the agent can seal questions, collect controlled answers, grade them and extend the ledger in-session. Keep the ledger file in version control so the chain survives across runs.

### Design the eval before running it

1. Write each item so the expected answer is checkable by rule where possible.
2. Register the subject(s) under test — unregistered subjects are refused by design.
3. Seal the question set before the subject sees it.
4. Grade, then verify the ledger chain and the report root hash before citing any score.

## Example

**User**: "Grade my extraction agent against these 20 cases and make the results checkable."

**Output**: the skill walks Claude through sealing the case set, running controlled answers, deterministic grading, verifying the hash chain, and producing a report with a root hash — plus a `PENDING_SEMANTIC` list for the cases that genuinely need a semantic judge instead of invented scores.

## Tips

- Treat `PENDING_SEMANTIC` as a feature: an honest pending beats a plausible fabricated score.
- Mount an external judge for semantic items; the engine records `UNCERTAIN` when two judges disagree rather than averaging away the doubt.
- The local hash chain protects against silent tampering, not against an attacker who can rewrite your local files — publish or commit the ledger for real verifiability.

## Common Use Cases

- Regression evaluation before shipping a new agent version.
- Public benchmarks where scores must be recomputable by readers.
- Procurement or vendor comparisons where both sides audit the grading trail.
