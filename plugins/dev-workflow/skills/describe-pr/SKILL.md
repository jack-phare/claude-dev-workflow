---
name: describe-pr
description: Generate comprehensive PR descriptions
model: sonnet
---

# Generate PR Description

You are tasked with generating a comprehensive pull request description.

## Process

### Step 1: Identify the PR

1. **Check if current branch has a PR**:
   ```bash
   gh pr view --json url,number,title,state 2>/dev/null
   ```

2. **If no PR exists**, list open PRs:
   ```bash
   gh pr list --limit 10 --json number,title,headRefName,author
   ```

3. **Ask user which PR** if needed, or confirm the current one

### Step 2: Gather Information

```bash
# Get the full diff
gh pr diff [number]

# Get commit history
gh pr view [number] --json commits

# Get base branch info
gh pr view [number] --json baseRefName

# Get PR metadata
gh pr view [number] --json url,title,number,state
```

### Step 3: Analyze Changes

Think deeply about:
- **Purpose**: What problem does this solve?
- **Scope**: What's included and excluded?
- **Impact**: User-facing changes vs internal improvements
- **Risk**: Breaking changes, migration needs
- **Testing**: How was this verified?

### Step 4: Run Verification

Execute verification commands and note results:
```bash
# Run tests
uv run pytest tests/ -v

# Check linting
uv run ruff check src/

# Type checking
uv run ty check src/
```

### Step 5: Generate Description

Create the PR description following this template:

```markdown
## Summary

[2-3 sentences describing what this PR does and why]

## Changes

### [Category 1, e.g., "Core Changes"]
- [Change 1 with brief explanation]
- [Change 2 with brief explanation]

### [Category 2, e.g., "Tests"]
- [Test additions/changes]

### [Category 3, e.g., "Configuration"]
- [Config changes if any]

## Testing

### Automated
- [x] Unit tests pass: `uv run pytest tests/unit/`
- [x] Linting passes: `uv run ruff check src/`
- [ ] Integration tests: `uv run pytest tests/integration/` (if applicable)

### Manual Testing
- [ ] [Manual verification step 1]
- [ ] [Manual verification step 2]

## Impact

**User-facing changes**: [Yes/No - describe if yes]

**Breaking changes**: [Yes/No - describe if yes]

**Migration needed**: [Yes/No - describe if yes]

## Related

- Closes #[issue number] (if applicable)
- Related to #[PR number] (if applicable)
- Plan: `thoughts/plans/[plan-name].md` (if applicable)

## Screenshots

[If UI changes, include before/after screenshots]

---

**Checklist**:
- [ ] Tests added/updated
- [ ] Documentation updated (if needed)
- [ ] No secrets or credentials included
```

### Step 6: Save and Update PR

1. **Save locally**:
   ```bash
   mkdir -p thoughts/prs
   # Write to thoughts/prs/{number}_description.md
   ```

2. **Update the PR**:
   ```bash
   gh pr edit [number] --body-file thoughts/prs/[number]_description.md
   ```

3. **Confirm success** and remind user of any manual testing needed

## Guidelines

**Be thorough but scannable**:
- Use clear headings
- Bullet points over paragraphs
- Highlight important information

**Focus on WHY**:
- Not just what changed, but why it matters
- What problem does this solve?
- What's the user impact?

**Be honest about testing**:
- Mark checkboxes accurately
- Note what couldn't be automated
- Be clear about manual testing needs

**Handle multi-component PRs**:
- Organize by component/category
- Make dependencies clear
- Note order of review if relevant

## Verification Status Meanings

- `[x]` - Verified, passed
- `[ ]` - Not yet verified / needs manual testing
- `[!]` - Verified, failed (include details)

## Common Sections by PR Type

**Feature PR**:
- Summary, Changes, Testing, User Impact

**Bug Fix PR**:
- Problem, Root Cause, Solution, Testing, Regression Risk

**Refactor PR**:
- Motivation, Changes, Testing, No Behavior Change Verification

**Documentation PR**:
- Summary, Changes, Preview Link (if applicable)

## Workflow Complete

After PR is created/updated, present:

```
PR ready for review: [PR URL]

**Title**: [PR title]
**Changes**: [X files changed]
**Status**: Ready for review

---
**Workflow complete!**

Optional next steps:
- Wait for CI checks to pass
- Request reviewers
- Address review feedback

If changes needed after review:
/implement-plan thoughts/plans/YYYY-MM-DD-plan-name.md
```
