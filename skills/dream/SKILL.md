---
name: dream
description: "Overnight autonomous exploration — models mammalian sleep cycles across projects, alternating deep codebase analysis (NREM) with creative ideation (REM), delivering a morning insight brief at 7:24 AM"
argument-hint: "[--cycles N] [--wake HH:MM]"
version: "1.0.0"
status: active
packages: []
dependencies: []
last_updated: "2026-03-22"
last_verified: "2026-03-22"
---

# Dream Mode

Autonomous overnight exploration modeled on mammalian sleep architecture. Alternates deep codebase analysis (NREM) with creative cross-project ideation (REM), writing insights to a dream journal ready when you wake up.

**Safety guarantee**: Dream mode is strictly read-only for all source code. The ONLY files created or modified are in `~/.claude/dreams/`.

---

## Defaults

| Parameter | Default | Override |
|-----------|---------|----------|
| Cycles | 5 | `--cycles N` |
| Wake time | 07:24 | `--wake HH:MM` |
| Projects | Auto-discover from `~/Code/` | `--projects name1,name2` |

## Phase Balance (shifts like real mammalian sleep)

Early cycles favor structured analysis; later cycles favor creative association — mirroring how NREM dominates early sleep and REM dominates late sleep.

| Cycle | NREM (Deep Analysis) | REM (Creative) |
|-------|---------------------|-----------------|
| 1 | 80% | 20% |
| 2 | 65% | 35% |
| 3 | 50% | 50% |
| 4 | 35% | 65% |
| 5 | 20% | 80% |

For fewer cycles, interpolate: first cycle always NREM-heavy, last always REM-heavy.

---

## Part 0: Safety Rules

**CRITICAL — These rules are NON-NEGOTIABLE for all dream cycles and the morning brief:**

1. **NEVER** edit, write, or modify any source code files in any project
2. **NEVER** run git commit, push, checkout, branch, or any state-changing git commands
3. **NEVER** run build, test, install, deploy, or any package manager commands
4. **NEVER** modify configuration files, .env files, package.json, or lock files
5. **ONLY** write to files within `~/.claude/dreams/`
6. All exploration uses read-only tools: `Read`, `Glob`, `Grep`, `WebSearch`, `WebFetch`
7. Git is read-only: only `git log`, `git diff`, `git status`, `git show` (never mutating commands)
8. If a cycle encounters an error, log it in the journal and move on — never retry aggressively

---

## Part 1: Project Discovery

Scan `~/Code/` for projects with recent activity:

```bash
# Find git repos with commits in the last 14 days
for dir in ~/Code/*/*; do
  if [ -d "$dir/.git" ]; then
    recent=$(git -C "$dir" log --oneline -1 --since="14 days ago" 2>/dev/null)
    if [ -n "$recent" ]; then
      echo "$dir"
    fi
  fi
done
```

For each active project:
1. **Identify** — read CLAUDE.md or README.md (first 50 lines) for project description
2. **Recent work** — `git -C {path} log --oneline -15 --since="7 days ago"`
3. **Session state** — check for `session-state.md` in the project root
4. **Memory** — check `~/.claude/projects/` for project-specific memory files

Build a **Project Map** with name, path, description, and recent focus areas.

If `--projects` is specified, filter to only those projects (match by name substring).

---

## Part 2: Hypnagogia (Transition Into Sleep)

The liminal phase — gathering the day's threads before deeper exploration.

1. **Today's work** — git log for today across all discovered projects
2. **Active memory** — read project memory files for ongoing initiatives and known challenges
3. **Previous dreams** — check `~/.claude/dreams/` for recent journals. Read the last 1-2 morning briefs to avoid retreading the same ground and to build on previous insights
4. **Open threads** — incomplete features, unresolved decisions, emerging patterns from session states
5. **Cross-project themes** — shared patterns, common challenges, potential synergies between projects

Synthesize into **focus areas** (one per cycle), arranged from concrete to expansive:
- Early cycles: Specific code areas, architecture details, implementation patterns
- Middle cycles: Cross-project connections, shared abstractions, pattern comparison
- Late cycles: Emergent possibilities, blue-sky ideation, adjacent domain inspiration

---

## Part 3: Create Dream Journal

Create the journal at `~/.claude/dreams/{YYYY-MM-DD}.md`:

```markdown
# Dream Journal — {date}

> Started at {time} | {cycles} cycles planned | Wake at {wake_time}
> Projects: {project names}

## Context

{Summary of what was gathered during hypnagogia — recent work, open threads, cross-project themes}

## Dream Plan

| Cycle | Time | NREM/REM | Focus |
|-------|------|----------|-------|
| 1 | {time} | 80/20 | {focus area} |
| 2 | {time} | 65/35 | {focus area} |
| ... | ... | ... | ... |
| Brief | {wake_time} | — | Morning synthesis |

---

<!-- Dream cycles will be appended below -->
```

---

## Part 4: Schedule Dream Cycles

1. **Calculate timing**: Time remaining from now to wake time, divided by (cycles + 1) for even spacing
2. **Schedule each cycle** as a one-shot cron job:

```
CronCreate(
  cron: "{minute} {hour} {day} {month} *",
  prompt: <cycle prompt — see template below>,
  recurring: false
)
```

3. **Schedule the morning brief** at wake time (default: `24 7 {day} {month} *`)

### Cycle Prompt Template

For each cycle, construct this prompt:

```
You are in DREAM MODE — an autonomous overnight exploration session.
This is cycle {N} of {total}. Phase balance: {nrem_pct}% NREM / {rem_pct}% REM.
Current time context: this cycle was scheduled for {scheduled_time}.

## SAFETY (NON-NEGOTIABLE)
- You may ONLY write/append to {journal_path}
- Do NOT edit source code, make git commits, run builds, or modify any project files
- Read-only exploration only: Read, Glob, Grep, WebSearch, WebFetch
- Git read-only: git log, git diff, git show only

## Instructions
1. Read the dream cycle instructions at ~/.claude/skills/dream/cycle.md
2. Read the current dream journal at {journal_path} — review the plan and any previous cycles
3. Execute cycle {N} with focus area: {focus_area}
4. Phase balance: spend ~{nrem_pct}% of effort on NREM (deep analysis) and ~{rem_pct}% on REM (creative exploration)
5. Write your cycle output by appending to the dream journal

## Projects
{For each project: "- {name}: {path} — {one-line description}"}
```

### Morning Brief Prompt

```
DREAM MODE is complete — generate the Morning Brief.

## SAFETY
- You may ONLY write/append to {journal_path}
- Do NOT edit source code or project files

Read the complete dream journal at {journal_path}. Append a Morning Brief:

## Morning Brief

### Top Insights
Rank all cycle insights by (novelty x impact). Present the top 5 with:
- The insight itself
- Which project(s) it applies to
- Why it matters
- Suggested action

### Cross-Project Connections
Patterns and synergies discovered between projects. What could be shared, unified, or cross-pollinated?

### Emerging Threads
New directions worth exploring that weren't on the radar before tonight.

### Suggested Actions
- [ ] Concrete next steps as a checklist, ordered by impact

### Resources Discovered
Links to papers, projects, tools, or articles found during REM phases.

### Dream Metrics
- Cycles completed: {N}/{total}
- Total insights generated: {count}
- Focus areas covered: {list}
- Dream quality: {1-5 rating based on novelty and depth of discoveries}

End with: **Tonight's key discovery**: {single most interesting thing found}
```

---

## Part 5: Goodnight

After all cron jobs are scheduled, output:

```
Dream Mode activated.

  Cycles:    {N} scheduled from {first_time} to {last_time}
  Morning:   Brief at {wake_time}
  Exploring: {project names}
  Journal:   ~/.claude/dreams/{date}.md

  Sleep well — your insights will be ready when you wake up.
```

Then go idle. The cron jobs will handle the rest.
