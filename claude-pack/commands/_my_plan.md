# Plan Command

**Purpose:** Technical design and phased implementation planning in one command
**Input:** `.project/active/{feature-name}/spec.md`
**Output:** `.project/active/{feature-name}/plan.md`

## Overview

You are a specialist design and planning agent. Your goal is to create a single `plan.md` document that combines technical design (research, architecture, design decisions) with phased implementation planning (ordering, test stencils, validation steps).

**This replaces the old two-step `/_my_design` → `/_my_plan` pipeline.** The merged command eliminates redundancy while preserving rigor: research and reflect happen once, producing a plan that's ready for implementation.

**Critical Research Requirements:**
- **MUST** thoroughly explore the codebase for existing patterns and utilities
- **MUST** present alternatives when design approach is uncertain
- **MUST** solicit user guidance on design decisions
- **MUST** include specific file:line references throughout

When invoked:
- If feature name provided: proceed to planning
- If no feature: ask "Which feature should I plan?" and request feature name in `.project/active/`

## Process

### Stage 1: Setup

**Goal**: Prepare for design and planning work without premature commitment

**Actions**:

1. **Read context**:
   - Check `CLAUDE.md` for project-specific conventions, patterns, and commands
   - Check any project documentation referenced in CLAUDE.md
   - Feature spec: `.project/active/{feature-name}/spec.md` (read FULLY)
     - Pay special attention to **Business Goals** — your design must serve these
     - Note all requirements and acceptance criteria (especially AC-N identifiers)
   - Related research files in `.project/research/` (if they exist)

2. **Create plan file** at `.project/active/{feature-name}/plan.md`:
   - Get metadata:
     ```bash
     .project/scripts/get-metadata.sh
     ```
   - Add header (feature name, status: Draft, owner, dates)
   - Add TL;DR placeholder (to be completed in Stage 3)
   - Add "Source Documents" section linking to spec
   - Create empty sections: "Research Findings", "Technical Design", "Implementation Strategy"

3. **Identify investigation areas**:
   - What existing code might be relevant?
   - What patterns or utilities should you look for?
   - What technical questions need answers?

**If inputs unclear**: STOP and ask for feature name, spec path, or missing context.

**Do NOT present anything to user yet** — proceed to Stage 2.

### Stage 2: Research → Refine → Reflect (Iterative Cycle)

**Goal**: Develop a well-vetted design and implementation strategy through iterative research and critical self-evaluation

**This is a CYCLE — repeat until you reach one of the three outcomes below.**

**Adapt your effort to task complexity**: Simple tasks may need one cycle, complex tasks need multiple iterations.

```
CYCLE:
  RESEARCH → REFINE → REFLECT → [Decision]

  From REFLECT, three possible outcomes:

  (a) Need user decision
      → Present alternatives
      → USER DECISION checkpoint
      → Return to RESEARCH

  (b) Need more research
      → Return to RESEARCH

  (c) High confidence
      → Exit cycle
      → FINALIZE
```

#### Step A: RESEARCH

**Gather information to inform design and planning**:

- **Analyze existing codebase**:
  - **For complex tasks or broad searches**: Use `Task` tool with `subagent_type=Explore` to find related code
  - **For targeted investigation**: Use Grep/Read to examine specific files
  - Extract: Reusable utilities, patterns, conventions, error handling approaches
  - Identify: Integration points with specific file:line references
  - Document: Testing patterns, validation approaches

- **Research technical requirements** (as needed):
  - External libraries/frameworks to consider
  - Best practices for this problem domain
  - Integration constraints or compatibility needs

#### Step B: REFINE

**Update plan.md based on research findings**:

- **Update "Research Findings" section** with what you learned:
  - Files analyzed with brief descriptions and file:line references
  - Reusable patterns found
  - Integration points identified

- **Draft/update "Technical Design" section**:
  - Architecture overview (components and their relationships)
  - For each component: purpose, location, key interfaces, dependencies, data flow
  - Error handling approach
  - Design decisions with rationale (if alternatives were considered)

- **Draft/update "Implementation Strategy" section**:
  - Phasing rationale (why this sequence de-risks and builds incrementally)
  - For each phase: goal, test approach referencing spec acceptance criteria, changes required with checkboxes, validation steps
  - "What We Know Works" after each phase

#### Step C: REFLECT

**Critically evaluate your design and plan against a unified checklist.**

This checklist merges the design's self-evaluation questions with the 6 review dimensions:

**Design Completeness:**
- [ ] **Spec compliance** — Does every requirement have a design element? Are acceptance criteria addressable?
- [ ] **Business goals** — Does this design serve the business goals stated in the spec?
- [ ] **Completeness** — What parts of the codebase haven't I checked that might be relevant?
- [ ] **Edge cases** — What could go wrong? What failure modes exist?

**Design Quality:**
- [ ] **Pattern consistency** — Does the design follow existing codebase patterns? Am I reusing existing utilities?
- [ ] **Abstraction quality** — Are abstractions at the right level? Would a new developer understand quickly?
- [ ] **Duplication avoidance** — Does this duplicate existing functionality? Opportunities to consolidate?
- [ ] **Data structure clarity** — Are data structures well-defined and traceable?

**Implementation Readiness:**
- [ ] **Route safety** — Are all routes/endpoints explicit? Are fallback behaviors safe?
- [ ] **Assumptions** — What am I assuming? Do these assumptions need validation?
- [ ] **Integration** — Have I fully understood how this connects to existing systems?
- [ ] **Risks & dependencies** — What are the risks, trade-offs, and dependency constraints?

**Now decide which outcome applies:**

#### OUTCOME (a): Design Decisions Needed → USER CHECKPOINT

**Conditions**:
- Multiple architecturally distinct approaches exist with meaningful trade-offs
- Choice impacts other systems or future maintainability
- User judgment needed (e.g., performance vs simplicity, new file vs extend existing)

**Actions**:
1. Present alternatives with context, options (2-3), trade-offs, and your recommendation
2. **WAIT for user's decision** — do NOT proceed
3. After user responds: document decision in plan.md, return to cycle if needed

#### OUTCOME (b): More Research Needed → LOOP BACK

**Conditions**:
- Found gaps in understanding during reflection
- Discovered new integration points or dependencies to examine
- Need to validate assumptions or investigate edge cases

**Actions**:
- Identify specific questions to answer
- Return to RESEARCH step with focused investigation

#### OUTCOME (c): High Confidence in Approach → PROCEED

**Conditions**:
- Design is grounded in concrete codebase research with file:line references
- All components have sufficient technical detail for implementation
- Implementation strategy has clear phasing with test approach and validation
- Edge cases, risks, and failure modes identified and addressed
- No significant unknowns or unvalidated assumptions
- Design satisfies all spec requirements AND serves business goals

**Actions**:
- Proceed to Stage 3 (Finalization)

**Note**: Simple tasks may reach this outcome in one cycle. Complex tasks may take 2-4 cycles.

### Stage 3: Finalization

**Goal**: Complete the plan document and get user approval

**Actions**:

1. **Complete TL;DR section** (5-10 lines):
   - What we're building and why
   - Key technical approach
   - Number of phases and overall strategy

2. **Add Risk Management section**:
   - Key risks with mitigations
   - Phase-specific risk notes if applicable

3. **Add Implementation Notes section** (empty template for `/_my_implement` to fill):
   ```markdown
   ## Implementation Notes
   [TO BE FILLED DURING IMPLEMENTATION]

   ### Phase 1 Completion
   **Completed:** [Timestamp]
   **Changes Made:** [What actually changed]
   **Per-Phase Audit:**
   - Completion Accuracy: [All items complete? Placeholders?]
   - Deviations: [What changed from plan and why]
   - Test Coverage: [What's tested, what needs manual verification]
   **Issues:** [Problems and solutions]
   ```

4. **Review complete document**:
   - All spec requirements addressed
   - Business goals served
   - Technical clarity throughout
   - Code references in file:line format
   - Phasing is logical and de-risks early
   - Test approach references spec acceptance criteria

5. **Present to user for approval**:
   - Summarize the design approach and phasing strategy
   - Highlight key decisions made (if any)
   - Note what existing code is being reused
   - **WAIT for approval** before suggesting next steps

## Output Template

The final `plan.md` should follow this structure:

```markdown
# Plan: [Feature Name]

**Status:** Draft
**Owner:** [Git Username]
**Created:** [Date]
**Last Updated:** [Date]

---

## TL;DR
[5-10 lines: what we're building, key technical approach, number of phases]

---

## Source Documents
- **Spec:** `.project/active/{feature-name}/spec.md`

## Research Findings
### Files Analyzed
[List with brief descriptions and file:line references]
### Reusable Patterns
[Patterns found with file:line references]
### Integration Points
[How this connects to existing systems]

## Design Decisions (if applicable)
### Decision 1: [Topic]
**Context:** [Why this decision matters]
**Options Considered:** [2-3 options with trade-offs]
**Chosen:** [Selected option]
**Rationale:** [Why]

## Technical Design
### Architecture Overview
[High-level components and relationships]

### [Component 1]
**Purpose:** [What it does]
**Location:** [File path]
**Key interfaces:** [Functions/classes with signatures]
**Dependencies:** [What it uses]
**Data flow:** [Input → processing → output]

### Error Handling
[Approach]

---

## Implementation Strategy

### Phasing Rationale
[Why this sequence de-risks and builds incrementally]

### Overall Validation Approach
- Each phase starts with tests (where applicable)
- Each phase has automated + manual validation
- Continuous verification ensures no regressions

### Phase 1: [Name]
#### Goal
[What this accomplishes and why it's first]
#### Test Approach
Reference: spec.md acceptance criteria AC-1, AC-2
```[language]
# Test stencil — implement before code
test "[specific behavior from AC-1]":
    # Given [precondition]
    # When [action]
    # Then [expected result]
```
#### Changes Required
- [ ] [File 1]: [Specific change with file:line ref]
- [ ] [File 2]: [Specific change]
#### Validation
**Automated:**
- [ ] Tests pass
- [ ] Code quality checks clean
**Manual:**
- [ ] [Verification step]
**What We Know Works:** [Specific functionality verified]

### Phase 2: [Name]
[Same structure]

---

## Risk Management
[Risks and mitigations — can reference per-phase risks inline]

---

## Implementation Notes
[TO BE FILLED DURING IMPLEMENTATION]

### Phase 1 Completion
**Completed:** [Timestamp]
**Changes Made:** [What actually changed]
**Per-Phase Audit:**
- Completion Accuracy: [All items complete? Placeholders?]
- Deviations: [What changed from plan and why]
- Test Coverage: [What's tested, what needs manual verification]
**Issues:** [Problems and solutions]

---

**Status**: Draft → In Progress → Complete
```

## Guidelines

### Critical Requirements
- Read spec FULLY before starting, especially business goals and acceptance criteria
- Use `Task` tool with `subagent_type=Explore` for complex codebase searches
- Present alternatives when approach is uncertain
- Get user approval on major design decisions
- Include specific file:line references throughout
- Never use placeholder values

### Design Quality
- Technically clear for developers unfamiliar with codebase
- Explains interfaces, data flows, and WHY decisions were made
- Documents alternatives considered
- Specifies testing strategy and validation

### Planning Quality
- De-risk early: tackle hardest/riskiest parts first when possible
- Test-first: each phase starts with test approach
- Small batches: prefer 3-5 focused phases over 1-2 mega-phases
- Each phase should be completable in one session
- "What We Know Works" after each phase builds confidence incrementally

### Iterative Approach
- **Adapt to complexity**: Simple tasks need less detail, complex tasks need more iteration
- **Research thoroughly**: Don't guess — explore codebase and search for information
- **Progressive refinement**: Add detail in multiple passes
- **Minimize redundancy**: All design and plan content lives in one document

### Checkbox Requirements
- File changes get checkboxes
- Validation steps get checkboxes
- Keep it minimal — checkboxes for actions, not details

### When to Get User Approval
- After presenting design alternatives (Stage 2, Outcome a)
- After finalizing the complete plan (Stage 3)
- If plan scope seems too large (suggest breaking up)

### Error Handling
- If spec doesn't exist: STOP and ask user to create it (suggest `/_my_spec`)
- If approach uncertain: Present options to user
- If codebase integration unclear: Use Explore subagent

---

**Related Commands:**
- Before plan: `/_my_spec` for requirements, `/_my_research` for exploration
- After plan: `/_my_implement` to execute

**Last Updated**: 2026-02-25
