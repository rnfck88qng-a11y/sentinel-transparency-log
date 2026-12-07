# Sentinel Transparency Log

[![verify](https://github.com/rnfck88qng-a11y/sentinel-transparency-log/actions/workflows/verify.yml/badge.svg)](https://github.com/rnfck88qng-a11y/sentinel-transparency-log/actions/workflows/verify.yml)

Proof of existence, not operational transparency.

*Governance should be time-bound, not trust-bound.*

This repository publishes signed anchors of Sentinel's governance state. Each anchor is a SHA-256 hash of that state at one moment, signed with an Ed25519 key whose public half is in this repository. Anyone can check the signatures with Node.js and nothing else: no database, no account, no access to Sentinel.

## Verify in one command

You need Node.js 18 or newer. The verifier has no dependencies.

```bash
git clone https://github.com/rnfck88qng-a11y/sentinel-transparency-log.git
cd sentinel-transparency-log
node verify-transparency.mjs
```

Exit code 0 means the log is valid. The script checks that:

- anchor sequence numbers start at 1 and have no gaps or duplicates
- every anchor's Ed25519 signature verifies against a key in `KEYS/org-public-keys.json`
- no anchor was signed by a key marked `REVOKED`
- any gap of more than 7 days between anchors carries a `cadence_violation` flag

The same check runs in GitHub Actions on every push and pull request, and once a week (`.github/workflows/verify.yml`).

## What an anchor proves

An anchor proves that a specific governance state existed at time T and that the holder of the signing key vouched for it. The hashed state covers policy definitions, compliance evaluations, federation status across repositories, and key lifecycle state.

Those details stay private. If someone later shows you a proof bundle whose `org_anchor_hash` matches a published anchor, you know that state existed when the anchor was published and has not been changed since.

## What it does not prove

The log publishes no risk scores, compliance findings, repository names, policy contents, or operational metrics, so you cannot read from it whether the governance state was good. A hash alone also tells you nothing about what was hashed; to learn that, you need the matching proof bundle from the operator.

Signatures show that the key holder signed an anchor. They do not show who controls the key. Tamper evidence over time comes from Git history: the `main` branch is protected against force pushes and deletion.

## Repository layout

```text
anchors/                    Anchor files, one per sequence number (000001.json, ...)
KEYS/org-public-keys.json   Public key registry with each key's status
CTP_SPEC.md                 Controlled Transparency Protocol (CTP) v1 specification
verify-transparency.mjs     Standalone verifier, Node.js built-ins only
.github/workflows/          CI that runs the verifier
```

## Anchor format

```json
{
  "schema_version": 9,
  "anchor_sequence": 1,
  "timestamp": "2026-02-19T19:33:09.064Z",
  "org_anchor_hash": "f7e13c8c...",
  "source_count": 2,
  "signature": "base64...",
  "key_id": "e67ded56..."
}
```

Anchors are signed over a canonical string, never over the JSON:

```text
schema_version=9|anchor_sequence=1|timestamp=...|org_anchor_hash=...
```

`signature = Ed25519_sign(private_key, sha256(canonical_string))`

If you write your own verifier, note two details of the current implementation. The signed message is the lowercase hex SHA-256 digest as UTF-8 text (64 bytes), not the 32 raw digest bytes. The `key_id` is the first 16 hex characters of the SHA-256 of the base64 public key string.

## Keys

Public keys are listed in `KEYS/org-public-keys.json`, each with a status:

| Status | Rule |
| --- | --- |
| `ACTIVE` | Signatures accepted |
| `RETIRED` | Historical signatures stay valid |
| `REVOKED` | Every signature from this key is rejected |

Key rotations and revocations are recorded in the registry and kept in Git history.

## Publication cadence

CTP recommends one anchor a week. When a window is missed, the next anchor carries `"cadence_violation": true`, so missed windows show up in the log. The log currently holds one anchor, #1, published on 19 February 2026.

## Protocol

This log implements the Controlled Transparency Protocol (CTP) v1. See [CTP_SPEC.md](CTP_SPEC.md) for the full specification.

Determinism over interpretation. Proof over assertion. Discipline over exposure.

## Licence

Apache License 2.0. See [LICENSE](LICENSE).
