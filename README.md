# labspace-sbx-sdlc

**Agents in the SDLC: From CVE to Merged PR, Fully Governed.**

Docker Scout flags a wall of CVEs in the Product Catalog image. An AI agent
inside a Docker Sandbox (`sbx`) picks up the finding, **migrates the app to
Docker Hardened Images (DHI)** — driving critical/high CVEs to near-zero — bumps
the remaining flagged dependencies, proves the fix with Scout, and opens a PR
against an in-lab Gitea via the Gitea MCP server behind the Docker MCP Gateway.
Gitea Actions re-runs the Scout gate. Every decision lands in the audit trail.

> **The selling point:** *Scout surfaces the vulnerabilities → Docker Hardened
> Images bring them down to near-zero → a governed agent does the whole
> remediation and opens the PR, without ever holding a Git token or stepping
> outside policy.* This is the [container-security DHI
> story](https://github.com/ajeetraina/labspace-container-security) performed
> **autonomously and governed end-to-end**.

The numbers the lab reproduces on the `catalog-service-node` image:

| Stage | Base image | Critical/High CVEs | Scout policy |
| --- | --- | --- | --- |
| Before (vulnerable) | `node:18` | **2C · 26H** | 4/7 failing |
| After (DHI) | `dhi.io/node:24-debian13` | **0C · 0H** | 7/7 passing |

...and the runtime image comes out **~10× smaller** with signed SBOM / VEX /
SLSA / FIPS attestations.

---

## Prerequisites

This is an **sbx** labspace: the terminal runs on your **host** via `ttyd` so
`sbx` talks to the host hypervisor (a sandbox cannot run inside a container).

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) — running
- [`ttyd`](https://github.com/tsl0922/ttyd) — powers the host terminal panel
  - **macOS** — `brew install ttyd`
  - **Linux** — `sudo apt install ttyd`
  - **Windows** — `scoop install ttyd`
- [`sbx`](https://github.com/docker/sbx-releases) — runs natively on each OS's
  own hypervisor (Apple Hypervisor.framework / Windows Hypervisor Platform /
  Linux KVM)
  - **macOS** — `brew install docker/tap/sbx`
  - **Windows 11** — `winget install -h Docker.sbx`
  - **Linux** — `sudo apt install docker-sbx` (or the Docker apt repo)
- A **logged-in Docker CLI** (`docker login`) — Docker Scout and DHI both use it
- **[Docker Scout](https://docs.docker.com/scout/)** — bundled with recent
  Docker Desktop; verify with `docker scout version`

> **DHI tier.** This lab defaults to the **free DHI tier** at `dhi.io` (no Docker
> Hub subscription required) — you just `docker login dhi.io`. If you have a paid
> plan with `dhi-node` mirrored into your org, see *Paid tier* below.

## Quick start (macOS / Linux)

```bash
git clone https://github.com/ajeetraina/labspace-sbx-sdlc
cd labspace-sbx-sdlc
bash start-labspace.sh
```

The launcher checks `ttyd`/`sbx`, starts the sbx daemon (detached), spins up two
host `ttyd` terminals (ports 8085 / 8087), seeds the instructions volume, and
brings up the labspace UI. Do **not** launch with a bare `docker compose up` —
that would run the terminal inside a container where `sbx` can't reach the
hypervisor.

Open **http://localhost:3030** — lab instructions on the left, your host
terminal (with `sbx` ready) on the right.

## Quick start (Windows)

The bundled launcher automates the same flow with PowerShell (ConPTY
workarounds included):

```powershell
git clone https://github.com/ajeetraina/labspace-sbx-sdlc
cd labspace-sbx-sdlc
pwsh -File start-labspace.ps1
```

Then open http://localhost:3030.

## First-run setup (once)

The launcher gets the lab UI up; before starting **Section 01**, do this one-time
setup on the host terminal:

```bash
# 1. Log in to Docker (Scout + DHI use these credentials)
docker login
docker login dhi.io                     # free DHI tier

# 2. Point Scout at your Docker organization (for policy evaluation)
docker scout config organization <your-org>

# 3. Allow the three hosts the sandboxed agent needs (default-deny otherwise)
sbx policy allow network "git.dockerlabs.xyz,registry.dockerlabs.xyz,registry.npmjs.org,dhi.io,api.anthropic.com"

# 4. Confirm the lab stack resolves
curl -sS http://git.dockerlabs.xyz >/dev/null && echo "Gitea reachable"
```

> The Product Catalog app is **already vendored** into [`project/`](./project) in
> its deliberately vulnerable state (`node:18` base + downgraded deps) — nothing
> to clone. Section 02 tours it; Section 03 scans it with Scout.

### Paid tier (org-mirrored DHI)

If your org has `dhi-node` mirrored on Docker Hub, skip `docker login dhi.io` and
override the two image variables in `labspace/labspace.yaml`:

```yaml
dhiNodeDev: "<your-org>/dhi-node:24-debian13-dev"
dhiNodeRuntime: "<your-org>/dhi-node:24-debian13"
```

## What you'll walk through

| # | Section | What happens |
| --- | --- | --- |
| 01 | The Problem | Why an agent in the SDLC needs an OS boundary, not just app permissions |
| 02 | Meet the Workload | Tour + run the Product Catalog app; green test baseline |
| 03 | The Ticket: Scout Finds a Wall of CVEs | `docker scout` surfaces 2C·26H on `node:18` — the ticket |
| 04 | The Sandbox | Launch the agent in `sbx`: own kernel, own daemon, default-deny network |
| 05 | Governed Tools | Register Gitea MCP behind the MCP Gateway; the agent holds no Git token |
| 06 | The Remediation Run | Agent migrates the Dockerfile to **DHI** + bumps flagged deps → Scout near-zero |
| 07 | The PR | Agent opens the PR *through the Gateway*, not `gh` + a raw token |
| 08 | CI Validates | Gitea Actions re-runs the Scout gate — green because DHI |
| 09 | Audit + Revoke | Trace every allow/deny + MCP call; pull a rule mid-run to see live deny |
| 10 | DHI Attestations | SBOM · VEX · SLSA · FIPS — the supply-chain proof |
| 11 | Recap | The three pillars, and the 60-minute partner demo path |

**60-minute partner demo path:** sections 02 → 09.

## Architecture decisions (locked)

1. **One sandbox, whole stack.** Per docs.docker.com/ai/sandboxes/architecture:
   each sandbox has its own Docker daemon; builds and tests run *inside* the
   single sandbox. Sandbox = agent blast radius. Never one-sandbox-per-service.
2. **DHI is the remediation.** The agent fixes CVEs by migrating to Docker
   Hardened Images (base-image change + multi-stage distroless runtime) and
   bumping the remaining flagged npm deps — not a one-line version pin.
3. **Gitea, not GitHub.** Self-contained PR + CI loop; no customer OAuth,
   demo-safe offline, mid-run revocation 100% reproducible.
4. **The agent never holds a Git token.** PRs only work through the Gateway.
5. **Reproducible "before".** `project/` is pinned to `node:18` + downgraded
   deps so Scout always shows the same CVE wall. Never pre-fix it.

## Reused from

- [`ajeetraina/labspace-container-security`](https://github.com/ajeetraina/labspace-container-security):
  the Product Catalog (`catalog-service-node`) app + its vulnerable-state patch,
  the Scout → DHI migration narrative, and the attestations material.
- [`ajeetraina/labspace-docker-ai-governance`](https://github.com/ajeetraina/labspace-docker-ai-governance):
  the sbx + `ttyd` launcher wiring, network/filesystem policy framing, and MCP
  Gateway governance.
- `dockersamples/labspace-containerized-sdlc`: Gitea + registry + Actions compose
  scaffolding (dockerlabs.xyz DNS pattern), labspace.yaml format.

## Repo layout

```
labspace-sbx-sdlc/
├── README.md                  # you are here (setup lives here, not in a lab section)
├── start-labspace.sh / .ps1   # host launcher (sbx daemon + ttyd + UI)
├── compose.yaml               # labspace content include + override
├── compose.override.yaml      # sbx wiring (dummy workspace, ttyd interface)
├── project/                   # the Product Catalog app (vendored, vulnerable state)
│   ├── Dockerfile             # FROM node:18  ← the agent rewrites this to DHI
│   ├── src/ · test/           # Express API + Jest/Testcontainers suite
│   └── compose.yaml           # Postgres · Kafka · S3 (localstack) · mock inventory
└── labspace/                  # the 11 lab sections + labspace.yaml
```
