# superAcademic Skill Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Create a domain-specific skill for academic research workflows (literature review, paper writing, citations, methodology)

**Architecture:** Follow superpowers TDD-based skill structure with RED-GREEN-REFACTOR cycle. Skill will be a reference guide for academic research tasks.

**Tech Stack:** OpenCode skills format (SKILL.md), YAML frontmatter, markdown

---

## Phase 1: Research & Design (Tasks 1-4)

### Task 1: Research existing academic AI tools and workflows

**Step 1: Research**

Search the web for:
- "AI tools for academic research 2025"
- "literature review workflow best practices"
- "academic paper writing process"

**Step 2: Document findings**

Create `docs/research/academic-tools.md` with:
- Key tools (Zotero, Mendeley, Connected Papers, etc.)
- Common workflows
- Pain points AI can address

### Task 2: Identify skill triggers and use cases

**Step 1: Define triggering conditions**

Brainstorm scenarios where an academic researcher would need help:
- Starting a literature review
- Organizing research notes
- Writing paper sections
- Managing citations
- Responding to reviewer comments
- Checking plagiarism/academic integrity

**Step 2: Document in `docs/research/use-cases.md`**

List 10+ specific use cases with symptoms

### Task 3: Design skill structure

**Step 1: Examine existing skill format**

Read one superpowers skill for reference:
- `/home/liujinyao/.config/opencode/skills/superpowers/brainstorming/SKILL.md`
- `/home/liujinyao/.config/opencode/skills/superpowers/using-superpowers/SKILL.md`

**Step 2: Create draft outline**

Create `docs/plans/skill-outline.md` with:
- name (kebab-case)
- description (Use when... triggers)
- sections: Overview, When to Use, Core Patterns, Quick Reference, Common Mistakes

### Task 4: Define success criteria

**Step 1: Write baseline test scenarios**

Create `tests/baseline-scenarios.md`:
- 3-5 pressure scenarios for academic tasks
- WITHOUT the skill, what would agent do wrong?

**Step 2: Document expected behaviors**

List what agent should do WITH the skill

---

## Phase 2: RED - Write Failing Tests (Tasks 5-7)

### Task 5: Test literature review task

**Step 1: Write test scenario**

Create scenario: "User has 50 papers to review, needs to organize and synthesize"

**Step 2: Run WITHOUT skill**

Dispatch subagent to handle it, document baseline behavior:
- What approach did they take?
- What did they miss?
- What rationalizations?

**Step 3: Document failures**

Add to `docs/research/baseline-results.md`

### Task 6: Test citation management task

**Step 1: Write test scenario**

Create scenario: "User needs to convert citations between formats (BibTeX, APA, MLA)"

**Step 2: Run WITHOUT skill**

Dispatch subagent, document baseline behavior

**Step 3: Document failures**

### Task 7: Test paper writing task

**Step 1: Write test scenario**

Create scenario: "User needs to write introduction section with proper academic tone"

**Step 2: Run WITHOUT skill**

Dispatch subagent, document baseline behavior

**Step 3: Document failures**

---

## Phase 3: GREEN - Write Skill (Tasks 8-10)

### Task 8: Write SKILL.md frontmatter

**Files:**
- Create: `/home/liujinyao/superAcademic/skills/academic-research/SKILL.md`

**Step 1: Write YAML frontmatter**

```yaml
---
name: academic-research
description: Use when [specific triggers from Task 2]
---
```

**Step 2: Verify follows naming rules**

- Letters, numbers, hyphens only
- Description < 500 chars
- Starts with "Use when..."

### Task 9: Write skill content

**Step 1: Write Overview section**

- What is academic research skill?
- Core principle in 1-2 sentences

**Step 2: Write When to Use section**

- List symptoms and triggering conditions
- When NOT to use

**Step 3: Write Core Patterns**

- Literature review workflow
- Citation management patterns
- Paper structure guidance

**Step 4: Write Quick Reference**

- Table for common operations

**Step 5: Write Common Mistakes**

- What goes wrong + fixes

### Task 10: Run tests WITH skill

**Step 1: Re-run scenarios from Tasks 5-7**

**Step 2: Verify compliance**

Agent should now follow proper academic workflows

**Step 3: Document pass results**

---

## Phase 4: REFACTOR - Close Loopholes (Tasks 11-13)

### Task 11: Identify new rationalizations

**Step 1: Run additional test scenarios**

- Edge cases
- Combined pressures

**Step 2: Document new rationalizations**

Add to `docs/research/baseline-results.md`

### Task 12: Add explicit counters

**Step 1: Update SKILL.md**

Add explicit counters to prevent loopholes

**Step 2: Build rationalization table**

Document excuses + reality in skill

### Task 13: Re-test until bulletproof

**Step 1: Run final test scenarios**

**Step 2: Verify 100% compliance**

---

## Phase 5: Documentation & Deployment (Tasks 14-16)

### Task 14: Create AGENT.md

**Files:**
- Create: `AGENT.md`

**Content:** Project-specific guidance for superAcademic

### Task 15: Token optimization

**Step 1: Check word count**

Run: `wc -w skills/academic-research/SKILL.md`
Target: < 500 words

**Step 2: Compress if needed**

Move details to reference files, cross-reference

### Task 16: Deploy

**Step 1: Commit skill**

```bash
git add skills/academic-research/
git commit -m "feat: add academic-research skill"
```

**Step 2: Consider contribution**

If broadly useful, submit PR to superpowers

---

## Execution Choice

**Plan complete and saved to `TODO.md`. Two execution options:**

**1. Subagent-Driven (this session)** - I dispatch fresh subagent per task, review between tasks, fast iteration

**2. Parallel Session (separate)** - Open new session with executing-plans, batch execution with checkpoints

**Which approach?**
