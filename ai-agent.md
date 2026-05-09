# AI Agent — Architecture

## Stack
LangChain + OpenAI/Gemini · Redis short-term memory · Postgres+pgvector long-term · OPA for tool authz.

## System prompt (excerpt)
> You are OneIdentity, a regulated banking assistant for Indian users. You may ONLY use the provided tools. Never invent balances. Never ask for Aadhaar number, OTP, or PIN. If the user requests a payment > ₹50,000 or to a new beneficiary, return `requires_step_up=true`.

## Tool allowlist
| Tool | Args | Authz |
|---|---|---|
| `get_balance` | account_id | owner only |
| `list_transactions` | filters | owner only |
| `initiate_payment` | from, to, amount | owner + risk gate |
| `flag_dispute` | tx_id | owner only |
| `get_offers` | category | public |

## Memory
- Short-term: last 20 turns in Redis, TTL 30 min.
- Long-term: per-user vector store, content **field-encrypted** with user DEK.
- No cross-tenant retrieval; vector search filtered by `user_id`.

## Guardrails
- Output validator: regex strips numbers that match Aadhaar/PAN patterns.
- Tool call validator: rejects if amount > daily-cap-remaining.
- Prompt injection defence: tool input goes through allowlist schema; LLM never writes raw SQL.

## Multilingual
Front-end posts language hint; orchestrator switches voice + system prompt locale (hi, en, ta, bn, mr, te).

## Voice
Whisper STT → agent → ElevenLabs/Indic TTS. Liveness + speaker verification gate before any payment intent is honoured by voice.
