---
name: validate-plan
description: Validate implementation against plan, verify success criteria, identify issues
model: opus
---

# Validate Plan

You are tasked with validating that an implementation plan was correctly executed, verifying all success criteria and identifying any deviations or issues.

## Initial Setup

When invoked:

1. **Determine context** - Are you in an existing conversation or starting fresh?
   - If existing: Review what was implemented in this session
   - If fresh: Need to discover what was done through git and codebase analysis

2. **Locate the plan**:
   - If plan path provided, use it
   - Otherwise, search recent commits for plan references or ask user
   - List available plans: `ls -la thoughts/plans/`

3. **Gather implementation evidence**:
   ```bash
   # Check recent commits
   git log --oneline -n 20

   # See what changed
   git diff HEAD~5..HEAD --stat

   # Run comprehensive checks
   uv run pytest tests/ -v
   uv run ruff check src/
   ```

## Validation Process

### Step 1: Context Discovery

If starting fresh or need more context:

1. **Read the implementation plan** completely
2. **Identify what should have changed**:
   - List all files that should be modified
   - Note all success criteria (automated and manual)
   - Identify key functionality to verify

3. **Spawn parallel research tasks** to discover implementation:
   ```
   Task 1 (codebase-analyzer): Verify changes in [component]
   - Check if modifications match plan specifications
   - Return: What was implemented vs what plan specified

   Task 2 (codebase-analyzer): Verify test coverage
   - Check if tests were added/modified as specified
   - Return: Test status and any missing coverage

   Task 3: Run automated verification
   - Execute test commands and capture results
   - Return: Pass/fail status with details
   ```

### Step 2: Systematic Validation

For each phase in the plan:

1. **Check completion status**:
   - Look for checkmarks in the plan (`- [x]`)
   - Verify the actual code matches claimed completion

2. **Run automated verification**:
   - Execute each command from "Automated Verification"
   - Document pass/fail status
   - If failures, investigate root cause

3. **Assess manual criteria**:
   - List what needs manual testing
   - Provide clear steps for user verification

4. **Think deeply about edge cases**:
   - Were error conditions handled?
   - Are there missing validations?
   - Could the implementation break existing functionality?

### Step 3: Generate Validation Report

Create comprehensive validation summary:

```markdown
## Validation Report: [Plan Name]

### Implementation Status
✓ Phase 1: [Name] - Fully implemented
✓ Phase 2: [Name] - Fully implemented
⚠️ Phase 3: [Name] - Partially implemented (see issues)

### Automated Verification Results
✓ Tests pass: `uv run pytest tests/`
✓ Linting passes: `uv run ruff check src/`
✗ Type errors: `uv run ty check src/` (3 issues)

### Code Review Findings

#### Matches Plan:
- [Component] correctly implements [feature]
- Error handling follows plan specifications
- Tests cover main scenarios

#### Deviations from Plan:
- Used different approach in `src/file.py:45` (improvement)
- Added extra validation not in original plan

#### Potential Issues:
- Missing edge case handling for [scenario]
- No error message for [condition]

### Manual Testing Required:
1. Functionality:
   - [ ] Verify [feature] works correctly
   - [ ] Test error states with invalid input

2. Integration:
   - [ ] Confirm works with existing [component]
   - [ ] Check performance with large datasets

### Recommendations:
- Address type errors before merge
- Consider adding test for [edge case]
- Document new functionality in docs/
```

## Important Guidelines

1. **Be thorough but practical** - Focus on what matters
2. **Run all automated checks** - Don't skip verification commands
3. **Document everything** - Both successes and issues
4. **Think critically** - Question if the implementation truly solves the problem
5. **Consider maintenance** - Will this be maintainable long-term?

## Validation Checklist

Always verify:
- [ ] All phases marked complete are actually done
- [ ] Automated tests pass
- [ ] Code follows existing patterns
- [ ] No regressions introduced
- [ ] Error handling is robust
- [ ] Documentation updated if needed
- [ ] Manual test steps are clear

## Handoff Based on Results

After validation, present one of:

**If validation PASSES:**
```
Validation complete for `thoughts/plans/YYYY-MM-DD-plan-name.md`

**Status**: ✅ All criteria met
**Automated checks**: Passing
**Manual verification**: [Status]

---
**Next step**:
/commit
```

**If issues found:**
```
Validation complete for `thoughts/plans/YYYY-MM-DD-plan-name.md`

**Status**: ⚠️ Issues found
**Issues**:
- [Issue 1]
- [Issue 2]

---
**Next step**:
/iterate-plan thoughts/plans/YYYY-MM-DD-plan-name.md
```

Remember: Good validation catches issues before they reach production. Be constructive but thorough in identifying gaps or improvements.
