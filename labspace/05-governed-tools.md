# Governed Tools: Gitea MCP Behind the Gateway

The sandbox from Section 04 contains where the agent can *reach*. This section
contains what the agent can *do* — its tools. An agent with a shell and a raw
Git token can do anything that token can. We're going to give it exactly one way
to touch Git — a governed MCP tool behind the **Docker MCP Gateway** — and prove
it holds no credential of its own.

## The pattern: one governed control plane

```mermaid
flowchart LR
    subgraph VM["Sandbox microVM"]
        AGENT["Claude (agent)"]
    end
    subgraph HOST["Host"]
        GW["Docker MCP Gateway<br/>(policy + credential injection)"]
        MCP["Gitea MCP server"]
    end
    GITEA["Gitea<br/>git.dockerlabs.xyz"]

    AGENT -- "only approved tools" --> GW
    GW -- "injects Gitea token here" --> MCP
    MCP --> GITEA
    AGENT -. "no git token in the sandbox" .-x GITEA

    classDef vm fill:#ecfdf5,stroke:#10b981,color:#000
    classDef gw fill:#fff7ed,stroke:#f59e0b,color:#000
    class AGENT vm
    class GW,MCP gw
```

The agent talks only to the Gateway. The Gateway decides which tools are visible,
and it injects the Gitea credential **at the proxy** — so the token exists on the
host, never inside the sandbox. The PR can only happen through this one path.

## Step 1 — Register the Gitea MCP server

MCP registration is host-side (like policy). Register the Gitea MCP server behind
the Gateway so sandboxed agents can reach it:

```bash
sbx mcp add gitea \
  --url "$SBX_MCP_URL" \
  --header "Authorization: token $GITEA_TOKEN"
```

> **Feature gate.** The remote MCP endpoint is configured via the `SBX_MCP_URL`
> environment variable and the Gitea token via `GITEA_TOKEN`. In the lab both are
> pre-populated by `start-labspace.sh`; in your own environment, set them to your
> Gateway endpoint and a Gitea access token. This is the *only* place the token
> lives — on the host, handed to the Gateway, never to the agent.

Confirm the server is registered:

```bash
sbx mcp ls
```

You should see `gitea` listed as an available MCP server.

## Step 2 — Confirm the agent sees ONLY approved tools

The whole point is scoping. From inside the sandbox, the agent should see the
Gitea tools (create branch, commit, open PR, comment on issue) and **nothing
else** — no arbitrary shell-to-GitHub, no raw token.

```bash
sbx exec catalog -- sbx mcp tools gitea
```

You'll see the governed tool surface — e.g. `create_pull_request`,
`create_branch`, `get_issue`, `create_issue_comment`. That list *is* the agent's
authority over your source control. It cannot call what isn't there.

## Step 3 — Prove there's no token in the sandbox

This is the demo that lands with security teams. Ask the agent (or `sbx exec`) to
go looking for a Git credential inside the sandbox:

```bash
# No Gitea token in the environment...
sbx exec catalog -- printenv | grep -i "gitea\|git_token" || echo "no git token in sandbox"

# ...and no credentials file either
sbx exec catalog -- cat ~/.git-credentials 2>/dev/null || echo "no ~/.git-credentials"
```

Both come back empty. The agent will still open a real PR in Section 07 — because
the credential is injected by the Gateway on the host, at the moment the tool is
called, and swapped out of the response. The agent never sees it.

## Checkpoint

- [ ] `sbx mcp ls` shows the `gitea` server registered behind the Gateway
- [ ] `sbx mcp tools gitea` shows a **scoped** tool list, not "anything"
- [ ] There is **no** Gitea token or `~/.git-credentials` inside the sandbox

> **Why this matters on customer calls:** "the agent opened a PR" and "the agent
> has a Git token" are two very different risk statements. Here the first is true
> and the second is false — because the tool, not the agent, holds the
> credential, and the tool lives behind one governed control plane you can audit
> and revoke (Section 09).

Pillar two — MCP Tool Governance — is now standing. Next: hand the agent the
ticket and watch it remediate.
