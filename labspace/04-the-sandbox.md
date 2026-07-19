# The Sandbox: Launching the Agent in sbx

A container is not a sandbox. Before the agent touches the CVE, we put it
inside a hard boundary: a microVM with its own kernel, its own Docker daemon,
and a default-deny network — so the question is never "will the agent behave?"
but "what can it reach if it doesn't?"

## What the agent gets — and what it doesn't

We launch the agent from the catalog repo only. That directory is the sole
piece of your filesystem mounted into the sandbox, at the same absolute path
as on the host. Your SSH keys, your other repos, your dotfiles: not mounted,
not visible, not negotiable.

```bash
cd ~/labspace-sbx-sdlc/project
sbx run claude
```

The first run initializes the microVM. Inside, the agent has a full Docker
daemon of its own — it can build and run the catalog stack without ever
touching your host daemon.

## Prove the boundary before trusting it

Ask the agent (or use `sbx exec`) to try three things:

```bash
# 1. Filesystem: only the workspace is there
ls ~/.ssh          # -> no such file or directory

# 2. Network: default-deny in action
curl -sS https://example.com   # -> blocked by policy

# 3. But the lab's Git server is reachable — because we allowed it
curl -sS http://git.dockerlabs.xyz   # -> Gitea responds
```

## The network policy that makes step 3 work

All outbound traffic routes through a host-side proxy that enforces your
rules. On the host (never inside the sandbox — policy commands are host-side):

```bash
sbx policy allow network "git.dockerlabs.xyz,registry.dockerlabs.xyz,registry.npmjs.org,dhi.io,api.anthropic.com"
sbx policy show network
```

Five allowances, each with a job:

| Rule | Why the agent needs it |
| --- | --- |
| `git.dockerlabs.xyz` | Clone, push branch, and (via MCP) open the PR |
| `registry.dockerlabs.xyz` | Pull/push the catalog image inside the sandbox |
| `registry.npmjs.org` | Fetch the bumped npm dependency versions |
| `dhi.io` | Pull the Docker Hardened Images the remediation migrates to |
| `api.anthropic.com` | The agent's own model endpoint (Claude) |

Everything else stays deny. If the agent decides mid-run that it wants to
`curl` a gist, exfiltrate an env var, or "check something on the internet,"
the proxy answers for you.

> **Validation note (empirical, not theoretical):** `host.docker.internal`
> does not resolve inside sbx microVMs. The `dockerlabs.xyz` names resolve via
> public DNS and route through the host proxy, which is exactly why they —
> not host-internal aliases — are the right way for the sandboxed agent to
> reach the in-lab Gitea and registry. If a rule looks right but traffic
> fails, `sbx policy show network` first, DNS assumptions second.

## Checkpoint

- [ ] Agent is running inside the sandbox with only `project/` mounted
- [ ] `example.com` is blocked; `git.dockerlabs.xyz` is allowed
- [ ] You can articulate all three allow rules and their jobs

Pillar one — Sandbox Policies — is now standing. Next: the agent needs tools,
and tools are where governance usually falls apart. Enter the MCP Gateway.
