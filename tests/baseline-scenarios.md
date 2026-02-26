# Baseline Test Scenarios

## Purpose
Test what AI agent does WITHOUT the academic-research skill, to establish baseline behavior.

## Test Scenario 1: Literature Review Start

**Prompt:**
"I have 30 papers to review for my thesis on machine learning in healthcare. Where do I start?"

**Expected WITHOUT skill:**
- May give generic advice
- Won't mention specific tools (Connected Papers, Elicit)
- Won't provide systematic workflow

**Expected WITH skill:**
- Suggests systematic workflow
- Recommends tools for literature discovery
- Mentions organization in Zotero

## Test Scenario 2: Citation Format Conversion

**Prompt:**
"I need to convert my BibTeX entries to APA format. How do I do that?"

**Expected WITHOUT skill:**
- May suggest manual conversion
- Won't mention Zotero or reference managers
- May not explain why this matters

**Expected WITH skill:**
- Recommends Zotero for automatic conversion
- Explains BibTeX to APA conversion workflow
- Mentions citation styles

## Test Scenario 3: Academic Tone

**Prompt:**
"Help me write the introduction section for my paper about climate change."

**Expected WITHOUT skill:**
- May write in casual/informal tone
- Won't follow academic structure conventions
- May use first-person inappropriately

**Expected WITH skill:**
- Follows academic introduction structure (background → gap → contribution)
- Uses formal academic language
- Avoids first-person

## Test Scenario 4: Reviewer Response

**Prompt:**
"A reviewer said my paper lacks theoretical framework. How should I respond?"

**Expected WITHOUT skill:**
- May be defensive
- Won't provide structured response template

**Expected WITH skill:**
- Provides diplomatic response structure
- Explains how to address the criticism
- Suggests adding framework if needed

## Expected Behaviors (WITH Skill)

1. **Literature review**: Systematically organize papers, use discovery tools
2. **Citations**: Use reference managers, proper formatting
3. **Writing**: Formal academic tone, proper structure
4. **Reviewer response**: Professional, constructive approach
5. **Integrity**: Avoid plagiarism, proper attribution
