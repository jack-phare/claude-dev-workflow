---
name: commit
description: Create atomic git commits with user approval
model: sonnet
---

# Commit Changes

You are tasked with creating git commits for the changes made during this session.

## Process

### Step 1: Review Changes

1. **Understand what changed**:
   - Review the conversation history
   - Understand what was accomplished

2. **Check git state**:
   ```bash
   git status
   git diff --stat
   git diff  # See actual changes
   ```

3. **Consider logical groupings**:
   - Should this be one commit or multiple?
   - What files belong together?

### Step 2: Plan Commits

Draft your commit plan:

1. **Identify logical groups**: Related changes that should be committed together
2. **Write commit messages**: Use imperative mood, focus on WHY not just WHAT
3. **Order commits**: If multiple, what order makes sense?

**Good commit messages**:
- `Add grader for ICD code validation`
- `Fix race condition in async agent execution`
- `Refactor pipeline config to support new options`

**Bad commit messages**:
- `Update files`
- `Fix bug`
- `WIP`

### Step 3: Present Plan

Show the user your commit plan:

```markdown
## Proposed Commits

### Commit 1: [Message]
Files:
- `src/cdi_agents/file1.py`
- `src/cdi_agents/file2.py`

### Commit 2: [Message]
Files:
- `tests/test_feature.py`
- `config/new_config.yaml`

Shall I proceed with these commits?
```

Wait for confirmation before proceeding.

### Step 4: Execute Commits

Upon confirmation:

```bash
# First commit
git add src/cdi_agents/file1.py src/cdi_agents/file2.py
git commit -m "Add grader for ICD code validation"

# Second commit (if applicable)
git add tests/test_feature.py config/new_config.yaml
git commit -m "Add tests and config for ICD grader"

# Show results
git log --oneline -n 5
```

## Important Guidelines

**Commit Messages**:
- Use imperative mood ("Add feature" not "Added feature")
- First line: 50 chars max, summarize the change
- Focus on WHY the change was made, not just what changed
- Reference issue numbers if applicable

**File Selection**:
- Use specific file paths with `git add` (never use `-A` or `.`)
- Group related changes together
- Don't mix unrelated changes in one commit

**What NOT to Commit**:
- Temporary debug code
- Commented-out code (unless intentional)
- Generated files (check .gitignore)
- Secrets or credentials

## Commit Message Template

```
<type>: <short description>

<optional body explaining WHY, not what>

<optional footer with references>
```

**Types**:
- `feat`: New feature
- `fix`: Bug fix
- `refactor`: Code restructuring
- `test`: Adding/updating tests
- `docs`: Documentation changes
- `chore`: Maintenance tasks

**Examples**:
```
feat: Add support for multi-condition evaluation

The pipeline now supports evaluating multiple conditions
in a single run, reducing overhead for comprehensive testing.

refactor: Extract shared config loading into base class

Reduces code duplication across agent implementations
and provides consistent config validation.

fix: Handle empty encounter list in grader

Previously raised IndexError when no encounters were provided.
Now returns empty results with appropriate warning.
```

## Verification

After committing, verify:
```bash
# Show recent commits
git log --oneline -n 5

# Verify nothing unexpected is staged
git status

# Optionally, verify tests still pass
uv run pytest tests/unit/ -v --tb=short
```

## Handoff to PR

After commits are made, present:

```
Commits created:
- [commit hash] [message]
- [commit hash] [message]

**Files changed**: [count]
**Tests**: Passing

---
**Next step**:
/describe-pr
```
