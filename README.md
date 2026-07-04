# 401 Showdown — Proof's x401 vs. Openclaw's (claw401) x401

_Battle-test + differentiation study. Andrew Cordivari, 2026-07-03._

## The headline finding

**These are two different protocols that collide on one name.** "x401" means two
unrelated things:

| | **Proof x401** (in `agentic-payments`) | **Openclaw x401** (`claw401`) |
|---|---|---|
| What it proves | *A trusted issuer attests a real-world attribute about you* (personhood, age, residency, accreditation) — **credentialed authorization** | *You control this keypair* — **key-custody authentication** |
| One-line analogy | "Present a verifiable credential" | "Sign in with your wallet" (SIWE/SIWS) |
| Layer | Authorization / identity-of-a-human | Authentication / identity-of-a-key |
| Trust source | Third-party issuers + selective disclosure | Self-sovereign; the public key *is* the identity |
| Transport | HTTP headers `PROOF-REQUEST/RESPONSE/RESULT`, W3C DC API, OpenID4VP, DCQL, SD-JWT-VC | Ed25519 challenge → sign → verify; Solana base58 keys, tweetnacl/PyNaCl |
| Payments | Deliberately *adjacent* to x402 (binds "which human authorized this payment") | No payment concept at all |
| Backers | Proof + Circle (authors); Visa, Okta, MATTR, OpenAI, Lightspark (reviewers) | Single maintainer, `clawindex4@gmail.com`, v0.1.0 |

They are **not competitors** — they solve orthogonal problems and are, in fact,
**composable**. The genuinely bleeding-edge opportunity is the *bridge* between
them (see [`03-use-cases.md`](03-use-cases.md), §"The composability play").

## What I actually verified (not just read)

- **Proof x401 upstream (`github.com/proof/x401`) is spec-only** — Markdown spec,
  Draft v0.2.0, *no reference implementation*. Reference implementations are
  "especially wanted."
- **`agentic-payments` is a working reference implementation** of Proof x401 bound
  to x402 payments. I ran its suite: **173 tests / 28 files pass in 1.66s**, offline.
- **claw401's SDKs are real, not vaporware** — `@claw401/sdk@0.1.0` (npm),
  `claw401-sdk` (PyPI), `claw401-core@0.1.0` (crates.io, ~80 downloads), all
  published 2026-03-08, Apache-2.0. I downloaded and **statically audited** the TS
  and Python sources (did not execute the untrusted packages).
- **claw401's own README examples don't run** against the shipped API, and its
  "deterministic across SDKs" claim **breaks for free-form proof claims** — I
  reproduced the divergence. Details + evidence in [`02-battle-test.md`](02-battle-test.md).

## The verdict in one paragraph

claw401 is a small, clean, dependency-light, offline, microsecond-fast Ed25519
auth library — genuinely useful for machine-to-machine agent authentication where
no human and no real-world attribute is involved, and where you already have
Solana-style keypairs. But it is early (v0.1.0, single pseudonymous maintainer,
README-only repo), its docs are untested, and two of its higher-level primitives
(sessions, agent attestations) ship **without integrity protection** — they are
forgeable/replayable bearer objects unless the integrator adds their own crypto.
Proof x401 is a heavier, standards-based, governance-backed protocol for proving
*credentialed human attributes* and binding them to payments — strictly more
capable for regulated/commerce use cases, but requiring an issuer ecosystem,
credential wallets, and OID4VP/DC-API infrastructure that is overkill for simple
"prove you hold this key" auth. **Pick by the question you're answering: "is this
the right key?" → claw401; "did a real, credentialed human authorize this?" →
Proof x401. If your system needs both, run both.**

## Files in this folder

- [`01-what-they-actually-are.md`](01-what-they-actually-are.md) — grounded technical
  description of each protocol, from the specs and the source.
- [`02-battle-test.md`](02-battle-test.md) — strengths/weaknesses matrix, the six
  concrete claw401 findings (with reproducible evidence), and the Proof-side limits.
- [`03-use-cases.md`](03-use-cases.md) — five use cases where the two address
  *different* problems, plus the composability play.
- [`evidence/`](evidence/) — the reproducible harness (canonicalization-divergence
  demo, registry probes).
