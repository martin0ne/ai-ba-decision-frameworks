---
date: 2026-05-27
type: decision-framework
framework-name: meta-framework-ai-ba-tool-selection
source: internal research synthesis (Perplexity Deep Research, 2026) sekcja 10 synthesis + flatlogic.com + castaldosolutions.it + dominikgabor.com + Builder.io
status: published-draft
---

# Meta-Framework: 7 Axes dla AI BA Tool Selection 2026

> Synthesis decision framework — jak BUDOWAĆ decision framework. Hot-reload dla każdy nowy tool category. 7 axes covering scope / team / regulatory / budget / timeline / readiness / lock-in.

## TL;DR — The Synthesizer's Rule

> *"The right question is where you want AI to sit in your workflow, not which AI has the highest benchmark score."*

**Mierz zanim wybierasz, wybierz z exit plan, reevaluuj co kwartał.** Rynek zmienia się szybciej niż vendor-lock pozwoli obsłużyć — jedyną defensible pozycją jest **synthesizer who cites sources and measures outcomes**, NIE brand loyalist.

---

## The 7 Axes

| # | Axis | Questions to Answer | Tool Implication |
|---|---|---|---|
| 1 | **Project Scope** | MVP validation vs production app vs internal tool? | Lovable / Bolt for MVP; Cursor / CC for production codebase |
| 2 | **Team Size & Skills** | Solo, small (2-10), medium (10-50), enterprise (50+)? | No terminal comfort → Cursor / Lovable; terminal-native → Claude Code |
| 3 | **Regulatory / Data** | RODO, KSeF, HIPAA, financial data w PL/EU? | n8n self-hosted; open-source LLM on-premise; Mistral (EU) |
| 4 | **Budget & TCO** | Monthly API spend vs infra + ops cost? | Measure TCO: n8n self-host beats Zapier at >$200/mc bill |
| 5 | **Timeline** | Hours to demo, days to MVP, weeks to production? | Lovable for hours; Bolt for days; Claude Code for weeks+ |
| 6 | **Production-Readiness Target** | Prototype → discard vs prototype → scale? | v0 for discard-UI; Lovable + GitHub for scale; Cursor for existing repo |
| 7 | **Vendor Lock-in Tolerance** | Open-source stackable vs managed simplicity? | n8n / open-source LLM for low tolerance; Zapier / Make for high |

---

## Axis Deep Dive

### Axis 1: Project Scope

**Spectrum:**
- **MVP validation (1-2 weeks)** → Lovable / Bolt.new / v0 — focus on speed, sacrifice production polish
- **Production app (1-3 months)** → Cursor + Claude Code z manual code review; lub Lovable → export → refaktor w Cursor
- **Internal tool (1-2 weeks ongoing)** → no-code (Lovable / Make / Zapier) jeśli minimal logic

**Anti-pattern:** używać MVP tool dla production scale (Lovable bez migration plan dla 10K users SaaS).

### Axis 2: Team Size & Skills

**Spectrum:**
- **Solo (Marcin's context)** → tools optimized for individual productivity (Claude Code + Cursor + Lovable). NIE enterprise tools z onboarding overhead.
- **Small team (2-10)** → collaboration-friendly (Cursor sharing / Lovable team workspaces / Zapier team accounts)
- **Medium (10-50)** → governance layers (Notion / Confluence / Jira integration mandatory)
- **Enterprise (50+)** → SSO / SCIM / audit logs / SOC 2 wymagane (Lovable Enterprise / Cursor Business / n8n Enterprise)

**For Marcin (solo 2026):** focus na tools które jednoosobowo można maintain. **NIE adopt enterprise tools przed scaling event.**

### Axis 3: Regulatory / Data

**Spectrum:**
- **No regulatory** (B2C non-PII / public data) → cloud-first OK (Zapier / Make / Lovable Cloud / direct LLM APIs)
- **RODO basic** (B2B contact data) → EU data residency mandatory (Supabase EU / n8n.cloud EU / Mistral La Plateforme); DPA per provider
- **RODO + PKE** (Polish email marketing) → PKE Art. 398 zgody mandatory (NIE just "uzasadniony interes" RODO)
- **HIPAA / financial / healthcare** → SOC 2 / on-premise / open-source self-host required
- **Polish KSeF / JPK** → custom integrations (n8n + Code node + Polish SDKs jak ksef2)

**For Marcin (biura księgowe + B2B sales — RODO + PKE):**
- **Must-have:** Supabase EU Frankfurt + DPA signed
- **Watch:** Gemini Direct API (no formal DPA — billing account workaround eliminuje training)
- **Future trigger:** klient enterprise → Vertex AI europe-west4 (formal DPA) lub on-premise GLM-5.1

### Axis 4: Budget & TCO

**TCO ≠ monthly API spend** (per [tool-lock-in-audit-exit-plan](tool-lock-in-audit-exit-plan.md)):

```
TCO = Implementation + Recurring + Hidden costs
    + Data preparation + Change management
    + Ongoing iteration cycles
    + Maintenance burden
```

**Quarterly audit triggers:**
- Zapier bill > $200/mc → audit n8n self-host migration (Hetzner $3-7/mc)
- Cursor credit overages → audit Claude Code CLI replacement
- LLM API spend > $500/mc → audit LiteLLM router + multi-LLM strategy
- Lovable Pro $25/mc per private project → audit Free + custom Supabase if >3 projects

**Illustrative TCO:** a lean fixed monthly subscription base + variable usage. The fixed base stays acceptable when kept small and variable cost scales only with paid client delivery.

### Axis 5: Timeline

**Spectrum:**
- **Hours to demo** → Lovable (1-2h MVP z prompt) + Vercel deploy
- **Days to MVP** → Bolt.new (developer-friendly iteration) lub Lovable extended
- **Weeks to production** → Claude Code + Cursor + hand-code dla custom Polish stack
- **Months to enterprise** → full SDLC z dedicated team + governance

**For a 3-day demo deadline:** Lovable + n8n MCP + Vercel deploy = jedyny realistic timeline. Cursor / Claude Code custom build = >1 tydzień minimum.

### Axis 6: Production-Readiness Target

**Spectrum:**
- **Prototype → discard** (validation only, throw-away) → v0 / Bolt rapid prototyping
- **Prototype → iterate** (multiple klient demos) → Lovable z GitHub sync (export later jeśli scale)
- **Prototype → scale** (becomes production app) → Lovable + manual code review + Vercel + Supabase Pro $25/mc; Q1 post-PMF: refaktor w Cursor / Claude Code
- **Production from day 1** → Cursor + Claude Code z TDD + monitoring + governance

**Anti-pattern:** używać "production from day 1" approach dla validation MVP — over-engineering, slow time-to-feedback.

### Axis 7: Vendor Lock-in Tolerance

**Spectrum:**
- **Low tolerance** (long-term independence priority) → open-source stackable (n8n self-host + GLM-5.1 + Mistral + Supabase self-host)
- **Medium tolerance** (acceptable trade-offs documented) → cloud z exit plan ready (Lovable + GitHub sync; n8n.cloud + self-host migration plan; Supabase + Pro tier z pg_dump export)
- **High tolerance** (managed simplicity priority) → Zapier + Vercel + closed LLM APIs

**For Marcin (OSS integrator core principle per internal decision log):**
- **Bias:** medium-low tolerance
- **Default:** open-source where possible (Supabase + Mistral / GLM-5.1 future)
- **Acceptable trade-offs:** Lovable Cloud (Free, GitHub sync) + n8n.cloud Starter (€24/mc, self-host trigger ready)

---

## Combined Decision Process (apply 7 axes per nowy tool / category)

```markdown
## Tool Selection Decision — [Tool Name + Category]

### Context
- **Project scope:** [MVP / production / internal tool]
- **Team size:** [solo / small / medium / enterprise]
- **Regulatory:** [none / RODO basic / RODO+PKE / healthcare]
- **Budget:** [available + TCO realistic +40-60%]
- **Timeline:** [hours / days / weeks / months]
- **Production target:** [discard / iterate / scale / production-day-1]
- **Lock-in tolerance:** [low / medium / high]

### Tool candidates
1. [Tool A] — pros: [...] cons: [...]
2. [Tool B] — pros: [...] cons: [...]
3. [Tool C] — pros: [...] cons: [...]

### Decision per 7 axes

| Axis | Best fit | Reasoning |
|---|---|---|
| 1 Scope | [tool] | [...] |
| 2 Team | [tool] | [...] |
| 3 Regulatory | [tool] | [...] |
| 4 Budget/TCO | [tool] | [...] |
| 5 Timeline | [tool] | [...] |
| 6 Production target | [tool] | [...] |
| 7 Lock-in | [tool] | [...] |

### Synthesis
- **Winner:** [tool z most axes alignment]
- **Trade-offs accepted:** [axis where suboptimal + mitigation]
- **Exit plan:** [migration path documented]
- **Quarterly reevaluation trigger:** [conditions for re-audit]
```

---

## Top 5 Action Items dla AI BA cite-able expert

### 1. Subscribe i annotate primary sources (NIE secondhand)

- [simonwillison.net](https://simonwillison.net) — weekly LLM notes, RSS
- [latent.space](https://latent.space) — 170K+ AI engineers podcast
- [builder.io/blog](https://builder.io/blog) — cite-worthy AI coding benchmarks
- [lmcouncil.ai/benchmarks](https://lmcouncil.ai/benchmarks) — live benchmark tracker 30+ models
- [tldl.io/resources/llm-api-pricing-2026](https://tldl.io) — real-time pricing tracker

### 2. Personal benchmark log

Weekly: 3 identical prompts × 3 providers (Claude Opus / GPT-5.4 / Gemini Flash) → log cost / quality / speed. Build personal "jagged intelligence" map per task type.

### 3. Exit plan dla każdego tool choice

- GitHub sync (Lovable / Cursor)
- Data export (Make → n8n / Supabase pg_dump)
- Model-agnostic abstraction (LiteLLM przed Claude / GPT API)
- Document migration steps PRZED adopt (NIE after burn)

### 4. Trackuj produkcyjne metryki

- Token cost per completed task (NIE per 1M tokens)
- Time-to-working-feature (NIE time-to-commit)
- Bug rate na AI-generated vs human-written code
- Deployment frequency change z AI tools

### 5. Community participation > passive consumption

- Komentuj r/cursor, r/n8n, r/LocalLLaMA z konkretnymi danymi → buduje cite-ability
- Polskie community: DevstockAcademy, Akademia Automatyzacji, LinkedIn PL AI Engineers
- Conferences: Infoshare AI (Gdańsk), AI Engineer Day PL — cite-able case studies

---

## Polski Context Application

**Top AI Consultants PL 2025-2026 (śledzić):**
- **Mateusz Chrobok** — Cybersecurity & AI Consultant (LinkedIn + YouTube + AI_devs kurs)
- **Filip Kozera** — AI startup builder (LinkedIn-first content)
- **Marcin Iwuć** — finanse + AI (cross-domain alignment)
- **Maciej Małecki** — n8n + automatyzacja PL community
- **Karol Stryja + Marcin Sawicki** — Szkoła Promptowania (szkolapromptowania.com)

**Polskie konferencje:** PyData Warsaw / AI Engineer Day PL / Infoshare AI Gdańsk / Devoxx PL Kraków — cite-able case studies + networking.

**Polskie media IT:** Bulldogjob.pl / Just Join IT / No Fluff Jobs blog / Spider's Web Tech — salary benchmarks + market data.

---

## Anti-patterns Summary

❌ **Tool selection przed process measurement** — measure cost AS-IS first

❌ **Single-axis dominance** — np. "tanie więc bierzemy" ignorując regulatory / lock-in

❌ **Hype-driven adoption** — Twitter buzz NIE = production fit

❌ **No exit plan** — 6-month sunk cost trap inevitable

❌ **Quarterly skip** — rynek zmienia się Q1→Q2→Q3, recalibracja mandatory

❌ **Mono-vendor dogmatism** — multi-tool stack acceptable + common

---

## Decision Rule (synthesis)

> *"The right question is where you want AI to sit in your workflow, not which AI has the highest benchmark score."*

Apply 7 axes per decision. Pick z exit plan. Reevaluate quarterly. **Defensible position = synthesizer who cites + measures, NIE brand loyalist.**

---

## Sources & Further Reading

- **flatlogic.com Dec 2025** — vendor lock-in enterprise patterns
- **castaldosolutions.it Feb 2026** — SME tool selection framework
- **dominikgabor.com Apr 2026** — EU consultant tool framework
- **Builder.io** — most-cited 2026 benchmarks
- **Karpathy 2025 year in review** — RLVR + jagged intelligence + vibe coding

## Related Frameworks (closing loop)

- [when-to-use-n8n-vs-make-vs-zapier](when-to-use-n8n-vs-make-vs-zapier.md) — Axis 3-4 (regulatory + budget) applied to automation
- [ai-app-builders-decision-framework](ai-app-builders-decision-framework.md) — Axes 1-2 (scope + team) applied to coding tools
- [llm-routing-strategy-2026](llm-routing-strategy-2026.md) — Axis 4-7 (TCO + lock-in) applied to LLM providers
- [tool-lock-in-audit-exit-plan](tool-lock-in-audit-exit-plan.md) — Axis 7 deep dive z migration paths

