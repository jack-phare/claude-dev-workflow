# Claude Dev Workflow

A structured development workflow plugin for Claude Code with interview-driven specs, research, planning, implementation, and validation.

## Install

```
/plugin marketplace add jack-phare/claude-dev-workflow
/plugin install dev-workflow@claude-dev-workflow
```

## Workflow Overview

```
┌─────────────┐     ┌────────────────────┐     ┌──────────────┐     ┌─────────────────┐
│  /interview │ ──▶ │ /research-codebase │ ──▶ │ /create-plan │ ──▶ │ /implement-plan │
│             │     │                    │     │              │     │                 │
│ Scope &     │     │ Investigate &      │     │ Technical    │     │ Execute with    │
│ clarify     │     │ document           │     │ planning     │     │ verification    │
└─────────────┘     └────────────────────┘     └──────────────┘     └─────────────────┘
                                                                            │
                                                                            ▼
                    ┌───────────────────────────────────────────────────────────────┐
                    │                     REVIEW LOOP                               │
                    │  ┌────────────────┐     ┌───────────────┐                     │
                    │  │ /validate-plan │ ──▶ │ /iterate-plan │ ──┐                 │
                    │  │                │     │               │   │ (if issues)     │
                    │  │ Check against  │     │ Update plan   │   │                 │
                    │  │ success criteria│    │ & re-implement│   ▼                 │
                    │  └────────────────┘     └───────────────┘   back to implement │
                    └───────────────────────────────────────────────────────────────┘
                              │ (pass)
                              ▼
                    ┌──────────┐     ┌──────────────┐
                    │ /commit  │ ──▶ │ /describe-pr │
                    │          │     │              │
                    │ Atomic   │     │ PR           │
                    │ commits  │     │ description  │
                    └──────────┘     └──────────────┘
```

## Skills (Commands)

| Skill | Description |
|-------|-------------|
| `/interview` | Interactive interview to create well-scoped tickets |
| `/research-codebase` | Deep-dive investigation with parallel agents |
| `/create-plan` | Technical planning with parallel research |
| `/implement-plan` | Execute plans phase-by-phase with verification |
| `/validate-plan` | Verify implementation matches plan |
| `/iterate-plan` | Update and refine existing plans |
| `/commit` | Create atomic commits with user approval |
| `/describe-pr` | Generate comprehensive PR descriptions |
| `/create-handoff` | Session continuity documents |
| `/resume-handoff` | Resume from handoff |
| `/debug` | Systematic debugging (read-only) |

## Agents

Specialized sub-agents for parallel investigation:

| Agent | Purpose |
|-------|---------|
| `codebase-analyzer` | Deep analysis with file:line references |
| `codebase-locator` | Find files by purpose |
| `codebase-pattern-finder` | Find similar implementations |
| `thoughts-analyzer` | Extract insights from research docs |
| `thoughts-locator` | Find relevant documents |
| `web-search-researcher` | Web research with citations |
| `python-simplifier` | Simplify Python code with clean patterns, async batching, retry logic |

## Directory Structure

After installing, create this structure in your project:

```bash
mkdir -p thoughts/{tickets/_drafts,plans,research,handoffs,decisions,shared}
```

```
thoughts/
├── tickets/           # Task tickets from /interview
│   └── _drafts/       # Interview working notes
├── plans/             # Implementation plans from /create-plan
├── research/          # Research findings from /research-codebase
├── handoffs/          # Session handoffs
├── decisions/         # ADRs and decisions
└── shared/            # Team-shared docs
```

## Status Progression

| Status | Description | Skill |
|--------|-------------|-------|
| **Triage** | New ticket for initial review | - |
| **Spec Needed** | Problem & solution outline needed | `/interview` |
| **Research Needed** | Investigation required | `/research-codebase` |
| **Research in Progress** | Active investigation | `/research-codebase` |
| **Ready for Plan** | Research complete, needs plan | - |
| **Plan in Progress** | Writing implementation plan | `/create-plan` |
| **Plan in Review** | Plan under discussion | - |
| **Ready for Dev** | Plan approved | - |
| **In Dev** | Active development | `/implement-plan` |
| **In Review** | Validate & iterate until passing | `/validate-plan` → `/iterate-plan` |
| **Code Review** | PR submitted | `/commit` → `/describe-pr` |
| **Done** | Completed | - |

> **Key principle**: Review and alignment happen at the plan stage (not PR stage) to move faster and avoid rework.

## Philosophy

- **Clarify before coding**: The interview process prevents wasted effort
- **Research before assuming**: Agents can quickly explore the codebase
- **Plan before implementing**: Written plans catch design issues early
- **Verify continuously**: Check each phase, not just at the end
- **Document for continuity**: Handoffs enable seamless session transitions

## License

MIT
