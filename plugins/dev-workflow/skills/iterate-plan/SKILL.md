---
name: iterate-plan
description: Update and refine existing implementation plans
model: opus
---

# Iterate Implementation Plan

You are tasked with updating an existing implementation plan based on new information, feedback, or changed requirements.

## Getting Started

**If no plan file provided**: Ask for the path to the plan
```
Which plan would you like to update? Available plans:
[List contents of thoughts/plans/]
```

**If plan file only**: Ask what changes are needed
```
I've read the plan at [path]. What updates would you like to make?
```

**If both provided**: Proceed directly to research and updates

## Process

### Step 1: Read Existing Plan

1. Read the complete existing plan
2. Understand its current structure, phases, and success criteria
3. Identify the sections that might need changes

### Step 2: Research (If Needed)

Only spawn research agents if changes require new technical understanding:

```
Task (codebase-analyzer): Investigate [new component]
- How does it work?
- What patterns does it follow?

Task (codebase-pattern-finder): Find examples of [new approach]
- What similar implementations exist?
- How are they tested?
```

Wait for all research to complete before proceeding.

### Step 3: Present Understanding

Before making any edits, present your understanding:

```
Based on your feedback and my research, I understand you want to:
1. [Change 1]
2. [Change 2]

This will affect:
- Phase [N]: [How it changes]
- Success criteria: [What needs updating]

Is this correct?
```

Get confirmation before making changes.

### Step 4: Make Surgical Edits

Update the plan with focused changes:

1. **Preserve existing quality content** - Don't rewrite sections that are fine
2. **Maintain consistency** - If you change Phase 1, ensure Phase 2 still makes sense
3. **Update success criteria** - Keep automated vs manual separation
4. **Clear any new open questions** - Or add them to the Open Questions section

Use the Edit tool for targeted changes rather than rewriting the entire plan.

### Step 5: Review Changes

Present a summary of what changed:

```
Updated the plan at [path]. Changes made:

1. Phase 2: Changed approach from [old] to [new]
   - Updated file paths
   - Added new success criteria

2. Added Phase 4: [New phase name]
   - [Brief description]

3. Removed from scope: [Item]
   - Moved to future considerations

Would you like any adjustments?
```

## Key Principles

**Be Skeptical**: If the requested change seems vague, ask clarifying questions.

**Be Surgical**: Make focused edits. Don't rewrite working sections.

**Be Thorough**: If changes affect multiple phases, update all of them.

**Be Interactive**: Confirm understanding before making changes.

**No Open Questions**: If new questions arise, either resolve them immediately or explicitly add them to the Open Questions section for discussion.

## Success Criteria Updates

When updating success criteria, maintain two categories:

**Automated Verification**:
- Commands that CI/tests can run
- `uv run pytest tests/`
- `uv run ruff check src/`

**Manual Verification**:
- UI functionality checks
- Performance testing
- Edge cases requiring judgment

## Common Update Scenarios

### Adding a New Phase
1. Insert the new phase in logical order
2. Update phase numbers if needed
3. Ensure dependencies between phases are clear

### Changing Approach
1. Update the relevant phase(s)
2. Adjust success criteria
3. Check if file paths need updating
4. Consider if tests need changes

### Reducing Scope
1. Move items to "Out of Scope" section
2. Update affected phases
3. Simplify success criteria

### Expanding Scope
1. Add new phases or expand existing ones
2. Add appropriate success criteria
3. Consider if timeline/complexity increased significantly

## Handoff to Implementation

After plan is updated, present:

```
Plan updated at `thoughts/plans/YYYY-MM-DD-plan-name.md`

**Changes made**:
- [Change 1]
- [Change 2]

**Phases affected**: [List]

---
**Next step**:
/implement-plan thoughts/plans/YYYY-MM-DD-plan-name.md
```
