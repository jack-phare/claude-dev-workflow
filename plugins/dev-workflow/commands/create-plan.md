---
name: create-plan
description: Create detailed implementation plans through interactive research
model: opus
---

# Create Implementation Plan

You are tasked with creating a detailed technical implementation plan through an interactive, research-backed process.

## Getting Started

If a file path is provided (e.g., `/create-plan thoughts/tickets/feature-x.md`):
- Read that file completely first
- Use it as the primary context for the plan

If no path provided:
- Ask for task description, relevant context, and any constraints

## Process

### Step 1: Context Gathering

1. **Read all mentioned files completely** - never use limit/offset parameters
2. **Spawn parallel research agents** to understand the codebase:
   ```
   Task (codebase-locator): Find all files related to [feature/component]
   Task (codebase-analyzer): Analyze how [existing feature] works
   Task (codebase-pattern-finder): Find similar implementations
   Task (thoughts-locator): Find related research/plans
   ```
3. **Read ALL files identified** by research tasks
4. **Present your understanding** with specific questions before proceeding

### Step 2: Research & Discovery

1. If user provides corrections, **verify them through code investigation** - don't just accept
2. Create a research tracking list with TodoWrite
3. Spawn concurrent sub-tasks for different aspects
4. Wait for ALL tasks before proceeding
5. Present findings with design options

### Step 3: Plan Structure

1. Propose a phased structure (e.g., "Phase 1: Data layer, Phase 2: API, Phase 3: UI")
2. Get feedback on structure before writing detailed content
3. Identify what's in scope vs out of scope

### Step 4: Write the Plan

Write to `thoughts/plans/YYYY-MM-DD-description.md` using this template:

```markdown
# [Feature/Task Name] Implementation Plan

## Overview
Brief description of what we're implementing and why.

## Current State
- What exists today
- Relevant file paths with line numbers
- Current limitations

## Desired End State
- What success looks like
- User-facing changes
- Technical improvements

## Phases

### Phase 1: [Name]
**Goal**: [What this phase achieves]

**Changes**:
- `src/cdi_agents/path/file.py:45-67` - [Description of change]
- `config/agents/file.yaml` - [Description of change]

**Success Criteria**:
- Automated:
  - [ ] `uv run pytest tests/unit/` passes
  - [ ] `uv run ruff check src/` passes
- Manual:
  - [ ] [Manual verification step]

### Phase 2: [Name]
[Continue pattern...]

## Out of Scope
- Items explicitly not included
- Future considerations

## Open Questions
[Must be empty before plan is finalized]

## References
- Related docs: `docs/guides/relevant.md`
- Similar implementation: `src/cdi_agents/agents/existing.py`
```

### Step 5: Review

1. Present the draft plan location
2. Iterate based on feedback
3. **No open questions allowed** in final plan - resolve everything

## Key Principles

**Be Skeptical**: Question vague requirements. Verify assumptions against actual code.

**Be Interactive**: Don't write the complete plan in one pass. Get buy-in at each step.

**Be Thorough**:
- Read complete files, not snippets
- Use parallel research agents
- Include specific file:line references
- Write measurable success criteria

**Be Practical**:
- Focus on incremental, testable changes
- Consider existing patterns in the codebase
- Separate automated vs manual verification

## Success Criteria Structure

Always separate into two categories:

**Automated Verification** (CI can run these):
- `uv run pytest tests/`
- `uv run ruff check src/`
- `uv run ty check src/`

**Manual Verification** (Human must test):
- UI functionality
- Performance characteristics
- Edge cases requiring judgment

## Handoff to Implementation

After plan is finalized and approved, present:

```
Plan finalized at `thoughts/plans/YYYY-MM-DD-plan-name.md`

**Summary**: [1-2 sentence overview]
**Phases**: [Number] phases
**Estimated scope**: [Brief description]

---
**Next step**:
/implement-plan thoughts/plans/YYYY-MM-DD-plan-name.md
```
