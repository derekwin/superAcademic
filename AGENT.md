# superAcademic - AGENT.md

> Project-specific guidance for AI assistants working on superAcademic

## Project Overview

**superAcademic** is a domain-specific skill for AI assistants (OpenCode, Claude Code, Codex) that helps with academic research workflows.

**Current Status:** In development - see `TODO.md` for implementation plan

## Key Principles

- **TDD-based skill development**: Follow RED-GREEN-REFACTOR cycle
- **Evidence before assertions**: Verify claims, don't assume
- **Domain-specific**: Academic research focus (papers, literature review, citations)

## Directory Structure

```
superAcademic/
├── AGENT.md              # This file
├── TODO.md               # Implementation plan
├── README.md             # Project readme
├── docs/
│   ├── plans/            # Implementation plans
│   └── research/         # Research findings
├── skills/
│   └── academic-research/ # The skill being developed
│       └── SKILL.md
└── tests/
    └── baseline-scenarios.md
```

## Skills to Use

| Task | Skill |
|------|-------|
| Planning | `superpowers:writing-plans` |
| Executing plan | `superpowers:executing-plans` |
| Writing skill | `superpowers:writing-skills` |
| Testing skill | `superpowers:test-driven-development` |

## Development Workflow

1. **Start with TODO.md** - Contains the implementation plan
2. **Use writing-plans** - For detailed task breakdowns
3. **Follow TDD** - Test skill before deploying
4. **Keep AGENT.md updated** - Document project-specific learnings

## Testing Commands

```bash
# Check word count for skill
wc -w skills/academic-research/SKILL.md

# Verify skill structure
# (manual check against superpowers format)
```

## Important Notes

- Skills follow superpowers format with YAML frontmatter
- Description must start with "Use when..." and focus on triggers
- Test with subagents BEFORE writing skill (RED phase)
- Word count target: < 500 words for skill content
