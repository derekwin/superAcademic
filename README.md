# superAcademic

A domain-specific skill for AI assistants (OpenCode, Claude Code, Codex) that helps with academic research workflows.

## What is this?

`academic-research` is a skill that helps AI assistants provide better guidance for:
- Literature reviews
- Paper writing
- Citation management
- Responding to reviewer comments

## Installation

### For OpenCode

```bash
cp -r skills/academic-research/ ~/.config/opencode/skills/
```

### For Claude Code

```bash
cp -r skills/academic-research/ ~/.claude/skills/
```

### For Codex

```bash
cp -r skills/academic-research/ ~/.agents/skills/
```

## Usage

The skill activates automatically when working on academic research tasks:

- "Help me write a literature review"
- "How do I convert BibTeX to APA?"
- "Reviewer said my paper lacks theoretical framework"
- "Find related papers to [paper X]"

## Features

- **Literature Review Workflow** - Systematic approach to reviewing papers
- **Citation Management** - Zotero recommendations, format conversion
- **Paper Structure** - Introduction, Methods, Results, Discussion templates
- **Reviewer Response** - Diplomatic response templates

## Quick Start

See [`docs/showcase.md`](docs/showcase.md) for a complete workflow example.

## Files

```
superAcademic/
├── skills/academic-research/SKILL.md   # The skill
├── docs/research/                       # Research findings
├── AGENT.md                            # Project guidance
└── README.md                           # This file
```

## Developing

See `TODO.md` for implementation plan.
