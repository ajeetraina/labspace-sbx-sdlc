# The Ticket: Scout Finds a Wall of CVEs

Every agentic SDLC story starts with a trigger. Ours is a vulnerability
report — the most common "ticket" a remediation agent will ever pick up — and
we generate it the way a real team does: by scanning the image with **Docker
Scout**.

## Build the image so Scout has something to analyse

```bash terminal-id=main
cd project
docker build -t catalog-service:vuln .
```

This builds from `FROM {{ vulnerableBaseImage }}` — the deliberately old base
image — plus the downgraded dependencies. It's the "before".

## Quickview: the wall

```bash terminal-id=main
docker scout quickview catalog-service:vuln
```

Expected output (approximate):

```none no-copy-button
  Target             │  catalog-service:vuln    │    2C    26H    25M   122L     4?
    digest           │  360db4f00cbd            │
  Base image         │  node:18                 │    2C    26H    25M   122L     4?
  Updated base image │  node:24-debian13 (DHI)  │    0C     0H     0M     0L
```

Two things jump out:

1. **`node:18` is carrying 2 critical and 26 high CVEs** before you've written a
   single line of application code. Most of an image's vulnerabilities come from
   the base, not from you.
2. **Scout is already pointing at the answer** — a hardened base image takes
   critical/high to **zero**. That's the remediation the agent will perform.

## Drill into the critical/high CVEs

```bash terminal-id=main
docker scout cves catalog-service:vuln --only-severity critical,high
```

You'll see the specific CVEs, the affected packages, and the fixed versions —
the exact evidence the agent will reason over in Section 06.

## Policy evaluation: this is what "failing" looks like

```bash terminal-id=main
docker scout policy catalog-service:vuln
```

```none no-copy-button
Policy status  FAILED  (4/7 policies met)

  Status │                     Policy                     │           Results
─────────┼────────────────────────────────────────────────┼──────────────────────────────
  ✓      │ Default non-root user                          │
  !      │ AGPL v3 licenses found                         │    3 packages
  !      │ Fixable critical or high vulnerabilities found │    2C    26H
  ✓      │ No high-profile vulnerabilities                │
  ✓      │ No outdated base images                         │
  !      │ Unapproved base images found                   │    1 deviation
  ✓      │ Supply chain attestations                      │
```

**4/7 policies met.** This is the reactive "scan and fix" treadmill: research the
CVEs, bump things one at a time, rebuild, still dozens left, security blocks the
deploy, repeat. We're going to break that loop by having the agent **start
secure** — migrate to Docker Hardened Images — instead of chipping away.

## Turn the finding into a ticket

In a real pipeline, this Scout finding opens an issue automatically. Here we do
it once by hand so you can see the exact briefing the agent receives. Open Gitea
(`http://git.dockerlabs.xyz`, sign in as `{{ giteaUser }}` / `{{ giteaPassword }}`)
and create an issue on the `catalog` repo:

> **Title:** Remediate critical/high CVEs in catalog-service image
>
> **Body:** `docker scout quickview` reports the `catalog-service` image
> (base `{{ vulnerableBaseImage }}`) carries **2 critical and 26 high** CVEs and
> fails 4/7 Scout policies. Remediate by migrating the Dockerfile to **Docker
> Hardened Images** (`{{ dhiNodeRuntime }}`, multi-stage) and bumping any
> remaining flagged npm dependencies. Ensure the tests pass and `docker scout
> quickview` shows **0 critical / 0 high** and **7/7 policies**. Open a PR
> against `main`.

That issue is the agent's entire briefing. Everything else — what it can touch,
where it can connect, which tools it may call — is decided by policy, not by the
prompt. That's the point of the next two sections.

## Checkpoint

- [ ] `docker scout quickview` shows the 2C/26H wall on `catalog-service:vuln`
- [ ] `docker scout policy` shows **4/7** policies met (the "before")
- [ ] Issue #1 exists in Gitea on the `catalog` repo, asking for a DHI migration

> **Why this matters on customer calls:** the trigger is boring on purpose. The
> interesting part of an agentic SDLC is never the ticket — it's the boundary
> around the thing that acts on it, and the *quality* of the fix it produces.
> Ours produces near-zero CVEs, not a Band-Aid.
