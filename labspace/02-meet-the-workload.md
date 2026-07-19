# Meet the Workload: Product Catalog

Before we hand anything to an agent, let's meet the application it's going to
work on — as a human developer would. If you can't describe the workload, you
can't judge whether the agent's change was good.

## What it is

The **Product Catalog** ([`catalog-service-node`](https://github.com/dockersamples/catalog-service-node))
is a real-world Node.js + Express service. It's not a toy: it's backed by
PostgreSQL, publishes events to Kafka, stores product images in S3
(LocalStack in the lab), and calls an external inventory API (mocked with
WireMock). This is deliberately the kind of app a partner actually ships.

It's already vendored into [`project/`](./project) — **no cloning needed**. It
ships here in a *deliberately vulnerable state* so the security journey is
reproducible (more on that in Section 03):

- Base image pinned to **`{{ vulnerableBaseImage }}`** (old, unoptimised)
- Several dependencies **downgraded** to versions with known CVEs

> Do **not** "fix" `project/` by hand — the whole lab depends on this reproducible
> "before". The agent will fix it, the right way, in Section 06.

## Tour the code

Two files are worth opening now, because they're where the story lands later:

```bash terminal-id=main
cd project
ls src/services        # ProductService · InventoryService · StorageService · PublisherService
```

- `src/index.js` — the Express API (listens on port **{{ appPort }}**)
- `Dockerfile` — starts with `FROM {{ vulnerableBaseImage }}`. **This one line is
  the source of most of the CVEs**, and it's the line the agent will rewrite.

```bash terminal-id=main
head -12 project/Dockerfile
```

You should see `FROM {{ vulnerableBaseImage }} AS base`. Hold that thought.

## Run it

The app's own compose file brings up the whole stack (Postgres, Kafka,
LocalStack, WireMock, and the service):

```bash terminal-id=main
cd project
docker compose up -d
```

Give it a few seconds, then hit the API:

```bash terminal-id=main
curl -s http://localhost:{{ appPort }}/api/products | head -c 400 ; echo
```

You get a JSON list of products back — the service is alive. Open
**Product Catalog App** (`http://localhost:{{ appPort }}`) in the services panel to
click around.

## The green test baseline

The remediation must not break the app. The project ships a Jest suite with
Testcontainers-backed integration tests — the same suite the agent (and CI) will
use to prove the change is safe:

```bash terminal-id=main
cd project
npm install
npm run unit-test
```

The unit tests should pass. This is the **green baseline** — the bar the agent's
remediation has to clear. (The full `npm test` also runs the Testcontainers
integration suite, which spins up throwaway Postgres/Kafka/LocalStack containers;
it's heavier, and in the lab the agent runs it inside the sandbox's own Docker
daemon.)

## Tear it back down

We'll rebuild fresh in the next section, so stop the stack:

```bash terminal-id=main
cd project
docker compose down
```

## Checkpoint

- [ ] The Product Catalog stack came up and `/api/products` returned JSON
- [ ] You found `FROM {{ vulnerableBaseImage }}` in `project/Dockerfile`
- [ ] `npm run unit-test` is green — you know the bar the agent must clear

> **Why this matters on customer calls:** the agent isn't being turned loose on a
> hello-world. It's a multi-service app with a real test suite — so when the
> agent's fix passes these tests, that's a result a reviewer can trust.

Next: point Docker Scout at the image and watch the CVE wall appear — the ticket
that kicks off the whole run.
