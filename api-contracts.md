# API Contracts (selected)

All endpoints: `https://api.oneidentity.in/v1` · mTLS + Bearer JWT · responses signed.

## Auth
### `POST /auth/vid/initiate`
```json
{ "vid": "1234567890123456", "device_id": "df_..." }
→ { "txn_id": "uidai_tx_...", "expires_in": 180 }
```
### `POST /auth/vid/verify`
```json
{ "txn_id": "uidai_tx_...", "otp": "******" }
→ { "access_token": "...", "refresh_token": "...", "expires_in": 300 }
```

## Accounts (NPCI mapper)
### `GET /accounts/linked`
```json
→ [{
  "id": "acc_...", "bank": "SBI", "ifsc": "SBIN0001234",
  "masked": "XXXX 4821", "type": "SAVINGS", "primary": true
}]
```
### `GET /accounts/{id}/balance`
Step-up auth required when stale > 5 min.

## Transactions
### `POST /tx/upi`
```json
{
  "from_account_id": "acc_...",
  "to_vpa": "merchant@oneid",
  "amount_paise": 124000,
  "note": "groceries",
  "intent_signature": "base64..."
}
→ { "tx_id": "...", "status": "PENDING|SUCCESS|BLOCKED", "risk_score": 12 }
```
Server validates: daily cap, beneficiary, risk score, signed intent.

### `POST /tx/aeps/withdraw`
Same envelope, requires biometric assertion from sandbox.

### `GET /tx/history?from=...&to=...&channel=...`

## AI Agent
### `POST /ai/chat`
```json
{ "message": "what's my SBI balance?", "session_id": "..." }
→ { "reply": "...", "tools_used": ["get_balance"], "citations": [...] }
```
Tool allowlist: `get_balance`, `list_transactions`, `initiate_payment`, `flag_dispute`.

## Risk
### `POST /risk/score` (internal, service-to-service only)
### `GET /risk/alerts`

## Merchant
### `POST /merchants/onboard`
### `POST /merchants/qr/generate`

## Admin
### `GET /admin/users/{id}/posture`
### `POST /admin/users/{id}/freeze`

---
Full OpenAPI 3.1 spec: see `openapi.yaml` (stub). Generate Swagger UI with `npx @redocly/cli preview-docs openapi.yaml`.
