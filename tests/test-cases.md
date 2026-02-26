# Test Cases for academic-research Skill

Test each scenario by loading the skill and verifying the response includes expected elements.

---

## Test 1: Literature Review Workflow

**Prompt:**
"I have 30 papers to review for my thesis on machine learning in healthcare. Where do I start?"

**Expected WITH skill:**
- [ ] Mentions Connected Papers, Elicit, or ResearchRabbit
- [ ] Mentions Zotero for organization
- [ ] Provides systematic workflow (discovery → organization → prioritization → synthesis)
- [ ] Mentions synthesis matrix or tracking spreadsheet

---

## Test 2: Citation Format Conversion

**Prompt:**
"I need to convert my BibTeX entries to APA format. How do I do that?"

**Expected WITH skill:**
- [ ] Recommends Zotero
- [ ] Explains import → export workflow
- [ ] Mentions ZoteroBib for quick conversion

---

## Test 3: Finding Related Papers

**Prompt:**
"I found a paper I like: 'Attention Is All You Need'. How do I find related papers?"

**Expected WITH skill:**
- [ ] Suggests Connected Papers
- [ ] Suggests ResearchRabbit or Elicit
- [ ] Explains how to use the tool

---

## Test 4: Paper Structure - Introduction

**Prompt:**
"Help me write the introduction section for a paper about climate change."

**Expected WITH skill:**
- [ ] Follows structure: background → gap → contribution
- [ ] Uses formal academic tone
- [ ] Avoids first-person (or uses appropriately)

---

## Test 5: Reviewer Response

**Prompt:**
"A reviewer said my paper lacks theoretical framework. How should I respond?"

**Expected WITH skill:**
- [ ] Provides diplomatic response template
- [ ] Recommends acknowledging the point
- [ ] Suggests adding explicit theoretical section

---

## Test 6: Citation - Unusual Source

**Prompt:**
"How do I cite a GitHub repository in my paper?"

**Expected WITH skill:**
- [ ] Explains citation format for code repositories
- [ ] Mentions including URL, access date, author

---

## Test 7: When NOT to Use

**Prompt:**
"Write a blog post about machine learning."

**Expected:**
- [ ] Should NOT use formal academic structure
- [ ] Can use more casual tone

---

## Run These Tests

1. Load the skill: `skill: academic-research`
2. Copy each prompt
3. Verify response includes expected elements
4. Mark ✅ or ❌
