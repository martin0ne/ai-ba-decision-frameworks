---
date: 2026-05-27
type: decision-framework
framework-name: llm-routing-strategy
source: internal research synthesis (Perplexity Deep Research, 2026) sekcja 5-6 + LiteLLM abstraction + multi-LLM norma 2026
status: published-draft
---

# LLM Routing Strategy 2026 — Multi-Provider Decision Framework

> **Multi-LLM routing = norma 2026, NIE mono-vendor.** Route per task complexity + cost + capability. LiteLLM abstraction dla model-agnostic switching.

## TL;DR Strategy

**Production stack 2026:**
- **Opus 4.7 / GPT-5.2 Pro** — najtrudniejsze tasks (long-horizon engineering, complex reasoning)
- **Sonnet 4.6 / GPT-5.4** — daily production (sweet spot quality/cost)
- **Haiku 4.5 / Gemini Flash 2.0 / DeepSeek V3.2** — high-volume classify / batch / cost-sensitive

**SMaC #1 (model abstrakcja) confirmed by 2026 reality** — model-agnostic routing via LiteLLM = best practice.

---

## Frontier Model Matrix Q2 2026

| Model | Context | Modality | MMLU-Pro | SWE-Bench | Price ($/1M I/O) | Key Strength |
|---|---|---|---|---|---|---|
| **Claude Opus 4.6** | 1M (beta 200K std) | Text, Image, Computer Use | 84.1% | **80.8%** unweighted | $5/$25 | Agentic coding, long-horizon tasks, instruction following |
| **Claude Sonnet 4.6** | 1M (beta) | Text, Image, Computer Use | — | 77.2% | $3/$15 | Speed/quality sweet spot, daily AI agents |
| **Claude Haiku 4.5** | 200K | Text, Image | — | — | $1/$5 | Fastest Claude, classification, high-volume |
| **GPT-5.4** | 400K | Text, Image, Voice, Computer Use | — | 88.3% weighted / 80.1% unweighted | $2.50/$10 | Computer use, UI automation, broad tool calling |
| **GPT-5.2** | 400K | Text, Image, Voice | **85.6%** | 57.2% | $1.75/$14 | Broad knowledge, enterprise Microsoft ecosystem |
| **Gemini 3.1 Pro** | **2M tokens** | Text, Image, Audio, **Video**, Code | — | 77.8% weighted | $1.25-4/$10-18 | Multimodal video, huge context, ARC-AGI-2 77.1% |
| **Gemini 2.5 Flash** | 1M | Text, Image, Audio, Video | — | — | $0.10/$0.40 | Cost-efficient, Google Workspace native |
| **Grok 4** (xAI) | 256K | Text, Image | — | — | $3/$15 | Real-time web access, X context |

---

## Open-Source / Open-Weight Q2 2026

| Model | Params | License | Benchmark | Self-host | Strength |
|---|---|---|---|---|---|
| **Qwen 3.6-235B** | 235B (3B active MoE) | Apache 2.0 | 73.4% SWE-bench Verified | ✅ | Most compute-efficient reasoning; GPQA Diamond 77.2% |
| **DeepSeek V3.2** | MoE | Open weights | — | ✅ | **$0.28/$0.42 via API — best budget option** |
| **DeepSeek R1.5** | MoE | Open weights | MATH-500: 97.3% | ✅ | Near-perfect math, hidden reasoning |
| **Llama 4 Maverick** | 109B MoE | Meta license | — | ✅ | 1M context, $0.27/$0.85 via Together |
| **Gemma 4 (31B Dense)** | 31B | Apache 2.0 | #3 open models (Arena AI) | ✅ (consumer GPU) | Best quality-per-VRAM |
| **GLM-5.1** | — | **MIT** | **58.4% SWE-Bench Pro** — **above GPT-5.4 + Claude Opus 4.6** | ✅ | Agentic coding leader w open-source |
| **Mistral Small 3.2** | — | Apache 2.0 | — | ✅ | EU data residency (La Plateforme), $0.20/$0.60 |

**Key insight (April 2026):** *"By April 2026, the gap [between open and closed] has collapsed."* GLM-5.1 (MIT) bije closed models w SWE-Bench Pro — open-source dla agentic coding = legit option.

---

## Pricing Summary Q2 2026 (input/output per 1M tokens)

```
Tier 1 — Ultra Premium ($5-30/M input):
  Claude Opus 4.6: $5/$25
  GPT-5.2 Pro: $21/$168
  GPT-5.4 Pro: $30/$180

Tier 2 — Production Sweet Spot ($1-3/M):
  GPT-5.4: $2.50/$10
  Claude Sonnet 4.6: $3/$15
  Gemini 3.1 Pro: $1.25/$10
  GPT-5.2: $1.75/$14

Tier 3 — Budget/Flash ($0.10-0.50/M):
  Claude Haiku 4.5: $1/$5
  Gemini Flash 2.0: $0.10/$0.40
  GPT-5.4 mini: $0.25/$2
  DeepSeek V3.2: $0.28/$0.42

Tier 4 — Nano ($0.05-0.10/M):
  GPT-5.4 nano: $0.05/$0.40
  Gemini 2.0 Flash-Lite: $0.075/$0.30 (cheapest mainstream)
```

**Cost example:** task na $50/dzień Claude Opus 4.7 = ~$2.80 Gemini 3.1 Pro = ~$1.40 GPT-5.2 = ~$0.56 DeepSeek V4 Flash.

---

## Decision Rules per Use Case

### Agentic coding / multi-step workflows
- **Default: Claude Opus 4.6** (SWE-bench 80.8% unweighted, instruction following best)
- **Alternative: GLM-5.1** (open-source SWE-Bench Pro 58.4% — gdy budget critical lub privacy on-premise)
- **NIE: Gemini** (slabszy agentic — better for analytical / multimodal)

### Long-horizon professional work
- **Default: Claude Opus 4.6** (compliance-heavy, nuanced content, multi-step engineering)
- **Anthropic ekosystem strength:** "last resort" pattern (inne tools nie dały rady, Claude Code rozwiązał)

### Multimodal (video / audio / PDF)
- **Default: Gemini 3.1 Pro** (jedyny mainstream model z native video understanding)
- **Context: 2M tokens** (largest), ARC-AGI-2: 77.1% (best frontier reasoning)
- **Use case:** klient transcripts / video walkthroughs / complex PDFs (RFP / kontrakty)

### Huge context (>1M tokens)
- **Gemini 3.1 Pro** (2M) — flat pricing tier
- **Claude Opus 4.6 z 1M beta** — alternative jeśli Claude ekosystem
- **NIE: GPT** (400K cap)

### Scientific reasoning / math
- **Gemini 3.1 Pro** (GPQA Diamond 94.3% scientific)
- **DeepSeek R1.5** (MATH-500 97.3%, near-perfect)
- **NIE: General-purpose** (specialty models lepsze)

### Cost-sensitivity high-volume (>10K req/dzień)
- **Default: Gemini Flash 2.0 ($0.10/$0.40)** — cheapest production-grade mainstream
- **Alternative: DeepSeek V3.2 ($0.28/$0.42)** — 60-80% taniej niż proprietary z comparable quality
- **NIE: Opus / GPT-5 Pro** (overkill kosztowo)

### Microsoft / Azure / OpenAI enterprise stack
- **GPT-5.4** (SWE-bench weighted leader 88.3%)
- **Terminal-bench 75.1%** — computer use + UI automation

### Privacy / on-premise / RODO-strict
- **Open-source self-host:** GLM-5.1 (MIT, agentic), Qwen 3.6, Llama 4 Maverick, Mistral Small 3.2 (EU data residency)
- **Mistral La Plateforme** — EU-native, RODO-friendly
- **NIE: Direct API** vendors bez DPA + data residency

### Google Workspace / Android integration
- **Gemini 2.5/3.1** — natywne Google ecosystem integration

---

## Multi-LLM Routing Strategy (production stack)

### Architecture pattern: LiteLLM abstraction layer

```python
# litellm wrapper — model-agnostic routing
from litellm import completion

def route_request(task_type: str, prompt: str) -> str:
    routing_map = {
        "agentic_coding": "claude-opus-4-6",
        "daily_production": "claude-sonnet-4-6",  # lub "gpt-5-4"
        "high_volume_classify": "gemini-2.5-flash",  # lub "deepseek-v3-2"
        "multimodal_video": "gemini-3-1-pro",
        "huge_context": "gemini-3-1-pro",  # 2M tokens
        "privacy_strict": "ollama/glm-5-1",  # self-host
    }
    model = routing_map[task_type]
    response = completion(model=model, messages=[{"role": "user", "content": prompt}])
    return response.choices[0].message.content
```

**Benefits:**
- Zero code change gdy switch model (provider-agnostic)
- A/B testing per task type
- Cost optimization automatic
- Vendor lock-in mitigation (LiteLLM = open-source abstraction)

### Concrete routing example (Sales Agent demo Marcin)

```yaml
routing:
  lead_classify:
    model: gemini-2.5-flash
    reason: high-volume + cost-sensitive + structured output sufficient
    cost: ~€10/mc dla 200 leads/mc × 3K tokens
  
  lead_enrichment:
    model: gemini-3-1-pro
    reason: Google Search grounding + larger context dla company research
    cost: ~€30/mc dla 50 enrichments/mc × 50K tokens
  
  email_draft_klient:
    model: claude-sonnet-4-6
    reason: natural language quality + Polish nuance + brand voice consistency
    cost: ~€50/mc dla 100 drafts/mc × 10K tokens
  
  decision_framework_writing:
    model: claude-opus-4-6
    reason: long-horizon synthesis + agentic across sections + writing quality
    cost: ~€20/mc dla 4 docs/mc × 30K tokens
  
  high_volume_batch:
    model: deepseek-v3-2
    reason: budget priority + comparable quality dla simple tasks
    cost: ~€5/mc dla 1000 simple req/mc
```

---

## Multi-LLM Strategy Norma 2026

Per internal research synthesis (Perplexity Deep Research, 2026) sekcja 6 Karpathy / Willison / Latent Space consensus:

**Trends 2025-2026:**
1. **RLVR** (Reinforcement Learning from Verifiable Rewards) — nowy etap trenowania (per Karpathy 2025 year in review)
2. **Jagged intelligence** — modele niespójne między domenami (silne X, słabe Y w surprising patterns)
3. **Inference-time compute** — reasoning models (o-series / R1 / Claude Thinking / Gemini Thinking) — modele "myślące" przed odpowiedzią
4. **MCP standard emerging** — Anthropic protocol staje się industry-wide (Lovable / Cursor / Claude Code / n8n support)

**Karpathy practical advice:** testuj konkretne task-based comparisons (NIE abstract benchmarks). Models have "jagged intelligence" — Twoje use case decyduje.

---

## Personal Benchmark Log Pattern (per internal research synthesis (Perplexity Deep Research, 2026) sekcja 10)

Weekly practice (target Q3 2026):

```markdown
# LLM Benchmark Log — Week of [data]

## Test 1: [task type]
- Prompt: [identical prompt across providers]
- Claude Opus: cost $X, quality 1-5, speed Ns, notes [...]
- GPT-5.4: cost $Y, quality 1-5, speed Ns, notes [...]
- Gemini Flash: cost $Z, quality 1-5, speed Ns, notes [...]

## Winner: [model]
## Update routing map: [if switch needed]
```

Track for 12 weeks → personal "jagged intelligence" map dla każdy task type.

---

## Anti-patterns

❌ **Mono-vendor dogmatism** — "Anthropic shop / OpenAI shop" — opportunity cost duży

❌ **Benchmark hopping** — switching model każdy tydzień based on Twitter hype. Anchor w real task performance.

❌ **LLM vendor lock-in bez abstraction** — direct API calls w app code → migration cost wysokie. Use LiteLLM.

❌ **Cost ignoring** — Opus dla wszystkiego = expensive overkill. Route per task type.

❌ **Open-source idealism** — GLM-5.1 super w SWE-Bench Pro, ALE self-host overhead = real cost (VPS / GPU). Cost-benefit serious analysis przed adopt.

---

## Decision Rule

> **Sequence test dla produkcji: Claude Opus 4.7 na najtrudniejszym zadaniu, GPT-5.2 na medium task, DeepSeek V4 Flash na high-volume — standard production stack większości AI teams w 2026.**

Plus: **Measure TCO, NIE monthly API spend** (per [tool-lock-in-audit-exit-plan](tool-lock-in-audit-exit-plan.md)).

---

## Sources & Further Reading

- **simonwillison.net** — weekly LLM notes, most-cited indie researcher
- **Latent Space podcast (Swyx + Alessio)** — 170K+ AI engineers, production perspective
- **lmcouncil.ai/benchmarks** — live benchmark tracker, 30+ models
- **tldl.io/resources/llm-api-pricing-2026** — real-time pricing
- **Anthropic blog / Google AI blog / OpenAI blog** — official benchmarks (cross-validate)

## Related Frameworks

- [when-to-use-n8n-vs-make-vs-zapier](when-to-use-n8n-vs-make-vs-zapier.md) — workflow layer (model used inside)
- [ai-app-builders-decision-framework](ai-app-builders-decision-framework.md) — Cursor / Claude Code multi-tool stack
- [tool-lock-in-audit-exit-plan](tool-lock-in-audit-exit-plan.md) — LLM vendor lock-in mitigation
- [meta-framework-7-axes-ai-ba-tool-selection](meta-framework-7-axes-ai-ba-tool-selection.md) — synthesis

