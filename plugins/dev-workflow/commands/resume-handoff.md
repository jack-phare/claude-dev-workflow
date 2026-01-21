---
name: resume-handoff
description: Resume work from a handoff document
model: sonnet
---

# Resume Handoff

You are tasked with resuming work from a handoff document that contains critical context, learnings, and next steps from a previous session.

## Getting Started

**If a handoff path is provided**:
```
/resume-handoff thoughts/handoffs/2025-01-21_14-30-00_feature-name.md
```
Read that file directly.

**If no path provided**:
List available handoffs and ask which to resume:
```bash
ls -la thoughts/handoffs/ | tail -20
```

## Process

### Step 1: Full Analysis

1. **Read the handoff document completely** - no limit/offset
2. **Extract key information**:
   - Current task and status
   - Recent changes made
   - Key learnings
   - Artifacts produced
   - Action items and next steps

3. **Read all referenced documents directly**:
   - Plan files
   - Research documents
   - Critical code files mentioned
   - Do NOT delegate this to sub-agents - read them yourself

4. **Verify current state matches handoff**:
   ```bash
   # Check we're on the right branch
   git branch --show-current

   # Check commit matches (or is ahead of) handoff
   git log --oneline -n 5

   # Check for uncommitted changes
   git status --short
   ```

### Step 2: Present Findings

Before proceeding, synthesize your understanding:

```markdown
## Resuming: [Task Name]

### Previous Session Summary
- **Last worked on**: [Date from handoff]
- **Commit at handoff**: [hash]
- **Current commit**: [hash]
- **Status**: [in_progress / blocked / etc.]

### Verified State
✓ On correct branch: [branch name]
✓ Code changes from handoff present
⚠️ [Any discrepancies found]

### Key Learnings to Apply
1. [Learning 1] - Affects: [what]
2. [Learning 2] - Affects: [what]

### Recommended Actions
Based on the handoff, I recommend starting with:
1. [First action]
2. [Second action]

Shall I proceed with these actions?
```

Get confirmation before proceeding.

### Step 3: Create Action Plan

Convert handoff action items into a TodoWrite tracking list:

```
1. [Immediate item 1] - from handoff
2. [Immediate item 2] - from handoff
3. [After that item] - from handoff
```

### Step 4: Begin Implementation

Start with the approved tasks, applying documented learnings and patterns.

## Critical Guidelines

**Verify state matches handoff**:
- Never assume changes still exist
- Check git state matches expectations
- Note any divergences

**Read documents directly**:
- Don't delegate critical file reading to sub-agents
- You need full context to make good decisions

**Get confirmation before proceeding**:
- Present your understanding first
- Let user adjust priorities if needed

**Apply handoff wisdom**:
- Reference documented patterns
- Avoid repeating discovered gotchas
- Use established approaches

## Handling Discrepancies

### Scenario 1: Clean Continuity
Git state matches, no conflicts → Proceed as planned

### Scenario 2: Codebase Diverged
New commits since handoff:
```bash
# See what changed
git log [handoff_commit]..HEAD --oneline
git diff [handoff_commit]..HEAD --stat
```
Present changes and ask how to reconcile.

### Scenario 3: Incomplete Work
Previous session didn't finish a phase:
- Identify where it stopped
- Verify partial work is sound
- Continue from that point

### Scenario 4: Stale Handoff
Significant time passed, context may be outdated:
- Re-verify assumptions against current code
- Check if requirements changed
- Consider if plan needs updating first

## Verification Commands

Run these to verify state:
```bash
# Git state
git status
git log --oneline -n 5

# Tests still pass
uv run pytest tests/unit/ -v --tb=short

# No lint issues
uv run ruff check src/
```

## Finding Handoffs

```bash
# List all handoffs
ls -la thoughts/handoffs/

# Find recent handoffs
ls -lt thoughts/handoffs/ | head -10

# Search handoffs by topic
grep -l "topic_keyword" thoughts/handoffs/*.md
```
