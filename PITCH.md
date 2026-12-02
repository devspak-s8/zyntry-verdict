# Zyntry Verdict: The AI Courtroom

**One line:** Zyntry Verdict verifies what the machines make. Three
adversarial agents put AI-generated work on trial against sealed standards
the AI can never read, and a claim only counts when an executed test proves
it.

## The problem, measured

Self-verification fails quietly. While validating multi-agent verification
against open models, we found three frontier models (llama-3.3-70b,
llama-3.1-8b, glm-4.7) silently dropping the verification protocol: zero
claims formed across more than 100 live calls while every surface metric
said the system was healthy. We found it, fixed it, and published the data.
That finding is the thesis: single-model grading fails in ways nobody
notices, and you need adversarial infrastructure just to see the failure.

## The product

Three AI agents with deliberately separated interests. An Investigator
reads the real artifact in a sandbox. A Challenger writes NEW exploit tests
to break the work. A Proponent fixes what gets proven broken. Claim status
is derived by the court from executed evidence, never declared by the
model. The standard is sealed: hidden tests staged physically outside the
agent sandbox, so the AI under judgment cannot read, write, or run them.

Every exploit the Challenger proves is promoted into the sealed standard
permanently. The bug caught on run one can never silently return on run
forty. That precedent ledger is the moat: it compounds with every verdict
and only exists inside our platform.

## Live traction (month one)

- 3,857 npm downloads in the first 10 days, best day 1,142
- 41 signups, 9 running on their own model keys (BYOK)
- 29 completed verdicts on the hosted court
- First partner pilot activated: $25 in credits redeemed on their own key
- 6 verified domains shipped with zero engine changes: code,
  infrastructure config, data analysis, system prompts, business
  documents, structured data
- 20 MCP tools for AI coding agents, an SDK, and a GitHub Action
- Pricing live: $0.03 triage / $0.75 full trial per verdict, refunds on
  interruption

## The honesty record

The court refused to certify our own engine twice during dogfooding, and
both times it was right and we were wrong. One of our own case packs
scores 0/5 against the court. Three production bugs found by our own
testing this month, fixed same day, published same day. All of it is in
the public records. A verification company that hides its losses would be
lying to you. We do not.

## The learning loop (why compute matters)

Every verdict produces verified outcomes: exploits that proved real
flaws, fixes that passed sealed standards. That is training data with
labels from execution, not from a model grading itself. The loop is built
and deployed end to end: learn extracts training data with full
provenance, you fine-tune, the court re-judges the post-trained model on
sealed tests it never saw, and a Wilson 95% confidence interval gate
decides adoption. No statistical separation, no promotion.

When models start improving themselves, someone has to prove the
improvement is real. That is the layer we are building, and compute turns
it from architecture into a demonstration.

## Try it

No signup, no key, one command:

```
npx zyntry-verdict@latest demo
```

Hosted court: https://verdict.zyntry.space
Public records, losses included: https://github.com/devspak-s8/zyntry-verdict
Product docs: https://zyntry.space/products/zyntry-verdict/docs
Changelog: https://verdict.zyntry.space/docs/changelog
