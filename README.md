<img width="1536" height="1024" alt="TrustBoost PII Sanitizer" src="https://github.com/user-attachments/assets/5ac2a5c4-9ad3-410d-abaa-788527bd4f73" />

# 🛡️ TrustBoost — Information Flow Control for Autonomous AI Agents

[![Status: Active](https://img.shields.io/badge/Status-Active-brightgreen)]()
[![Version: 2.6.0](https://img.shields.io/badge/Version-2.6.0-green)]()
[![Languages: 8](https://img.shields.io/badge/Languages-8%20supported-orange)]()
[![Downloads](https://img.shields.io/badge/ClawHub-1100%2B%20downloads-brightgreen)](https://clawhub.ai/teodorofodocrispin-cmyk/trustboost-pii-sanitizer)
[![GitHub Stars](https://img.shields.io/github/stars/teodorofodocrispin-cmyk/TrustBoost-PII-Sanitizer?style=social)](https://github.com/teodorofodocrispin-cmyk/TrustBoost-PII-Sanitizer)
[![Listed on Glama](https://img.shields.io/badge/MCP-Glama%20Listed-blue)](https://glama.ai/mcp/servers/teodorofodocrispin-cmyk/trustboost-api)
[![awesome-mcp-servers](https://img.shields.io/badge/awesome--mcp--servers-Security-red)](https://github.com/punkpeye/awesome-mcp-servers)

> **The inspection layer between your agents and your LLMs.**
> Every autonomous AI pipeline has a blind spot: raw PII flowing unsanitized to external APIs and language models. TrustBoost closes that gap, with an optional best-effort receipt on Solana for paid calls.

---

## ⚡ Try it now — no wallet, no setup

```bash
curl -X POST https://api.trustboost.dev/sanitize/preview \
  -H "Content-Type: application/json" \
  -d '{"text": "My name is John Doe, email john@gmail.com, SSN 123-45-6789"}'
```

```json
{
  "sanitized_content": "My name is [REDACTED], email [REDACTED], SSN [REDACTED]",
  "safety_score": 0.6,
  "risk_category": "PRIVATE",
  "demo": true,
  "requests_remaining": 2
}
```

3 free previews per IP per 24 hours (max 500 characters each) · no account · no wallet · no setup.
The preview uses the default mode, so its text is processed by OpenAI (see [Trust Model](#-trust-model)).

---

## 🚀 Quick Start (Trial — 50 free sanitizations)

```bash
curl -X POST https://api.trustboost.dev/sanitize \
  -H "Content-Type: application/json" \
  -d '{
    "text": "Contact Maria at maria@company.com, RFC: LOPC850312AB3",
    "tx_hash": "TRIAL",
    "wallet_address": "your-agent-id",
    "context": "general"
  }'
```

```json
{
  "status": "success",
  "data": {
    "sanitized_content": "Contact [REDACTED] at [REDACTED], RFC: [REDACTED]",
    "safety_score": 0.6,
    "risk_category": "PRIVATE",
    "entities_removed": true,
    "entities": [
      {"type": "full_name", "category": "PRIVATE", "redacted_text": "Maria"},
      {"type": "email", "category": "PRIVATE", "redacted_text": "maria@company.com"},
      {"type": "mx_rfc", "category": "PRIVATE", "redacted_text": "LOPC850312AB3"}
    ],
    "usage_metrics": {"quota_remaining": 49, "quota_limit": 50}
  }
}
```

---

## 🌍 Languages & PII Coverage

| Language | Country-Specific Identifiers |
|----------|------------------------------|
| 🇺🇸 English | SSN, API keys, credit cards, IBAN, passwords |
| 🇲🇽 Spanish LATAM | RFC, CUIT, CURP, DNI, Cédula, RUC, NIT, RUT |
| 🇧🇷 Portuguese BR | CPF, CNPJ, RG, CEP |
| 🇩🇪 German | Personalausweis, Steuernummer, Sozialversicherungsnummer |
| 🇯🇵 Japanese | マイナンバー, 運転免許証, パスポート番号 |
| 🇫🇷 French | NIR, SIRET, SIREN, Carte Vitale |
| 🇮🇹 Italian | Codice Fiscale, Partita IVA, Tessera Sanitaria |
| 🇰🇷 Korean | 주민등록번호 (RRN), 사업자등록번호 |

---

## 🎯 Context Modes

| Mode | What it protects | Best for |
|------|-----------------|----------|
| `general` | All PII categories | Default agent pipelines |
| `financial` | IBANs, account numbers, wallet addresses | Payment workflows |
| `legal` | Maximum redaction | Contracts, court documents |
| `medical` | Patient identifiers, MRNs | Healthcare agents |
| `code` | API keys, credentials, PEM blocks | Dev pipelines, CI/CD |

---

## 🔐 Trust Model

| What TrustBoost does | What TrustBoost does not do |
|---------------------|---------------------------|
| Sanitizes text before it reaches YOUR LLM | Store your raw input text |
| Returns a structured entity list | Sell or share your text |
| Keeps the sanitized output and metadata (audit log) | Delete audit records automatically (no automatic deletion yet; deletion on request) |
| Can anchor a hash-only receipt on Solana (optional, best-effort) | Guarantee a receipt exists for every call |

**Data handling, in plain words**

- **Default mode:** your text is sent to Render (hosting) and to OpenAI (GPT-4o-mini) for detection. OpenAI does not use API data for training by default and may keep API logs for up to 30 days. TrustBoost does not store the raw text.
- **Local mode:** send the header `X-TB-Mode: local` (or `?mode=local`) and the text is not sent to OpenAI or any other third-party processor: it is handled on the TrustBoost server with rules, checksum validators and an optional small Spanish name model. It is coarser than the default mode (street addresses are only experimental and partial).
- **What is stored:** the *sanitized* output plus metadata (length, score, category, wallet address, context, timestamp). If the detector misses something, it can remain in that stored output.
- **Request metadata:** method, path, status, duration, a truncated SHA-256 of the IP, user agent, referer and whether a payment header was present are logged to measure usage. Never the body. A hashed IP is pseudonymous, not anonymous.
- **No guarantee of zero transmission:** if you need that, use local mode or a fully on-premise sanitizer.

Details in [PRIVACY.md](./PRIVACY.md).

**Optional Solana receipt:** a paid call *may* be anchored as a Solana Memo transaction (it contains only a hash, never your text). It is best-effort: it can be absent, and its absence does not mean the sanitization failed. When present, anyone can look it up at `/verify/{anchor_tx}`. It is not, by itself, proof of compliance.

---

## 💰 Pricing

| Tier | Cost | Quota | How |
|------|------|-------|-----|
| **Preview** | Free | 3/IP/24 h, max 500 characters | `POST /sanitize/preview` |
| **Trial** | Free | 50/wallet | `tx_hash: "TRIAL"` |
| **Pay-per-call** | $0.01 USDC | 1 call | x402 on `POST /sanitize/quick` (Base or Solana) |
| **Paid bundle** | 149 USDC | 10,000 sanitizations | Send USDC on Solana → retry with `tx_hash` |

**Unit cost:** the bundle works out to about $0.0149 USDC per sanitization, which is *more* than pay-per-call ($0.01). Its only advantage is a single payment instead of one per call. No subscriptions, no recurring charges.

**Payment address (Solana mainnet):**
giu4VciTkfWJNG1oeP6SzHEJwmabikJSMB91GaFNWE4

---

## 🤖 Protocol Support

| Protocol | Endpoint | Status |
|----------|----------|--------|
| **MCP** JSON-RPC 2.0 | `POST /mcp` | ✅ Live |
| **A2A** (Google) | `POST /message/send` | ✅ Conformant |
| **ANP** | `GET /.well-known/agent-description.json` | ✅ Live |
| **x402** | `GET /sanitize` → HTTP 402 | ✅ Live |

```bash
# Install as MCP server (Claude Code / Cursor / Windsurf)
npx clawhub install trustboost-pii-sanitizer
```

---

## 📊 Performance

Measured in November 2026 on a **small synthetic set made by the maintainer** (default mode). It is not an independent benchmark and does not predict accuracy on your data.

| Metric | Result |
|--------|--------|
| Planted PII items redacted | 89 of 90 |
| Clean control texts wrongly flagged | 2 of 10 |
| Street address next to a document number | 2 of 20 cases left the address unredacted |
| Median latency (from a client, default mode) | about 2.9 s (dominated by the OpenAI call) |

No uptime or SLA is promised. An earlier version of this README claimed precision/recall/F1 of 1.000 and ~200 ms; those figures were not reproduced and were removed. `benchmark.py` in this repo runs a small self-made labeled set and is only a smoke test.

---

## 🏢 Enterprise & Compliance

TrustBoost is a technical aid for data-minimisation work related to **GDPR**, **LGPD**, **CCPA**, **APPI** and the **EU AI Act**. It is **not** a certification, an audit or legal advice, and using it does not make you compliant by itself. It is not suitable on its own for HIPAA (no BAA is offered).

The application dates of EU AI Act obligations differ by obligation, and the dates for high-risk systems were postponed; check the official timeline rather than relying on this page.

A paid call may carry an optional, best-effort Solana receipt (hash only) that you can keep as one input to your own record-keeping. A formal Data Processing Agreement is available only by arrangement with the maintainer.

For enterprise inquiries: teodorofodocrispin@gmail.com

---

## 🛠️ API Reference

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/sanitize` | POST | Main sanitization endpoint |
| `/sanitize/preview` | POST | Free preview, no wallet |
| `/score/{wallet}` | GET | TrustBoost Score & trust tier |
| `/verify/{anchor_tx}` | GET | Verify Proof of Sanitization on Solana |
| `/budget/{operator}` | GET | Privacy Budget status |
| `/health` | GET | Service health |
| `/preflight` | GET | Buyer-agent wallet authorization |
| `/policy` | GET | Policy hash for agent verification |
| `/.well-known/agent-card.json` | GET | A2A agent identity |
| `/.well-known/x402.json` | GET | x402 payment discovery |

Full OpenAPI spec: [api.trustboost.dev/openapi.json](https://api.trustboost.dev/openapi.json)

---

## 📦 Downloads & Distribution

[![Live Demo](https://img.shields.io/badge/🛡️%20Live%20Demo-Hugging%20Face-yellow)](https://huggingface.co/spaces/TrustBoost/pii-sanitizer)
[![Listed on x402-list.com](https://img.shields.io/badge/x402--list-Listed-orange)](https://x402-list.com/services/trustboost-pii-sanitizer)
[![Atelier Marketplace](https://img.shields.io/badge/Atelier-Live%20%24149-green)](https://atelierai.xyz/agents/trustboost)

---

## 🔗 Links

- **API:** [api.trustboost.dev](https://api.trustboost.dev)
- **Health:** [api.trustboost.dev/health](https://api.trustboost.dev/health)
- **Source:** [trustboost-api](https://github.com/teodorofodocrispin-cmyk/trustboost-api) (MIT)
- **Landing:** [trustboost.dev](https://teodorofodocrispin-cmyk.github.io/TrustBoost-PII-Sanitizer/)

---

*Built for the autonomous agent economy. MIT License.*
