# LLMFork — B2B DevOps & Cost-Control Gateway for AI Agents

> **One key. `62` curated frontier, workhorse, open-weight & TEE models across `17` labs (`Anthropic` + `OpenAI` protocols), Zero-Storage RAM `Auto-Cache`, `60s` Loop Breaker, `200K` Context Cliff Guards, strict `BIGINT` microdollar accounting, and prepaid multi-chain stablecoin settlement.**

- **Website:** [llmfork.com](https://llmfork.com)
- **Developer Console:** [app.llmfork.com](https://app.llmfork.com)
- **Gateway Endpoints:** `https://api.llmfork.com` (Anthropic) · `https://api.llmfork.com/v1` (OpenAI)
- **Live Telemetry & Status:** [llmfork.com/status](https://llmfork.com/status)

---

## Verified Production Benchmark

- **`DeepSeek V4.1 Flash` Coding Run:** **`-76.7%` observed bill drop** (`$5.07 → $1.18`, `454` agent requests, `~41.0M` tokens, `88.8%` KV-cache hit rate).
- **Repeated Prompt Input Cost:** volatile RAM `Auto-Cache` reduces **repeated prompt input token costs only** via `0.025x–0.05x` cache-read multipliers on supported routes (`0` bytes of prompts ever written to disk — strict Zero Data Retention; uncached input and output tokens bill at standard `1.00x` rates).

---

## Official Open-Source Repositories

| Repository | Purpose | Target Tools |
| :--- | :--- | :--- |
| [**`claude-code-cost-guard`**](https://github.com/llmfork/claude-code-cost-guard) | KV-cache hygiene, `/v1/messages/count_tokens` 200K Cliff Guard, and isolated Haiku subagent delegation | `Claude Code`, `Cline` (Anthropic mode), `Cursor` |
| [**`n8n-evolution-whatsapp-agent`**](https://github.com/llmfork/n8n-evolution-whatsapp-agent) | Importable `workflow.json` + typed Node.js 22 client combining Whisper, RAG embeddings & Dual-Protocol RAM `Auto-Cache` under one key | `n8n`, `Evolution API`, `Dify`, WhatsApp bots |
| [**`llmfork-budget-guard`**](https://github.com/llmfork/llmfork-budget-guard) | Explicit opt-in `llmfork/budget-guard` triage routing, Task Budget Passes (`maxSpendUusd`, `SOFT_FINAL_TURN`, `HTTP 402 key_spend_cap_exceeded`, `In-Place Extend`), `85%` soft-cap downgrade & Glass-Box `X-LLMFork-*` telemetry | `OpenClaw`, `Hermes` multi-agent harnesses, background workers |
| [**`llmfork-mcp`**](https://github.com/llmfork/llmfork-mcp) | `@llmfork/mcp-server` (`4` tools + `2` resources) for live `62`-model lookup, deterministic `BIGINT` Auto-Cache savings estimation, and `$0.00` ping | `Claude Code`, `Cursor`, `Cline`, `MCP` clients |
| [**`llmfork-compare-benchmarks`**](https://github.com/llmfork/llmfork-compare-benchmarks) | Reproducible 3-arm KV-cache CLI benchmark (`direct_native_cache` vs `llmfork_cache_off` vs `llmfork_sticky_autocache`) in pure `BigInt` microdollars | Coding agents, CI cost audits, KV-cache verification |
| [**`promptfoo-benchmarks`**](https://github.com/llmfork/promptfoo-benchmarks) | Reproducible Promptfoo coding, strict JSON, parallel tool-calling & authorized AppSec evaluation suites with fail-closed `BigInt` normalizer and verified 48-call DeepSeek V4.1 Flash 1214 vs 1017 summary | `Promptfoo`, agent evals, model migration audits |
| [**`llmfork-run`**](https://github.com/llmfork/llmfork-run) | Zero-dependency process-bound CLI runner that mints capped `EPHEMERAL` keys (`sk-lfrk-eph-v1-...`) strictly in memory with sliding `idleTtlSec` and deterministic revocation on exit | `Claude Code`, coding CLIs, CI runners |
| [**`n8n-nodes-llmfork`**](https://github.com/llmfork/n8n-nodes-llmfork) | Zero-runtime-dependency MIT community n8n node (`chatCompletion`, `embeddings`, `transcribeAudio`, `ping`, `listModels`) with `Auto-Cache`, `X-LLMFork-Tag`, fallback chains, `llmfork/budget-guard`, and `BigInt` microdollar telemetry | `n8n`, `Evolution API`, WhatsApp agencies |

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
- [Models Catalog (62 Models / 17 Labs)](https://llmfork.com/models) · [Transparent Pricing & Savings Calculator](https://llmfork.com/pricing)
- [Prepaid Stablecoin Rails (`$5` min, `0%` LLMFork platform fee on L2/BSC/TON)](https://llmfork.com/pay) · [PT-BR](https://llmfork.com/pt-br/pay) · [ES (LATAM)](https://llmfork.com/es/pay)
- **ZDR & Security Contacts:** zero prompt bodies stored on disk; report security or compliance inquiries to `support@llmfork.com`.
