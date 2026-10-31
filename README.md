# dbmatter-state

Signed runtime state for **d&b Matter** (a closed-source internal quoting app).
This repository holds **one signed document** and nothing else.

**No secrets are published here.** The file contains only:

- a list of licensed user names allowed to run the app, with a level and an end date;
- a list of revoked user names;
- a freshness window (how long a machine may stay offline before the app locks);
- an Ed25519 signature over all of the above.

The app trusts this file **only** because the signature verifies against an
Ed25519 public key compiled into the binary. Nothing about the URL, the
repository visibility, or GitHub's access control is a security assumption:
an attacker who rewrites `state.json` invalidates the signature, and the app
locks rather than accepts it. Without a signature check the app also locks
(fail closed) — a missing or unreachable state document never means "allow".

| File | Role |
|---|---|
| `state.json` | the signed document the app reads (regenerated, never hand-edited) |
| `signed` field | the exact canonical string that was signed; the app parses every value out of it, so there is no parallel field to tamper with |

Signing is done off-GitHub with a dedicated CHECKIN key (separate from the
license-signing key, so a leak here cannot mint licenses and cannot decrypt
any data pack). `README.md` and `state.json` are the only files in this repo.
