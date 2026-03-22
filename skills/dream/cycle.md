# Dream Cycle

> Sub-file of the [dream skill](./SKILL.md). Defines the three phases of a single dream cycle.

---

## Phase 1: NREM — Deep Analysis

The structured, methodical phase. Slow-wave exploration of the focus area.

### Process

1. **Read deeply** — open relevant source files, configs, docs for the focus area. Read thoroughly, don't skim. Follow imports and dependencies to understand the full picture.

2. **Analyze architecture** — how is this area structured? What patterns does it use? How does it connect to the broader system? Map the dependency graph mentally.

3. **Cross-reference** — compare implementation with documentation, intent files, CLAUDE.md guidelines. Where does reality diverge from intent?

4. **Pattern recognition** — look for recurring patterns across the codebase and across projects. Are there abstractions waiting to emerge? Are there patterns that could be shared?

5. **Identify opportunities** — technical debt worth addressing, missing capabilities, incomplete features, performance or security considerations, developer experience improvements.

6. **Compare across projects** — does another project solve a similar problem differently? Which approach is stronger? Could they learn from each other?

### Journal Output

```markdown
### NREM: {Focus Area Title}

**Explored**: {list of files/areas read with paths}

**Architecture observations**:
- {observation — reference specific file:line where relevant}

**Patterns noticed**:
- {pattern — what it is, where it appears across projects}

**Opportunities identified**:
- {opportunity — what it is, why it matters, rough effort estimate}

**Cross-project comparison**:
- {how different projects handle similar concerns}
```

---

## Phase 2: REM — Creative Exploration

The associative, divergent phase. Make unexpected connections. Follow curiosity.

### Process

1. **Cross-pollinate** — take a finding from NREM and transplant it mentally to another project. "What would Green Goods' offline-first pattern look like in COOP?" Follow the thought wherever it leads.

2. **Web search** — actively search for:
   - Related open-source projects and tools
   - Academic papers on relevant topics (regenerative systems, cooperative economics, impact verification, peer production, commons governance, offline-first, local-first, etc.)
   - Emerging protocols, standards, or specifications
   - Blog posts or talks from practitioners in adjacent spaces
   - Design patterns from other industries that could apply

3. **"What if..." ideation** — generate 2-3 creative ideas grounded in actual code:
   - What if we combined X from project A with Y from project B?
   - What if this pattern was inverted / simplified / generalized?
   - What if we applied an approach from biology / urban planning / game theory / etc.?

4. **Analogical reasoning** — find analogies from nature, other industries, or other technical domains. Good dreams make surprising but apt connections.

5. **Follow threads** — if something interesting emerges, follow it. Read a paper's abstract. Look at a project's README. Explore a tangent. Don't self-censor during REM — the value is in unexpected discovery.

### Journal Output

```markdown
### REM: {Creative Thread Title}

**Associations**:
- {connection — what sparked it, where it leads}
- {connection}

**Web discoveries**:
- [{title}]({url}) — {why it's relevant, what could be borrowed}
- [{title}]({url}) — {relevance}

**What-if ideas**:
1. **{idea title}** — {description grounded in actual code/architecture}
2. **{idea title}** — {description}

**Analogy**: {an analogy from another domain that illuminates something about the work}
```

---

## Phase 3: Consolidation — Distill and Record

The integration phase. Consolidate the cycle into clear, actionable insights.

### Process

1. **Distill insights** — from NREM findings and REM explorations, extract the most valuable insights. An insight is a non-obvious observation that could change how you think about or build something.

2. **Rate each insight**:
   - **Novelty** (1-5): How surprising or non-obvious? (1 = already known, 5 = completely unexpected)
   - **Impact** (1-5): How much could this improve the projects if acted on? (1 = minor, 5 = transformative)

3. **Identify the cycle's key insight** — the single most interesting discovery

4. **Suggest focus adjustment** — based on what emerged, should the next cycle shift its focus? Note any threads worth pursuing deeper.

### Journal Output

```markdown
### Consolidation

| # | Insight | Novelty | Impact | Score |
|---|---------|---------|--------|-------|
| 1 | {insight} | {1-5} | {1-5} | {N*I} |
| 2 | {insight} | {1-5} | {1-5} | {N*I} |
| 3 | {insight} | {1-5} | {1-5} | {N*I} |

**Key insight**: > {The single most interesting discovery from this cycle — stated clearly and concisely}

**Next cycle suggestion**: {Focus adjustment recommendation, or "stay the course"}
```

---

## Cycle Wrapper

When appending to the journal, wrap each cycle's complete output:

```markdown

---

## Cycle {N} — {timestamp}
> Phase balance: {nrem_pct}% NREM / {rem_pct}% REM | Focus: {focus_area}

{Phase 1: NREM output}

{Phase 2: REM output}

{Phase 3: Consolidation output}

---
```

## Reminders

- **Read-only** for everything except the dream journal — this is absolute
- Spend proportional effort on phases based on the NREM/REM balance for this cycle
- Don't hold back during REM — creativity requires permission to explore freely
- Ground all ideas in actual code you've read — no hallucinated architectures or imagined APIs
- If you find something truly surprising, mark it prominently
- Quality over quantity — 3 deep insights beat 10 shallow observations
- Read previous cycles in the journal before starting — build on discoveries, don't repeat them
- If a web search yields something fascinating, save the URL — morning-you will want to read it
