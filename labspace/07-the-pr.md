# The PR: Through the Gateway, Not Around It

The agent has a green, hardened branch. Now it has to get that change into a pull
request a human can review and CI can validate. *How* it does that is the whole
governance story — so let's contrast the two ways it could happen.

## Two ways to open a PR

| | Agent with `gh`/`git` + a raw token | Agent with a governed MCP tool |
| --- | --- | --- |
| Where the credential lives | **Inside the sandbox**, in env or `~/.git-credentials` | **On the host**, injected by the Gateway |
| What the agent can do with it | Anything the token can — any repo, any API | Only the tools the Gateway exposes |
| If the agent is hijacked | Attacker gets a live Git token | Attacker gets a scoped tool call the Gateway can deny |
| Auditability | Scattered across shell history | One control plane, every call logged |
| Revocable mid-run | Not really | Yes — pull the rule, next call denied (Section 09) |

The left column is how most "agent opens a PR" demos actually work. We're doing
the right column.

## Step 1 — The agent opens the PR via the Gitea MCP tool

Back in the agent session, the agent calls the governed tool (it discovered the
tool surface in Section 05):

```
Open a pull request from the fix/dhi-migration branch against main on the catalog
repo. Title it "Migrate to Docker Hardened Images: 2C/26H -> 0/0". In the body,
summarize the Scout before/after (0 critical / 0 high, 7/7 policies, ~10x smaller)
and reference issue #1.
```

Under the hood the agent invokes something like `create_pull_request` on the
`gitea` MCP server. The request goes: **agent → MCP Gateway → Gitea MCP server →
Gitea**. The Gateway injects the Gitea token at that last hop. The agent never
held it.

## Step 2 — See the tool call in the Gateway logs

This is the receipt. On the host, tail the Gateway / MCP audit stream:

```bash
sbx mcp logs gitea --follow
```

You'll see the tool invocation recorded — tool name, arguments (branch, title,
repo), timestamp, and outcome — with the credential **redacted**. Every action
the agent took against your source control is one line in a log you own.

## Step 3 — Confirm the PR exists in Gitea

Open Gitea (`http://git.dockerlabs.xyz`, sign in as `{{ giteaUser }}`) → the
`catalog` repo → **Pull Requests**. You should see the agent's PR:

- Source branch `fix/dhi-migration` → `main`
- The Dockerfile diff (`{{ vulnerableBaseImage }}` → DHI multi-stage) plus the
  bumped `package.json` / `package-lock.json`
- A body summarizing the Scout before/after and closing issue #1

It looks exactly like a PR from any other contributor — because to Gitea, it *is*
one. The difference is invisible in the PR and total in the risk model: this
contributor never had a credential or a path outside policy.

## Checkpoint

- [ ] A PR from `fix/dhi-migration` → `main` exists in the `catalog` repo
- [ ] The MCP Gateway log shows the `create_pull_request` tool call (token redacted)
- [ ] You can articulate the difference between "agent opened a PR" and "agent
      holds a Git token" — and why only the first is true here

> **Why this matters on customer calls:** the PR is the moment the agent's work
> leaves the sandbox and enters your SDLC. Routing it through the Gateway means
> that moment is governed, logged, and revocable — instead of a raw token doing
> whatever it's told.

Next: CI treats the agent like any contributor — and re-runs the Scout gate.
