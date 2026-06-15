---
date: 2026-05-27
type: decision-framework
framework-name: tool-lock-in-audit-exit-plan
source: internal research synthesis (Perplexity Deep Research, 2026) sekcja 8 anti-patterns + illustrative stack audit + Lovable migration plan
status: published-draft
---

# Tool Lock-in Audit + Exit Plan Framework 2026

> Pre-mortem checklist + migration paths per vendor. Critical insight: **"jedyną defensible pozycją jest synthesizer who cites sources and measures outcomes, NIE brand loyalist."** Rynek zmienia się szybciej niż jakikolwiek vendor-lock pozwoli obsłużyć.

## TL;DR Framework

**Pre-mortem checklist przed każdym nowym toolem (per internal research synthesis (Perplexity Deep Research, 2026) sekcja 8):**
1. Czy mogę wyeksportować kod / dane?
2. Czy koszt rośnie liniowo z wolumenem?
3. Czy team ma skills do maintenance?
4. Jaki jest mój exit plan?

**Jeśli ANY ❌ → reconsider lub explicit risk acceptance.**

---

## Anti-patterns z 2026 community

### "Resume-Driven Development"

Najczęstszy anti-pattern (dev.to lingo.dev Sep 2025, flatlogic.com Dec 2025): wybór Cursora (bo wszyscy piszą na Twitterze) lub Claude Code (bo "najwyższy SWE-bench") **zanim zidentyfikujesz swój actual bottleneck**.

Practical check-list (Builder.io 2026):
- *"Pick tools by acceptable failure mode: no-code, code-gen, or agents — choose what you can maintain."*
- *"Be willing to jump between tools and models. Regularly reevaluate (possibly outdated) assumptions about the 'best' tools."*
- *"Don't buy into the hype that tool makers are selling."*

### Scope Drift i Decision Paralysis

*"The most common mistake is starting with the tool. The correct approach is starting with the process, measuring its current cost (in hours, errors, missed opportunities), and only then choosing the technology that optimizes it best."* (automation community 2026)

### Sunk Cost po 6 Miesiącach

Reddit r/automation + r/cursor pattern: po 6 miesiącach inwestycji w Make/Zapier, cost sensitivity sprawia że migracja do n8n wydaje się zbyt droga — **nawet gdy n8n savings > migration cost w ciągu 3 miesięcy**.

Solution: **quarterly cost audit**, hybrid stack acceptable (Zapier + n8n = "most common UK enterprise combination in 2026").

---

## Vendor Lock-in Patterns per Tool

### Lovable Cloud — 7-step migration plan (documented)

**Lock-in:** Lovable Cloud używa Supabase pod spodem (open standard) + Lovable's own AI agent + Lovable platform features.

**Exit plan:**
1. **GitHub sync enable** (już built-in feature)
2. **Lovable export → GitHub repo** (one-click)
3. **Vercel / Netlify deploy z GitHub** (replace Lovable Cloud hosting)
4. **Own Supabase project** (replace Lovable's managed Supabase if used)
5. **Auth migration:** createUser() API custom script (Lovable Cloud auth → own Supabase auth)
6. **CSV export users + magic link re-invite** (or Dsync tool)
7. **DNS update** custom domain → new host

**Time investment:** ~1 dzień focused work.

> *"You want less vendor lock-in and more portability over the long term. This doesn't mean leaving Lovable. You can keep building there while owning your data."* (Lovable community 2026)

### Make.com — Cloud-only (no self-host escape)

**Lock-in:** *"No — Make.com cannot be self-hosted. It is exclusively a cloud SaaS product."*

**Exit plan:**
- Export scenarios as JSON (Make export feature)
- Manual rebuild w n8n / Pipedream (NIE direct import — JSON formats incompatible)
- Time investment: ~1-3 dni per complex scenario

**Mitigation:** dla RODO-sensitive workloads, switch n8n self-host early (NIE 6 months in).

### Cursor — Credit System Trap

**Lock-in:** Cursor przeszedł na credit-based billing czerwiec 2025. *"Heavy users reported $10-20 daily overages. One team's $7,000 annual subscription depleted in a single day. Enable spend limits immediately."* (Builder.io Feb 2026)

**Exit plan:**
- Code = local (NIE vendor cloud) — easy escape to VS Code / IntelliJ
- Settings export jako JSON (preferences portable)
- Replace z Claude Code CLI dla autonomous tasks
- Time investment: ~1-2 dni learning curve

**Mitigation:** **Enable hard spend limits od day 1**. Don't trust auto-renewal.

### LLM Vendor Lock-in (Claude / OpenAI / Google)

**Lock-in:** direct API calls embedded w app code → migration cost wysokie + provider-specific features (function calling syntax / system prompt format / context window assumptions).

**Exit plan (per [llm-routing-strategy-2026](llm-routing-strategy-2026.md)):**
- **LiteLLM abstraction layer** (open-source Python) → model-agnostic interface
- **Open formats** dla embeddings (cosine similarity portable, vendor-specific embeddings NIE)
- **Hybrid model strategy** — proprietary (specialized tasks) + open-source (core automation)
- **CAIO best practice (LinkedIn 2026):** *"Measure total cost of ownership (TCO), not monthly API spend."*

### n8n Cloud → Self-host Migration

**Lock-in:** n8n.cloud Starter €24/mc minimum (NIE free tier). Pricing pressure jeśli scale.

**Exit plan (per internal research synthesis (Perplexity Deep Research, 2026) sekcja 16 resolved decision #2):**
- **Trigger:** ≥1 płatny klient retainer signed (NIE pilot — real revenue stream)
- **Self-host:** Hetzner DE $3-7/mc lub OVH PL (RODO-friendly)
- **Migration:** export workflows JSON → import own n8n instance → switch webhook URLs
- **Time investment:** ~1-2 dni setup + workflow re-test

### Supabase — Open-source escape

**Lock-in low:** Supabase = open-source Postgres + auth + RLS. Self-host alternative available.

**Exit plan:**
- pg_dump database → restore w self-host Postgres
- Replace Supabase auth z Auth0 / Clerk / custom (z User table preserved)
- Time investment: ~1-3 dni

**Mitigation:** Free tier OK dla portfolio. Pro $25/mc gdy klient deployment (acceptable cost vs lock-in risk).

---

## Worked Example — Solo Operator Stack Audit (illustrative)

> Illustrative example of applying this framework to a typical solo AI-builder stack. Cost columns are qualitative tiers, not anyone's actual bill — the point is the lock-in / exit-plan reasoning, not the numbers.

| Tool category | Cost tier | Lock-in level | Exit plan ready | Action |
|---|---|---|---|---|
| **Premium AI coding plan** | premium subscription | Low | Switch provider via prompt rewrite | Keep (best agentic value) |
| **IDE assistant** | low subscription | Low | Replace with CLI agent / plain IDE | Keep with spend limits enabled |
| **App builder (cloud)** | free tier | Medium (Cloud) | 7-step migration documented | Free tier OK; paid only for private projects |
| **Managed automation** | entry cloud tier | Medium | Self-host trigger: ≥1 paying client retainer | Keep cloud, migration plan ready |
| **LLM API + cloud billing** | usage-based | Low | LiteLLM abstraction layer | Direct API OK; enterprise tier per client |
| **Managed Postgres + auth** | free tier | Low | Open-source self-host alternative | Free for portfolio; paid per client project |
| **Static hosting** | free tier | Low | GitHub → Netlify / Cloudflare Pages | Free for portfolio |

**Total:** a lean fixed monthly subscription base + variable usage-based API cost. Keep the fixed base small; let variable cost scale only with paid client work.

**Exit plan readiness:** ✅ every tool above has a documented escape path — the real deliverable of this audit.

---

## Pre-mortem Checklist (apply per nowy tool)

Before signing up any new tool, ask:

```markdown
## Pre-mortem checklist — [Tool Name]

### Cost
- [ ] Free tier dostępny? Czy adequate dla mojego use case?
- [ ] Pricing tier upgrade path liniowy z wolumenem? Czy step-jump?
- [ ] Spend limits / budget alerts configurable?
- [ ] Hidden costs (overages / add-ons / per-feature pricing)?

### Data / code portability
- [ ] Export format dostępny (JSON / CSV / native files)?
- [ ] Bidirectional sync z GitHub / version control?
- [ ] API access dla migration scripts?
- [ ] Open-source alternative jako fallback?

### Maintenance burden
- [ ] Self-host option dostępna?
- [ ] Mam VPS / DevOps skills jeśli self-host?
- [ ] Update cadence (breaking changes co kwartał?)?
- [ ] Community support active (GitHub issues / Discord / Reddit)?

### Compliance
- [ ] EU data residency available?
- [ ] DPA dostępny?
- [ ] RODO Art. 22 considerations (auto-decision logic)?
- [ ] SOC 2 / GDPR certifications jeśli enterprise klient?

### Exit plan
- [ ] Konkretne kroki migration documented przed adopt?
- [ ] Quarterly reevaluation trigger zdefiniowany (cost / quality / new entrants)?
- [ ] Alternative tool research done?
- [ ] Sunk cost mitigation strategy (NIE 6-month commit blind)?
```

**Decision rule:** jeśli 3+ ❌ → reconsider lub explicit risk acceptance with mitigation plan.

---

## Hybrid Stack Acceptable Trade-offs

**Community pattern (UK enterprise 2026):** Zapier + n8n combination = "most common UK enterprise stack" 2026.

**Why hybrid works:**
- Zapier dla niszowych integracji (8,500+) gdzie n8n nie dowozi
- n8n dla RODO-sensitive + high-volume + AI agent workflows
- Cost optimization: route workflows per cost-per-task tier

**Marcin's hybrid potential:**
- **Claude Code + Cursor** — autonomy (refactors) + velocity (tab completions)
- **Lovable + Cursor** — MVP demos (Lovable) + production polish (Cursor)
- **n8n.cloud + n8n self-host** — public demos (cloud Starter) + klient production (self-host Hetzner)

---

## Quarterly Reevaluation Process

Every quarter (Q1/Q2/Q3/Q4 end):

```markdown
## Quarterly Tool Audit — [Quarter] [Year]

### Cost review
- Compare last quarter spend per tool vs value delivered
- Flag tools z >$100/mc cost — alternatives audit

### New entrants check
- Any new tools w category (Builder.io blog / Latent Space / dev community)?
- Test 1 alternative per category (1-week trial)

### Exit plan refresh
- Per tool: still valid? New gotchas discovered?
- Migration scripts up-to-date?

### Decision update
- Keep / migrate / hybrid
- Document reasoning w session note
```

---

## Sources & Further Reading

- **Builder.io blog** — Cursor credit trap warnings + Claude Code architecture deep dive
- **dev.to lingo.dev Sep 2025** — "Resume-Driven Development" anti-pattern
- **flatlogic.com Dec 2025** — vendor lock-in patterns enterprise
- **Reddit r/cursor, r/automation, r/LocalLLaMA** — community real-world migration stories
- **LiteLLM GitHub** — open-source LLM abstraction implementation

## Related Frameworks

- [when-to-use-n8n-vs-make-vs-zapier](when-to-use-n8n-vs-make-vs-zapier.md) — n8n self-host trigger
- [ai-app-builders-decision-framework](ai-app-builders-decision-framework.md) — Cursor spend limits + Lovable GitHub sync
- [llm-routing-strategy-2026](llm-routing-strategy-2026.md) — LiteLLM abstraction implementation
- [meta-framework-7-axes-ai-ba-tool-selection](meta-framework-7-axes-ai-ba-tool-selection.md) — synthesis

