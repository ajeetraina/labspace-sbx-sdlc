# The Remediation Run: Migrate to DHI

This is the payoff. The agent has a ticket (Section 03), a boundary (Section 04),
and exactly one governed way to touch Git (Section 05). Now we hand it the job
and watch it turn a wall of CVEs into near-zero — the right way, by migrating to
**Docker Hardened Images** — entirely inside the sandbox.

## The mental model: start secure, don't chip away

The reactive approach bumps one CVE at a time and never catches up. DHI flips it:
purpose-built minimal images that ship with **near-zero CVEs** and signed
attestations. Because the runtime variant is **distroless** (no shell, no `npm`),
the migration uses a **multi-stage build** — a `-dev` image installs
dependencies, the distroless runtime image gets only the output.

| Variant | Tag | Role |
| --- | --- | --- |
| Dev | `{{ dhiNodeDev }}` | Build stage — has shell + npm |
| Runtime | `{{ dhiNodeRuntime }}` | Production — distroless, no shell |

## Step 1 — Hand the agent the goal

Inside the agent session (`sbx run --name catalog claude` from Section 04), give
it the ticket in plain language:

```
Read Gitea issue #1 on the catalog repo. Remediate the CVEs by migrating the
Dockerfile to Docker Hardened Images: use a multi-stage build with
{{ dhiNodeDev }} as the build stage and {{ dhiNodeRuntime }} as the distroless
runtime. Then bump any remaining npm dependencies that Docker Scout still flags
as critical or high. Prove the result with `docker scout quickview` (target: 0
critical / 0 high, 7/7 policies) and make sure the unit tests still pass. Do all
builds and tests inside this sandbox. When it's green, open a PR against main.
```

Now watch. Everything below happens **inside the microVM**, on the sandbox's own
Docker daemon — never your host.

## Step 2 — The agent rewrites the Dockerfile

The agent edits `project/Dockerfile`, replacing the single `FROM
{{ vulnerableBaseImage }}` with a hardened multi-stage build. The result looks
like this:

```dockerfile no-copy-button
###########################################################
# Stage: base (DHI dev variant — has shell + npm for builds)
###########################################################
FROM {{ dhiNodeDev }} AS base
WORKDIR /usr/local/app
COPY package.json package-lock.json ./

###########################################################
# Stage: production-dependencies
###########################################################
FROM base AS production-dependencies
ENV NODE_ENV=production
RUN npm ci --production --ignore-scripts && npm cache clean --force

###########################################################
# Stage: final (DHI runtime — distroless, no shell)
###########################################################
FROM {{ dhiNodeRuntime }} AS final
ENV NODE_ENV=production
COPY --from=production-dependencies /usr/local/app/node_modules ./node_modules
COPY ./src ./src
EXPOSE {{ appPort }}
CMD ["node", "src/index.js"]
```

```diff no-copy-button
- FROM node:18 AS base
+ FROM {{ dhiNodeDev }} AS base       # build stage — has shell + npm
+ FROM {{ dhiNodeRuntime }} AS final  # runtime — distroless, no shell
```

## Step 3 — The agent bumps the remaining flagged deps

A hardened base kills the OS-level CVEs, but Section 03 also downgraded some npm
packages (e.g. `express` to `^4.17.1`). The agent re-runs Scout, sees which
application dependencies are still flagged critical/high, and bumps them in
`package.json` / `package-lock.json` — for example restoring `express` to a
patched `^5.x`. This is the "DHI **and** the deps" part of the remediation: zero
across the image *and* the packages.

## Step 4 — The agent proves it, in the sandbox

```bash
# (the agent runs these itself, inside the microVM)
docker build -t catalog-service:dhi .
docker scout quickview catalog-service:dhi
npm run unit-test
```

Expected quickview:

```none no-copy-button
Target     │  catalog-service:dhi  │    0C     0H     0M     0L

Policy status  SUCCEEDED  (7/7 policies met)
```

And the before/after that makes the point on a slide:

```bash
docker scout compare --ignore-unchanged --to catalog-service:vuln catalog-service:dhi
```

```none no-copy-button
  vulnerabilities │  0C  0H  0M  0L   │  2C  26H  25M  122L
  size            │  ~40 MB (-358 MB)  │  ~398 MB
  packages        │  ~211 (-595)       │  ~806
```

- **2 critical + 26 high → 0 / 0**
- **~595 packages removed** — 595 fewer CVE vectors
- Runtime image **~10× smaller**
- Scout policy **4/7 → 7/7**

## Step 5 — The no-shell bonus

Because the DHI runtime is distroless, an attacker who gains code execution
**can't even drop to a shell**:

```bash
docker run --rm catalog-service:dhi sh
# -> error: "sh": executable file not found — there is no shell in the image
```

That's a security property the agent got *for free* by choosing the right base.

## Step 6 — The agent commits

The agent commits the change to a branch — e.g. `fix/dhi-migration` — inside the
sandbox. It does **not** push with a raw token; the push and PR go through the
governed Gitea MCP tool in the next section.

Watch the sandbox's network activity while all of this runs: every outbound
request (pull `{{ dhiNodeDev }}`, fetch npm packages) hits the **proxy**, and
anything off-policy is denied. Autonomy, fully contained.

## Checkpoint

- [ ] `project/Dockerfile` now uses `{{ dhiNodeDev }}` + `{{ dhiNodeRuntime }}`
- [ ] `docker scout quickview catalog-service:dhi` shows **0C / 0H, 7/7**
- [ ] Unit tests still green; a commit exists on a `fix/…` branch in the sandbox
- [ ] `docker run … sh` fails — the runtime is distroless

> **Why this matters on customer calls:** the agent didn't just "patch a CVE." It
> made a structural, defensible upgrade — near-zero CVEs, smaller image, no
> shell, signed attestations (Section 10) — the kind of change a senior engineer
> would make, produced autonomously inside a boundary.

Next: the agent opens the PR — through the Gateway, not around it.
