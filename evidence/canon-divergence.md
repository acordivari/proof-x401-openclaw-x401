# Evidence — cross-SDK canonicalization divergence (finding F4)

claw401's headline claim: a "single canonical signing format across TypeScript,
Python, and Rust." This holds for the protocol's fixed schemas (challenge, session,
attestation) but **breaks for the free-form `claims` in `signProof`**, because the
two SDKs canonicalize with their language's native JSON encoder.

- **TS** (`@claw401/sdk` `dist/index.js`): `JSON.stringify(sortKeys(obj))`
- **Python** (`claw401-sdk` `utils.py`): `json.dumps(sortKeys(obj),
  separators=(",",":"), ensure_ascii=False)`

JavaScript has no int/float distinction, so `5.0` serializes as `5`; Python keeps
`5.0`. Different bytes → different Ed25519 signature input → cross-SDK verification
fails.

## Reproduce (stdlib only — does NOT execute the claw401 packages)

```bash
node -e 'const o={amount:5.0,"𝔞":1,b:2};
  const s=(x)=>{if(x===null||typeof x!=="object")return x;
    if(Array.isArray(x))return x.map(s);
    const r={};for(const k of Object.keys(x).sort())r[k]=s(x[k]);return r;};
  console.log("JS  :", JSON.stringify(s(o)));'

python3 -c '
import json
def sk(o):
    if isinstance(o,dict): return {k:sk(v) for k,v in sorted(o.items())}
    if isinstance(o,list): return [sk(v) for v in o]
    return o
o={"amount":5.0,"\U0001D51E":1,"b":2}
print("PY  :", json.dumps(sk(o), separators=(",",":"), ensure_ascii=False))'
```

## Observed output

```
JS  : {"amount":5,"b":2,"𝔞":1}
PY  : {"amount":5.0,"b":2,"𝔞":1}
```

`"amount":5` vs `"amount":5.0` — a proof signed by the Python SDK with a numeric
claim will not verify in the TS SDK. Secondary hazard: JS sorts object keys by
UTF-16 code unit, Python by Unicode code point, so non-BMP keys in claims can also
reorder and diverge.

**Fix:** adopt a language-agnostic canonicalization such as JCS (RFC 8785), which
pins number formatting and key ordering across implementations.

---

## What did NOT diverge (fair-play note)

For the fixed **Challenge** schema — `{domain, expiresAt, issuedAt, nonce,
version}`, all ASCII strings + integers — the TS and Python canonicalizers produce
identical bytes, and both correctly include the `version` field (TS injects
`PROTOCOL_VERSION`; Python `Challenge.to_dict()` defaults it). So the **core
authentication flow is genuinely cross-SDK compatible.** The divergence is confined
to the one place the protocol accepts arbitrary user data (`Proof.claims`) — which
is also the least-tested, highest-blast-radius surface.
