# 02 — Battle test: strengths, weaknesses, and six concrete findings

Method: I fetched Proof's spec, ran `agentic-payments`'s offline suite (**173/173
pass**), confirmed `github.com/proof/x401` is spec-only, and **statically audited**
claw401's shipped TS + Python sources (downloaded the npm tarball and PyPI wheel and
read them — I did **not** execute the untrusted packages). Findings below cite the
exact source; the reproducible harness is in [`evidence/`](evidence/).

---

## Strengths / weaknesses matrix

| Axis | Proof x401 (`agentic-payments`) | Openclaw x401 (`claw401`) |
|---|---|---|
| **Core question** | "Did a credentialed human authorize this?" | "Does the caller control this key?" |
| **Cryptographic maturity** | SD-JWT-VC, ES256 x5c chains, OID4VP nonce, issuer status/revocation | Ed25519 detached sig — solid primitive, thin protocol around it |
| **Replay protection** | OID4VP nonce + challenge-sealed `transaction_data`; single-use, payment-bound | Nonce cache, **but caller-supplied**; default impl is single-process in-memory (see F3) |
| **Integrity of higher primitives** | Everything is signed (VC, KB-JWT, HAM Intent) | Challenge/proof/attestation signed; **sessions are not** (see F2) |
| **Revocation** | Yes — `RevocationChecker`, OCSP/status-list, fail-closed | **None** — proofs/attestations with no TTL "never expire"; no revocation list |
| **Real-world identity** | Yes — issuer-attested attributes, selective disclosure | No — key custody only, zero PII |
| **Payment binding** | Yes — the whole point (`transaction_data` digest ↔ challenge) | No payment concept |
| **Offline verification** | No — needs issuer metadata / status reachability | **Yes** — fully self-contained, no network |
| **Footprint / speed** | Heavy: OID4VP infra, credential wallet, DC API (browser-centric) | **Tiny, µs-fast, dependency-light, server-side** |
| **Governance / longevity** | Proof + Circle; Visa/Okta/OpenAI reviewers; standards-track | Single maintainer, gmail, v0.1.0, README-only repo (see F6) |
| **Spec stability** | Draft 0.2.0, *moving* — SDK dropped a primitive in 0.2.0 (see PL2) | v0.1.0, unversioned churn risk, but tiny surface |
| **Docs accuracy** | Extensive, matches a 173-test impl | **README examples don't run** (see F1) |
| **Reference impl** | None upstream — you build it (this repo does) | Ships working SDKs in 3 languages |

---

## claw401 — six concrete findings (from the audited source)

### F1 — The README's own examples don't match the shipped API  ·  _severity: medium (adoption friction)_

`claw401/README.md` shows:

```ts
const challenge = generateChallenge({ domain: "app.example.com", ttl: 300 });
const ok = await verifySignature({ challenge, signature: sig, walletPubkey: pubkey });
if (ok.valid) { /* authenticated */ }
```

The **shipped** `index.d.ts` says otherwise on three counts:

1. `generateChallenge` takes `ttlMs` (milliseconds), **not** `ttl`. `{ ttl: 300 }`
   is silently ignored → you get the 5-minute default, not 300 s. A silent
   misconfiguration, the worst kind.
2. `verifySignature` is **synchronous** (returns `VerifySignatureResult`, not a
   Promise) — `await` is meaningless and misleads.
3. Its real shape is `verifySignature({ signedChallenge: {challenge, signature,
   publicKey}, expectedDomain, nonceCache, clockSkewMs })`. The README omits the
   two **required** args (`expectedDomain`, `nonceCache`) and mis-nests the other
   three. **The documented snippet throws immediately.**

The Python README claims parallel usage; the shipped `verify_signature` likewise
requires `expected_domain` and `nonce_cache` positionally. Takeaway: the docs were
never run against the package. For a security primitive, that's a trust smell.

### F2 — Sessions have no integrity protection (forgeable)  ·  _severity: HIGH_

`verifySession` performs **no cryptographic check**. From the shipped TS
(`dist/index.js`, lines 193–211) it validates only: not-expired, domain-match,
required-scopes-present. It never re-derives `sessionId`, never checks a signature —
and the `Session` type **has no signature field at all** (confirmed in both
`index.d.ts` and Python `types.py` lines 56–64: `sessionId, publicKey, scopes,
domain, createdAt, expiresAt, nonce` — no MAC, no sig).

Because `serializeSession()` exists explicitly "for storage or transmission" and
the docs tout deterministic IDs "useful for distributed session stores," the
intended pattern puts the session on the wire. **Anyone can hand-craft**
`{scopes:["admin"], domain:"app.example.com", expiresAt: <far future>, ...}` and
`verifySession` returns `{valid:true}`. There is no server secret anywhere in the
session path.

This is not a bug in one SDK — it's structural (no signature in the type). It's
survivable *if* the integrator treats the `Session` as server-only state behind an
opaque handle and never trusts a client-presented session — but the library
markets "verifiable" sessions and provides zero integrity, so a naïve integrator
ships an auth bypass. Contrast Proof x401, where every artifact (VC, KB-JWT, HAM
Intent) is signed.

### F3 — Replay resistance is conditional on the integrator  ·  _severity: medium_

The README says "replay resistant **by design**." In the code, replay resistance
is entirely delegated to a **caller-supplied `nonceCache`**, and the only bundled
implementation, `InMemoryNonceCache`, is single-process and non-persistent — its
own docstring says "For production use, replace with a distributed cache (Redis,
etc.) that persists across process restarts and horizontal replicas." So on any
horizontally-scaled or restart-prone deployment, the *same* signed challenge can be
replayed against a different replica within the 5-minute validity window unless the
integrator wires a shared store. "By design" overstates what ships. (The challenge
TTL does bound the window, so this is a narrower gap than F2 — but it's a gap the
marketing hides.)

### F4 — "Deterministic across TS/Python/Rust" breaks for free-form claims  ·  _severity: medium_  ·  **reproduced**

The headline claim is a "single canonical signing format across TypeScript,
Python, and Rust." For the protocol's **fixed** structures (challenge, session,
attestation — all ASCII strings + integers) the two canonicalizers **do** agree:
TS `JSON.stringify(sortKeys(x))` and Python `json.dumps(sortKeys(x),
separators=(",",":"), ensure_ascii=False)` produce identical bytes, and both
correctly include the `version` field. Credit where due: the core auth flow is
cross-SDK compatible.

**But `signProof` accepts arbitrary `claims: Record<string, unknown>`,** and there
the canonicalizers diverge. JavaScript has no int/float distinction, so it renders
`5.0` as `5`; Python renders the float `5.0` as `5.0`. Reproduced with stdlib only
(no claw401 code — see [`evidence/canon-divergence.md`](evidence/canon-divergence.md)):

```
JS  : {"amount":5,"b":2,"𝔞":1}
PY  : {"amount":5.0,"b":2,"𝔞":1}
```

Different canonical bytes → a proof signed by the Python SDK with any float/whole
number claim **fails Ed25519 verification in the TS SDK**, and vice-versa. Also
lurking: JS sorts keys by UTF-16 code unit while Python sorts by code point, so
proof claims containing non-BMP keys can sort differently and diverge too. The
"deterministic across SDKs" guarantee holds for the schema-fixed parts and **fails
precisely where the protocol accepts user data** — the least-tested, highest-blast-
radius spot. A canonicalization like JCS (RFC 8785) would have closed this.

### F5 — Agent attestations are replayable bearer tokens, with no revocation  ·  _severity: medium_

`createAgentAttestation` has an *operator* sign "agent key X has capabilities Y,"
and the docs say to attach it to requests via a header (`serializeAttestation` →
`X-Agent-Attestation`). But `verifyAgentAttestation` only checks the operator
signature + expiry + optional operator-pin. It does **not** require the agent to
prove control of `agentKey` on *this* request (no fresh agent-signed challenge is
bound in). So a captured attestation header is **replayable by anyone** who sees
it — it's a bearer token. Combined with "no TTL ⇒ never expires" and **no
revocation mechanism anywhere in the library**, a single leaked attestation is a
permanent capability grant. For the advertised "verifiable agent identity on MCP
tool calls" use case, that's a meaningful hole. (Proof x401's model binds the
holder via a KB-JWT over a fresh nonce and has issuer revocation.)

### F6 — Project maturity / supply-chain risk  ·  _severity: context-dependent_

- Local `claw401/` repo is **README-only** (`git ls-files` → just `README.md`; two
  commits). The "live" SDKs live elsewhere.
- All three packages: **v0.1.0**, published the same day (2026-03-08), single
  maintainer on a **generic gmail** (`clawindex4@gmail.com`), npm `repository`
  field points at the bare org URL `github.com/claw401` (no resolvable source
  repo). crates.io shows ~**80 downloads**. No tests ship in the packages.
- The README asserts a website, protocol spec (`/protocol`), and whitepaper on
  `claw401.xyz`, plus "token and on-chain components in progress" — the crypto-token
  angle plus a thin, anonymous, brand-new package is a pattern worth healthy
  skepticism before depending on it in anything that touches money or trust.

**None of this means it's malicious** — the code I read is clean, correct Ed25519
and does what it says for the challenge flow. But bus-factor, unversioned churn,
untested docs, and an unverifiable source repo are real risks for a security
dependency.

---

## Proof x401 — the honest weaknesses

Not to let the heavyweight off easy:

- **PL1 — Operationally heavy.** Requires an issuer ecosystem, a credential wallet,
  and OID4VP/DC-API plumbing. The DC API is browser-centric (`navigator.credentials
  .get`), which is awkward for pure server-to-server agents — `agentic-payments`
  notes a headless agent *can't* complete a human-in-the-loop redirect mid-purchase,
  forcing the "delegated mandate: present once, spend many" workaround.
- **PL2 — Draft spec churn.** v0.2.0 **dropped** the Verifier Challenge + encryptor
  primitive from the SDK, so `agentic-payments` had to **vendor** it
  (`packages/credentials/src/x401-binding.ts`) and carry the binding inside an
  opaque result field. Building on a moving draft costs you re-work.
- **PL3 — No upstream reference implementation.** You build the verifier, wallet
  driving, and payment binding yourself (which is exactly why this repo exists).
  The SDK "never verifies credentials and never drives the wallet."
- **PL4 — Overkill for simple auth.** If all you need is "prove you hold this key,"
  standing up issuers + OID4VP is enormous overhead. This is precisely claw401's
  (or SIWS's) sweet spot.

---

## Bottom line

- **Security-primitive quality:** Proof x401 > claw401 today — everything is
  signed and revocable; claw401 ships two forgeable/replayable primitives
  (sessions F2, attestations F5) and untested docs (F1).
- **Simplicity / fit for pure machine auth:** claw401 > Proof x401 — offline,
  µs-fast, no ecosystem, no PII. If you already have wallet keys and no human is in
  the loop, Proof x401 is the wrong tool.
- **They are not substitutes.** See [`03-use-cases.md`](03-use-cases.md).
