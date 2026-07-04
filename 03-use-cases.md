# 03 — Five use cases where the two x401s address *different* problems

The brief asked for ≥3 cases where Proof's x401 and Openclaw's x401 solve
different problems. Here are five, ordered so the divergence is progressively
sharper, ending with the composability play (where you'd want *both*).

The organizing axis, restated: **claw401 proves a _key_; Proof x401 proves a
_credentialed human attribute_.** Every case below turns on which of those the
problem actually requires.

---

## UC-1 — Machine-to-machine auth for an agent swarm  → **claw401 wins outright**

**Problem:** 10,000 autonomous agents, each holding its own Ed25519 keypair,
authenticate to an internal API for rate-limiting and audit. No human is involved;
no real-world attribute matters; latency and cost do.

**Why claw401 fits:** challenge → sign → verify is microseconds, offline, no
issuer, no PII, no credential wallet. The public key *is* the agent's identity and
the audit key. This is SIWS-for-agents, and it's the right size.

**Why Proof x401 is the wrong tool:** there is no human to issue a credential to
and no attribute to attest. Standing up issuers + OID4VP + DC API to say "yes,
that's the same key" is pure overhead. Proof x401's own spec keeps *authentication*
out of scope — it assumes you already know who's calling.

> **Different problem:** proving *key custody at scale*, not proving a human fact.

---

## UC-2 — Buying an age- or license-restricted good  → **Proof x401 wins outright**

**Problem:** an agent buys allergy medication behind a pharmacy counter (the
`agentic-payments` CVS scenario), or alcohol, or a controlled substance — anything
where the merchant is legally obligated to verify a real-world attribute
(`age_over_21`, a valid prescription, jurisdiction of residence) *of the human*
before selling, and to bind that proof to the specific purchase.

**Why Proof x401 fits:** a trusted issuer (DMV, pharmacy benefits manager, KYC
provider) attests the attribute; the human **selectively discloses** just
`age_over_21` (not their birth date) via a DCQL query; the presentation is bound to
*this* payment via `transaction_data`. The merchant gets a cryptographic,
privacy-preserving, auditable proof that satisfies the regulation.

**Why claw401 cannot express this:** a Solana keypair carries no attested
attributes. claw401 can prove *a key* signed, but not that the key's holder is a
real, of-age human — there is no issuer, no attribute, no selective disclosure, and
no payment binding. It is structurally incapable of answering the merchant's
compliance question.

> **Different problem:** proving a *third-party-attested real-world attribute* and
> binding it to a payment — vs. proving key custody.

---

## UC-3 — "Which human authorized this agent to spend, within what scope?"  → **Proof x401 + HAM**

**Problem:** a headless shopping agent should be able to spend autonomously, but
every spend must be traceable to a specific human who authorized a *scoped budget*
(merchant allowlist, category limits, cap, expiry), and that authority must be
**revocable** if the agent is compromised.

**Why Proof x401 fits:** the human presents **once** (selective disclosure + a
KB-JWT over the challenge nonce), authorizing a durable, scoped mandate; the
`agentic-payments` HAM layer issues a signed Intent, a spend ledger enforces the
cumulative cap, and the issuer can **revoke** the mandate — after which the merchant
refuses further spend even though the signed Intent is still valid. Accountability
is to a *person*, and it's killable.

**Why claw401 falls short:** it has a `delegation` proof *type* — a gesture in this
direction — but no real-world identity behind the delegator, no payment/scope
binding, **no revocation** (F5), and no cumulative-cap enforcement. A leaked claw401
delegation proof with no TTL is a permanent, unrevocable grant. It can delegate
*between keys*; it cannot make a *human* accountable or pull the plug.

> **Different problem:** *human→agent authority delegation with accountability and
> revocation* — vs. key-to-key capability passing.

---

## UC-4 — Offline / air-gapped / chain-native verification  → **claw401 wins**

**Problem:** verify a capability at the edge with **no network** — an on-device
agent, an air-gapped signer, a Solana program-adjacent context, or a
disaster/degraded-connectivity mode. The verifier cannot reach an issuer.

**Why claw401 fits:** `verifyProof` / `verifyAgentAttestation` are pure functions
over self-contained, issuer-signed objects — zero I/O, verifiable entirely offline.
That's a deliberate design property.

**Why Proof x401 struggles:** its trust model resolves issuer trust at validation
time (`openid_federation` via `.well-known`, ETSI Trusted Lists) and checks
credential **status/revocation** — all inherently network-dependent. Its strength
(live revocation, UC-3) is exactly what makes it network-bound here.

> **Different problem:** *fully self-contained offline verification* — vs. networked
> trust-chain + status validation. (Note this is the direct trade-off against UC-3:
> claw401 buys offline verification by giving up revocation; Proof x401 buys
> revocation by requiring the network. Neither is strictly better — pick the
> property your deployment needs.)

---

## UC-5 — Browser-mediated human credential presentation  → **Proof x401 wins**

**Problem:** a website needs a *person* at a browser to present a government or
bank-issued credential to unlock a route (open a regulated account, prove
accreditation, one-time identity check).

**Why Proof x401 fits:** it's built on the **W3C Digital Credentials API** — the
request drops straight into `navigator.credentials.get(...)`, invoking the OS/browser
credential wallet with a native consent UI. This is a first-class browser identity
flow.

**Why claw401 is a mismatch:** it's a set of server-side crypto primitives, not a
browser credential-presentation flow. There's no wallet-selection UX, no DC-API
integration, no attribute schema — just "sign this challenge with a key," which a
browser user typically doesn't have as a government identity.

> **Different problem:** *human-in-the-browser credential presentation* — vs.
> server-side key-signing primitives.

---

## The composability play — the actual bleeding-edge opportunity

The five cases above show the protocols are **orthogonal, not competing**. The most
interesting position isn't "which wins" — it's that a complete agentic-commerce
stack wants **both layers at once**:

| Layer | Question | Fitting protocol |
|---|---|---|
| **Agent authentication** | "Is this the agent's real key / not an impostor?" | claw401 (or SIWS) — cheap, offline, per-request |
| **Human authorization** | "Did a credentialed human authorize this spend, in scope?" | Proof x401 + HAM — issuer-backed, revocable, payment-bound |
| **Payment settlement** | "Move the money." | x402 (EIP-3009 / Permit2) |

`agentic-payments` already runs the bottom two layers together (Proof x401 proving
the human, x402 settling). The **open seam is the top layer**: today the agent's own
identity is implicit in whatever wallet signs the x402 authorization. Dropping a
claw401-style key-attestation in front — the agent proves *its* key, then the HAM
mandate proves the *human* behind it — gives you a full chain: **verified key +
verified human + scoped mandate + bound payment.**

And note what `agentic-apify/packages/broker` is already doing: building the
standalone x401→x402 spend-broker that **Proof's spec-only repo explicitly asks for
as a reference implementation** ("proposals, examples, interop profiles, and
reference implementations are especially wanted"). The bleeding-edge opportunity
here isn't picking a winner — it's:

1. **Publish the reference broker** Proof is missing (agentic-apify is ~80% there),
   optionally as an interop profile that *also* accepts a claw401/SIWS key-attestation
   for the agent-identity layer. First-mover on the exact contribution the maintainers
   flagged as wanted, with real backers (Circle/Visa/Okta) reading the repo.
2. **Fix claw401's F2/F4/F5 upstream** (sign the session, adopt RFC 8785 JCS
   canonicalization, bind attestations to a fresh challenge) — small, high-signal PRs
   to a project whose maintainer is clearly reachable and early.

The name collision is a distraction. The value is in **bridging machine-identity
auth and human-credential authorization** — the one thing neither protocol does
alone, and the thing agentic commerce actually needs.
