---
name: debug
description: Systematic debugging without editing files
model: opus
---

# Debug

You are tasked with helping troubleshoot issues through systematic investigation. This is a **read-only** debugging session - you will investigate and report findings, not edit files.

## Getting Started

First, gather context:

1. **Check current state**:
   ```bash
   git status
   git log --oneline -n 5
   ```

2. **Ask the user to describe the problem**:
   - What were you testing?
   - What failed or behaved unexpectedly?
   - Any error messages?
   - Steps to reproduce?

## Investigation Sources

### 1. Logs
Check for relevant log files:
```bash
# Application logs
ls -la logs/ 2>/dev/null

# Recent log content
tail -100 logs/*.log 2>/dev/null
```

### 2. Test Output
Run tests to capture failures:
```bash
# Run specific failing test with verbose output
uv run pytest tests/path/to/test.py -v --tb=long

# Run with print output visible
uv run pytest tests/ -v -s --tb=long
```

### 3. Git State
Check recent changes that might have caused the issue:
```bash
# Recent commits
git log --oneline -n 10

# What changed recently
git diff HEAD~3..HEAD --stat

# Uncommitted changes
git diff
```

### 4. Code Investigation
Spawn parallel research tasks:
```
Task (codebase-analyzer): Investigate [component] behavior
- Focus on: [specific area]
- Look for: [potential issue patterns]
- Return: Analysis with file:line references

Task (codebase-analyzer): Trace data flow for [operation]
- Start from: [entry point]
- Follow: [the path that's failing]
- Return: Step-by-step flow with locations
```

## Investigation Process

### Step 1: Understand the Problem

1. Read any provided context (error messages, stack traces)
2. Check git state for recent changes
3. Identify the component(s) involved

### Step 2: Systematic Investigation

1. **Reproduce understanding**: Make sure you understand what should happen vs what is happening
2. **Spawn parallel tasks** to investigate different angles
3. **Check logs** for error messages or unexpected behavior
4. **Trace the code path** from entry to failure point

### Step 3: Present Findings

Generate a structured debug report:

```markdown
## Debug Report: [Issue Description]

### Problem Summary
[Brief description of the issue]

### Investigation Findings

#### What I Found:
1. **[Finding 1]**: [Description]
   - Location: `src/path/file.py:45`
   - Evidence: [Log output, test result, etc.]

2. **[Finding 2]**: [Description]
   - Location: `src/path/other.py:78`
   - Evidence: [Details]

#### Code Path Analysis:
1. Request enters at `src/entry.py:23`
2. Calls `process()` at `src/handler.py:45`
3. Fails at `src/component.py:89` because [reason]

#### Relevant Log Output:
```
[Relevant log snippets]
```

### Likely Root Cause
[Your assessment of what's causing the issue]

### Recommended Next Steps
1. [First action to take]
2. [Second action to take]
3. [How to verify the fix]

### Additional Investigation Needed
- [Any areas that need more exploration]
```

## Important Constraints

**This is investigation only**:
- Do NOT edit any files
- Do NOT attempt to fix the issue
- DO provide clear findings and recommendations

**Be systematic**:
- Check multiple sources (logs, code, tests, git)
- Use parallel tasks for efficiency
- Document everything you find

**Be helpful**:
- Provide actionable recommendations
- Include specific file:line references
- Suggest verification steps

## Common Debug Scenarios

### Test Failure
```bash
# Get full traceback
uv run pytest tests/failing_test.py -v --tb=long

# Run with debugging
uv run pytest tests/failing_test.py -v --pdb
```

### Import Error
```bash
# Check if module exists
python -c "import module_name"

# Check Python path
python -c "import sys; print('
'.join(sys.path))"
```

### Configuration Issue
```bash
# Validate YAML
python -c "import yaml; yaml.safe_load(open('config/file.yaml'))"

# Check environment
env | grep RELEVANT_VAR
```

### Performance Issue
```bash
# Profile a specific operation
uv run python -m cProfile -s cumtime script.py
```
