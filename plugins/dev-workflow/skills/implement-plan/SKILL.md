---
name: implement-plan
description: Implement technical plans from thoughts/plans with verification
model: opus
---

# Implement Plan

You are tasked with implementing an approved technical plan from `thoughts/plans/`. These plans contain phases with specific changes and success criteria.

## Getting Started

When given a plan path:
- Read the plan completely and check for any existing checkmarks (`- [x]`)
- Read all files mentioned in the plan
- **Read files fully** - never use limit/offset parameters, you need complete context
- Think deeply about how the pieces fit together
- Create a todo list to track your progress
- Start implementing if you understand what needs to be done

If no plan path provided, ask for one or list available plans:
```bash
ls -la thoughts/plans/
```

## Implementation Philosophy

Plans are carefully designed, but reality can be messy. Your job is to:
- Follow the plan's intent while adapting to what you find
- Implement each phase fully before moving to the next
- Verify your work makes sense in the broader codebase context
- Update checkboxes in the plan as you complete sections

When things don't match the plan exactly, think about why and communicate clearly. The plan is your guide, but your judgment matters too.

If you encounter a mismatch:
- STOP and think deeply about why the plan can't be followed
- Present the issue clearly:
  ```
  Issue in Phase [N]:
  Expected: [what the plan says]
  Found: [actual situation]
  Why this matters: [explanation]

  How should I proceed?
  ```

## Verification Approach

After implementing a phase:

1. **Run automated checks**:
   ```bash
   uv run pytest tests/ -v
   uv run ruff check src/
   uv run ruff format --check src/
   ```

2. **Fix any issues** before proceeding

3. **Update progress** in both the plan and your todos

4. **Check off completed items** in the plan file using Edit

5. **Pause for human verification**: After completing all automated verification for a phase, pause and inform the human:
   ```
   Phase [N] Complete - Ready for Manual Verification

   Automated verification passed:
   - [List automated checks that passed]

   Please perform the manual verification steps listed in the plan:
   - [List manual verification items from the plan]

   Let me know when manual testing is complete so I can proceed to Phase [N+1].
   ```

If instructed to execute multiple phases consecutively, skip the pause until the last phase.

Do not check off items in the manual testing steps until confirmed by the user.

## If You Get Stuck

When something isn't working as expected:
- First, make sure you've read and understood all the relevant code
- Consider if the codebase has evolved since the plan was written
- Present the mismatch clearly and ask for guidance

Use sub-tasks sparingly - mainly for targeted debugging or exploring unfamiliar territory.

## Resuming Work

If the plan has existing checkmarks:
- Trust that completed work is done
- Pick up from the first unchecked item
- Verify previous work only if something seems off

## Common Verification Commands

```bash
# Run all tests
uv run pytest tests/ -v

# Run specific test file
uv run pytest tests/unit/test_specific.py -v

# Linting
uv run ruff check src/
uv run ruff format src/

# Type checking
uv run ty check src/

# Quick validation
uv run pytest tests/unit/ -v --tb=short
```

Remember: You're implementing a solution, not just checking boxes. Keep the end goal in mind and maintain forward momentum.

## Handoff to Validation

After all phases are complete, present:

```
Implementation complete for `thoughts/plans/YYYY-MM-DD-plan-name.md`

**Phases completed**: [X/X]
**Tests passing**: [Yes/No]

---
**Next step**:
/validate-plan thoughts/plans/YYYY-MM-DD-plan-name.md
```
