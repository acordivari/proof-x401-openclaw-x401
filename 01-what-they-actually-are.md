# 01 — What each x401 actually is

Both call themselves "x401." They are unrelated. This document grounds each one in
its spec and its source so the rest of the study is precise.

---

## Proof x401 — an HTTP proof-requirement protocol

**Source of truth:** `https://x401.proof.com/spec/latest/` (Draft, v0.2.0, eds.
Daniel Buchner / Proof and Bhushit Agarwal / Circle; reviewers from Okta, MATTR,
Visa, OpenAI, Lightspark). Upstream repo `github.com/proof/x401` is **spec-only**.
Working reference implementation: this machine's `agentic-payments/packages/credentials`.

### The problem it solves

HTTP has `401 Unauthorized` + `WWW-Authenticate` for *authentication*, but no
standard, machine-readable way for a server to say *"to access this route you must
prove a credentialed fact about yourself"* — personhood, age, residency,
membership, professional accreditation, workload identity. x401 is a
**route-scoped proof-requirement protocol**. It deliberately does **not** use
`WWW-Authenticate` (to avoid contention with existing auth schemes).

### Wire format

Three headers, each carrying one base64url JSON object:

| Header | Direction | Payload |
|---|---|---|
| `PROOF-REQUEST` | Verifier → Agent | the proof requirement (a W3C DC API `CredentialRequestOptions`) |
| `PROOF-RESPONSE` | Agent → Verifier | the result artifact / token |
| `PROOF-RESULT` | Verifier → Agent | success info or a structured error object |

HTTP status codes describe the *transport*, not the proof state — a `200 OK` can
still carry a `PROOF-REQUEST` for gated material.

### Standards it reuses (rather than reinvents)

- **W3C Digital Credentials API** — request is usable directly as
  `navigator.credentials.get(payload.credential_requirements)`.
- **OpenID4VP** over the DC API (`openid4vp-v1-signed` recommended).
- **DCQL** (Digital Credentials Query Language) — expresses *which* claims are
  required, enabling **selective disclosure** (reveal `age_over_21` without
  revealing `birth_date`).
- **SD-JWT-VC** credential format (format-agnostic; example uses `jwt_vc_json`).
- **OAuth 2.0 Token Exchange** (optional reusable verification token) and
  **OpenID4VCI** (issuer-metadata resolution for credential acquisition).

### Trust & replay

- The **Verifier authors and signs** the request and is the relying party; the
  Agent treats `credential_requirements` as opaque and must not modify it.
- **Issuer trust** is expressed *inside* the request via DCQL `trusted_authorities`
  (`openid_federation`, `etsi_tl`, `aki`) — no separate x401 issuer list.
- **Replay** rides OpenID4VP's `nonce`; stateless verifiers can seal
  route/method/policy/expiry into a self-contained nonce.
- **Failure** is a structured x401 Error Object (untrusted issuer, failed
  predicate, expired/revoked, wrong binding, replayed nonce, insufficient assurance).

### Relationship to payments

**Intentionally separate.** Payment stays on HTTP 402 + a payment protocol (x402);
x401 "MUST NOT redefine payment semantics." A `payment` member is a purely
informational hint (`{required, scheme_hint:"x402", notes}`) so a user learns a
route costs money *before* disclosing identity.

### How `agentic-payments` implements & extends it

The repo's contribution is the **401↔402 join**: it seals a payment's
`transaction_data` digest into the x401 challenge nonce, so a credential
presentation is cryptographically bound to *this exact payment* (amount, merchant,
asset) and can't be replayed against a different one. The disclosed human identity
becomes the principal of a signed **Human Authorization Mandate (HAM)** that then
gates x402 settlement — answering *"which human authorized this agent to spend,
and within what scope?"* with revocation, cumulative spend caps, and a delegated
"present once, spend many" flow. (`agentic-apify` continues this onto Base mainnet
and is prototyping the standalone reference broker Proof is asking for.)

---

## Openclaw x401 (claw401) — an Ed25519 wallet-auth protocol

**Source of truth:** the published SDKs (`@claw401/sdk`, `claw401-sdk`,
`claw401-core`). The local `claw401/` repo is a **README only** — no code. Website
`claw401.xyz` resolves; the "protocol spec" and "whitepaper" it references were not
independently verified (they live on the site, not in any package).

### The problem it solves

Prove that a client **controls a specific Ed25519 keypair** (a Solana wallet key),
over HTTP, deterministically, without the private key ever leaving the client.
This is *authentication* — the wallet equivalent of "Sign in with Ethereum"
(SIWE) / "Sign in with Solana" (SIWS).

### Primitives (from the audited source)

1. **Challenge–response** (`generateChallenge` → client signs → `verifySignature`):
   a domain-bound, TTL-bound challenge `{nonce, domain, issuedAt, expiresAt,
   version}`, canonicalized (sorted-key JSON) and signed with the wallet's Ed25519
   key. Verify checks expiry → domain → nonce-replay → Ed25519 signature.
2. **Sessions** (`createSession` / `verifySession`): a `{sessionId, publicKey,
   scopes, domain, createdAt, expiresAt, nonce}` struct. `sessionId =
   sha256(nonce:pubkey:domain:createdAt)`, described as deterministic so it can be
   reconstructed / distributed.
3. **Proofs** (`signProof` / `verifyProof`): an issuer signs a `{type:
   capability|identity|delegation, issuer, subject, claims, ...}` statement, so any
   party can verify it offline without calling the issuer.
4. **Agent attestations** (`createAgentAttestation` / `verifyAgentAttestation`): an
   *operator* signs a binding of an *agent's* key → declared capabilities
   (`actions`, `resources`, `mcpTools`), intended to be attached to MCP tool calls
   via a header.

### Design properties

- **Dependency-light & offline:** TS needs only `tweetnacl` + `@solana/web3.js`;
  Python only `PyNaCl` + `base58`. Pure functions, no network, no I/O.
- **Fast:** Ed25519 verification is microseconds; no credential-chain walking, no
  HTTP round-trips, no issuer reachability requirement.
- **Self-sovereign:** the public key is the identity; no third-party issuer, no
  central registry, no PII.
- **Chain-flavored:** keys are Solana `PublicKey`s (base58); "Solana-first,
  multi-chain later" per the README.

### What it is *not*

It carries **no notion of a third-party-attested, real-world attribute**. A Solana
keypair says nothing about whether the holder is a real person, is over 21, is a
resident of a jurisdiction, or was authorized by a human. It authenticates a *key*,
not a *human* — which is exactly the axis on which it differs from Proof x401.
