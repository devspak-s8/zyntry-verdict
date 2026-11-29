# Zyntry Verdict GitHub Action

Adversarial verification in CI: three AI agents put your code on trial
against sealed standards the code cannot read or run. The workflow fails
unless the court returns `resolved-verified`.

```yaml
- uses: devspak-s8/zyntry-verdict/action@v1
  with:
    key: ${{ secrets.ZV_KEY }}
```

With an installed case pack and the full courtroom:

```yaml
- uses: devspak-s8/zyntry-verdict/action@v1
  with:
    key: ${{ secrets.ZV_KEY }}
    case: multi-tenant-auth
    mode: courtroom
```

## Setup

1. Get a key (free trial credit, no card): `npx zyntry-verdict@latest signup`
2. Store it as the `ZV_KEY` secret in your repository.
3. Add the step to your workflow.

Omit `case` to verify your own repo: run `npx zyntry-verdict@latest init`
once locally, commit the generated `.zyntry.case.json`, and the Action
auto-detects it. With `zv init --kind prompt|document|data` the same step
verifies AI-generated prompts, documents, and structured data against a
sealed standard you own.

Cost: route mode is $0.03 per verdict (triage first, full courtroom only
if it fails), courtroom mode is $0.75. Interrupted verdicts are refunded
automatically.

Every verdict is exportable as a signed certificate and every exploit the
challenger proves is promoted into the sealed standard permanently, so the
bug caught on this build can never silently return on a later one.
