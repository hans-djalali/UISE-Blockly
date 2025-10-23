# Citations & Facts to Verify - UISE 2026 Paper

## Purpose
This document lists ALL statements in your drafts that need citations or factual verification BEFORE I write the polished versions.

---

## INTRODUCTION Section - Missing Citations/Verifications

### Paragraph 2 (Blockly ecosystem claim)
**Current text:** "Since most of the popular BBPEs used in classrooms are built on the Google Blockly library, making Blockly accessible will make all Blockly-based BBPEs accessible~\cite{}."

**Issues:**
- Empty citation
- Need to verify which platforms ACTUALLY use Blockly

**QUESTION FOR YOU:**
1. Does **Scratch 3.0** use Blockly? (Or does it use its own library?)
2. Does **Microsoft MakeCode** use Blockly? (You mentioned it earlier)
3. Does **Code.org** use Blockly?
4. Any other major educational platforms that use Blockly?

**Possible citation:**
- If you can't find a peer-reviewed paper, we can cite Blockly's official website or documentation listing platforms
- Alternative: Rephrase to be more specific: "Major BBPEs such as MakeCode and Code.org are built on Blockly..."

---

### Paragraph 3 (Prior work mentions)
**Current text:** "While promising prototypes such as Accessible Blockly and GridWorld have shown potential..."

**Issues:**
- **GridWorld** is mentioned but NOT cited
- Is this the same as the Accessible Blockly GridWorld demo, or a separate project?

**QUESTION FOR YOU:**
1. What is GridWorld? Is it:
   - Part of Accessible Blockly project?
   - A separate system?
   - Should we cite it or remove it?

**Note:** If it's minor or not peer-reviewed, we might remove it to save space.

---

## RELATED WORK Section - Verification Needed

### Good news: Most citations are present!
Your Related Work section has citations for most claims. A few checks needed:

**Paragraph 1:**
**Current:** "Das et al.~\cite{das2021accessible} an accessible BBPE..."
- **Grammar issue:** Missing "proposed" or "developed"
- **Citation OK:** Already cited

**Paragraph 1:**
**Current:** "Moumita et al.~\cite{tabassum2024accessible} took similar approach..."
- **Grammar issue:** Missing "a" before "similar"
- **Citation OK:** Already cited

---

## DESIGN GOALS Section - Questions

### No missing citations, but need clarification:

**QUESTION FOR YOU:**
1. The 5 design goals (Structured Navigation, Fully Accessible Editing, etc.) - are these YOUR design goals for EAF, OR are they synthesized from prior literature?
   - If YOUR goals: Keep as is
   - If from literature: Should cite source

2. WAI-ARIA mention in "Non-visual Output" - should we cite WAI-ARIA spec?
   - Add: `\cite{wai-aria-spec}` or similar?

---

## GENERAL QUESTIONS FOR ALL SECTIONS

### About your implementation:
**QUESTION FOR YOU:**
1. You said you tested with "3 experts" - were these:
   - Accessibility experts (sighted)?
   - BVI users?
   - Mixed?

2. Did you test EAF with any specific Blockly platforms? (e.g., integrated with MakeCode, Code.org, or vanilla Blockly?)
   - This affects claims in Introduction about "seamless integration"

3. RQ1 asks "Can EAF be seamlessly integrated..." - have you actually integrated it with multiple platforms, or is this a design goal?

---

## FACT CHECKING NEEDED

### Verify these factual claims:

1. **Introduction, Para 1:** CSForAll initiative - citation is correct (`santo2019equity`)
   - ✅ Verified in your references

2. **Related Work:** All the projects mentioned (Accessible Blockly, Blocks4All, OctoStudio, Quorum Blocks)
   - ✅ All have citations in your references

3. **Design Goals:** WAI-ARIA, NVDA, JAWS, VoiceOver mentioned
   - Standard screen readers, no citation needed (common knowledge)
   - BUT: If you want to cite WAI-ARIA spec, I can add it

---

## RECOMMENDATIONS FOR CITATIONS

### High Priority - Need BEFORE writing:
1. ✅ **Blockly platforms claim** - Verify which use Blockly, or rephrase
2. ✅ **GridWorld** - Clarify what this is, cite or remove

### Medium Priority - Would strengthen paper:
3. **WAI-ARIA specification** - Add official W3C spec citation
4. **Blockly official** - If claiming "most platforms use Blockly," cite Blockly website/documentation

### Low Priority - Optional:
5. **Recent papers** - You mentioned conferences prefer recent papers. Your references span 2009-2024. Should we look for more 2023-2024 papers?

---

## ACTION ITEMS FOR YOU

**Please answer these questions so I can proceed with confidence:**

### Critical (need before writing):
- [ ] Which platforms actually use Blockly? (Scratch 3.0, MakeCode, Code.org?)
- [ ] What is GridWorld? Should we cite it or remove it?
- [ ] Have you actually integrated EAF with multiple platforms, or is RQ1 about feasibility?

### Important (affects framing):
- [ ] Were your 3 experts BVI users or sighted accessibility professionals?
- [ ] Did you test integration with specific platforms (which ones)?

### Optional (would improve):
- [ ] Should we add WAI-ARIA spec citation?
- [ ] Any recent 2023-2024 papers we should include?

---

## NEXT STEPS

Once you answer these questions, I will:
1. ✅ Create **Related_Work.tex** with verified facts
2. ✅ Create **Design_Goals.tex** with proper connections to literature
3. ✅ Create **Introduction.tex** with all citations filled in
4. ✅ Create **Claude_Progress.md** to track our work

**Please review this file and provide answers to the questions marked above!**

---

## Status: ⏸️ WAITING FOR YOUR INPUT

Last updated: 2025-10-22
