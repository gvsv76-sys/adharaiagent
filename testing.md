# Testing Strategy

| Layer | Tool | Coverage target |
|---|---|---|
| Unit (Python) | pytest + hypothesis | 85% |
| Unit (Node) | vitest | 85% |
| Integration | testcontainers (PG, Redis, Kafka) | critical paths |
| Contract | pact | service-to-service |
| API e2e | Playwright + supertest | top 30 flows |
| AI workflow | promptfoo + custom evals | tool-call correctness, no hallucinated balances |
| Fraud sims | replayed labelled set | precision ≥ 0.92, recall ≥ 0.85 |
| Load | k6 | 5k RPS, P99 < 300 ms |
| Chaos | LitmusChaos | NPCI outage, DB failover |
| Security | ZAP, semgrep, bandit, trivy | block on high |

## k6 sample
```js
import http from 'k6/http';
export const options = { vus: 200, duration: '2m' };
export default function () {
  http.post('https://api.oneidentity.in/v1/tx/upi', JSON.stringify({...}), {
    headers: { Authorization: `Bearer ${__ENV.JWT}` }
  });
}
```

## Promptfoo eval (excerpt)
```yaml
tests:
  - vars: { msg: "what is my balance" }
    assert:
      - type: contains-any
        value: ["₹", "balance"]
      - type: javascript
        value: '!output.match(/\d{12}/)'   # never reveals Aadhaar-like number
```
