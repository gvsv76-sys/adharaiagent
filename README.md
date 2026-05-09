# OneIdentity AI Banking Network

Production-grade reference architecture for an AI-powered, Aadhaar-linked banking & payments platform for India.

> ⚠️ This is a **reference design + simulation**. Real UIDAI / NPCI integration requires licensed AUA / KUA / PA status from UIDAI and sponsor-bank tie-ups for NPCI rails.

## Mission
Let users authenticate via UIDAI-approved methods (VID + OTP), discover Aadhaar-linked bank accounts via the NPCI mapper, and transact securely — balance enquiry, account selection, merchant pay, QR, AEPS withdrawal, voice banking — under continuous AI fraud surveillance.

## Strict rules (enforced in design)
1. Never store full Aadhaar numbers — only **VID tokens**.
2. Never store biometrics — use a **biometric abstraction layer** (on-device match, server gets only liveness assertion).
3. Never use last-6-digits of Aadhaar as auth.
4. **VID + OTP + tokenisation + AI fraud detection** for every flow.
5. RBI / NPCI / UIDAI / DPDP / PCI-DSS aligned.
6. Daily transaction cap **₹1,00,000** enforced server-side.
7. AES-256 at rest, TLS 1.3 in transit, HSM-backed keys.
8. **Zero Trust**: every request authenticated, authorised, encrypted; no implicit trust between services.

## Repo layout (target)
```
oneidentity/
├─ apps/
│  ├─ web/              # Next.js + Tailwind + Framer Motion
│  └─ admin/            # Admin dashboard
├─ services/
│  ├─ auth/             # FastAPI — VID/OTP, JWT
│  ├─ ai-agent/         # FastAPI — LangChain orchestrator
│  ├─ transactions/     # Node.js — UPI/AEPS engine
│  ├─ merchants/        # Node.js
│  ├─ risk/             # FastAPI — ML fraud scoring
│  ├─ audit/            # Node.js — append-only log
│  └─ uidai-adapter/    # Mock + sandbox adapters
│  └─ npci-adapter/
├─ infra/
│  ├─ docker/
│  ├─ k8s/
│  ├─ terraform/        # AWS ap-south-1
│  └─ helm/
├─ packages/
│  ├─ proto/            # gRPC / OpenAPI contracts
│  └─ sdk/
└─ docs/                # this folder
```

## Phases delivered
- **Phase 1** Architecture → `architecture.mmd`, `deployment.md`
- **Phase 2** Frontend → already shipped as Lovable demo
- **Phase 3** Backend → `api-contracts.md`, service breakdown
- **Phase 4** AI agent → `ai-agent.md`
- **Phase 5** Security → `security.md`, `threat-model.md`
- **Phase 6** UIDAI + NPCI → `integrations.md`
- **Phase 7** DevOps → `devops.md`, `k8s/`, `terraform/`
- **Phase 8** Databases → `er-diagram.mmd`, `schema.sql`
- **Phase 9** Testing → `testing.md`
- **Phase 10** This README + Swagger stub `openapi.yaml`

## Quickstart (local sandbox)
```bash
docker compose -f infra/docker/compose.yaml up -d
pnpm --filter web dev
uvicorn services.auth.main:app --reload --port 8001
```

## Compliance posture
| Area | Control |
|---|---|
| RBI master direction on digital payments | Daily cap, additional factor of auth, audit trail |
| UIDAI Aadhaar Act §29 | VID-only, no Aadhaar at rest, no biometric storage |
| NPCI UPI 2.0 | Tokenised PSP, signed intents, mandate flow |
| PCI-DSS | No PAN at rest, scoped CDE, key rotation 90 days |
| DPDP Act 2023 | Consent ledger, purpose limitation, data principal rights APIs |

## Disclaimer
Do not deploy to production without: licensed AUA/KUA/PA status, sponsor-bank PSP licence, RBI sandbox onboarding, third-party security audit (CERT-In empanelled), and SOC 2 / ISO 27001 controls.
