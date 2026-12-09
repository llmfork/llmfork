# LLMFork — B2B DevOps & Cost-Control Gateway for AI Agents

> **One key. 47 frontier, workhorse & open-weight models (`Anthropic` + `OpenAI` protocols), Zero-Storage RAM `Auto-Cache`, `60s` Loop Breaker, Context Cliff Guards, strict `BIGINT` microdollar accounting, and 7-network prepaid stablecoin settlement.**

- **Website:** [llmfork.com](https://llmfork.com)
- **Developer Console:** [app.llmfork.com](https://app.llmfork.com)
- **Gateway Endpoints:** `https://api.llmfork.com` (Anthropic) · `https://api.llmfork.com/v1` (OpenAI)
- **Live Telemetry & Status:** [llmfork.com/status](https://llmfork.com/status)

---

## Verified Production Benchmark

- **`DeepSeek V4.1 Flash` Coding Run:** **`-76.7%` observed bill drop** (`$5.07 → $1.18`, `454` agent requests, `~41.0M` tokens, `88.8%` KV-cache hit rate).
- **Repeated Prompt Input Cost:** up to `~88%–97.5%` lower on Anthropic & OpenAI repeated system/tool prefixes via volatile RAM `Auto-Cache` (`0` bytes of prompts ever written to disk — strict Zero Data Retention).

---

## Official TypeScript Starter Repositories

| Repository | Purpose | Target Tools |
| :--- | :--- | :--- |
| [**`claude-code-cost-guard`**](https://github.com/llmfork/claude-code-cost-guard) | KV-cache hygiene, `/v1/messages/count_tokens` 200K Cliff Guard, and isolated Haiku subagent delegation | `Claude Code`, `Cline` (Anthropic mode), `Cursor` |
| [**`n8n-evolution-whatsapp-agent`**](https://github.com/llmfork/n8n-evolution-whatsapp-agent) | Importable `workflow.json` + typed Node.js 22 client combining Whisper, RAG embeddings & Dual-Protocol RAM `Auto-Cache` under one key | `n8n`, `Evolution API`, `Dify`, WhatsApp bots |
| [**`llmfork-budget-guard`**](https://github.com/llmfork/llmfork-budget-guard) | Explicit opt-in `llmfork/budget-guard` triage routing, `85%` soft-cap downgrade & Glass-Box `X-LLMFork-*` telemetry | `OpenClaw`, background workers, classifiers |

---

## 30-Second Zero-Cost Dry-Run (`$0.00` Balance)

Test authentication, TLS, and Glass-Box headers without spending balance using `llmfork/ping`:

```bash
curl -sS -D - https://api.llmfork.com/v1/chat/completions \
  -H "Authorization: Bearer sk-lfrk-v1-YOUR_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "llmfork/ping",
    "messages": [{"role": "user", "content": "ping"}]
  }'
```

Inspect returned Glass-Box headers:
- `X-LLMFork-Mode: dry_run`
- `X-LLMFork-Cost-Uusd: 0`
- `X-LLMFork-Settlement-Status: PING_FREE`

---

## Architecture, Security & Payment Hubs

- [Agent Integration Guides](https://llmfork.com/agents) · [Claude Code](https://llmfork.com/agents/claude-code) · [n8n](https://llmfork.com/agents/n8n) · [OpenClaw](https://llmfork.com/agents/openclaw)
- [Models Catalog (47 Models)](https://llmfork.com/models) · [Transparent Pricing & Savings Calculator](https://llmfork.com/pricing)
- [Prepaid Stablecoin Rails (7 Networks, `$5` min, `0%` fee on L2/BSC/TON)](https://llmfork.com/pay) · [PT-BR](https://llmfork.com/pt-br/pay) · [ES (LATAM)](https://llmfork.com/es/pay)
- **ZDR & Security Contacts:** zero prompt bodies stored on disk; report security or compliance inquiries to `support@llmfork.com`.
