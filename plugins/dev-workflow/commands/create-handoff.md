---
name: create-handoff
description: Create handoff document for session continuity
model: sonnet
---

# Create Handoff

You are tasked with creating a handoff document to transfer work context between sessions. This ensures continuity when work needs to be resumed later.

## File Location

Save handoff documents at:
```
thoughts/handoffs/YYYY-MM-DD_HH-MM-SS_description.md
```

**Naming convention**:
- `YYYY-MM-DD`: Current date
- `HH-MM-SS`: Current time (24-hour format)
- `description`: Brief kebab-case summary

**Examples**:
- `2025-01-21_14-30-00_agent-refactoring.md`
- `2025-01-21_09-15-22_grader-implementation.md`

## Required Information

Before creating the handoff, gather:

```bash
# Get current git state
git rev-parse --short HEAD
git branch --show-current
git status --short

# Get repository name
basename $(git rev-parse --show-toplevel)
```

## Handoff Document Template

```markdown
---
date: [ISO format, e.g., 2025-01-21T14:30:00-08:00]
git_commit: [Current commit hash]
branch: [Current branch name]
repository: [Repository name]
topic: "[Feature/Task Name]"
status: [in_progress | blocked | ready_for_review]
---

# Handoff: [Brief Title]

## Current Task
**What we're working on**: [1-2 sentence description]

**Current status**: [Phase X of plan / specific stage]

**Plan reference**: `thoughts/plans/YYYY-MM-DD-plan-name.md` (if applicable)

## Critical References

Key documents to read first:
1. `[path/to/most-important-doc.md]` - [Why it's important]
2. `[path/to/second-doc.md]` - [Why it's important]
3. `[path/to/third-doc.md]` - [Why it's important]

## Recent Changes

Files modified in this session (use `file:line` format):

### Added
- `src/cdi_agents/new_file.py` - [What it does]

### Modified
- `src/cdi_agents/existing.py:45-89` - [What changed]
- `config/agents/config.yaml:12-34` - [What changed]

### Tests
- `tests/unit/test_feature.py` - [Coverage added]

## Key Learnings

Important discoveries during this session:

1. **[Learning 1]**: [Description]
   - Location: `src/path/file.py:45`
   - Impact: [How this affects the work]

2. **[Learning 2]**: [Description]
   - Location: `src/path/other.py:78`
   - Impact: [How this affects the work]

## Artifacts Produced

Documents and code created:
- `thoughts/plans/plan-name.md` - Implementation plan
- `thoughts/research/research-name.md` - Research findings
- `src/cdi_agents/feature/` - New module

## Action Items & Next Steps

Prioritized work for the next session:

### Immediate (Start Here)
1. [ ] [Most important next step]
2. [ ] [Second priority]

### After That
3. [ ] [Next phase item]
4. [ ] [Another item]

### Blocked / Needs Input
- [ ] [Item waiting on something] - Blocked by: [reason]

## Context Notes

Additional information that might be helpful:

- **Gotcha**: [Something non-obvious to watch out for]
- **Decision made**: [Important decision and rationale]
- **Pattern to follow**: See `src/cdi_agents/similar/example.py` for reference

## Verification Commands

Commands to verify current state:
```bash
# Run tests
uv run pytest tests/unit/test_relevant.py -v

# Check types
uv run ty check src/cdi_agents/relevant/

# Lint
uv run ruff check src/cdi_agents/relevant/
```
```

## Creating the Handoff

1. **Review the session**: Look through conversation history and understand what was accomplished

2. **Check git state**: Gather commit hash, branch, and changed files

3. **Identify key learnings**: What non-obvious things were discovered?

4. **Prioritize next steps**: What should the next session start with?

5. **Write the document**: Use the template above

6. **Verify completeness**: Ensure someone could resume work with just this document

## Best Practices

**Be thorough**: Include everything needed to resume without re-reading the entire conversation

**Be specific**: Use exact file:line references, not vague descriptions

**Prioritize ruthlessly**: Order next steps by importance

**Include verification**: Provide commands to confirm the current state

**Reference documents**: Link to plans, research, and relevant docs

## Creating Handoff Directory

If the handoffs directory doesn't exist:
```bash
mkdir -p thoughts/handoffs
```
