# UISE 2026 Paper - Progress Tracker

## Project: Accessible Blockly (EAF) Paper for UISE 2026

**Submission Deadline:** 5 days from October 22, 2025
**Format:** Full Paper (8 pages, including references)
**Conference:** 1st International Workshop on User Interface and Experience for Software Engineering

---

## Current Status: 🟡 IN PROGRESS - Awaiting Information

**Phase:** Verification & Fact-Checking
**Next Action:** Author to answer questions in `Citation_Questions.md`

---

## Section Status Overview

| Section | Status | Notes |
|---------|--------|-------|
| **Abstract** | ❌ TODO | Not started |
| **1. Introduction** | 🟡 Draft exists | Needs: citation verification, decision on RQ vs Contributions |
| **2. Related Work** | 🟢 Strong draft | Needs: minor polish, grammar fixes |
| **3. Design Goals** | 🟢 Good draft | Needs: narrative introduction, connection to Related Work |
| **4. EAF Architecture** | ❌ TODO (Rubel) | Waiting for content |
| **5. Accessible Blockly Design** | ❌ TODO | Waiting for content |
| **6. Implementation** | ❌ TODO | Waiting for content |
| **7. Evaluation** | 🟡 Outline only | Need details about 3-expert study |
| **8. Limitations** | ❌ TODO | Need to write |
| **9. Conclusion** | ❌ TODO | Need to write |
| **Acknowledgments** | ❌ TODO | Need funding info |
| **References** | 🟢 Complete | Need to verify all work |

---

## Files Created

✅ **Citation_Questions.md** - Questions for author to verify facts
✅ **Claude_Progress.md** - This tracking file
⏳ **Related_Work.tex** - Waiting for fact verification
⏳ **Design_Goals.tex** - Waiting for fact verification
⏳ **Introduction.tex** - Waiting for decision on structure
⏳ **RESEARCH_TASKS.md** - Needs update for UISE context

---

## Critical Decisions Needed

### Decision 1: RQ-Oriented vs. Contribution-Oriented Introduction
**Current:** Introduction uses Research Questions (RQ1, RQ2, RQ3)
**Alternative:** Use numbered Contributions instead

**Context:**
- UISE 2026 is systems/UI engineering focused
- You have working prototype + 3 expert evaluation
- Contribution-oriented may be better for systems paper

**Options:**
- **Keep RQs:** If you have strong evaluation results to "answer" them
- **Switch to Contributions:** Emphasizes what you built (framework, navigation model, implementation)

**Status:** ⏸️ Waiting for author preference

### Decision 2: Blockly Platform Claims
**Issue:** Paper claims "most popular BBPEs use Blockly" but citation is missing

**Options:**
1. Verify claim and add citation
2. Rephrase to be more specific: "Major platforms like MakeCode and Code.org use Blockly"
3. Remove claim if can't verify

**Status:** ⏸️ Waiting for author to verify facts

### Decision 3: GridWorld Citation
**Issue:** GridWorld mentioned but not cited

**Options:**
1. Add citation if it's a published system
2. Remove if it's minor/unpublished
3. Clarify if it's part of Accessible Blockly

**Status:** ⏸️ Waiting for author input

---

## Key Questions Awaiting Answers

**From Citation_Questions.md:**

### Critical Questions:
1. Which platforms actually use Blockly? (Scratch 3.0, MakeCode, Code.org?)
2. What is GridWorld? Cite or remove?
3. Have you integrated EAF with multiple platforms (for RQ1)?

### Important Questions:
4. Were your 3 experts BVI users or sighted accessibility professionals?
5. Which specific platform(s) did you test EAF with?

### Optional Questions:
6. Should we add WAI-ARIA spec citation?
7. Any recent 2023-2024 papers to include?

---

## Work Completed

### Phase 1: Setup & Planning ✅
- [x] Read existing paper draft
- [x] Understand UISE 2026 context
- [x] Identify evaluation constraints (3 experts, no quantitative data)
- [x] Determine paper format (8-page full paper)
- [x] Create verification checklist

### Phase 2: Fact-Checking (IN PROGRESS) 🟡
- [x] Identify all missing citations
- [x] Identify claims needing verification
- [x] Create Citation_Questions.md
- [ ] **WAITING:** Author to answer questions

### Phase 3: Writing (NEXT) ⏳
- [ ] Create Related_Work.tex
- [ ] Create Design_Goals.tex
- [ ] Create Introduction.tex

---

## Timeline (5 Days Remaining)

### Day 1 (Today - Oct 22):
- ✅ Fact verification questions created
- ⏸️ Waiting for author answers

### Day 2 (Oct 23):
- **Goal:** Complete Introduction, Related Work, Design Goals (these 3 sections)
- Create polished LaTeX files

### Day 3 (Oct 24):
- **Goal:** Help with remaining sections (Architecture, Design, Implementation)
- Depends on Rubel's content

### Day 4 (Oct 25):
- **Goal:** Evaluation section
- Need details about 3-expert study

### Day 5 (Oct 26):
- **Goal:** Final polish, abstract, conclusion
- **Buffer day for reviews/revisions**

---

## Notes & Observations

### Strengths of Current Draft:
- ✅ Related Work is comprehensive and well-cited
- ✅ Design Goals are clear and well-structured
- ✅ Introduction has good flow and motivation
- ✅ References are thorough (17 citations, 2009-2024)

### Areas Needing Attention:
- ⚠️ Missing citations (Blockly platforms, GridWorld)
- ⚠️ Evaluation section very sparse - needs expansion
- ⚠️ Decision needed on RQ vs. Contribution framing
- ⚠️ Several sections marked "TODO" (Architecture, Implementation, etc.)

### Alignment with UISE 2026:
- ✅ **Perfect fit** for "Engineering practices for accessibility (A11y)"
- ✅ Addresses "Cross-platform or cross-device frameworks"
- ✅ Could position as "Open-source tools supporting UI/UX in SE workflows"
- ✅ Demonstrates UI engineering rigor

---

## Communication Log

### Oct 22, 2025 - Initial Discussion:
- Author wants help with 3 sections: Introduction, Related Work, Design Goals
- Paper is for UISE 2026 (NOT UIST as initially thought)
- Prototype is implemented with core functionality
- Tested with 3 experts (need to clarify who they are)
- Full paper format (8 pages)
- 5 days until submission
- Author wants LaTeX/Overleaf format
- Author requests: "Do not write anything without asking first"

### Oct 22, 2025 - Questions Sent:
- Created Citation_Questions.md with all verification questions
- Waiting for author responses

---

## Next Actions

### Immediate (Waiting for Author):
1. ⏸️ Review Citation_Questions.md
2. ⏸️ Provide answers to critical questions
3. ⏸️ Decide on RQ vs. Contribution approach

### Once Author Responds:
1. 📝 Create Related_Work.tex (FIRST - easiest)
2. 📝 Create Design_Goals.tex (SECOND - needs narrative)
3. 📝 Create Introduction.tex (THIRD - needs decision)
4. 🔄 Iterate based on feedback

---

## Questions for Future Sections

### For Evaluation Section (when we get there):
- How many experts? (3 confirmed)
- What were their backgrounds?
- What tasks did they perform?
- How long were sessions?
- What feedback did you collect?
- Any quantitative data at all?
- Did you do WCAG testing?
- Did you test screen reader compatibility yourself?

### For Implementation Section:
- What tech stack? (JavaScript/TypeScript?)
- How does extension mechanism work?
- What ARIA roles did you use?
- Code examples available?

---

## Reminders

- ⏰ **Deadline:** 5 days
- 📄 **Format:** 8 pages including references
- 🎯 **Focus:** Sections 1, 2, 3 first (Introduction, Related Work, Design Goals)
- ✅ **Verify all facts** before writing
- 🔄 **Iterative process** - get author feedback at each step

---

**Status:** 🟡 PAUSED - Waiting for author input on Citation_Questions.md

**Last Updated:** October 22, 2025
**Next Update:** After author provides answers
