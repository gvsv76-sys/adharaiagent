# UIDAI + NPCI Integration

## UIDAI (sandbox-first)
| Capability | Endpoint | Notes |
|---|---|---|
| OTP generation | `/otp/{ver}/{ac}/{uid|vid}/{lk}` | VID only |
| OTP auth | `/auth/{ver}/{ac}/{uid|vid}/{lk}` | PID block AES-256 + RSA |
| eKYC | `/ekyc/{ver}/{ac}/{ra}/{lk}` | License key from UIDAI |
| Biometric | `/auth` with bio FMR/FIR | We use **on-device match only** |

Adapter design (`services/uidai-adapter/`):
- Builds PID block, encrypts session key with UIDAI public cert.
- Signs request with AUA private key in HSM (never leaves).
- Retries idempotent (txn id) with exponential backoff.
- Audit log every call (request hash, response hash, latency).

## NPCI
| Rail | Use |
|---|---|
| **UPI 2.0** | Merchant pay, QR, P2P |
| **AEPS** | Agent withdrawals using on-us biometric |
| **Mapper** | Resolve VID → linked accounts |
| **Tokenisation** | Card-on-file replacement |

Adapter design (`services/npci-adapter/`):
- Connects via NPCI VPN tunnel + dual mTLS.
- Signed XML/JSON intents with sponsor bank's PSP key.
- Heartbeat + circuit breaker (Resilience4j).
- All requests Kafka'd → audit + reconciliation jobs nightly.

## Mock for local dev
```python
# services/uidai-adapter/mock.py
@app.post("/uidai/otp/initiate")
def init(req: VidReq):
    return {"txn_id": f"mock_{uuid4()}", "expires_in": 180}

@app.post("/uidai/otp/verify")
def verify(req: OtpReq):
    return {"ok": req.otp == "123456", "ekyc_token": "mock_ekyc"}
```
