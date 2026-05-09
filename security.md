# Security Architecture

## Zero Trust principles
- **Identity-aware proxy** at every hop (mTLS + SPIFFE identities between services).
- **Short-lived JWTs** (5 min access, 30 min refresh, rotated on use).
- **Continuous authorization** — OPA/Rego policies evaluated per request.
- **Device posture**: fingerprint + attestation (Play Integrity / DeviceCheck) required.

## Cryptography
| Asset | Control |
|---|---|
| Data at rest | AES-256-GCM, keys in AWS KMS / CloudHSM |
| Data in transit | TLS 1.3 only, HSTS, certificate pinning on mobile |
| Tokens | Signed JWTs (RS256) via HSM-held keys, never exported |
| PII fields | Field-level encryption (envelope) with per-tenant DEKs |
| Backups | Encrypted snapshots, cross-region, 30-day retention |

## Aadhaar / biometric handling
- **Never** persist Aadhaar number. Accept VID only; convert to internal opaque `vid_token` after first use.
- **Biometric abstraction layer**: match happens on-device or inside UIDAI sandbox; server stores only `{txnId, outcome, timestamp}`.
- Last-6-digit of Aadhaar is **explicitly disallowed** as a credential.

## Tokenisation
- All bank account numbers are mapped to NPCI-issued reference tokens before storage.
- VPA / card data tokenised via in-house vault (PCI-DSS scoped, no PAN leaves vault).

## Rate limiting & abuse
- Per-IP, per-VID-token, per-device sliding windows.
- Adaptive throttling driven by risk score (fraud engine feedback loop).

## AI fraud engine
Inputs: txn metadata, device fingerprint, geo, velocity, beneficiary novelty, behavioural embedding.
Model: gradient-boosted ensemble + sequence model on user history.
Output: score 0–100 + reason codes → action {allow, step-up, block}.
Step-up: re-OTP, voice challenge, or 24h cooling period.

## Audit
- Append-only audit log signed with hash-chain (each entry = `H(prev || payload)`).
- Streamed to Kafka → cold storage in S3 Object Lock (WORM).

## Secrets
- AWS Secrets Manager + IRSA (no static creds in pods).
- Rotation: DB creds 7d, API keys 30d, signing keys 90d.

## Incident response
- 24×7 SOC, runbooks in `docs/runbooks/`.
- RTO 1h, RPO 5 min.
- CERT-In reportable incidents → notify within 6 hours.
