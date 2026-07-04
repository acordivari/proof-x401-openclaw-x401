# Evidence — claw401 is real (registry + source probes)

Establishes that claw401's SDKs exist and were audited from source, and records the
maturity signals behind finding F6.

## Packages exist and are published

```bash
npm view @claw401/sdk version           # -> 0.1.0
curl -s -o /dev/null -w '%{http_code}' https://pypi.org/pypi/claw401-sdk/json   # -> 200
curl -s -H 'User-Agent: research (email)' https://crates.io/api/v1/crates/claw401-core  # -> claw401-core 0.1.0
curl -s -o /dev/null -w '%{http_code}' https://claw401.xyz    # -> 307 (site resolves)
```

## Metadata (maturity signals → F6)

| Field | @claw401/sdk (npm) | claw401-sdk (PyPI) | claw401-core (crates) |
|---|---|---|---|
| Version | 0.1.0 | 0.1.0 | 0.1.0 |
| Published | 2026-03-08 | 2026-03-08 | 2026-03-08 |
| License | Apache-2.0 | Apache-2.0 | Apache-2.0 |
| Deps | `@solana/web3.js`, `tweetnacl` | `PyNaCl`, `base58` | (Rust) |
| Downloads | — | — | ~80 |
| Maintainer | `claw401 <clawindex4@gmail.com>` | "Claw401 Protocol" | — |
| `repository` | `github.com/claw401` (bare org, no repo) | `claw401.xyz` | — |

- Single maintainer, generic gmail, all three published the same day, npm points at
  a non-resolvable bare-org URL, no tests shipped in the packages.
- Local `dev26/claw401/` repo: `git ls-files` → **only `README.md`**; 2 commits.

## Source audited without executing (safe method)

`npm i` was intentionally **not** run (it would execute the untrusted package's
lifecycle scripts). Instead the tarball/wheel were downloaded and unpacked read-only:

```bash
# npm
curl -s -o sdk.tgz https://registry.npmjs.org/@claw401/sdk/-/sdk-0.1.0.tgz
tar -xzf sdk.tgz          # extract only — no scripts run
# read package/dist/index.js, package/dist/index.d.ts

# pypi
curl -s -o claw.whl "$(curl -s https://pypi.org/pypi/claw401-sdk/json \
  | node -e 'console.log(JSON.parse(require("fs").readFileSync(0)).urls[0].url)')"
unzip -q claw.whl -d unpacked   # a wheel is a zip — no execution
# read unpacked/claw401/{auth,session,proof,agent,utils,types}.py
```

All findings in `02-battle-test.md` cite these unpacked sources by file and line.

## Proof side, for contrast

- `github.com/proof/x401`: **spec-only** (`spec.md` + spec-up render tooling; no
  SDK). Draft v0.2.0. "Reference implementations especially wanted."
- `agentic-payments`: working reference impl. `npm test` → **173 passed (173), 28
  files, 1.66s**, fully offline.
