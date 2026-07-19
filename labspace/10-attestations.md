# DHI Attestations: SBOM, VEX, SLSA, FIPS

Near-zero CVEs is half the story. The other half is **provenance** — being able
to prove *what's in the image, where it came from, and which CVEs don't apply*.
Docker Hardened Images ship every one of those proofs as a **signed
attestation**, so the agent's remediation isn't just secure, it's *audit-ready*.

## List what ships inside a DHI

```bash terminal-id=main
docker scout attest list {{ dhiNodeRuntime }}
```

| Attestation | What it is |
| --- | --- |
| CycloneDX SBOM | Bill of materials — components, libraries, versions |
| SPDX SBOM | SBOM in SPDX format (widely adopted in open source) |
| Scout SBOM | SBOM generated and signed by Docker Scout |
| OpenVEX | Identifies non-applicable CVEs and explains why |
| in-toto vulnerabilities | Known CVEs affecting the image's components |
| SLSA provenance | Source, build params, and build environment |
| SLSA verification summary | Compliance with SLSA requirements |
| Scout health | Signed summary of security and quality posture |

## View the SBOM

```bash terminal-id=main
docker scout attest get {{ dhiNodeRuntime }} \
    --predicate-type https://spdx.dev/Document
```

You get a signed, machine-readable list of exactly what's in the image. When a
new CVE drops tomorrow, you can answer "are we affected?" from this — no
guessing.

## Inspect the SLSA provenance

```bash terminal-id=main
docker buildx imagetools inspect {{ dhiNodeRuntime }} \
    --format '{{ "{{" }}json .Provenance{{ "}}" }}' | head -80
```

Provenance answers "where did this image come from?" — the source, the build
parameters, and the environment — cryptographically, not by trust.

## FIPS / STIG — for regulated environments

DHI includes **FIPS 140-validated** cryptographic modules for government,
healthcare, finance, and defense:

```bash terminal-id=main
docker scout attest get \
    --predicate-type https://docker.com/dhi/fips/v0.1 \
    --predicate \
    {{ dhiNodeFips }}
```

```plaintext no-copy-button
"certification": "CMVP #4985",
"standard": "FIPS 140-3",
"status": "active"
```

> **On STIG attestations, `result: failed` is expected — not broken.** A STIG is
> a ~200-point OS security checklist; the rolled-up flag flips to `failed` if
> *any* rule fails. Read the `summary` instead: typically ~86 passed, ~107 not
> applicable, ~5 failed — and those 5 are **host-OS** rules (kernel crypto
> policy, network stack) that can't apply to a minimal distroless container. The
> attestation is valid and signed; it's a checklist written for a full OS being
> run against a stripped-down appliance.

## VEX — kill false positives in your other scanners

The most practical attestation for day-to-day work. **VEX** (Vulnerability
Exploitability eXchange) documents tell external scanners which CVEs have already
been assessed as **non-exploitable**, so Grype/Trivy/Wiz stop crying wolf.

Export the merged VEX document from the agent's migrated image:

```bash terminal-id=main
docker scout vex get catalog-service:dhi --output vex.json
```

Feed it to another scanner:

```bash no-copy-button
grype catalog-service:dhi --vex vex.json
trivy image --vex vex.json catalog-service:dhi
```

The false positives that used to eat a reviewer's afternoon are filtered out
automatically, with a signed rationale for each.

## Checkpoint

- [ ] `docker scout attest list {{ dhiNodeRuntime }}` shows the signed
      attestation set (SBOM, VEX, SLSA, …)
- [ ] You exported a VEX document from `catalog-service:dhi`
- [ ] You can explain why a DHI STIG `result: failed` is expected, not a defect

> **Why this matters on customer calls:** "0 CVEs" is a number; **signed SBOM +
> VEX + SLSA provenance** is a *paper trail*. Together they answer the two
> questions every auditor asks — "what's in it?" and "can you prove it?" — for a
> fix an agent produced autonomously.

Next: the recap, and the 60-minute partner demo path.
