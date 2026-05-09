# Threat Model (STRIDE)

| Threat | Vector | Mitigation |
|---|---|---|
| **Spoofing** | Stolen VID + SIM-swap | Device binding + behavioural biometrics + voice challenge on high risk |
| **Tampering** | MITM on payment intent | mTLS + signed UPI intents + replay nonce |
| **Repudiation** | User denies transaction | Hash-chained audit log + signed JWT context per txn |
| **Information disclosure** | DB exfiltration | Field-level encryption; tokens worthless without HSM |
| **Denial of service** | Flood AEPS endpoint | WAF + adaptive rate limit + circuit breakers to NPCI |
| **Elevation of privilege** | Compromised microservice | SPIFFE identity, OPA per-call authz, network policies |

## Top 10 abuse cases & defences
1. **Account takeover** — device fingerprint + step-up auth + impossible-travel detection.
2. **Mule account payments** — beneficiary novelty + graph anomaly detection.
3. **AEPS fraud at agent points** — geo + velocity + agent-level risk band.
4. **OTP phishing** — bind OTP to device + show last 4 of beneficiary inside SMS template.
5. **API scraping of mapper** — per-VID rate limit + bot detection.
6. **Insider data access** — JIT access via PAM, all queries logged & alerted.
7. **Supply chain (npm/pypi)** — SLSA provenance, Sigstore verification, lockfile pinning.
8. **Prompt injection on AI agent** — strict tool allowlist, output validators, no raw SQL from LLM.
9. **Model exfiltration via memory** — per-user encrypted memory, no cross-tenant retrieval.
10. **Voice deepfake** — liveness + challenge-response + risk-tier-based fallback to OTP.

## Pen-test checklist
- [ ] OWASP ASVS L2
- [ ] OWASP API Top 10 (BOLA, BFLA, mass assignment)
- [ ] Mobile MASVS L2 + R
- [ ] LLM Top 10 (prompt injection, insecure tool use)
- [ ] Cloud benchmark (CIS AWS)
