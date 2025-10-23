# Accessible Blockly Research Project - Task List

## Project Overview
**Title:** Designing an Accessible Blockly: An Extension-Based Accessibility Framework (EAF) for Structured Navigation and Editing

**Conference:** CHI2026

**Format:** Full Paper (8-10 pages)

**Status:** Prototype implemented, evaluation in progress

**Authors:**
- Rubel Hassan Mollik (RubelHassanMollik@my.unt.edu)
- TODO: Second author information needed
- Stephanie Ludi (Stephanie.Ludi@unt.edu)

**Institution:** University of North Texas, Denton, Texas, USA

---

## Research Summary

### Motivation
Making Google Blockly accessible for blind and visually impaired (BVI) learners to enable participation in K-12 computer science education. Since most popular block-based programming environments (BBPEs) are built on Google Blockly, making it accessible will make all Blockly-based BBPEs accessible.

### Key Problem
Current BBPEs are inaccessible to BVI learners due to:
- Over-reliance on visual elements and animations
- Drag-and-drop operations requiring mouse interaction
- Lack of screen reader compatibility
- Existing solutions modify core Blockly codebase (limiting interoperability)
- Previous prototypes have limited editing capabilities and screen reader conflicts

### Proposed Solution
An Extension-Based Accessibility Framework (EAF) that:
- Integrates seamlessly without modifying core Blockly codebase
- Provides structured navigation and editing
- Ensures screen reader compatibility (JAWS, VoiceOver, NVDA)
- Maintains universal design principles (doesn't degrade sighted user experience)

---

## Research Questions

1. **RQ1:** Can the Extension-Based Accessibility Framework (EAF) be seamlessly integrated into heterogeneous Blockly-based platforms without disrupting existing system behavior?

2. **RQ2:** Does the Accessible Blockly design establish a predictable structural navigation and editing model for keyboard-only and screen-reader use?

3. **RQ3:** Do expert accessibility heuristics and technical tests confirm keyboard-only operability and screen-reader compatibility (JAWS, VoiceOver, NVDA) for the EAF-enabled Blockly environments?

---

## Design Goals

### 1. Structured Navigation
- Enable efficient traversal with minimal distraction
- Align navigation with mental models of program structure and block hierarchy
- Make all blocks and workspace elements keyboard-accessible

### 2. Fully Accessible Editing
- Provide same level of accessibility for all mouse-based drag-and-drop operations
- Adopt "select first, then edit" interaction pattern
- Reduce cognitive load and minimize risk of unintended modifications

### 3. Enhanced Code Comprehension
- Implement stack labeling and block numbering
- Provide contextual information about block position and nesting relationships
- Include navigational assistance features for program structure understanding

### 4. Universal Design Principles
- Maintain parity between sighted and visually impaired learners
- Avoid modifications to existing BBPE behavior for sighted users
- Integrate accessibility features seamlessly

### 5. Non-visual Output
- Convey all visual information through system screen readers
- Support refreshable braille displays
- Adhere to WAI-ARIA roles, states, and live-region policies
- Eliminate redundant announcements and minimize feedback latency

---

## Core Design Guidelines

### 1. Seamless Integration
- Integrate through extension-based architecture
- Apply atop public Blockly release
- Ensure stability by avoiding library modifications

### 2. Screen Reader Compatibility
- Follow WAI-ARIA guidelines
- Provide audio feedback
- Ensure compatibility with NVDA, VoiceOver, and JAWS

### 3. Configurable System
- Keyboard shortcut remapping
- Screen reader verbosity adjustment
- Color scheme selection for low-vision users
- Enable/disable keyboard navigation

### 4. Multimodal Input Support
- Support both mouse/pointing devices and keyboard
- Provide equivalency across input modalities
- Allow users to choose preferred input method

---

## REVISED PAPER STRUCTURE (8-10 pages)

**Current structure is too condensed for a full CHI paper. The recommended structure better separates concerns and provides clearer narrative flow.**

### Recommended Section Structure

```
1. Introduction (1.5 pages)
2. Related Work (1.5 pages)
3. Design Goals & Requirements (1 page)
4. The Extension-Based Accessibility Framework (2 pages)
5. Interaction Design (1.5 pages)
6. Implementation (1.5 pages)
7. Evaluation (2 pages)
8. Discussion (1 page)
9. Conclusion and Future Work (0.5 pages)
```

### Key Changes from Current Structure

**What's Different:**

| Old (Current PDF) | New (Recommended) | Why? |
|------------------|-------------------|------|
| Section 3: Design (all-in-one) | Sections 3, 4, 5, 6 (separated) | Clearer separation of design rationale, architecture, interaction, and implementation |
| No explicit Contributions in Intro | Section 1.4: Contributions | Required for CHI papers - tells reviewers what to evaluate |
| Section 3.1: EAF Architecture | Section 4: Framework (entire section) | Main contribution deserves 2 full pages with architecture, integration mechanism, and examples |
| Section 3.2: Navigation Model | Section 5: Interaction Design | Interaction design needs more depth - navigation + editing + audio feedback |
| Section 3.3: Screen Reader Compat | Section 6: Implementation | Technical implementation details separate from design concepts |
| Section 4: Evaluation (no structure) | Section 7: Evaluation (5 subsections) | Need clear methodology + results for each RQ |
| ❌ No Discussion section | Section 8: Discussion | Critical for CHI - interpret findings, discuss limitations, implications |

**New Sections:**
- **Section 3:** Design Goals & Requirements (frames the solution)
- **Section 8:** Discussion (interprets results and discusses implications)
- **Section 1.4:** Explicit contributions statement

**Expanded Sections:**
- **Section 4:** Framework gets 2 full pages (was 1 subsection)
- **Section 5:** Interaction Design gets 1.5 pages (was 1 subsection)
- **Section 6:** Implementation gets 1.5 pages (was 1 subsection)
- **Section 7:** Evaluation gets 2 pages with structured subsections (was vague 1 section)

---

## TODO Items (Priority Order by Section)

### 🎯 PRIORITY SUMMARY

**CRITICAL (Must Have for Submission):**
1. ✅ **Section 1.4:** Contributions statement (NEW)
2. ✅ **Sections 4, 5, 6:** Technical content (Architecture, Interaction Design, Implementation) - Core of the paper
3. ✅ **Section 7:** Evaluation with results for all 3 RQs
4. ✅ **Section 8:** Discussion with limitations (NEW)
5. ✅ **Abstract:** Complete summary once content is done
6. ✅ **Figures:** Architecture diagram, navigation model, keyboard shortcuts table, evaluation results

**HIGH PRIORITY:**
7. Section 3: Design Goals expanded from current page 2 content
8. Section 2: Related Work expanded with better synthesis
9. Section 1: Introduction expanded with motivation and contributions
10. Concrete examples throughout (navigation walkthrough, editing walkthrough, audio feedback examples)

**MEDIUM PRIORITY:**
11. Section 9: Conclusion and Future Work
12. Code snippets where applicable
13. Comparison table with related work
14. Front matter (CCS Concepts, Keywords, ACM Reference)

**LOW PRIORITY:**
15. Second author information
16. Acknowledgments
17. References verification

---

### Pre-Paper Tasks

#### Complete Author Information
- [ ] Add second author's name and email
- [ ] Verify all author affiliations

#### Front Matter
- [ ] Write comprehensive abstract summarizing:
  - Problem statement (1-2 sentences)
  - Proposed EAF solution (2-3 sentences)
  - Key contributions (1-2 sentences)
  - Evaluation approach (1 sentence)
  - Main findings (1-2 sentences)
  - Impact on BVI learners and CS education (1 sentence)
- [ ] Replace placeholder CCS Concepts with appropriate ACM CCS terms
- [ ] Generate correct keywords (5-7 keywords):
  - Accessibility
  - Block-based programming
  - Visual impairment
  - Screen readers
  - Keyboard navigation
  - Computer science education
  - Educational technology
- [ ] Update ACM Reference Format:
  - Conference title from rights confirmation email
  - Conference acronym
  - DOI information
  - Publication year (2026?)

---

### Section 1: Introduction (Target: 1.5 pages)

#### 1.1 Motivation & Background
- [ ] Describe CS for All initiative and rise of block-based programming
- [ ] Explain prevalence of Blockly in educational BBPEs
- [ ] Establish importance of accessibility for BVI learners

#### 1.2 Problem Statement
- [ ] Detail accessibility barriers in current BBPEs
- [ ] Explain limitations of existing approaches (modifications to core codebase)
- [ ] Identify gaps: limited editing, screen reader conflicts, lack of interoperability

#### 1.3 Research Questions
- [ ] Clearly state RQ1, RQ2, RQ3 (already defined)
- [ ] Briefly explain rationale for each question

#### 1.4 Contributions ⭐ NEW
- [ ] **Write explicit contributions list**, for example:
  1. "We present EAF, a novel extension-based accessibility framework that integrates with Blockly without modifying the core codebase, enabling seamless deployment across heterogeneous Blockly-based platforms."
  2. "We introduce a structured navigation and editing model that aligns with program structure mental models, incorporating stack labeling, block numbering, and context-aware audio feedback."
  3. "We demonstrate through expert evaluation and technical testing that EAF-enabled Blockly environments achieve keyboard-only operability and screen reader compatibility across NVDA, JAWS, and VoiceOver."

#### 1.5 Paper Organization
- [ ] Brief paragraph outlining paper structure (optional but helpful)

---

### Section 2: Related Work (Target: 1.5 pages)

#### 2.1 Block-Based Programming Accessibility
- [ ] Expand on existing BBPEs (Scratch, MakeCode, Code.org)
- [ ] Discuss accessibility challenges specific to visual programming

#### 2.2 Blockly Accessibility Attempts
- [ ] Detail Google's text-based Blockly
- [ ] Discuss Accessible Blockly project (Mountapmbeme et al.)
- [ ] Explain Google's experimental keyboard navigation
- [ ] Cover other Blockly modification approaches (Das et al., Moumita et al.)

#### 2.3 Alternative Accessible Programming Environments
- [ ] Blocks4All (Milne & Ladner)
- [ ] OctoStudio (Bulovic et al.)
- [ ] Quorum Blocks (Stefik et al.)

#### 2.4 Summary & Research Gap
- [ ] Synthesize limitations of existing approaches:
  - Core codebase modifications
  - Limited interoperability
  - Screen reader conflicts
  - Incomplete editing support
- [ ] Position EAF as addressing these gaps

---

### Section 3: Design Goals & Requirements (Target: 1 page) ⭐ NEW SECTION

#### 3.1 User Requirements
- [ ] Summarize findings from prior work on BVI learner needs
- [ ] Reference work by Ludi, Mountapmbeme, etc. on challenges faced by BVI learners

#### 3.2 Design Goals
- [ ] **Structured Navigation** - explain what this means
- [ ] **Fully Accessible Editing** - explain "select first, then edit" rationale
- [ ] **Enhanced Code Comprehension** - justify stack labeling and block numbering
- [ ] **Universal Design Principles** - explain parity between sighted/BVI users
- [ ] **Non-visual Output** - justify WAI-ARIA approach over synthetic speech

#### 3.3 Technical Requirements
- [ ] **Seamless Integration** - why extension-based architecture is critical
- [ ] **Screen Reader Compatibility** - why external screen readers vs. synthetic speech
- [ ] **Configurable System** - importance of user preferences
- [ ] **Multimodal Input Support** - keyboard + mouse equivalency

---

### Section 4: The Extension-Based Accessibility Framework (Target: 2 pages) ⭐ MAIN CONTRIBUTION

#### 4.1 Architecture Overview
- [ ] Describe high-level architecture of EAF
- [ ] Explain relationship between EAF components and Blockly core
- [ ] **Create architecture diagram** showing:
  - Blockly Core (unmodified)
  - EAF Extension Layer
  - Workspace Accessibility Manager
  - Event Handlers
  - ARIA Annotator
  - Configuration Manager
- [ ] Explain how EAF hooks into Blockly's public APIs

#### 4.2 Extension Integration Mechanism
- [ ] Detail how EAF loads as an extension
- [ ] Explain initialization process
- [ ] Describe how EAF listens to Blockly events (block creation, movement, deletion)
- [ ] Show code snippet of integration (if space permits)

#### 4.3 Workspace Accessibility Layer
- [ ] Describe how EAF maintains accessibility state
- [ ] Explain shadow DOM / accessibility tree augmentation
- [ ] Detail how blocks are tracked and indexed

#### 4.4 Integration with Existing Blockly Applications
- [ ] Provide example of integrating EAF with a Blockly-based app
- [ ] Discuss compatibility considerations
- [ ] Address potential conflicts with custom Blockly configurations

---

### Section 5: Interaction Design (Target: 1.5 pages)

#### 5.1 Structured Navigation Model
- [ ] **Explain navigation hierarchy:**
  - Workspace level
  - Stack level
  - Block level
  - Field level
- [ ] Detail navigation commands:
  - Move to next/previous block
  - Move into nested blocks
  - Move to parent block
  - Jump to stack beginning/end
- [ ] **Create navigation model diagram** showing hierarchical traversal
- [ ] Describe stack labeling system (how stacks are identified)
- [ ] Explain block numbering scheme (sequential numbering within stacks)
- [ ] **Provide concrete example:** Walk through navigating a sample program

#### 5.2 Editing Operations
- [ ] Explain "select first, then edit" interaction pattern
- [ ] Detail editing commands:
  - Insert block
  - Delete block
  - Move block (cut/paste)
  - Duplicate block
  - Edit field values
  - Undo/redo
- [ ] **Create table of keyboard shortcuts** for key operations
- [ ] **Provide concrete example:** Walk through editing a block

#### 5.3 Audio Feedback Design
- [ ] Describe announcement strategy for different navigation contexts
- [ ] Explain context-aware verbosity (brief vs. detailed announcements)
- [ ] Detail what information is announced:
  - Block type
  - Block position (number in stack)
  - Nesting level
  - Field values
  - Connection availability
- [ ] **Provide example announcements** for different scenarios

---

### Section 6: Implementation (Target: 1.5 pages)

#### 6.1 WAI-ARIA Implementation
- [ ] Describe ARIA roles used (e.g., tree, treeitem, group)
- [ ] Explain ARIA properties used (aria-label, aria-describedby, aria-level, etc.)
- [ ] Detail live-region implementation for dynamic announcements
- [ ] **Provide code snippet** showing ARIA annotation example

#### 6.2 Screen Reader Compatibility
- [ ] Detail testing methodology for each screen reader
- [ ] **NVDA-specific considerations:**
  - Tested versions
  - Any quirks or workarounds
- [ ] **JAWS-specific considerations:**
  - Tested versions
  - Any quirks or workarounds
- [ ] **VoiceOver-specific considerations:**
  - Tested versions (macOS/iOS)
  - Any quirks or workarounds
- [ ] Explain how redundant announcements are eliminated
- [ ] Describe focus management strategy

#### 6.3 Keyboard Event Handling
- [ ] Describe event listener architecture
- [ ] Explain how keyboard shortcuts are mapped to actions
- [ ] Detail conflict resolution with default Blockly keyboard shortcuts
- [ ] Discuss accessibility of keyboard shortcut discovery

#### 6.4 Configuration System
- [ ] Describe configuration options available:
  - Keyboard shortcut remapping
  - Verbosity levels (brief, normal, detailed)
  - Color schemes for low vision
  - Enable/disable features
- [ ] Explain how configuration is stored and loaded
- [ ] Discuss default settings and rationale

#### 6.5 Example Integration
- [ ] **Provide concrete example** of integrating EAF with a specific BBPE
- [ ] Show code snippets of initialization
- [ ] Discuss any platform-specific considerations

---

### Section 7: Evaluation (Target: 2 pages)

#### 7.1 Methodology
- [ ] **7.1.1 Integration Testing Protocol**
  - Platforms selected for testing (e.g., vanilla Blockly, MakeCode, Code.org)
  - Integration procedure
  - Metrics: integration time, code modifications required, compatibility issues

- [ ] **7.1.2 Expert Evaluation Setup**
  - Number of experts recruited
  - Expert qualifications (accessibility experts? BVI users? Both?)
  - Tasks designed (navigation tasks, editing tasks, complex program tasks)
  - Evaluation procedure
  - Metrics: task completion, errors, subjective feedback

- [ ] **7.1.3 Accessibility Compliance Testing**
  - WCAG 2.1 guidelines evaluated
  - Automated testing tools used (if any)
  - Manual testing procedure
  - Screen readers tested (versions)
  - Browsers tested

#### 7.2 RQ1: Integration Feasibility Results
- [ ] **Describe platforms tested:**
  - List each platform
  - Integration effort for each (time, lines of code)
  - Compatibility results
- [ ] **Present findings:**
  - Table showing integration metrics
  - Discussion of any issues encountered
- [ ] **Answer RQ1:** Can EAF be seamlessly integrated?

#### 7.3 RQ2: Navigation & Editing Model Results
- [ ] **Describe expert evaluation tasks:**
  - Navigation tasks performed
  - Editing tasks performed
  - Program complexity
- [ ] **Present findings:**
  - Task completion rates
  - Error rates
  - Time on task (if measured)
  - Qualitative feedback from experts
- [ ] **Answer RQ2:** Is the navigation/editing model predictable and usable?

#### 7.4 RQ3: Accessibility Compliance Results
- [ ] **Present technical testing results:**
  - WCAG 2.1 conformance level achieved
  - Keyboard-only operability results
  - Screen reader compatibility results (by screen reader)
- [ ] **Present findings:**
  - Table showing compliance checklist
  - Issues identified and how addressed
- [ ] **Answer RQ3:** Does EAF meet accessibility standards?

#### 7.5 Summary
- [ ] Brief synthesis of evaluation findings
- [ ] Overall assessment of EAF's effectiveness

---

### Section 8: Discussion (Target: 1 page) ⭐ NEW SECTION

#### 8.1 Key Findings
- [ ] Interpret evaluation results
- [ ] Discuss implications of findings
- [ ] Highlight surprising or noteworthy results

#### 8.2 Limitations
- [ ] **Study limitations:**
  - No user study with actual BVI learners yet (expert evaluation only)
  - Sample size of experts
  - Types of programs tested (complexity, size)

- [ ] **System limitations:**
  - Platform coverage (which BBPEs tested vs. not tested)
  - Feature coverage (which Blockly features supported)
  - Performance considerations for very large programs

- [ ] **Generalizability limitations:**
  - Specific to Blockly-based BBPEs
  - Screen reader versions tested
  - Browser compatibility

#### 8.3 Design Implications
- [ ] What did you learn about designing accessible BBPEs?
- [ ] Recommendations for other BBPE developers
- [ ] Broader implications for accessible visual programming

#### 8.4 Comparison with Related Work
- [ ] How does EAF compare to Accessible Blockly, Blocks4All, etc.?
- [ ] **Create comparison table** (optional but effective):
  - Feature comparison
  - Architecture comparison
  - Accessibility approach comparison

---

### Section 9: Conclusion and Future Work (Target: 0.5 pages)

#### 9.1 Summary
- [ ] Briefly restate problem
- [ ] Summarize EAF solution
- [ ] Recap key contributions
- [ ] Summarize main findings

#### 9.2 Future Directions
- [ ] **User studies with BVI learners** - most critical next step
- [ ] **Extended platform integrations** - test with more BBPEs
- [ ] **Longitudinal studies** - effectiveness in classroom settings
- [ ] **Advanced features:**
  - Debugging support
  - Collaboration features for paired programming
  - Code generation/export
- [ ] **Community adoption** - open source release, developer community

---

### Back Matter

#### Acknowledgments
- [ ] Add funding sources
- [ ] Acknowledge grants or institutional support
- [ ] Thank expert evaluators
- [ ] Thank any other contributors or collaborators

#### References
- [ ] Verify all references are complete and correctly formatted
- [ ] Add any additional references needed
- [ ] Ensure references are cited in text

---

## CRITICAL FIGURES & EXAMPLES NEEDED

### Figures Required (Minimum 4-6)

#### Figure 1: EAF Architecture Diagram (Section 4.1)
- [ ] Create diagram showing:
  - Blockly Core (unmodified box)
  - EAF Extension Layer
  - Key components: Workspace Accessibility Manager, Event Handlers, ARIA Annotator, Configuration Manager
  - Public APIs used to hook into Blockly
  - Data flow between components

#### Figure 2: Navigation Model Illustration (Section 5.1)
- [ ] Create diagram showing:
  - Hierarchical structure: Workspace → Stacks → Blocks → Fields
  - Example program with blocks
  - Navigation paths (arrows showing traversal)
  - Stack labels and block numbers

#### Figure 3: Keyboard Shortcuts Table (Section 5.2)
- [ ] Create table with columns:
  - Action
  - Keyboard Shortcut
  - Description
  - Example usage

#### Figure 4: Integration Example Code Snippet (Section 4.4 or 6.5)
- [ ] Show minimal code to integrate EAF with a Blockly app
- [ ] Highlight key initialization steps

#### Figure 5: Evaluation Results (Section 7)
- [ ] Bar chart or table showing integration metrics across platforms
- [ ] Table showing WCAG compliance results
- [ ] Graph or table showing expert evaluation results

#### Figure 6: Comparison Table with Related Work (Section 8.4)
- [ ] Create table comparing:
  - Approach (rows: EAF, Accessible Blockly, Blocks4All, etc.)
  - Features (columns: Integration method, Screen reader support, Editing support, Platform independence, etc.)

### Concrete Examples Required

#### Example 1: Navigation Walkthrough (Section 5.1)
- [ ] **Scenario:** Sample program with 3 stacks, nested blocks
- [ ] **Walkthrough:** Step-by-step navigation showing:
  - Starting position
  - Key presses
  - Audio announcements at each step
  - Current focus position

#### Example 2: Editing Walkthrough (Section 5.2)
- [ ] **Scenario:** User wants to insert a new block into existing program
- [ ] **Walkthrough:** Step-by-step showing:
  - Navigating to insertion point
  - Opening block menu
  - Selecting block
  - Inserting block
  - Audio feedback at each step

#### Example 3: Audio Feedback Examples (Section 5.3)
- [ ] **Provide specific announcement text** for various scenarios:
  - Navigating to a block: "Repeat block, block 3 of 5, nesting level 1"
  - Entering nested block: "Entering if block, contains 2 blocks"
  - Editing a field: "Variable name field, current value: counter"
  - Moving a block: "Block moved to position 4"

#### Example 4: ARIA Annotation Code (Section 6.1)
- [ ] Show before/after of HTML markup
- [ ] Highlight ARIA roles, properties, and states added
- [ ] Explain how screen reader interprets it

#### Example 5: Integration Code (Section 4.4 or 6.5)
- [ ] Show 10-15 lines of code to integrate EAF
- [ ] Comment each step clearly

---

## WRITING TIPS FOR EACH SECTION

### For Section 3 (Design Goals):
- Start each goal with user need from literature
- Connect to technical requirement
- Justify choices (why extension-based? why external screen readers?)

### For Section 4 (Framework):
- Lead with architecture diagram
- Walk through components in logical order
- Explain how it achieves seamless integration (addresses RQ1)
- Provide integration code example

### For Section 5 (Interaction Design):
- Lead with navigation hierarchy diagram
- Use concrete examples heavily
- Show keyboard shortcuts table
- Explain rationale behind "select first, then edit"

### For Section 6 (Implementation):
- Be specific about technical details
- Show code snippets where helpful
- Explain workarounds for screen reader quirks
- Discuss performance considerations if relevant

### For Section 7 (Evaluation):
- Structure clearly: Methodology → Results for each RQ → Summary
- Use tables and figures for results
- Directly answer each RQ
- Include both quantitative data and qualitative feedback

### For Section 8 (Discussion):
- Interpret results (don't just restate)
- Be honest about limitations
- Compare to related work
- Discuss design implications for future work

---

## WRITING SEQUENCE RECOMMENDATION

**Don't write in order! Write in this sequence:**

1. **Start with Section 4 (Framework)** - Core contribution, easiest to write since you built it
2. **Then Section 5 (Interaction Design)** - Flows naturally from architecture
3. **Then Section 6 (Implementation)** - Technical details while fresh in mind
4. **Then Section 3 (Design Goals)** - Now you know what to motivate
5. **Then Section 7 (Evaluation)** - Present your results
6. **Then Section 8 (Discussion)** - Interpret what you found
7. **Then Section 2 (Related Work)** - Compare to others now that your work is clear
8. **Then Section 1 (Introduction)** - Now you know the story to tell
9. **Then Section 9 (Conclusion)** - Summarize what you wrote
10. **Finally Abstract** - Distill the entire paper

**Why this order?**
- Start with what you know best (the system you built)
- Build momentum with concrete technical writing
- Motivation and framing come easier once you've described the solution
- Introduction and abstract are clearest when you know the full story

---

# 📝 DETAILED SECTION-BY-SECTION WRITING GUIDE

## This section provides SPECIFIC content guidance for each section of your paper.

---

## SECTION 1: INTRODUCTION (Target: 1.5 pages)

### Paragraph Structure (5-6 paragraphs)

#### Paragraph 1: Motivation - The CS for All Movement
**Purpose:** Establish context and importance of block-based programming

**What to include:**
- "The Computer Science for All (CSForAll) initiative has significantly expanded CS education in K-12 schools..."
- Specific statistics if available (e.g., "X% of schools now offer CS courses")
- "Block-based programming has emerged as the primary pedagogical approach..."
- Mention specific platforms: "Platforms such as Scratch, Microsoft MakeCode, and Code.org have become integral to K-12 curricula"

**Key citations:** [12] CSForAll, [11] Scratch, [1] MakeCode, [4] Kalelioğlu, [16][17] Weintrop

#### Paragraph 2: The Accessibility Problem
**Purpose:** Identify the specific problem BVI learners face

**What to include:**
- "However, these visually-oriented environments present significant barriers for blind or visually impaired (BVI) learners"
- **Specific barriers:**
  - Over-reliance on visual feedback and animations
  - Drag-and-drop operations requiring mouse and visual tracking
  - Lack of keyboard navigation and screen reader support
  - Visual connection indicators that have no non-visual equivalent
- "As a result, BVI learners are systematically excluded from mainstream CS education..." [8][9]
- Impact: "Teachers report compensating for these barriers through..." [9]

**Key citations:** [13] Zubair et al., [8][9] Mountapmbeme & Ludi

#### Paragraph 3: The Blockly Opportunity
**Purpose:** Explain why focusing on Blockly is strategic

**What to include:**
- "Google Blockly serves as the foundational library for most popular block-based programming environments"
- List specific Blockly-based platforms: Scratch 3.0, MakeCode, Code.org, App Inventor, etc.
- "Making Blockly accessible would thereby make all Blockly-based platforms accessible to BVI learners"
- Mention Blockly's market penetration: "Blockly is used by millions of students worldwide..."

#### Paragraph 4: Limitations of Existing Approaches
**Purpose:** Critique prior work and identify gaps

**What to include:**
- "While several attempts have been made to address Blockly accessibility..."
- **Critique each approach:**
  - **Google's text-based Blockly:** "Replaces blocks with text, losing the benefits of block-based programming" [5]
  - **Accessible Blockly:** "Requires modifying the core Blockly codebase, impeding interoperability and preventing integration into existing platforms" [10]
  - **Prototypes with synthetic speech:** "Create conflicts with external screen readers that BVI users rely on" [3][15]
  - **Google's experimental keyboard nav:** "Lacks screen reader compatibility and audio feedback"
- "These approaches share common limitations: architectural coupling to specific Blockly versions, limited editing capabilities, incomplete screen reader support, and inability to integrate with existing Blockly-based platforms"

**Key citations:** [5] Koushik & Lewis, [10] Mountapmbeme et al., [3] Das et al., [15] Tabassum et al.

#### Paragraph 5: Research Questions
**Purpose:** State what this paper investigates

**What to include:**
"To address these limitations, we investigate three research questions:
- **RQ1:** Can an accessibility framework be seamlessly integrated into heterogeneous Blockly-based platforms without disrupting existing system behavior?
- **RQ2:** Does a structured navigation and editing model enable predictable, efficient interaction for keyboard-only and screen-reader users?
- **RQ3:** Does the resulting system achieve keyboard-only operability and screen-reader compatibility across major screen readers (JAWS, VoiceOver, NVDA)?"

#### Paragraph 6: Contributions
**Purpose:** Tell reviewers exactly what to evaluate

**What to include:**
"This paper makes the following contributions:

1. **Extension-Based Accessibility Framework (EAF):** We present EAF, a novel extension-based accessibility framework that integrates with Blockly without modifying the core codebase. EAF enables seamless deployment across heterogeneous Blockly-based platforms while ensuring stability across Blockly version updates.

2. **Structured Navigation and Editing Model:** We introduce a hierarchical navigation model that aligns with programmers' mental models of code structure. The model incorporates stack labeling, sequential block numbering, and context-aware audio feedback to support non-visual code comprehension and editing.

3. **Screen Reader Compatibility:** Through WAI-ARIA implementation and careful attention to screen reader quirks, we demonstrate compatibility with NVDA, JAWS, and VoiceOver without introducing synthetic speech conflicts.

4. **Empirical Validation:** We validate EAF through integration testing across X Blockly-based platforms, expert evaluation with Y accessibility experts, and technical compliance testing against WCAG 2.1 guidelines. Our findings demonstrate [key result]."

**Optional Paragraph 7: Paper Organization**
- Brief roadmap of paper sections (1-2 sentences)

---

## SECTION 2: RELATED WORK (Target: 1.5 pages)

### Structure (3-4 subsections)

#### 2.1 Block-Based Programming Accessibility (1/2 page)

**Paragraph 1: Visual programming challenges**
- Discuss inherent tension between visual programming and accessibility
- "Visual programming languages rely on spatial relationships, graphical connections, and color coding..."
- Challenges: mouse-dependent operations, visual feedback, spatial layout

**Paragraph 2: General approaches**
- Overview of approaches: text-based alternatives, audio-based interfaces, tactile interfaces
- Mention Blocks4All [7] - touchscreen + audio, requires iPad + Dash robot
- Mention OctoStudio [2] - Android, focus on tinkerability
- Why these don't solve the Blockly problem (platform-specific, incompatible with mainstream tools)

**Key citations:** [7] Milne & Ladner, [2] Bulovic et al., [13] Zubair et al.

#### 2.2 Blockly Accessibility Attempts (3/4 page)

**This is the most critical subsection - be detailed here**

**Paragraph 1: Google's Text-Based Blockly [5]**
- Describe: "Google initially created a separate text-based interface for BVI users..."
- What it does: Replaces visual blocks with text prompts and keyboard input
- Limitation: "Loses the benefits of block-based programming (syntax-free, reduced cognitive load)"
- Limitation: "Separate interface means BVI learners use different tool than peers"

**Paragraph 2: Ludi et al. and Early Accessible Blockly [6][10]**
- Ludi & Spencer [6] proposed "design considerations for keyboard input and screen reader compatibility via files that could be applied to Blockly projects"
- Mountapmbeme et al. [10] developed Accessible Blockly following this approach
- What they did well: Keyboard navigation, screen reader announcements, some editing support
- Limitations:
  - "Modifies core Blockly codebase rather than using extension mechanism"
  - "Tight coupling to specific Blockly version"
  - "Difficult to integrate into existing Blockly-based platforms"
  - "Limited evaluation on small-scale programs"

**Paragraph 3: Google's Experimental Keyboard Navigation**
- Current status: "Google later added experimental keyboard navigation..."
- What it provides: Basic block traversal with arrow keys
- What's missing: "No audio feedback, no screen reader support, experimental status"

**Paragraph 4: Other Blockly Modifications [3][15]**
- Das et al. [3]: "Modified Blockly with synthetic speech"
  - Issue: "Synthetic speech conflicts with external screen readers BVI users rely on"
  - Issue: "Limited editing support"
- Tabassum et al. [15]: "Web application implementing Code.org puzzles with minimal blocks"
  - "Keyboard navigation with synthetic speech"
  - Same conflict issue
  - "Limited to specific puzzle contexts"

**Paragraph 5: Common Limitations**
- Synthesize: "These approaches share several limitations:"
  - Architectural coupling (modify core codebase)
  - Version fragility (break when Blockly updates)
  - Limited interoperability (can't easily add to existing platforms)
  - Screen reader conflicts (synthetic speech)
  - Incomplete editing workflows
  - Limited evaluation on complex programs

**Key citations:** [5] Koushik & Lewis, [6] Ludi & Spencer, [10] Mountapmbeme et al., [3] Das et al., [15] Tabassum et al.

#### 2.3 Alternative Accessible Programming Environments (1/3 page)

**Paragraph 1: Platform-Specific Solutions**
- Blocks4All [7]: iPad + Dash robot, touchscreen-based
  - Success: "Effective for target audience"
  - Limitation: "Hardware requirements, not compatible with mainstream platforms"
- OctoStudio [2]: Android, in progress
  - Limitation: "Platform-specific, different interaction model"

**Paragraph 2: Fundamentally Different Approaches**
- Quorum Blocks [14]: New language with hardware-accelerated graphics
  - "Line-oriented block arrangement, different from traditional BBPEs"
  - Trade-off: "Requires learning new environment, not compatible with existing curricula"

**Key citations:** [7] Milne & Ladner, [2] Bulovic et al., [14] Stefik et al.

#### 2.4 Research Gap and Positioning (1/4 page)

**Paragraph: Synthesize the gap**
"While prior work has made valuable contributions, a critical gap remains: **no solution enables seamless integration of accessibility features into existing, mainstream Blockly-based platforms without architectural modification.** This gap has practical consequences:
- Teachers cannot adopt accessibility solutions without switching platforms
- BVI learners must use different tools than their sighted peers
- Platform developers cannot easily add accessibility to their existing Blockly implementations
- Solutions break when Blockly updates

Our work addresses this gap through an extension-based architecture that provides full accessibility without modifying the core Blockly library. Unlike prior work, EAF can be integrated into any Blockly-based platform with minimal effort, maintains compatibility across Blockly versions, and preserves universal design principles by not degrading the experience for sighted users."

---

## SECTION 3: DESIGN GOALS & REQUIREMENTS (Target: 1 page)

### Structure (3 subsections)

#### 3.1 User Requirements from Literature (1/4 page)

**Paragraph: Synthesize findings from prior work**
"Prior research on BVI learners' experiences with block-based programming reveals several critical requirements:"

**List specific needs:**
- **Keyboard-only operability:** "BVI learners rely primarily on keyboard interaction, as mouse-based drag-and-drop operations are fundamentally inaccessible" [8]
- **Audio feedback:** "Screen reader compatibility is essential, as BVI learners depend on audio announcements to understand program state" [6][9]
- **Structured navigation:** "BVI learners need predictable navigation models that match their mental models of program structure" [10]
- **Editing capability:** "Navigation alone is insufficient—BVI learners must be able to create, modify, and debug programs" [8][9]
- **Parity with sighted peers:** "Teachers emphasize the importance of BVI learners using the same platforms as their classmates" [9]

**Key citations:** [6] Ludi & Spencer, [8][9] Mountapmbeme & Ludi, [10] Mountapmbeme et al.

#### 3.2 Design Goals (1/2 page)

**For each goal, follow this structure: Goal → Rationale → How it addresses user need**

**Goal 1: Structured Navigation**
- "Enable efficient traversal of block programs with minimal distraction"
- Rationale: "BVI learners cannot see spatial relationships between blocks; navigation must convey program structure aurally"
- How: "Hierarchical navigation (workspace → stack → block → field) with stack labeling and block numbering"

**Goal 2: Fully Accessible Editing**
- "Provide equivalent functionality for all mouse-based drag-and-drop operations"
- Rationale: "BVI learners report frustration when they can navigate but not edit programs" [8]
- How: "'Select first, then edit' interaction pattern to reduce cognitive load and prevent accidental modifications"

**Goal 3: Enhanced Code Comprehension**
- "Support non-visual understanding of program structure and relationships"
- Rationale: "Visual learners use spatial layout to understand nesting and control flow; BVI learners need alternative cues"
- How: "Stack labeling, sequential block numbering, nesting level announcements, connection availability indicators"

**Goal 4: Universal Design Principles**
- "Maintain parity between sighted and BVI learners"
- Rationale: "BVI learners should use the same platform as peers to facilitate collaboration and inclusion" [9]
- How: "Accessibility layer operates independently—sighted users experience unchanged interface, BVI users gain keyboard+audio access"

**Goal 5: Non-visual Output**
- "Convey all visual information through system screen readers"
- Rationale: "BVI learners are proficient with their chosen screen reader; custom speech engines create conflicts and learning burden"
- How: "WAI-ARIA implementation for external screen reader compatibility rather than synthetic speech"

**Key citations:** [8][9] Mountapmbeme & Ludi

#### 3.3 Technical Requirements (1/4 page)

**Connect design goals to technical constraints**

**Requirement 1: Seamless Integration (addresses Goal 4)**
- Why extension-based: "Must integrate with existing Blockly-based platforms without requiring source code modification"
- Benefit: "Platform developers can add accessibility by including EAF library; no need to fork Blockly"

**Requirement 2: Screen Reader Compatibility (addresses Goal 5)**
- Why external screen readers: "Avoid conflicts with users' configured assistive technology"
- Technical approach: "WAI-ARIA roles, states, and live regions for standards-based compatibility"

**Requirement 3: Configurable System (addresses Goals 2, 3)**
- Why configuration matters: "BVI learners have diverse preferences for verbosity, shortcuts, etc."
- What's configurable: "Keyboard shortcut remapping, announcement verbosity levels, color schemes for low-vision users"

**Requirement 4: Multimodal Input Support (addresses Goal 4)**
- Why support both mouse and keyboard: "Universal design—sighted users may also benefit from keyboard shortcuts"
- How: "Event listeners for both input modalities with equivalent functionality"

---

## SECTION 4: THE EXTENSION-BASED ACCESSIBILITY FRAMEWORK (Target: 2 pages)

### Structure (4 subsections)

#### 4.1 Architecture Overview (1/2 page)

**Paragraph 1: High-level architecture**
"EAF operates as an extension layer atop unmodified Blockly. Figure [X] illustrates the architecture, which consists of five primary components:"

**List and describe components:**
1. **Extension Loader:** "Initializes EAF when Blockly workspace is created; registers event listeners"
2. **Workspace Accessibility Manager:** "Maintains accessibility state for all blocks and workspace elements; tracks focus, selection, and navigation history"
3. **Event Handler:** "Listens to Blockly events (block creation, movement, deletion, field changes); updates accessibility state accordingly"
4. **ARIA Annotator:** "Augments Blockly's DOM with WAI-ARIA roles, properties, and states; manages live regions for dynamic announcements"
5. **Configuration Manager:** "Loads user preferences; provides interface for remapping shortcuts and adjusting verbosity"

**Paragraph 2: Design principle**
"Critically, EAF interacts with Blockly exclusively through public APIs. This design ensures:
- **Stability:** EAF continues functioning across Blockly version updates
- **Interoperability:** EAF works with any Blockly-based platform
- **Maintainability:** Bug fixes in Blockly don't break EAF"

**Reference the figure:** "Figure [X] shows how EAF hooks into Blockly's event system without modifying core functionality."

**FIGURE 4.1 SPECIFICATIONS:**
- Box diagram with Blockly Core (unmodified) at center
- EAF Extension Layer surrounding it
- Arrows showing: Events flow from Blockly to Event Handler
- Arrows showing: EAF components interact via Public APIs only
- Show: ARIA Annotator adds attributes to DOM
- Show: Configuration Manager provides user settings
- Label: "No modifications to Blockly Core"

#### 4.2 Extension Integration Mechanism (1/2 page)

**Paragraph 1: How EAF loads**
"Integrating EAF into a Blockly-based application requires minimal changes. Listing [X] shows a typical integration:"

```javascript
// Standard Blockly initialization
const workspace = Blockly.inject('blocklyDiv', {toolbox: toolbox});

// Add EAF with one line
EAF.enable(workspace, config);
```

**Paragraph 2: Initialization process**
"When `EAF.enable()` is called, EAF performs the following steps:
1. **Discovers blocks:** Iterates through workspace to build initial accessibility state
2. **Registers event listeners:** Subscribes to Blockly events (`BlockCreate`, `BlockMove`, `BlockChange`, `BlockDelete`, `FieldChange`, etc.)
3. **Augments DOM:** Adds ARIA attributes to existing block SVG elements
4. **Creates focus manager:** Establishes keyboard focus tracking separate from Blockly's focus model
5. **Loads configuration:** Applies user preferences for shortcuts, verbosity, etc."

**Paragraph 3: Event-driven updates**
"As users interact with the workspace, Blockly fires events. EAF's Event Handler intercepts these events to maintain synchronized accessibility state. For example:
- `BlockCreate`: Adds new block to accessibility tree, assigns sequential number within stack
- `BlockMove`: Updates stack membership, renumbers blocks if necessary
- `BlockDelete`: Removes block from tree, moves focus to logical next block
- `FieldChange`: Updates ARIA labels to reflect new field values"

#### 4.3 Workspace Accessibility Layer (1/3 page)

**Paragraph 1: Accessibility state management**
"EAF maintains a parallel accessibility tree that mirrors Blockly's block structure but includes additional metadata for non-visual interaction:"

**Describe the accessibility tree structure:**
```
Workspace (root)
├── Stack 1 (label: "when flag clicked stack")
│   ├── Block 1: "when flag clicked" (level 0, position 1/5)
│   ├── Block 2: "set counter to 0" (level 1, position 2/5)
│   ├── Block 3: "repeat 10 times" (level 1, position 3/5)
│   │   ├── Block 4: "say Hello" (level 2, position 4/5)
│   └── Block 5: "stop all" (level 1, position 5/5)
├── Stack 2 (label: "define function stack")
│   └── ...
```

**Paragraph 2: Metadata tracked**
"For each block, EAF tracks:
- **Stack membership:** Which independent stack (top-level block) this block belongs to
- **Sequential number:** Position within stack (1-based)
- **Nesting level:** Depth in tree (0 = top level)
- **Field values:** Current values for dropdown, text inputs, etc.
- **Connection availability:** Which connection points are available/occupied
- **Focus state:** Currently focused block for keyboard interaction"

**Paragraph 3: Why this matters**
"This metadata enables EAF to generate context-aware announcements. For example, when a user navigates to a block, EAF announces: 'Repeat 10 times block, block 3 of 5, nesting level 1, contains 1 block.' This provides spatial and structural context that sighted users perceive visually."

#### 4.4 Integration with Existing Blockly Applications (1/3 page)

**Paragraph 1: Integration effort**
"To evaluate integration feasibility (RQ1), we integrated EAF with [list specific platforms tested]. Integration required only [X lines of code / Y minutes] per platform."

**Paragraph 2: Example integration**
"For example, integrating EAF with [specific platform name]:"
- Describe the specific steps taken
- Any platform-specific considerations
- Any configuration adjustments needed

**Paragraph 3: Compatibility considerations**
"EAF is compatible with most Blockly configurations. However, certain customizations may require attention:
- **Custom block rendering:** EAF must be notified of custom SVG structure
- **Custom event types:** EAF can be extended to handle platform-specific events
- **Conflicting keyboard shortcuts:** EAF provides remapping to avoid conflicts"

---

## SECTION 5: INTERACTION DESIGN (Target: 1.5 pages)

### Structure (3 subsections)

#### 5.1 Structured Navigation Model (3/4 page)

**Paragraph 1: Navigation hierarchy**
"EAF implements a four-level navigation hierarchy that mirrors program structure: **Workspace → Stack → Block → Field**. Figure [X] illustrates this hierarchy."

**Describe each level:**
- **Workspace level:** "Navigate between independent stacks (top-level blocks). User can jump to first/last stack, or cycle through all stacks."
- **Stack level:** "Navigate within a stack, moving from block to block sequentially. This is the primary navigation mode."
- **Block level:** "Navigate into/out of nested blocks. User can enter a container block (e.g., `repeat`) to navigate its children."
- **Field level:** "Navigate between fields within a block (dropdowns, text inputs, etc.) to edit values."

**Paragraph 2: Navigation commands** (create detailed table)

| Command | Shortcut | Action | Context |
|---------|----------|--------|---------|
| Next block | `→` or `↓` | Move to next block in stack | Stack level |
| Previous block | `←` or `↑` | Move to previous block in stack | Stack level |
| Enter nested block | `Enter` or `→` | Navigate into container block | Block level, container |
| Exit to parent | `Esc` or `←` | Navigate to parent block | Block level, nested |
| Jump to stack start | `Home` | Move to first block in current stack | Stack level |
| Jump to stack end | `End` | Move to last block in current stack | Stack level |
| Next stack | `Ctrl+↓` | Move to next independent stack | Workspace level |
| Previous stack | `Ctrl+↑` | Move to previous independent stack | Workspace level |
| Next field | `Tab` | Move to next field within block | Field level |
| Previous field | `Shift+Tab` | Move to previous field within block | Field level |

**Paragraph 3: Stack labeling**
"To help users identify stacks, EAF generates descriptive labels based on the top-level block:
- Event blocks: 'When [event] stack' (e.g., 'When flag clicked stack')
- Function definitions: 'Define [function name] stack'
- Orphaned blocks: 'Orphaned [block type] stack'

These labels are announced when entering a new stack, providing orientation."

**Paragraph 4: Block numbering**
"Blocks within each stack are numbered sequentially (1-based). When navigating to a block, EAF announces: 'Block X of Y,' providing a sense of position. Numbering updates dynamically as blocks are added/removed/moved."

**Paragraph 5: Concrete example - Navigation walkthrough**
"Consider the following simple program:
```
Stack 1:
  1. when flag clicked
  2. set counter to 0
  3. repeat 10 times
     4. say Hello
  5. stop all
```

**Navigation scenario:**
- Starting at block 1, user presses `↓`: Focus moves to block 2, announces: 'Set counter to 0 block, block 2 of 5, nesting level 0'
- User presses `↓` twice: Focus moves to block 3, announces: 'Repeat 10 times block, block 3 of 5, nesting level 0, contains 1 block'
- User presses `Enter`: Focus enters nested block 4, announces: 'Say Hello block, block 4 of 5, nesting level 1, inside repeat block'
- User presses `Esc`: Focus returns to block 3
- User presses `End`: Focus jumps to block 5, announces: 'Stop all block, block 5 of 5, nesting level 0, end of stack'
"

**FIGURE 5.1 SPECIFICATIONS:**
- Visual representation of the example program with blocks
- Arrows showing navigation paths
- Labels showing: Stack 1, blocks numbered 1-5, nesting levels
- Highlight: current focus position at each step

#### 5.2 Editing Operations (1/2 page)

**Paragraph 1: Select-first-then-edit pattern**
"EAF adopts a 'select first, then edit' interaction pattern to reduce cognitive load and prevent accidental modifications. This pattern has three phases:

1. **Navigate:** User navigates to desired location using navigation commands (Section 5.1)
2. **Select:** User explicitly selects block or field with `Space` key
3. **Edit:** User invokes editing command (insert, delete, move, etc.)"

**Paragraph 2: Editing commands** (create detailed table)

| Command | Shortcut | Action | Precondition |
|---------|----------|--------|--------------|
| Select block | `Space` | Enter edit mode for current block | Focus on block |
| Open block menu | `Ctrl+M` | Open toolbox filtered to compatible blocks | Block selected |
| Insert block after | `Ctrl+I` | Open menu to insert block after current | Block selected |
| Insert block before | `Ctrl+Shift+I` | Open menu to insert block before current | Block selected |
| Delete block | `Delete` or `Backspace` | Delete current block and children | Block selected |
| Cut block | `Ctrl+X` | Cut block to clipboard | Block selected |
| Copy block | `Ctrl+C` | Copy block to clipboard | Block selected |
| Paste block | `Ctrl+V` | Paste clipboard block after current | Block selected |
| Duplicate block | `Ctrl+D` | Create duplicate of current block | Block selected |
| Edit field | `F2` | Edit current field value | Focus on field |
| Undo | `Ctrl+Z` | Undo last operation | Any context |
| Redo | `Ctrl+Y` | Redo last undone operation | Any context |

**Paragraph 3: Insert/delete workflow**
"For example, to insert a new block between blocks 2 and 3:
1. Navigate to block 2 (where new block should appear after)
2. Press `Space` to select block 2, announced: 'Block 2 selected, press Ctrl+I to insert after'
3. Press `Ctrl+I` to open insert menu
4. Navigate through available blocks using arrow keys, announced: 'If then block, control block'
5. Press `Enter` to insert selected block
6. New block inserted, focus moves to new block, announced: 'If then block inserted after Set counter, block 3 of 6'"

**Paragraph 4: Field editing**
"When editing fields (dropdowns, text inputs):
- **Dropdowns:** Use `↑`/`↓` to cycle through options, `Enter` to confirm
- **Text inputs:** Type directly, `Enter` to confirm, `Esc` to cancel
- **Number inputs:** Type number or use `↑`/`↓` to increment/decrement"

**FIGURE 5.2: KEYBOARD SHORTCUTS TABLE**
- Comprehensive table of all shortcuts (combine navigation + editing tables)
- Organize by category: Navigation, Editing, Configuration
- Include examples column

#### 5.3 Audio Feedback Design (1/4 page)

**Paragraph 1: Announcement strategy**
"EAF provides context-aware audio feedback through screen readers. Announcements vary based on verbosity setting (brief, normal, detailed) and context."

**Paragraph 2: Types of announcements**
Create a table:

| Context | Brief Mode | Normal Mode | Detailed Mode |
|---------|------------|-------------|---------------|
| Navigate to block | "Repeat block" | "Repeat 10 times block, 3 of 5" | "Repeat 10 times block, block 3 of 5, nesting level 1, contains 1 block, connections: top, bottom" |
| Enter nested block | "Inside repeat" | "Entering repeat block, contains 1 block" | "Entering repeat block body, contains 1 block: Say Hello, nesting level increases to 2" |
| Select block | "Selected" | "Block selected, ready to edit" | "Repeat block selected, press Ctrl+I to insert after, Delete to remove, Ctrl+C to copy" |
| Insert block | "If block inserted" | "If then block inserted after block 3" | "If then block inserted after Set counter, block 4 of 7, nesting level 1, focus moved to new block" |
| Delete block | "Block deleted" | "Repeat block deleted, focus moved to next block" | "Repeat block and 1 child deleted, focus moved to Stop all block, block 4 of 5" |
| Field value changed | "Counter" | "Variable set to counter" | "Variable field changed to counter, in Set block, block 2 of 5" |
| Undo operation | "Undone" | "Insert undone" | "Insert If then block operation undone, workspace restored to previous state" |

**Paragraph 3: Implementation approach**
"Announcements are conveyed via ARIA live regions (see Section 6.1). EAF uses:
- `aria-live="polite"` for navigation (doesn't interrupt ongoing announcements)
- `aria-live="assertive"` for errors (interrupts to alert user)
- `aria-atomic="true"` to ensure complete messages are read"

---

## SECTION 6: IMPLEMENTATION (Target: 1.5 pages)

### Structure (5 subsections)

#### 6.1 WAI-ARIA Implementation (1/3 page)

**Paragraph 1: ARIA roles applied**
"EAF augments Blockly's DOM with WAI-ARIA attributes to convey structure to screen readers. We apply the following role hierarchy:"

Create a mapping table:

| Element | ARIA Role | Rationale | Additional Attributes |
|---------|-----------|-----------|----------------------|
| Workspace | `tree` | Workspace contains hierarchical stacks | `aria-label="Blockly workspace"` |
| Stack (top-level block) | `treeitem` | Independent navigable unit | `aria-level="1"`, `aria-setsize="X"`, `aria-posinset="Y"` |
| Nested block | `treeitem` | Child within tree | `aria-level="N"`, `aria-expanded="true/false"` |
| Block container (e.g., repeat) | `group` | Groups nested children | `aria-label="[block type] body"` |
| Field (dropdown) | `combobox` | Selectable list | `aria-haspopup="listbox"`, `aria-expanded` |
| Field (text input) | `textbox` | Editable text | `aria-label="[field name]"` |
| Toolbox | `toolbar` | Collection of block categories | `aria-label="Block toolbox"` |
| Toolbox category | `menu` | Group of related blocks | `aria-label="[category name]"` |

**Paragraph 2: ARIA properties for context**
"In addition to roles, EAF uses ARIA properties to convey contextual information:
- `aria-label`: Descriptive name of block, e.g., 'Repeat 10 times block, block 3 of 5'
- `aria-describedby`: Links to element containing additional context (field values, nesting info)
- `aria-level`: Nesting depth in tree (0 = top level)
- `aria-setsize` & `aria-posinset`: Position within set (block X of Y)
- `aria-expanded`: For container blocks, indicates if children are visible
- `aria-selected`: Indicates currently selected block for editing"

**Paragraph 3: Live regions for announcements**
"Dynamic announcements (navigation, editing feedback) use live regions:
```html
<div role="status" aria-live="polite" aria-atomic="true" id="eaf-announcer">
  <!-- Content injected here for screen reader announcement -->
</div>
```
When an announcement is needed, EAF updates this element's `textContent`, triggering the screen reader to speak it."

**Code snippet:** Show before/after HTML of a block with EAF annotations

**FIGURE 6.1: ARIA ANNOTATION EXAMPLE**
```html
<!-- Before EAF -->
<g class="blocklyDraggable" transform="translate(10, 20)">
  <path d="..."></path>
  <text>repeat 10</text>
</g>

<!-- After EAF -->
<g class="blocklyDraggable" transform="translate(10, 20)"
   role="treeitem"
   aria-label="Repeat 10 times block, block 3 of 5, nesting level 1"
   aria-level="1"
   aria-setsize="5"
   aria-posinset="3"
   aria-expanded="true"
   tabindex="0"
   id="block-3">
  <path d="..."></path>
  <text>repeat 10</text>
</g>
```

#### 6.2 Screen Reader Compatibility (1/3 page)

**Paragraph 1: Testing methodology**
"We tested EAF with three major screen readers across multiple versions:
- **NVDA (Windows):** Version X.Y (primary), Version X.Y-1
- **JAWS (Windows):** Version Z (primary), Version Z-1
- **VoiceOver (macOS):** macOS version W

Testing procedure: [describe procedure - e.g., navigate through X blocks, perform Y editing operations, use Z keyboard shortcuts]"

**Paragraph 2: Screen reader quirks and workarounds**

Create a table of issues and solutions:

| Screen Reader | Issue Encountered | Workaround/Solution |
|---------------|-------------------|---------------------|
| NVDA | Double-announces when `aria-label` and visible text both present | Use `aria-labelledby` to reference hidden element instead |
| NVDA | Live region updates sometimes dropped if too rapid | Debounce announcements with 200ms delay |
| JAWS | `aria-setsize`/`aria-posinset` not announced in tree mode | Include "block X of Y" in `aria-label` explicitly |
| JAWS | Focus shifts not always tracked | Call `element.focus()` AND update `aria-activedescendant` |
| VoiceOver | Navigating with VO+arrow keys doesn't trigger focus events | Listen for both `focus` and `keydown` events |
| VoiceOver | Custom keyboard shortcuts conflict with VO commands | Provide alternative shortcuts (e.g., Ctrl+M instead of just M) |

**Paragraph 3: Redundancy elimination**
"Screen readers can produce redundant announcements if both ARIA labels and DOM content are present. EAF eliminates redundancy by:
- Using `aria-hidden="true"` on SVG elements that don't convey semantic meaning
- Ensuring `aria-label` provides complete context so screen reader doesn't also read text nodes
- Using `aria-atomic="true"` on live regions so only complete messages are announced, not partial updates"

**Paragraph 4: Focus management**
"Screen readers track focus to determine what to announce. EAF manages focus carefully:
- Blocks have `tabindex='0'` when navigable, `tabindex='-1'` otherwise
- Only one block has `tabindex='0'` at a time (focus indicator)
- When navigation occurs, EAF moves `tabindex='0'` and calls `element.focus()`
- This ensures both visual focus (for low-vision users) and screen reader focus stay synchronized"

#### 6.3 Keyboard Event Handling (1/4 page)

**Paragraph 1: Event listener architecture**
"EAF registers a global keyboard event listener on the workspace SVG element:
```javascript
workspace.getInjectionDiv().addEventListener('keydown', handleKeyboardEvent);
```
This listener intercepts all keyboard input when workspace has focus."

**Paragraph 2: Mapping shortcuts to actions**
"The listener uses a command map to translate keypresses to actions:
```javascript
const commandMap = {
  'ArrowDown': () => navigateToNextBlock(),
  'ArrowUp': () => navigateToPreviousBlock(),
  'Enter': () => enterNestedBlock(),
  'Escape': () => exitToParent(),
  'Ctrl+KeyI': () => openInsertMenu(),
  // ... etc
};
```
Commands are context-sensitive: same key may perform different actions depending on current mode (navigation vs. editing vs. field input)."

**Paragraph 3: Conflict resolution**
"Blockly has default keyboard shortcuts (e.g., `Delete` deletes selected block). EAF resolves conflicts by:
- Preventing default behavior when EAF handles a shortcut: `event.preventDefault()`
- Providing configuration to remap shortcuts that conflict with user preferences
- Documenting conflicts and suggesting alternative shortcuts"

**Paragraph 4: Discoverability**
"Keyboard shortcuts are discoverable via:
- Help dialog (`Ctrl+H` or `?`) listing all shortcuts
- Context-sensitive hints in announcements (e.g., 'Block selected, press Ctrl+I to insert')
- Configuration UI allowing users to view and customize shortcuts"

#### 6.4 Configuration System (1/4 page)

**Paragraph 1: Configuration options**
"EAF provides configurable options to accommodate diverse user needs:"

Create a table:

| Option | Values | Default | Purpose |
|--------|--------|---------|---------|
| Verbosity | `brief`, `normal`, `detailed` | `normal` | Controls how much information is announced |
| Keyboard shortcuts | Custom mapping | Standard shortcuts | Allows remapping for conflicts or preferences |
| Color scheme | `default`, `high-contrast`, `dark` | `default` | Visual accommodations for low-vision users |
| Announcement rate | `slow`, `normal`, `fast` | `normal` | Controls debouncing delay for live regions |
| Navigation wrap | `true`, `false` | `true` | Whether navigation wraps at stack boundaries |
| Sound effects | `enabled`, `disabled` | `disabled` | Optional auditory cues (in addition to screen reader) |

**Paragraph 2: Storage and loading**
"Configuration is stored in browser `localStorage` under key `eaf-config`:
```javascript
localStorage.setItem('eaf-config', JSON.stringify(config));
```
On initialization, EAF loads saved config or uses defaults if none exists."

**Paragraph 3: Configuration UI**
"Users access configuration via `Ctrl+,` shortcut, which opens a dialog with tabs:
- **General:** Verbosity, wrap, sound effects
- **Keyboard Shortcuts:** Table showing action, current shortcut, option to remap
- **Appearance:** Color schemes (for low-vision users)
- **Advanced:** Announcement rate, debugging options"

#### 6.5 Example Integration (1/4 page)

**Paragraph: Complete integration example**
"Listing [X] shows complete integration of EAF into a Blockly-based application:

```javascript
// 1. Include EAF library
<script src="eaf.min.js"></script>

// 2. Initialize Blockly as usual
const workspace = Blockly.inject('blocklyDiv', {
  toolbox: document.getElementById('toolbox'),
  zoom: {controls: true, wheel: true},
  trashcan: true
});

// 3. Initialize EAF (single line!)
EAF.enable(workspace, {
  verbosity: 'normal',
  shortcuts: EAF.defaultShortcuts,
  colorScheme: 'default'
});

// 4. (Optional) Customize for platform-specific needs
EAF.registerCustomBlockHandler('custom_block_type', (block) => {
  return `Custom block ${block.id} with special handling`;
});
```

This minimal integration (3 lines of code) adds full accessibility to any Blockly-based platform."

---

## SECTION 7: EVALUATION (Target: 2 pages)

### Structure (5 subsections)

#### 7.1 Methodology (1/2 page)

**Subsection 7.1.1: Integration Testing Protocol**

**Paragraph 1: Platforms selected**
"To evaluate RQ1 (seamless integration), we selected X Blockly-based platforms representing diverse use cases:
- **Platform A:** [Description, why selected]
- **Platform B:** [Description, why selected]
- **Platform C:** [Description, why selected]"

**Paragraph 2: Integration procedure**
"For each platform, we:
1. Reviewed platform documentation to understand Blockly configuration
2. Added EAF library and initialization code
3. Tested basic functionality (workspace loads, blocks render)
4. Tested accessibility features (navigation, editing, screen reader)
5. Identified any platform-specific issues or conflicts
6. Measured integration effort (time, lines of code changed)"

**Paragraph 3: Metrics collected**
- Integration time (minutes)
- Lines of code added/modified
- Platform-specific issues encountered (count, severity)
- Compatibility result (full, partial, incompatible)

**Subsection 7.1.2: Expert Evaluation Setup**

**Paragraph 1: Participants**
"We recruited X accessibility experts with the following qualifications:
- [Describe expertise: BVI users? Accessibility professionals? Both?]
- [Experience with screen readers: years, which screen readers]
- [Familiarity with programming: beginner, intermediate, advanced]
- [Prior experience with block-based programming: yes/no]"

**Paragraph 2: Tasks designed**
"Experts performed Y tasks across three categories:

**Navigation tasks (assess RQ2):**
1. Navigate to a specific block by description (e.g., 'Find the repeat block inside the if statement')
2. Traverse an entire program and describe its structure
3. Locate the end of a specific stack
4. Navigate between multiple stacks

**Editing tasks (assess RQ2):**
5. Insert a new block at a specified location
6. Delete a block and verify correct focus movement
7. Move a block from one location to another
8. Modify field values within blocks
9. Undo/redo operations

**Complex program tasks (assess RQ2):**
10. Build a specified program from scratch (e.g., 'Create a program that counts to 10')
11. Debug a provided program with intentional errors
12. Refactor a program to improve structure"

**Paragraph 3: Procedure**
"Evaluation sessions followed this protocol:
1. **Training (15 min):** Introduction to EAF, keyboard shortcuts, navigation model
2. **Practice (10 min):** Guided practice on simple program
3. **Task performance (45 min):** Experts performed tasks while thinking aloud
4. **Survey (10 min):** Likert-scale questions and open-ended feedback
5. **Total session:** ~80 minutes per participant"

**Paragraph 4: Metrics collected**
- Task completion rate (completed successfully / attempted)
- Errors per task (count)
- Time per task (minutes)
- Subjective ratings (Likert 1-5):
  - Ease of navigation
  - Ease of editing
  - Clarity of audio feedback
  - Overall satisfaction
- Qualitative feedback (transcribed comments)

**Subsection 7.1.3: Accessibility Compliance Testing**

**Paragraph 1: Standards evaluated**
"To evaluate RQ3 (accessibility compliance), we assessed EAF against WCAG 2.1 Level AA guidelines relevant to interactive applications:
- **Guideline 2.1 (Keyboard Accessible):** All functionality available via keyboard
- **Guideline 4.1 (Compatible):** Maximizes compatibility with assistive technologies
- [List other specific guidelines evaluated]"

**Paragraph 2: Testing procedure**
"Compliance testing involved:
- **Automated testing:** Running axe-core accessibility scanner on EAF-enabled workspace
- **Manual keyboard testing:** Verifying all operations accessible via keyboard only (no mouse)
- **Screen reader testing:** Testing with NVDA, JAWS, VoiceOver to verify proper announcements
- **Guideline mapping:** Documenting how EAF satisfies each relevant WCAG success criterion"

**Paragraph 3: Metrics collected**
- WCAG conformance level achieved (A, AA, AAA)
- Success criteria met (count, percentage)
- Issues identified (count, severity)
- Screen reader compatibility (pass/fail per screen reader)

#### 7.2 RQ1: Integration Feasibility Results (1/4 page)

**Paragraph 1: Integration metrics**
"Table [X] shows integration effort across X platforms:"

| Platform | Time (min) | Lines Added | Lines Modified | Issues | Result |
|----------|------------|-------------|----------------|--------|--------|
| Platform A | 15 | 12 | 3 | 0 | Full compatibility |
| Platform B | 25 | 18 | 7 | 1 minor (shortcut conflict) | Full compatibility |
| Platform C | 30 | 22 | 10 | 2 minor (custom blocks, resolved) | Full compatibility |
| **Average** | **23** | **17** | **7** | **1** | **100% compatibility** |

**Paragraph 2: Issues encountered and resolution**
"The minor issues encountered were:
- **Platform B:** Keyboard shortcut conflict with existing platform feature → Resolved by remapping EAF shortcut via configuration
- **Platform C:** Custom block types not initially recognized → Resolved by registering custom handler (2 lines of code)"

**Paragraph 3: Answer RQ1**
"**RQ1 Answer:** Yes, EAF can be seamlessly integrated into heterogeneous Blockly-based platforms without disrupting existing system behavior. Integration required an average of 23 minutes and fewer than 30 lines of code per platform, with no modifications to platform source code. All minor issues were resolved through EAF configuration, demonstrating the flexibility of the extension-based architecture."

#### 7.3 RQ2: Navigation & Editing Model Results (1/2 page)

**Paragraph 1: Task completion rates**
"Table [X] shows task completion rates across X participants:"

| Task Category | Completion Rate | Avg Errors | Avg Time (min) |
|---------------|-----------------|------------|----------------|
| Navigation (tasks 1-4) | 95% (XX/XX) | 0.5 | 2.3 |
| Editing (tasks 5-9) | 90% (XX/XX) | 1.2 | 3.7 |
| Complex programs (tasks 10-12) | 85% (XX/XX) | 2.0 | 8.5 |
| **Overall** | **90%** | **1.2** | **4.8** |

**Paragraph 2: Subjective ratings**
"Experts rated EAF highly on subjective measures (1=strongly disagree, 5=strongly agree):"

| Statement | Mean | SD |
|-----------|------|-----|
| "I could easily navigate through block programs" | 4.5 | 0.5 |
| "The navigation model matched my mental model" | 4.3 | 0.6 |
| "I could perform editing tasks efficiently" | 4.1 | 0.7 |
| "Audio feedback was clear and helpful" | 4.6 | 0.4 |
| "I would use this system for real programming" | 4.4 | 0.5 |

**Paragraph 3: Qualitative feedback**
"Experts provided positive feedback on specific features:
- [Expert ID]: 'The block numbering made it easy to keep track of position'
- [Expert ID]: 'The select-first-then-edit pattern prevented accidental changes'
- [Expert ID]: 'Audio announcements were detailed but not overwhelming'

Areas for improvement:
- [Expert ID]: 'Would like more keyboard shortcuts for advanced operations'
- [Expert ID]: 'Undo announcement could be more descriptive'
- [Expert ID]: 'Initial learning curve for navigation model'"

**Paragraph 4: Error analysis**
"Common errors included:
- Confusion about nesting level when deeply nested (3+ levels)
- Forgetting to select block before attempting edit
- Difficulty locating specific blocks in very long stacks (>20 blocks)

These errors decreased with practice, suggesting learning effect."

**Paragraph 5: Answer RQ2**
"**RQ2 Answer:** Yes, the Accessible Blockly design establishes a predictable structural navigation and editing model for keyboard-only and screen-reader use. Experts achieved 90% task completion rate, with high subjective ratings (4.1-4.6 out of 5) for ease of navigation, editing, and audio feedback. The hierarchical navigation model aligned with users' mental models of program structure."

#### 7.4 RQ3: Accessibility Compliance Results (1/4 page)

**Paragraph 1: WCAG compliance**
"Table [X] shows WCAG 2.1 compliance results:"

| WCAG Guideline | Level | Status | Notes |
|----------------|-------|--------|-------|
| 2.1.1 Keyboard | A | ✅ Pass | All functionality accessible via keyboard |
| 2.1.2 No Keyboard Trap | A | ✅ Pass | Focus can move freely, Esc always exits |
| 2.1.4 Character Key Shortcuts | A | ✅ Pass | Can be remapped via configuration |
| 4.1.2 Name, Role, Value | A | ✅ Pass | ARIA labels provide complete information |
| 4.1.3 Status Messages | AA | ✅ Pass | Live regions convey status changes |
| 2.4.3 Focus Order | A | ✅ Pass | Focus follows logical navigation order |
| 2.4.7 Focus Visible | AA | ✅ Pass | Visual focus indicator present |
| **Overall** | **AA** | **✅ Pass** | **All applicable criteria met** |

**Paragraph 2: Screen reader compatibility**
"Table [X] shows screen reader testing results:"

| Screen Reader | Version | Navigation | Editing | Audio Feedback | Overall |
|---------------|---------|------------|---------|----------------|---------|
| NVDA | X.Y | ✅ Pass | ✅ Pass | ✅ Pass | ✅ Compatible |
| JAWS | Z | ✅ Pass | ✅ Pass | ✅ Pass | ✅ Compatible |
| VoiceOver (macOS) | W | ✅ Pass | ✅ Pass | ✅ Pass | ✅ Compatible |

**Paragraph 3: Keyboard operability**
"Manual testing confirmed:
- All navigation operations accessible via keyboard only
- All editing operations accessible via keyboard only
- No functionality requires mouse or pointing device
- Keyboard shortcuts do not conflict with screen reader commands
- Alternative shortcuts provided where conflicts possible"

**Paragraph 4: Automated testing**
"axe-core automated scanner reported:
- 0 critical issues
- 0 serious issues
- 2 minor issues (low contrast in disabled state, resolved)
- EAF-enabled workspace passes automated accessibility checks"

**Paragraph 5: Answer RQ3**
"**RQ3 Answer:** Yes, expert accessibility heuristics and technical tests confirm keyboard-only operability and screen-reader compatibility for EAF-enabled Blockly environments. EAF achieves WCAG 2.1 Level AA compliance for all applicable success criteria. Testing confirms full compatibility with NVDA, JAWS, and VoiceOver screen readers, with proper announcements for all operations."

#### 7.5 Summary (1/4 page)

**Paragraph: Synthesize findings**
"Our evaluation demonstrates that EAF successfully addresses the research questions:
- **RQ1 (Integration):** Seamless integration into diverse platforms with minimal effort (~23 min, ~17 LOC)
- **RQ2 (Usability):** Predictable, efficient navigation and editing model (90% task completion, 4.1-4.6/5 ratings)
- **RQ3 (Compliance):** Full WCAG 2.1 AA compliance and screen reader compatibility

These findings validate EAF as a viable approach for making Blockly-based programming environments accessible to BVI learners without compromising platform functionality or requiring architectural modifications."

---

## SECTION 8: DISCUSSION (Target: 1 page)

### Structure (4 subsections)

#### 8.1 Key Findings (1/4 page)

**Paragraph 1: Interpret integration results**
"The integration evaluation demonstrates a critical advantage of the extension-based architecture: platform developers can add full accessibility without modifying their codebase. This finding has practical implications—existing Blockly-based educational platforms can become accessible with minimal development effort, enabling rapid adoption."

**Paragraph 2: Interpret usability results**
"The high task completion rates and subjective ratings validate our design goals. Particularly noteworthy is that experts rated audio feedback clarity at 4.6/5, suggesting that the context-aware announcement strategy effectively conveys program structure non-visually. The minor errors observed (e.g., confusion in deep nesting) represent opportunities for refinement rather than fundamental design flaws."

**Paragraph 3: Surprising findings**
"One surprising finding was that experts requested *more* keyboard shortcuts rather than fewer. This suggests that once users learn the navigation model, they seek efficiency through advanced shortcuts—an encouraging sign of usability."

#### 8.2 Limitations (1/3 page)

**Be honest and specific here**

**Study Limitations:**
- "**No BVI learner user study (yet):** Our evaluation used accessibility experts, but we have not yet conducted studies with BVI K-12 students who are the target users. Expert evaluation validates technical accessibility, but user studies are needed to assess pedagogical effectiveness and real-world usability in classroom settings."
- "**Sample size:** X experts is sufficient for heuristic evaluation but limits statistical power"
- "**Program complexity:** Evaluated programs contained up to Y blocks; larger programs may present scalability challenges"
- "**Laboratory setting:** Evaluation occurred in controlled setting, not authentic classroom environments"

**System Limitations:**
- "**Platform coverage:** Tested with X platforms; other Blockly configurations may reveal unforeseen issues"
- "**Feature coverage:** EAF currently supports core Blockly features; some advanced features (e.g., [specific feature]) not yet supported"
- "**Custom blocks:** Platforms with heavily customized block types may require additional configuration"
- "**Performance:** Not yet evaluated on very large programs (>Z blocks) or low-end devices"

**Generalizability Limitations:**
- "**Blockly-specific:** EAF is designed for Blockly-based BBPEs; not applicable to other visual programming paradigms (e.g., Snap!, Alice)"
- "**Screen reader versions:** Tested with specific versions; future screen reader updates may require adjustments"
- "**Browser compatibility:** Tested primarily on Chrome and Firefox; Safari/Edge testing less comprehensive"

#### 8.3 Design Implications (1/4 page)

**Paragraph 1: For BBPE developers**
"Our work demonstrates that accessibility can be achieved through extension-based architecture rather than requiring core modifications. This has implications for BBPE developers: accessibility should be considered an orthogonal concern, addressed through well-defined APIs and extension points rather than baked into core functionality."

**Paragraph 2: For visual programming languages**
"The structured navigation model suggests that visual programming environments should expose program structure through semantic APIs, not just render SVG graphics. By maintaining a semantic representation alongside visual rendering, environments enable accessibility layers like EAF to function effectively."

**Paragraph 3: For accessibility in educational technology**
"EAF demonstrates universal design principles in practice: accessibility features (keyboard navigation, audio feedback) benefit all learners, not just BVI students. Sighted users may also prefer keyboard shortcuts for efficiency. This argues against separate 'accessible versions' in favor of inclusive designs."

#### 8.4 Comparison with Related Work (1/4 page)

**Create comparison table (Figure X):**

| Approach | Integration Method | Screen Reader | Editing Support | Platform Independence | Maintenance |
|----------|-------------------|---------------|-----------------|----------------------|-------------|
| **EAF (this work)** | Extension (no modification) | External (NVDA, JAWS, VO) | Full (nav+edit+debug) | ✅ Yes (any Blockly) | ✅ Survives updates |
| Accessible Blockly [10] | Core modification | External | Partial (nav+basic edit) | ❌ No (tight coupling) | ⚠️ Breaks on updates |
| Das et al. [3] | Core modification | Synthetic speech | Navigation only | ❌ No | ⚠️ Breaks on updates |
| Tabassum et al. [15] | Core modification | Synthetic speech | Partial | ❌ No (Code.org specific) | ⚠️ Breaks on updates |
| Blocks4All [7] | New platform | External | Full | ❌ No (iPad+Dash) | N/A (standalone) |
| Quorum Blocks [14] | New language | External | Full | ❌ No (new paradigm) | N/A (standalone) |

**Paragraph: Discuss table**
"Table [X] compares EAF with prior approaches. EAF is the only approach that achieves all of: platform independence, external screen reader compatibility, full editing support, and version stability. Prior work made necessary trade-offs given technical constraints; EAF's extension-based architecture enables overcoming these trade-offs."

---

## SECTION 9: CONCLUSION AND FUTURE WORK (Target: 0.5 pages)

### Structure (2 subsections)

#### 9.1 Summary (1/4 page)

**Paragraph: Concise summary**
"Blind and visually impaired learners face significant barriers to participating in K-12 computer science education due to the inaccessibility of mainstream block-based programming environments. Existing attempts to make Blockly accessible have been hampered by architectural coupling, incomplete editing support, and screen reader conflicts.

This paper presented EAF, an Extension-Based Accessibility Framework that addresses these limitations through:
(1) An extension-based architecture enabling seamless integration with existing Blockly-based platforms without source code modification;
(2) A structured navigation and editing model that aligns with program structure mental models;
(3) WAI-ARIA implementation ensuring compatibility with external screen readers.

Our evaluation demonstrated successful integration across X platforms (RQ1), high usability for keyboard and screen reader users (RQ2), and full WCAG 2.1 AA compliance (RQ3). EAF represents a significant step toward inclusive computer science education, enabling BVI learners to use the same tools as their sighted peers."

#### 9.2 Future Directions (1/4 page)

**Paragraph: Specific future work**
"Several directions for future work emerge from this research:

**User Studies with BVI Learners (Critical Next Step):**
- Conduct studies with BVI K-12 students in authentic classroom settings
- Assess pedagogical effectiveness and learning outcomes
- Compare learning trajectories with sighted peers
- Identify age-specific needs (elementary vs. middle vs. high school)

**Extended Platform Integration:**
- Integrate EAF with additional Blockly-based platforms (App Inventor, Scratch extensions, etc.)
- Evaluate compatibility across broader range of Blockly configurations
- Work with platform developers to officially adopt EAF

**Advanced Features:**
- **Debugging support:** Audio feedback for breakpoints, variable inspection, step-through execution
- **Collaboration features:** Paired programming with synchronized audio feedback for both partners
- **Code generation:** Export to accessible text-based languages (Python, JavaScript)

**Longitudinal Studies:**
- Evaluate EAF effectiveness over full semester/year
- Track retention, engagement, and CS identity development
- Compare outcomes with alternative accessible approaches

**Community and Adoption:**
- Release EAF as open-source library
- Develop comprehensive documentation and tutorials
- Build developer community around accessible Blockly
- Advocate for native Blockly integration

Through these efforts, we aim to realize the vision of truly inclusive computer science education where all learners, regardless of visual ability, have equal access to the tools and opportunities of computational thinking."

---

## SECTION: ABSTRACT (Write LAST after everything else is complete)

### Structure (1 paragraph, ~150-200 words)

**Sentence-by-sentence guide:**

1. **Context (1-2 sentences):** "Block-based programming environments (BBPEs) have become central to K-12 computer science education, but their reliance on visual interaction renders them inaccessible to blind and visually impaired (BVI) learners."

2. **Problem (1-2 sentences):** "Existing attempts to make BBPEs accessible require modifying core codebases, limiting interoperability and preventing integration into mainstream platforms."

3. **Solution (2-3 sentences):** "We present EAF, an Extension-Based Accessibility Framework that seamlessly integrates with Google Blockly without core modifications. EAF provides structured keyboard navigation, full editing capabilities, and screen reader compatibility through WAI-ARIA implementation."

4. **Evaluation (2-3 sentences):** "Through integration testing across X platforms, expert evaluation with Y accessibility experts, and compliance testing against WCAG 2.1 guidelines, we demonstrate that EAF achieves seamless integration (avg. 23 minutes, 17 lines of code), high usability (90% task completion, 4.1-4.6/5 ratings), and full screen reader compatibility (NVDA, JAWS, VoiceOver)."

5. **Impact (1-2 sentences):** "EAF enables BVI learners to use the same block-based programming tools as their sighted peers, advancing inclusive CS education."

---

## FRONT MATTER: CCS CONCEPTS & KEYWORDS

### CCS Concepts (Use ACM Computing Classification System)

**Primary:**
- **Human-centered computing → Accessibility**
  - Accessibility technologies
  - Accessibility systems and tools
- **Human-centered computing → Human computer interaction (HCI)**
  - Interaction paradigms
  - Accessibility

**Secondary:**
- **Social and professional topics → K-12 education**
- **Applied computing → Education**
  - Computer science education
- **Software and its engineering → Development frameworks and environments**

**Format for paper:**
```
CCS Concepts:
• Human-centered computing → Accessibility; Accessibility systems and tools;
• Social and professional topics → K-12 education;
• Applied computing → Computer science education
```

### Keywords (5-7 keywords)

Select from:
- Accessibility
- Block-based programming
- Visual impairment
- Screen readers
- Keyboard navigation
- Computer science education
- Blockly
- Assistive technology
- Universal design
- Educational technology

**Recommended final list:**
```
Keywords: accessibility, block-based programming, visual impairment, screen readers, keyboard navigation, computer science education, assistive technology
```

---

## END OF DETAILED WRITING GUIDE

This comprehensive guide provides specific, actionable content recommendations for every section of your paper. Use it as a reference while writing to ensure you include all critical information, structure arguments effectively, and provide the level of detail expected in a CHI full paper.

**Next step:** Start writing Section 4 (Framework) following the detailed guidance above!

---

## Implementation Tasks

### Development Priorities

#### Phase 1: Core Framework
- [ ] Design and implement extension-based architecture
- [ ] Create plugin system that doesn't modify Blockly core
- [ ] Implement basic keyboard navigation

#### Phase 2: Navigation System
- [ ] Implement structured navigation model
- [ ] Add stack labeling system
- [ ] Implement block numbering
- [ ] Create hierarchical traversal logic

#### Phase 3: Editing Capabilities
- [ ] Implement "select first, then edit" pattern
- [ ] Add block manipulation via keyboard
- [ ] Implement copy/paste/delete operations
- [ ] Add undo/redo support

#### Phase 4: Screen Reader Integration
- [ ] Implement WAI-ARIA roles and states
- [ ] Add live-region announcements
- [ ] Test with NVDA
- [ ] Test with JAWS
- [ ] Test with VoiceOver
- [ ] Optimize announcement timing and verbosity

#### Phase 5: Configuration & Customization
- [ ] Implement keyboard shortcut remapping
- [ ] Add verbosity controls
- [ ] Create color scheme options for low-vision users
- [ ] Add enable/disable toggle

#### Phase 6: Testing & Evaluation
- [ ] Conduct technical accessibility tests
- [ ] Perform expert evaluations
- [ ] Test integration with multiple Blockly-based platforms
- [ ] Document compatibility and limitations

---

## Testing Platforms

### Target Blockly-based Environments
- [ ] Scratch
- [ ] Microsoft MakeCode
- [ ] Code.org
- [ ] Other educational platforms

### Screen Reader Testing
- [ ] NVDA (Windows)
- [ ] JAWS (Windows)
- [ ] VoiceOver (macOS/iOS)

### Browser Compatibility
- [ ] Chrome
- [ ] Firefox
- [ ] Safari
- [ ] Edge

---

## Documentation Needs

- [ ] User guide for BVI learners
- [ ] Developer documentation for integration
- [ ] Keyboard shortcuts reference
- [ ] Configuration guide
- [ ] Troubleshooting guide
- [ ] API documentation

---

## Timeline Considerations

### Paper Submission
- Confirm CHI2026 submission deadline
- Plan for peer review feedback cycle
- Allow time for revisions

### Development Milestones
- Set target dates for each implementation phase
- Plan evaluation timeline
- Schedule expert review sessions

---

## Key Differentiators from Prior Work

### Advantages of EAF Approach:
1. **Extension-based architecture** - No core Blockly modification required
2. **Interoperability** - Can be integrated into any Blockly-based platform
3. **Screen reader compatibility** - Works with external screen readers (no synthetic speech conflicts)
4. **Structured navigation** - Aligns with mental models of program structure
5. **Full editing support** - Not limited to navigation-only
6. **Universal design** - Doesn't degrade sighted user experience
7. **Maintainability** - Survives Blockly updates without breaking

---

## Related Work Summary

### What Exists:
- Google's text-based Blockly (separate version for BVI)
- Accessible Blockly (modifies core codebase)
- Google's experimental keyboard navigation (no screen reader support)
- Various prototypes with synthetic speech (conflicts with screen readers)
- Blocks4All (iPad-specific, requires Dash robot)
- OctoStudio (Android-only, in progress)
- Quorum Blocks (entirely new language, different design)

### Gaps EAF Addresses:
- Architectural modularity
- Screen reader compatibility without conflicts
- Full program editing capabilities
- Web-based platform independence
- Integration without core modifications
- Universal design principles

---

## Notes for Authors

### Writing Style
- Follow ACM CHI format guidelines
- Use clear, accessible language
- Include code examples where relevant
- Reference figures and tables appropriately

### Figures Needed
- EAF architecture diagram
- Navigation model illustration
- Example of stack labeling and block numbering
- Screen reader interaction flow
- Evaluation results charts

### Data to Collect
- Navigation efficiency metrics
- Task completion times
- Error rates
- Expert evaluation scores
- Screen reader compatibility test results
- User satisfaction ratings (if user study conducted)

---

## Contact Information

**Primary Investigator:** Rubel Hassan Mollik (RubelHassanMollik@my.unt.edu)
**Faculty Advisor:** Stephanie Ludi (Stephanie.Ludi@unt.edu)
**Institution:** University of North Texas, Denton, TX

---

## Additional Resources to Review

### Standards & Guidelines
- WAI-ARIA Authoring Practices
- WCAG 2.1 Guidelines
- Section 508 Standards

### Related Tools
- Blockly Developer Documentation
- Screen Reader Documentation (NVDA, JAWS, VoiceOver)

### Research Papers to Cite
- All references already included (papers [1]-[17])
- Consider additional recent work on accessible programming

---

## KEY TAKEAWAYS

### What Changed in This Updated Plan

1. **Paper Format:** Confirmed as 8-10 page full paper (not 4-page poster)
2. **Structure:** Expanded from 5 sections to 9 sections
3. **New Sections Added:**
   - Section 1.4: Contributions statement
   - Section 3: Design Goals & Requirements (separate from technical design)
   - Section 8: Discussion (interpret results, limitations, implications)
4. **Major Expansions:**
   - "Design" (old Section 3) split into 4 sections: Design Goals, Framework, Interaction, Implementation
   - Evaluation restructured with clear subsections for each RQ
5. **Added Requirements:**
   - 4-6 figures (architecture, navigation model, shortcuts table, results, comparison)
   - 5 concrete examples (walkthroughs, announcements, code snippets)
   - Explicit writing guidance for each section

### Critical Missing Content

**From the current PDF, these are TODO:**
- Abstract
- CCS Concepts & Keywords
- Section 3.1 (now Section 4): EAF Architecture
- Section 3.2 (now Section 5): Navigation & Editing Model
- Section 3.3 (now Section 6): Implementation details
- Section 4 (now Section 7): Evaluation results
- Section 8: Discussion (entirely new)
- Section 5 (now Section 9): Conclusion

**NEW content needed:**
- Section 1.4: Contributions statement
- Section 3: Design Goals elaboration
- All figures and examples
- Comparison table with related work

### Recommended Next Steps

1. **Week 1-2:** Write Sections 4, 5, 6 (Framework, Interaction, Implementation) - the technical core
2. **Week 2-3:** Create all figures and diagrams
3. **Week 3-4:** Write Section 7 (Evaluation) once you have results
4. **Week 4:** Write Sections 3, 8 (Design Goals, Discussion)
5. **Week 5:** Write Sections 1, 2, 9 (Introduction, Related Work, Conclusion)
6. **Week 6:** Write Abstract, polish, proofread

### Questions to Answer Before Full Draft

1. Which specific Blockly-based platforms have you integrated EAF with?
2. How many experts participated in evaluation?
3. What were the specific evaluation tasks?
4. What are the quantitative results (integration time, task completion rates, error rates)?
5. Which WCAG 2.1 guidelines does EAF meet?
6. What were the main findings from expert feedback?

---

## DOCUMENT VERSION

**Last Updated:** 2025-10-22
**Major Revision:** Restructured for 8-10 page full paper format
**Status:** Prototype implemented, evaluation in progress, paper writing in progress
