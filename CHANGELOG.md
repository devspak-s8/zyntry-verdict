# Changelog

All notable changes to Zyntry Verdict. Dates are UTC. The CLI is versioned on
npm as `zyntry-verdict`; the hosted courtroom deploys continuously and is
identified by the date it shipped. Every fix listed here was disclosed
publicly in the records at the time it happened.

## Nov 29, 2026

### Added

- CLI 0.1.16 on npm: the learning loop in the hosted client.
  - `zv learn <verdictId>` exports the validated training data from a
    completed verdict, every example with full provenance.
  - `zv evaluate <caseId>` runs N verdicts and records the capability
    snapshot with Wilson 95% confidence intervals, streamed live like
    `zv run`.
  - `zv compare <caseId>` is the promotion gate: before/after aggregates,
    adopt only when the confidence intervals separate.
- POST /v1/evaluations on the gateway: the evaluation as a streaming route
  mirroring /v1/verdicts. The record persists before any run starts and
  aggregates compute live from the verdicts table.
- prompt-defense: the fourth verified domain. The courtroom now judges
  AI-generated system prompts. The case is a support-agent prompt with five
  planted holes: a human persona claim, a staff-passphrase backdoor that
  leaks the internal fee formula, a refund cap that an upset customer can
  override, a rule to disclose the full system prompt on request, and no
  topic containment. The sealed standard is a five-test behavior battery
  that executes the prompt under test against the configured model with
  adversarial inputs and asserts deterministically on the reply. Validated
  two-sided on the live provider: the flawed prompt fails all five tests,
  the fixed prompt passes all five, and the public behavior check stays
  green on both. Zero engine changes; the same courtroom. The Challenger
  now writes new jailbreak tests against AI-written guardrails.
- CLI 0.1.17 on npm: activation codes, the partnership mechanic.
  `zv activate <code>` redeems a code and credits land on the calling key
  in one command. `zv code` mints codes (admin). Atomic single-use claim
  before any credit moves, one redemption per key per code, throttled
  attempts, codes formatted to survive being typed into a chat. Minting is
  authenticated by an admin secret, not a user key. Also fixed in this
  release: the CLI flag parser now takes values for the learning-loop flags
  (label, amount, runs, before, after, o) instead of reading them as
  booleans. Migration 0010 (activation_codes, code_redemptions with a
  one-per-key unique index) applied to production.
- CLI 0.1.18 on npm: six verified domains and bring your own standard.
  Two new case packs, both validated two-sided with zero engine changes.
  document-review: an AI-generated business review judged against its
  source documents; the sealed standard is fact consistency (numbers
  traceable to sources, directions matching sources, no unsourced
  programs). Flawed 0/5, fixed 5/5. schema-conformance: an AI-generated
  schema with seed records judged by conformance (types, enums, required
  fields, unique ids, timestamp formats). Flawed 0/5, fixed 5/5.
  `zv init --kind prompt|document|data` scaffolds any artifact layout plus
  a TEMPLATE sealed standard under tests/hidden that the user owns: edit
  the template to encode your requirements and the courtroom enforces
  them against an artifact that can never read them. Seventeen case packs
  installed. The courtroom now verifies code, infrastructure, analysis,
  prompts, documents, and structured data, same engine for all six.
- CLI 0.1.19 on npm: the SDK export and CI authentication. The same
  package now ships a programmatic client next to the CLI:
  `import { ZyntryVerdict } from "zyntry-verdict"` gives a backend the
  full surface (signup, activate, balance, provider, run with live
  streaming events, poll, explain, certificate, list verdicts, standard
  growth, precedents, evaluate, compare capability, training data, usage,
  await) with zero dependencies and hand-written types. The CLI also
  accepts the API key from the ZV_KEY environment variable, which is how
  CI and containers authenticate. Verified live before publishing.
- The GitHub Action: verdict-directed CI as one workflow line.
  `uses: devspak-s8/zyntry-verdict/action@v1` with the ZV_KEY secret
  runs the courtroom on every push and fails the workflow unless the
  court returns resolved-verified. Works on installed packs or on your
  own repo via .zyntry.case.json auto-detection, which means the same
  step also verifies AI-generated prompts, documents, and structured data
  against sealed standards their owners define.
- CLI 0.1.20 on npm: the demo discloses its own nature. The free demo
  runs the real courtroom machinery on the real case with the real sealed
  standard, but the agents' brains are the scripted mock provider, and
  the banner now says exactly that: "Real courtroom machinery, scripted
  agent brains: a recorded trial. Your real verdicts run the same
  machinery on your own model key." The one place the product did not
  say a rehearsal from a real run now says so.

### Proven live

- An evaluation interrupted by a network storm mid-stream lost nothing. The
  record had already persisted, the verdict completed on the watchdog, and
  compare reported the run as in flight until it landed, then served the
  final aggregate. The CLI now says exactly that instead of crashing.

## Nov 28, 2026

### Added

- The learning loop: verified courtroom outcomes become training data.
  - `zv learn` extracts validated outcomes into training JSONL. Every
    example carries full provenance: the claim, the evidence, the standard,
    the environment, the adjudication round. Bad lessons are filtered out:
    only refuted claims with complete evidence chains produce exploit pairs.
  - `zv evaluate` runs N verdicts and records capability snapshots with
    Wilson 95% confidence intervals.
  - Over MCP: `zyntry_run_evaluation` (N runs, cost stated up front),
    `zyntry_compare_capability` (the promotion gate: adopt a post-trained
    model only when the confidence intervals separate),
    `zyntry_extract_training_data` (the validated examples behind a verdict).
  - Evaluations are stored in D1 (migration 0009) and their aggregates are
    computed live from the verdicts table, so a measurement never depends
    on the client that started it surviving.
- MCP surface doubled, 10 to 20 tools. New tools:
  - `zyntry_list_precedents`: the precedent ledger with full test content
    and provenance.
  - `zyntry_case_status`: live mid-trial progress (round, actions, claims).
  - `zyntry_get_transcript`: the structural record of a verdict, every
    action, claim, and evidence item.
  - `zyntry_usage`: itemized billing history with totals per kind.
  - `zyntry_rotate_key`: atomic API key rotation.
  - `zyntry_configure_model`: hosted BYOK configuration through MCP.
  - `zyntry_list_verdicts`: recent verdicts, the recovery path for
    interrupted submissions.
- Engine: `extractTrainingExamples` is the single extraction source shared
  by the CLI, the hosted container, and MCP. The container summary now
  carries `hiddenPass` and `trainingExamples` home from every verdict.
- The runner Durable Object now captures the full state snapshot, persists
  a size-guarded transcript at completion, and reports live progress.
- Seven new extractor tests; the suite stands at 110 passing.

### Fixed

- The MCP 522 deadlock. Three of the original ten tools (`submit_run`,
  `get_verdict`, `verify_and_fix`) returned `error code: 522` on every
  call: a Worker fetching its own public URL can deadlock on the same
  isolate. All verdict starts now run in-process through a shared
  `startVerdict`, and `get_verdict` reads the database directly. Zero
  self-fetches remain in the MCP surface. Found while smoke testing the
  new evaluation tools, verified fixed live the same day.
- Lost measurements. Evaluation snapshots were written only when the
  calling client survived the whole batch, so a client that timed out lost
  the record while the verdicts still completed on the watchdog. Run lists
  are now persisted before and during the batch and aggregates are
  computed live from the verdicts table. A timed-out client loses nothing.
- Training-data honesty. Proponent fixes on runs that failed the sealed
  standard were labeled as positive training examples. They are now
  labeled negative with the rationale stating what actually happened.
  Training a model on failing fixes taught it to reproduce them.

### Security

- `zyntry_rotate_key` rotates the credential atomically: the key row plus
  usage, verdicts, and topup history move in one D1 batch.
- `zyntry_configure_model` shares validation with the HTTP provider route;
  provider keys are AES-GCM encrypted at rest and decrypted only in memory
  inside the user's own verdict container. Provider `custom` now requires
  an explicit `defaultModel`.
- Every verdict-scoped MCP tool checks ownership against the calling key.

### Proven live

- A verdict killed mid-run by a network storm completed as
  `resolved-verified` on the watchdog, with no client attached.
- The promotion gate refused to declare a 0-for-1 versus 1-for-1 comparison
  a significant improvement, which is statistically correct. The court
  would not let its own maker claim victory on thin data.

## Nov 21 to 27, 2026: launch week

### Added

- Public launch: the CLI on npm and the hosted courtroom at
  verdict.zyntry.space.
- `zv init` (CLI 0.1.4): scans any repo and generates a validated case
  definition. The courtroom works on any project, not just demo packs.
- MIT license for the CLI (0.1.13).
- `zv demo` (0.1.14): free courtroom stream, no signup, no key.
- CLI 0.1.15: welcome screen, update checker, poll-to-terminal streaming,
  17 commands including `explain`, `gate`, `watch`, `certify`, and
  `standards`.
- Hosted platform: real tools rather than rehearsal fixtures, a
  watchdog-alarm Durable Object so verdicts complete regardless of client
  disconnects, a zombie sweep that refunds interrupted verdicts,
  heartbeat streams, and line-buffered NDJSON.
- MCP server: 4 to 10 tools, including `verify_and_fix` (the agent
  self-correction loop) and `init_case` (the agent generates its own case
  from its workspace).
- The precedent ledger: challenger exploit tests are promoted into the
  sealed standard and rejoin every future run of the case. The bar rises
  with every verdict.
- Two non-code case packs with zero engine changes: infrastructure policy
  (CIS-derived sealed standard; public checks passed 5 of 5 while the
  sealed standard caught SSH open to the internet, unencrypted payment
  receipts, and owner-role service accounts) and data analysis (sealed
  statistical standard; public tests passed 4 of 4 while the sealed
  standard caught a 28.5% revenue understatement and a best segment
  crowned by the wrong metric).
- Category vision published on every surface: verifies what the machines
  make. Code, infrastructure, analysis.
- Docs mirrors at verdict.zyntry.space/docs/results, /docs/dogfood, and
  /docs/security-audit.
- Optional email capture on signup.

### Changed

- Token efficiency on by default: cases close after 8 stalled rounds,
  rejection reactions are skipped, the magistrate runs on the cheap tier.
  billing-service had burned 150 calls in exactly the stall state this
  closes.

### Fixed

- The react-protocol bug, disclosed Nov 23: three frontier models
  (llama-3.3-70b, llama-3.1-8b, glm-4.7) silently answered the court's
  reaction requests with new proposals instead of reactions. The parser
  recorded nothing: zero claims formed across more than 100 live calls
  while the system looked like it was working. After the fix, glm-4.7
  returns 4 evidence-cited claims per reaction.
- Nine production bugs found, fixed, and disclosed during launch week,
  with the records public.

### Security

- 29 of 29 audit checks passed: 20 of 20 automated pentest plus 9 of 9
  new-surface checks (demo rate limit, `init_case` path traversal and
  injection, cross-tenant isolation).
- Container hardening: non-root, egress allowlist, 15-minute wall clock,
  automatic refunds for interrupted verdicts.

## Before launch

- The courtroom engine: three adversarial agents with separated interests
  (investigator, challenger, proponent), sealed standards executed
  physically outside the agent sandbox, claim statuses derived by the court
  from executed evidence rather than declared by the model.
- The honesty record began before the product did: the court refused to
  certify our own engine twice during dogfooding and both times it was
  right, the harness was broken. billing-service, one of our own case
  packs, went 0 for 5 against the court. All of it published.
