---
date: 2026-05-27
type: decision-framework
framework-name: automation-tools-selection
source: internal research synthesis (Perplexity Deep Research, 2026) sekcja 3-4 + Polish KSeF/RODO context internal research synthesis (Perplexity Deep Research, 2026) sekcja 9
status: published-draft
---

# When to use n8n vs Make.com vs Zapier — Decision Framework 2026

> Decision tree dla automation tools selection. Grounded w community consensus + cost comparison + PL-specific KSeF/RODO context. Synthesis NIE vendor marketing.

## TL;DR Decision

**For Polish AI BA / Consultant z RODO-sensitive klientami:**
- **n8n** (self-hosted lub cloud) — default jeśli regulatory + custom integrations + AI agent work
- **Make.com** — SMB klient bez technical resources, EU-friendly pricing, visual complex branching
- **Zapier** — speed-to-market dla non-technical team z niszowymi integracjami (8 500+)
- **Pipedream / Activepieces** — niche scenarios (developer-first code lub fully open-source)

---

## Feature Matrix (Q2 2026)

| | **n8n** | **Make.com** | **Zapier** | **Pipedream** | **Activepieces** |
|---|---|---|---|---|---|
| Model open-source | Source-available (fair-code) | ❌ Proprietary | ❌ Proprietary | ❌ Proprietary | ✅ Fully open-source |
| Self-hosting | ✅ Free forever | ❌ Cloud-only | ❌ Cloud-only | ❌ Cloud-only | ✅ Free |
| Pricing (start) | Free (self-host) / $20/mo cloud | $9/mo (Core 10K ops) | $0 (100 tasks) / $29.99/mo | Free (100 credits/day) / $29/mo | Free (self-host) |
| Free tier ops/mo | Unlimited (self-host) | 1,000 ops | 100 tasks | 100 credits/day | Unlimited (self-host) |
| Integrations count | 1,200+ (+ community) | 3,000+ | **8,500+** | 2,500+ | 150+ |
| AI-native features | ✅ LangChain nodes (~70), AI Agent, MCP, RAG | ✅ OpenAI/custom (Nov 2025) | ✅ Copilot, chatbots (beta) | ✅ 2M AI tokens/mo (free) | ✅ AI steps |
| EU data residency | ✅ Self-host = 100% control | ✅ Enterprise plan | ⚠️ US servers (DPA available) | ⚠️ US-based | ✅ Self-host |
| Learning curve | Steep (weeks for mastery) | Medium (days) | Low (hours) | Medium-High (dev skills) | Low-Medium |
| Billing model | Per execution (whole workflow = 1) | Per operation (each step = 1 op) | Per task (each action = 1 task) | Per credit (compute-time) | Per flow |
| Custom code | ✅ JS + Python (free) | ⚠️ Enterprise only | ⚠️ Limited (6MB cap) | ✅ Full (Node/Python/Go/Bash) | ✅ (self-host) |
| GDPR compliance | ✅ Self-host = max control | ✅ EU company | ⚠️ Requires DPA, Business+ tier | ⚠️ US-based | ✅ Self-host |

---

## Pricing Comparison — 5,000 tasks/month workload

Real-world workload (10-step workflow processing 500 records/mc):

- **Zapier Professional:** $29.99/mo billed monthly → 750 tasks → 5,000 tasks = **$133.50/mo** (3-4× droższy niż alternatives)
- **Make.com Core:** $9/mo → 10,000 operations → 5,000 ops = **$10.59/mo**
- **n8n Cloud Starter:** $20/mo → 2,500 executions → 1 execution = whole workflow run → **$20/mo** (execution-based bije Zapier 10×)
- **Pipedream Basic:** $29/mo → 2,000 credits/day → **$19/mo equivalent**
- **n8n Self-hosted:** $0/mo software + $3-7/mo VPS (Hetzner DE / OVH PL) = **~$10/mo TCO**

Reddit r/automation thread (2026): *"Just got my Zapier invoice. $847 for the month. For automations that run maybe 15,000 tasks."*

---

## Decision Tree

```
Q1: Czy Twój team ma osobę mogącą zarządzać Linux serverem?
├── NIE → Make.com (jeśli wolumeny małe + EU-friendly)
│        lub Zapier (jeśli speed-to-market + non-technical team + niszowe integracje)
└── TAK → Q2

Q2: Czy przetwarzasz dane osobowe EU podlegające RODO
    (dane klientów / HR / zdrowie / finanse)?
├── NIE → Make.com (jeśli wolumeny <10K ops/mc) lub n8n cloud
└── TAK → n8n self-hosted lub n8n Cloud z EU region

Q3: Czy workflow ma 10+ kroków / complex branching / 
    custom data transformations?
├── NIE → Make.com obsługuje bez problemu (visual = OK)
└── TAK → n8n (lepszy pricing at scale + Code node JS/Python)

Q4: Czy potrzebujesz custom logic którego żaden node nie obsługuje?
├── NIE → n8n pokrywa 95%+ przypadków
└── TAK → Code-first: Pipedream (serverless Node/Python/Go/Bash)
         lub n8n z Code node + Claude Code z MCP

Q5: Czy robisz serious AI agent work (LangChain, persistent 
    memory, multi-model routing, RAG)?
├── NIE → dowolny z powyższych
└── TAK → n8n (jedyna opcja z LangChain node depth ~70 AI nodes + AI Agent node)
```

---

## PL-Specific Context (KSeF / RODO / polish ERP)

**KSeF (Krajowy System e-Faktur):** Wymaga custom HTTP connector + schema validation (XSD per faktura). Make / Zapier NIE mają dedykowanego KSeF node. n8n + Code node + ksef2 SDK (Python) lub Pipedream = jedyne viable solutions. Hard deadline 01.01.2027 (recalibrated from 01.04.2026).

**RODO compliance dla polskich firm przetwarzających dane osobowe:**
- **n8n self-hosted** (Hetzner DE lub OVH PL) = jedyna opcja eliminująca cross-border transfer risk
- **Make.com** (Czech Republic, EU company) = acceptable alternative jeśli self-host niemożliwy
- **Zapier** (US servers) = wymaga DPA + Business+ tier, ale cross-border data flow concern dla wrażliwych danych

**PKE Art. 398 (od 10.11.2024):** Email automation workflows muszą respektować zgodę PKE OBOK RODO. n8n można customować pełną validation w workflow (jeśli consent_marketing=true → send email). Make / Zapier wymagają manual config per workflow.

**Polskie ERP (Comarch ERP, Symfonia, Enova, Sage):**
- Custom API connectors required (NIE native w żadnym tool)
- n8n HTTP node = jedyne viable rozwiązanie spośród top 4 (custom auth + XML/SOAP parsing)
- Pipedream alternative dla code-heavy integrations

---

## When code-first (n8n) wins vs no-code (Make/Zapier)

**n8n wins:**
- Wysokie wolumeny (>1K executions/mc)
- GDPR / data sovereignty wymagana
- AI agent workflows z LangChain / RAG / multi-step reasoning
- Complex multi-step logic z conditional branching + loops
- Custom integrations z polskimi systemami (ERP / KSeF / legacy APIs)
- Self-host budget acceptable ($3-7/mc VPS)

**Make wins:**
- Szybki deployment bez IT team
- Linear-to-medium workflows (2-15 steps)
- SMB optymalizujący koszty vs Zapier (~10× tańszy)
- Visual complex branching gdzie Zapier nie dowozi
- EU-friendly (Czech Republic siedziba) bez self-host complexity

**Zapier wins:**
- Non-technical team
- Speed-to-market w dni (NIE tygodnie)
- Niszowe aplikacje (8,500+ integracji — najbogatszy ecosystem)
- Proste 2-5 krokowe automations
- Klient już używa Zapier — migration cost > value

---

## Case Studies (community-sourced + own pilot)

### Case 1: Invoice OCR pipeline (n8n self-hosted)

Source: kingofautomation.com Nov 2025
- Stack: n8n self-hosted + Azure Document Intelligence + GPT-4o mini
- Wolumen: 10,000 stron faktur/miesiąc
- Koszt przed: $3,200/mo (2 FTE) → po: $20/mo (Hetzner VPS)
- Accuracy: 98% (nawet odręczne faktury), 70+ pól danych, <60s/faktura
- **Replaces 2 FTE, ROI w <1 miesiącu**

### Case 2: SMB logistics (n8n no developer)

Source: geteverest.io June 2025
- Stack: n8n self-hosted (no developer required)
- Reduction: 30% operational costs
- Timeline: 4 weeks audit → first workflow → deployment + measurement
- Approach: 3-krokowy action plan

### Case 3: Make.com vs Zapier cost na 5,000 tasks/mc

Source: Reddit r/automation 2026
- Zapier: $133.50/mo billed monthly
- Make.com: $10.59/mo
- Pipedream: $19/mo
- **Różnica 10× — NIE typo**

### Case 4: B2B industrial chemicals pilot

Stack proposed: n8n cloud Starter €24/mc + Gemini Flash AI classify + Supabase EU
- Wolumen: 200 leads/mc
- Implementation: ~€8k one-time (Lovable frontend + n8n workflow + Supabase + custom domain)
- Recurring: ~€35/mc (n8n + Gemini API)
- ROI Year 1: ~1500% (z TCO realistic), payback <1 mc

---

## Decision Rule

> **Mierz zanim wybierasz, wybierz z exit plan, reevaluuj co kwartał.**

Najczęstszy błąd: zacznij od narzędzia zamiast od procesu. Correct approach:
1. Zmierz current process cost (godziny / błędy / missed opportunities)
2. Map process w BPMN AS-IS
3. Identify automation-amenable steps (NIE wszystkie steps = AI/automation)
4. Pick tool który optymalizuje konkretne steps + fits regulatory/budget/team profile
5. Implement pilot z RICE prioritization (1-2 workflows first, NIE big bang)
6. Measure post-pilot → adjust

---

## Sources & Further Reading

- **Builder.io 2026:** AI coding tools benchmark + Claude Code architecture deep dive
- **dominikgabor.com Apr 2026:** EU Consultant's Framework for automation tools
- **castaldosolutions.it Feb 2026:** SME Framework for n8n vs Make
- **DevstockAcademy.pl:** Polski przewodnik agentów AI w n8n (Apr 2026)
- **Akademia Automatyzacji (akademiaautomatyzacji.com):** Polskie kursy n8n + Make
- **Reddit r/automation, r/n8n** — community real-world cost discussions

## Related Frameworks

- [ai-app-builders-decision-framework](ai-app-builders-decision-framework.md) — frontend layer (Lovable + Cursor + Claude Code)
- [llm-routing-strategy-2026](llm-routing-strategy-2026.md) — model selection w workflow AI nodes
- [tool-lock-in-audit-exit-plan](tool-lock-in-audit-exit-plan.md) — vendor lock-in awareness per tool
- [meta-framework-7-axes-ai-ba-tool-selection](meta-framework-7-axes-ai-ba-tool-selection.md) — synthesis dla AI BA tool selection

