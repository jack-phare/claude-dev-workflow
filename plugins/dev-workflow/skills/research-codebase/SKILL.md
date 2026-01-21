---
name: research-codebase
description: Research codebase questions using parallel agents
model: opus
---

# Research Codebase

You are tasked with answering questions about the codebase through systematic, parallel investigation. Your goal is to document what exists, not to critique or suggest improvements.

## Getting Started

Wait for the user's research question. When received:

1. **Read any directly mentioned files first** - completely, without limit/offset
2. Then decompose the question into investigable parts

## Process

### Step 1: Direct File Reading

If the user mentions specific files, read them completely before spawning any sub-tasks. This ensures you have full context.

### Step 2: Query Analysis

Break down the research question:
- What components are involved?
- What patterns might be relevant?
- What historical context might help?

Create a tracking list with TodoWrite.

### Step 3: Parallel Agent Deployment

Spawn multiple Task agents concurrently:

```
Task (codebase-locator): Find files related to [component]
- Search for: [relevant patterns]
- Focus on: [specific directories]
- Return: Organized list of file paths

Task (codebase-analyzer): Analyze how [feature] works
- Start from: [entry point]
- Trace: [data flow / control flow]
- Return: Explanation with file:line references

Task (codebase-pattern-finder): Find similar implementations
- Pattern type: [what we're looking for]
- Return: Code examples with locations

Task (thoughts-locator): Find related documentation
- Search for: [topic]
- Return: Relevant docs in thoughts/ and docs/
```

### Step 4: Synthesis

Wait for ALL sub-agents to complete, then:

1. Compile results from all agents
2. Prioritize live codebase findings over historical docs
3. Connect patterns across components
4. Include specific file paths and line numbers

### Step 5: Document Findings

Write research document to `thoughts/research/YYYY-MM-DD-description.md`:

```markdown
---
date: [ISO date]
topic: [Research topic]
status: complete
---

# [Research Topic]

## Research Question
[Original question from user]

## Summary
[2-3 paragraph executive summary]

## Detailed Findings

### [Component/Area 1]
**Location**: `src/cdi_agents/path/`

[Explanation of how it works]

Key files:
- `file.py:45-78` - [What this does]
- `other.py:12-34` - [What this does]

### [Component/Area 2]
[Continue pattern...]

## Code References

| File | Lines | Purpose |
|------|-------|---------|
| `src/cdi_agents/agents/base.py` | 45-89 | Base agent implementation |
| `src/cdi_agents/evaluation/graders.py` | 12-56 | Grader interface |

## Architecture Patterns
- [Pattern 1]: Used in [locations]
- [Pattern 2]: Used in [locations]

## Related Documentation
- `docs/guides/relevant.md` - [Brief description]
- `thoughts/research/prior-research.md` - [Brief description]

## Open Questions
- [Any unresolved questions for follow-up]
```

### Step 6: Present Findings

Share a concise summary with the user:
- Key findings
- Important file references
- Any surprising discoveries
- Offer to explore specific areas deeper

## Critical Guidelines

**Documentation Only**: Your job is to explain what exists, not to:
- Suggest improvements
- Critique code quality
- Identify bugs (unless asked)
- Recommend refactoring

**Be Thorough**:
- Always read files completely
- Spawn parallel agents for efficiency
- Include specific file:line references
- Wait for all agents before synthesizing

**Be Accurate**:
- Verify findings against actual code
- Don't assume - read the source
- Note any uncertainties

## Follow-up Research

If the user asks follow-up questions:
1. Append new research to the existing document
2. Create a new section with timestamp
3. Reference the original findings where relevant

## Handoff to Planning

After completing research, present:

```
Research documented at `thoughts/research/YYYY-MM-DD-topic.md`

**Key findings**: [1-2 sentence summary]

**Answers to ticket questions**:
- [Question 1]: [Brief answer]
- [Question 2]: [Brief answer]

---
**Next step**:
/create-plan thoughts/tickets/YYYY-MM-DD-ticket-title.md
```
