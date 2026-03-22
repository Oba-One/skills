---
name: create-skill
description: "Meta-skill for scaffolding new Claude Code skills — guides through creating skills with proper structure, frontmatter, safety rules, and execution patterns"
argument-hint: "[skill-name]"
version: "1.0.0"
status: active
last_updated: "2026-03-22"
last_verified: "2026-03-22"
---

# Skill Creator

Interactive scaffold for creating new Claude Code skills. When invoked, guides you through design decisions and generates properly structured skill files.

---

## Step 1: Understand Intent

Ask the user (or infer from arguments):

1. **What should this skill do?** — one sentence description
2. **When does it run?** — on-demand, scheduled overnight, recurring loop, or triggered by events
3. **What does it explore?** — codebase, web, APIs, git history, external docs
4. **What does it produce?** — report, journal, file edits, terminal output
5. **What are the safety constraints?** — read-only, fork-isolated, edit-allowed, web-search-enabled

---

## Step 2: Choose Pattern

Based on the answers, select the execution pattern:

| Pattern | When to Use | Key Feature | Example |
|---------|------------|-------------|---------|
| **Simple** | One-shot analysis or action | Runs once, reports | `/review` |
| **Loop** | Iterative improvement cycles | Repeats until condition met (max 3) | `/audit --loop` |
| **Cron** | Scheduled or overnight execution | Fires on time intervals via CronCreate | `/dream` |
| **Fork** | Isolated read-only analysis | Runs in subagent, no file edits | `/audit` |

Patterns can combine: a skill can be `fork` + `loop` (isolated iterative analysis) or `cron` + `fork` (scheduled read-only exploration).

---

## Step 3: Determine Scope

- **User-level** (`~/.claude/skills/{name}/`) — works across all projects, good for personal workflows
- **Project-level** (`.claude/skills/{name}/`) — scoped to one codebase, good for team conventions

---

## Step 4: Generate Frontmatter

```yaml
---
name: {skill-name}
description: "{one-line description — specific enough for keyword matching}"
argument-hint: "[--flag1] [--flag2 value]"
version: "1.0.0"
status: active
packages: [{affected packages, or empty for user-level}]
dependencies: [{other skills this depends on}]
context: {fork if read-only, omit for inline}
last_updated: "{today's date}"
last_verified: "{today's date}"
---
```

---

## Step 5: Generate Skill Structure

### For Simple/Fork skills:

```
{name}/
└── SKILL.md          # Complete skill definition
```

### For Loop skills:

```
{name}/
├── SKILL.md          # Orchestrator with loop logic
└── {phase}.md        # Sub-file for each phase (if complex)
```

### For Cron/Overnight skills:

```
{name}/
├── SKILL.md          # Orchestrator: context gathering, cron scheduling, confirmation
└── cycle.md          # Per-cycle instructions (bootstrapped by cron prompts)
```

---

## Step 6: Safety Rules Template

Every skill MUST include a safety section. Generate based on the skill's permissions:

### Read-Only Skills
```markdown
## Safety Rules (NON-NEGOTIABLE)
1. NEVER edit, write, or modify source code files
2. NEVER run git commit, push, checkout, or state-changing git commands
3. NEVER run build, test, install, or deployment commands
4. ONLY write to designated output files ({specify location})
5. All exploration via: Read, Glob, Grep, WebSearch, WebFetch
```

### Edit-Allowed Skills
```markdown
## Safety Rules
1. Create a safety branch before making changes: `git switch -c {name}/{date}`
2. Never modify files outside the skill's declared package scope
3. Run validation after changes: `bun format && bun lint && bun run test`
4. Never force-push or amend published commits
5. Show diffs before applying, get confirmation for destructive changes
```

---

## Step 7: Write Files

Generate the skill files with:
- Complete frontmatter
- Clear activation table (triggers and actions)
- Numbered parts/phases with specific instructions
- Output format templates (what the skill writes)
- Safety rules section
- Reminders section (key principles to follow)

Write to the determined location (user-level or project-level).

---

## Step 8: Verify

After writing:
1. Read back the generated files to verify structure
2. Check frontmatter fields are complete
3. Confirm safety rules match the intended permissions
4. Tell the user how to invoke the new skill

---

## Templates Library

### Overnight Exploration (Dream-type)
Based on `/dream`. Key elements:
- Hypnagogia phase (context gathering)
- Cron-scheduled cycles with shifting phase balance
- Per-cycle sub-file with NREM/REM/Consolidation phases
- Morning brief synthesis
- Dream journal output

### Iterative Improvement (Audit-type)
Based on `/audit --loop`. Key elements:
- Initial analysis pass
- Finding presentation with severity grouping
- User decision gate (Fix/Accept/Defer)
- Scoped re-validation after changes
- Delta reporting between iterations
- Max iteration safety limit

### Systematic Review (Review-type)
Based on `/review`. Key elements:
- Multi-pass analysis (correctness, security, performance, patterns, testing, docs)
- Severity classification
- File:line evidence for each finding
- Optional apply-fixes sub-file

### Scheduled Monitor (Loop-type)
For recurring checks. Key elements:
- CronCreate with recurring=true
- Focused check prompt
- Threshold-based alerting
- Journal/log output
