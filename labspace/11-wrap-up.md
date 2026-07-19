# Recap: The Governed Agentic SDLC

You just ran a full agentic SDLC loop — CVE to merged PR — and the interesting
part was never the agent's cleverness. It was the **boundary** around it and the
**quality** of the fix it was allowed to produce.

## What actually happened

```mermaid
flowchart LR
    SCOUT["Scout finds<br/>2C · 26H CVEs"] --> TICKET["Gitea issue #1"]
    TICKET --> AGENT["Agent in sbx<br/>(own kernel + daemon,<br/>default-deny net)"]
    AGENT --> DHI["Migrate to DHI<br/>+ bump deps<br/>→ 0C · 0H, 7/7"]
    DHI --> PR["PR via Gitea MCP<br/>behind the Gateway<br/>(no git token)"]
    PR --> CI["Gitea Actions<br/>Scout gate → green"]
    CI --> AUDIT["Audit trail +<br/>mid-run revocation"]

    classDef s fill:#eff6ff,stroke:#3b82f6,color:#000
    classDef g fill:#ecfdf5,stroke:#10b981,color:#000
    class SCOUT,TICKET,CI s
    class AGENT,DHI,PR,AUDIT g
```

## The three pillars, demonstrated

| Pillar | Where you proved it | The proof |
| --- | --- | --- |
| **Sandbox Policies** | Section 04 | `example.com` blocked, allowed hosts reachable; only `project/` mounted; sandbox's own Docker daemon |
| **MCP Tool Governance** | Sections 05 & 07 | Agent held **no** Git token; PR opened only through the Gateway's scoped tool surface |
| **Audit & Visibility** | Section 09 | Every allow/deny + tool call mapped to a rule; a permission **revoked mid-run** and restored |

...and threaded through all of it, the **DHI selling point**: Scout surfaced the
vulnerabilities, Docker Hardened Images brought critical/high to **near-zero**
with signed SBOM / VEX / SLSA / FIPS attestations, and a governed agent did the
whole remediation.

## The numbers to remember

| | Before | After |
| --- | --- | --- |
| Critical / High CVEs | **2C · 26H** | **0C · 0H** |
| Scout policy | 4/7 failing | **7/7 passing** |
| Runtime image size | ~398 MB | ~40 MB (**~10× smaller**) |
| Shell in runtime | yes | **no (distroless)** |
| Supply-chain proof | build-time only | **signed SBOM · VEX · SLSA · FIPS** |
| Git token in the agent | — | **none (Gateway-injected)** |

## The 60-minute partner demo path

If you're running this live for a partner, the tight track is **Sections 02 → 09**:

1. **02–03** (10 min) — meet the app, Scout finds the CVE wall
2. **04–05** (15 min) — sandbox boundary + governed Gitea MCP tool
3. **06** (15 min) — the agent migrates to DHI, Scout goes to 0/0
4. **07–08** (12 min) — PR through the Gateway, CI Scout gate goes green
5. **09** (8 min) — the closer: audit trail + revoke a rule mid-run

Section 01 sets up the "why" if you have the extra few minutes; Sections 10–11
are the supply-chain proof and recap for security-focused audiences.

## Where to go next

- **Author policies in depth** — network + filesystem policy authoring, the Hub
  Admin Console, and the Governance API:
  [labspace-docker-ai-governance](https://github.com/ajeetraina/labspace-docker-ai-governance)
- **The full DHI hardening journey** (8 best practices, done by hand):
  [labspace-container-security](https://github.com/ajeetraina/labspace-container-security)
- **Docker Hardened Images** — get started:
  [docs.docker.com/dhi/get-started](https://docs.docker.com/dhi/get-started/)
- **Docker Sandboxes (`sbx`)** — architecture and policy reference:
  [docs.docker.com/ai/sandboxes](https://docs.docker.com/ai/sandboxes/)

> **The one-sentence takeaway:** an autonomous agent produced a near-zero-CVE,
> attested, reviewed, CI-validated fix on a real app — and never once stepped
> outside a boundary you could see and revoke. That's not "AI you hope behaves."
> That's **AI you can govern**.

🎉 **You've completed the lab.** Define the boundary once — enforce it on every
agent, every run.
