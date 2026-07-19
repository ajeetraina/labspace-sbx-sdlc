# The Audit Trail + Break It On Purpose

Everything so far demonstrated that the boundary *exists*. This section proves
you can *see through it and control it* — trace every decision the agent's run
produced back to a rule, and then revoke a rule mid-run and watch the boundary
bite in real time. This is the part that closes the deal with security teams.

## Part 1 — Trace the run

Every outbound request and every tool call the agent made during the remediation
was a policy decision. Pull the audit trail on the host:

```bash
# Network decisions: what the agent tried to reach, and the verdict
sbx policy audit network --since 30m
```

```none no-copy-button
TIME      DESTINATION            VERDICT   RULE
12:41:03  dhi.io:443             ALLOW     allow dhi.io
12:41:07  registry.npmjs.org:443 ALLOW     allow registry.npmjs.org
12:41:22  git.dockerlabs.xyz:443 ALLOW     allow git.dockerlabs.xyz
12:41:24  169.254.169.254:80     DENY      default-deny
12:41:31  paste.ee:443           DENY      default-deny
```

Two of those lines are the interesting ones: the agent (or something riding along
in a dependency) reached for the **cloud metadata endpoint** and for a
**pastebin**, and both were denied by default-deny — not by a rule someone
remembered to write, but by the *absence* of an allow. That's the posture you
want: everything not explicitly permitted is refused.

Now the tool calls:

```bash
# MCP tool calls: which governed tools the agent invoked, mapped to the server
sbx mcp audit --since 30m
```

```none no-copy-button
TIME      SERVER   TOOL                  VERDICT   ARGS (redacted)
12:44:10  gitea    get_issue             ALLOW     #1
12:47:52  gitea    create_branch         ALLOW     fix/dhi-migration
12:48:03  gitea    create_pull_request   ALLOW     title="Migrate to DHI…"
```

Every action the agent took against your source control is one auditable line,
mapped to the `gitea` server, with the credential redacted. Nothing the agent did
is invisible.

## Part 2 — Break it on purpose

Assertions are cheap; a live denial is convincing. Let's revoke the Gitea MCP
allow **while the agent is running** and watch the next attempt fail.

**1. Confirm the rule is currently in place:**

```bash
sbx mcp policy show gitea
```

**2. Revoke it — mid-run, from the host:**

```bash
sbx mcp policy deny gitea
```

**3. Ask the agent to do one more governed action** — e.g. "add a comment to the
PR summarizing the Scout results." Watch it fail *at the boundary*:

```none no-copy-button
✗ create_issue_comment denied by policy (server: gitea)
  the Docker MCP Gateway refused this tool call — no matching allow rule
```

The agent didn't crash and it didn't sneak around — it hit a wall the instant the
rule changed. No redeploy, no restart, no waiting for a token to expire: the
control plane said no, immediately.

**4. Restore it:**

```bash
sbx mcp policy allow gitea
```

Ask for the comment again — it succeeds. You just demonstrated **live, reversible
control** over what an autonomous agent is allowed to do, without stopping it.

## The same trick works on the network

For completeness, the network side is just as live. Deny the Git host and the
agent's next push is refused at the proxy; restore it and the push works again:

```bash
sbx policy deny network "git.dockerlabs.xyz"      # next git push -> blocked at proxy
sbx policy allow network "git.dockerlabs.xyz"     # restored
```

## Checkpoint

- [ ] `sbx policy audit network` shows the agent's allows **and** default-denies
      (metadata endpoint, pastebin)
- [ ] `sbx mcp audit` shows the governed Gitea tool calls, credential redacted
- [ ] You revoked the Gitea MCP rule mid-run, saw a live deny, and restored it

> **Why this matters on customer calls:** this is the differentiator. Anyone can
> claim their agent is safe. Being able to (a) show every decision it made mapped
> to a rule and (b) revoke a permission *while it runs* and watch it stop — that's
> a governance story a CISO can take to their board.

Pillar three — Audit & Visibility — is now standing. Next: the supply-chain proof
that ships *inside* the hardened images.
