# The Problem: Agents Without a Boundary

An AI coding agent in your SDLC is a new kind of contributor: it reads code,
runs shell commands, builds images, installs packages, and reaches out over the
network — autonomously, at machine speed, dozens of times a minute. That's
exactly what makes it useful. It's also exactly what makes it dangerous.

## Two boundaries, and only one of them holds

When people say "the agent is sandboxed," they usually mean one of two very
different things:

| | Application-level permissions | OS / hypervisor boundary |
| --- | --- | --- |
| **Enforced by** | The agent's own code / config | The kernel and the network proxy |
| **Bypassable by** | A prompt injection, a clever tool call, a bug | Nothing the agent can say or do |
| **Example** | "Don't run `rm -rf`", "only edit these files" | The `~/.ssh` directory isn't *mounted*, so it cannot be read |

Application-level guardrails are advice. The agent — or an attacker who has
smuggled instructions into a dependency, an issue comment, or a web page the
agent reads — can talk its way around advice. A kernel boundary can't be talked
around: if the SSH key was never mapped into the sandbox, no prompt makes it
appear.

## The horror-story shape

The incidents that make the rounds ("the agent deleted the prod database", "the
agent leaked the API key to a pastebin", "the agent `curl`ed a malicious script
and ran it") all share one shape:

1. The agent had **more reach than the task required** — host filesystem, host
   Docker, open network egress.
2. Something **steered it** — a poisoned dependency, an injected instruction, or
   just a confidently wrong plan.
3. There was **no boundary** between "the agent decided to" and "the blast
   landed on the host."

Notice what's *not* on that list: the model being evil. You don't need a
malicious model to get a catastrophic outcome — you need an over-privileged one.

## What this lab does about it

We give the agent a real, non-trivial job — remediate a wall of CVEs in a real
Node.js service by migrating it to **Docker Hardened Images** — and we do it
inside a boundary that makes the horror-story shape *impossible*:

- **Compute** is contained — the agent builds and tests on the **sandbox's own
  Docker daemon**, never your host's.
- **Filesystem** is contained — only the `project/` directory is mounted; SSH
  keys, other repos, and dotfiles are simply not there.
- **Network** is contained — default-deny egress; the agent reaches only the
  handful of hosts you allowed.
- **Tools** are contained — the agent opens its pull request through a single
  governed control plane (the MCP Gateway) and never holds a Git token.
- **Everything is audited** — every allow, every deny, every tool call maps back
  to a policy rule.

The rest of the lab is that story, end to end: Scout finds the problem, the agent
fixes it with DHI, the PR flows through the Gateway, CI validates it, and the
audit trail proves the boundary held the whole time.

> **Why this matters on customer calls:** the question a security team actually
> asks is never "is your agent well-behaved?" It's "what can it reach when it
> *isn't*?" This lab is an answer you can demonstrate, not just assert.

## Checkpoint

- [ ] You can state the difference between an application-level permission and an
      OS/hypervisor boundary
- [ ] You can name the three things the "horror-story shape" always has in common
- [ ] You're ready to meet the workload the agent will remediate

Next: the app itself — a real service with a real test suite, and a real CVE
problem baked in.
