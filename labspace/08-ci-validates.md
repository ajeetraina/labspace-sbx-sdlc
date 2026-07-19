# CI Validates the Agent: Gitea Actions + Scout Gate

A PR is a proposal, not a merge. The last thing that should trust an agent's work
is a human clicking merge on faith — so we let **CI** validate it first, exactly
as it would for any contributor. In this lab CI is **Gitea Actions**, and the
gate that matters is **Docker Scout**.

## The pipeline the agent's PR triggers

The `catalog` repo ships a Gitea Actions workflow at
`.gitea/workflows/ci.yaml`. When the agent's PR opens, Gitea Actions runs it on
the PR branch. Open it in Gitea (repo → the `.gitea/workflows` folder) — it looks
like this:

```yaml no-copy-button
name: CI
on:
  pull_request:
    branches: [main]

jobs:
  build-test-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Install deps
        run: npm ci

      - name: Unit tests
        run: npm run unit-test

      - name: Build image
        id: build
        run: |
          docker build -t catalog-service:${{ '{{' }} github.sha {{ '}}' }} .
          echo "image=catalog-service:${{ '{{' }} github.sha {{ '}}' }}" >> "$GITHUB_OUTPUT"

      # The gate: fail the pipeline if any critical/high CVE remains
      - name: Docker Scout CVEs
        uses: docker/scout-action@v1
        with:
          command: cves
          image: ${{ '{{' }} steps.build.outputs.image {{ '}}' }}
          only-severities: critical,high
          exit-code: true
```

The critical line is **`exit-code: true`** on the Scout step. It makes the
pipeline **fail** if any critical or high CVE is found. That's the gate that
stops a vulnerable image from ever reaching `main` — and it's the same gate,
whether the contributor is a human or an agent.

## Watch it run

In Gitea, open the agent's PR → **Actions** (or the checks tab on the PR). You'll
see the `build-test-scan` job start automatically:

1. **Install deps** — `npm ci`
2. **Unit tests** — the green baseline from Section 02, now on the agent's branch
3. **Build image** — from the agent's DHI Dockerfile
4. **Docker Scout CVEs** — the gate

## Why it goes green now

Before the agent's change, this pipeline would **fail** at the Scout step: the
`{{ vulnerableBaseImage }}` image had 2 critical and 26 high CVEs, so
`exit-code: true` returns non-zero. After the DHI migration, Scout finds **0
critical / 0 high** — the gate returns success, and the job is green.

```none no-copy-button
✓ Install deps
✓ Unit tests
✓ Build image
✓ Docker Scout CVEs        0C 0H  →  gate passed
```

The audience watches CI validate the agent's work like any other contributor's —
no special treatment, no "trust the agent" leap. The image is provably clean, or
the PR doesn't merge.

## The full loop, closed

Take a breath and look at what just happened without a single human writing code:

1. Scout opened a ticket (a CVE wall)
2. A governed agent, boxed in a sandbox, migrated the app to DHI and bumped deps
3. It opened a PR through the Gateway — holding no Git token
4. CI independently rebuilt and re-scanned the result and passed the Scout gate

A reviewer now merges a change that is **proven** clean, not asserted clean.

## Checkpoint

- [ ] The Gitea Actions `build-test-scan` job ran on the agent's PR
- [ ] The **Docker Scout CVEs** step passed (`0C / 0H`) — the gate is green
- [ ] You can point to `exit-code: true` as the line that enforces the gate

> **Why this matters on customer calls:** governance isn't only "contain the
> agent." It's "verify the output independently." The sandbox proves the agent
> couldn't misbehave; the CI Scout gate proves the result is actually secure.
> Two different guarantees, both demonstrated.

Next: the audit trail that ties every step back to a policy — and what happens
when we revoke a rule mid-run.
