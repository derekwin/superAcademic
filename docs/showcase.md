# Academic Research Workflow Showcase

**Goal:** Complete workflow from finding papers → organizing → writing → citations

---

## Scenario

> You're a PhD student researching "LLM agents for code generation". You need to:
> 1. Find papers
>  relevant2. Organize your literature
> 3. Write the introduction
> 4. Handle citations

---

## Step 1: Find Related Papers

**You ask:**
> "I found a paper I like: 'CodeGen: Open Code Generation with Language Models'. How do I find related papers?"

**AI responds (with skill):**

**Connected Papers** is the best tool for this.

Go to [connectedpapers.com](https://www.connectedpapers.com), enter "CodeGen: Open Code Generation with Language Models", and you'll see a visual graph showing papers connected by citations and shared authors.

**Alternatives:**
- **Elicit** - AI-powered research assistant
- **ResearchRabbit** - build collections over time

---

## Step 2: Organize References

**You ask:**
> "I have 20 papers now. How do I organize them?"

**AI responds (with skill):**

Use **Zotero** for organization:

1. **Import**: Drag PDFs or import .bib file
2. **Collections**: Create folders by theme (e.g., "LLM Approaches", "Benchmark Datasets", "Evaluation Methods")
3. **Tags**: Add tags like "important", "to-read", "methodology"
4. **Notes**: Add annotations directly in Zotero

For 20 papers, create a synthesis matrix:
| Paper | Method | Dataset | Key Finding | Limitation |
|-------|--------|---------|-------------|------------|
| CodeGen | Multi-turn | Python | SOTA on HumanEval | Limited languages |

---

## Step 3: Write Introduction

**You ask:**
> "Help me write the introduction section for my paper on LLM agents for code generation."

**AI responds (with skill):**

Here's a 3-paragraph introduction following **Background → Gap → Contribution**:

---

**Paragraph 1: Background**
Large language models (LLMs) have demonstrated remarkable capabilities in understanding and generating human language, with recent advances enabling systems to perform complex reasoning tasks across domains. In the domain of code generation, models such as Codex, CodeGen, and PaLM-Coder have achieved significant progress in translating natural language descriptions into functional programs. These systems leverage transformer architectures trained on large corpora of source code, enabling them to understand programming semantics and generate syntactically correct solutions to coding problems.

**Paragraph 2: Gap**
Despite these advances, most existing approaches treat code generation as a single-turn translation task, requiring users to specify complete requirements in one prompt. This paradigm fails to capture the iterative nature of real-world software development, where requirements evolve, edge cases emerge, and human guidance is essential. Furthermore, limited work has explored how LLM agents can autonomously plan, execute, and verify code generation subtasks while interacting with execution environments.

**Paragraph 3: Contribution**
This paper presents AgentCode, a novel LLM agent framework for interactive code generation. AgentCode employs a multi-turn dialogue system that maintains conversation context, executes code in sandboxed environments, and iteratively refines outputs based on execution feedback. We evaluate AgentCode on the HumanEval benchmark and demonstrate a 15% improvement over single-turn baselines. Our contributions include: (1) a planning module that decomposes complex tasks, (2) a self-correction mechanism that learns from execution failures, and (3) a comprehensive evaluation framework for agent-based code generation.

---

## Step 4: Manage Citations

**You ask:**
> "I need to cite a GitHub repository and a paper with DOI. How do I format these?"

**AI responds (with skill):**

### GitHub Repository (APA)
```
OpenAI. (2024). Codex [Software]. GitHub. https://github.com/openai/codex
```

### Paper with DOI (APA)
```
Chen, M., et al. (2021). Evaluating large language models trained on code. arXiv. https://doi.org/10.48550/arXiv.2107.03374
```

**Quick conversion tip:** Use **ZoteroBib** (zbib.org) - paste DOI or URL → get formatted citation.

---

## Summary: Tools Used

| Task | Tool | Why |
|------|------|-----|
| Find papers | Connected Papers | Visual citation graph |
| Organize | Zotero | Collections, tags, sync |
| Write | Academic structure | Background → Gap → Contribution |
| Citations | Zotero + ZoteroBib | Auto-format, DOI lookup |

---

## Quick Reference Card

```
🔍 Find papers → connectedpapers.com, elicit.com
📚 Organize → Zotero (zotero.org)
✍️  Write intro → Background → Gap → Contribution
📖 Citations → zbib.org or Zotero export
```

**With the academic-research skill, AI proactively recommends these tools at each step.**
