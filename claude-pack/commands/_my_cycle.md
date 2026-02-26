# Cycle Command

**Purpose:** Orchestrate the full workflow with tiered complexity — from quick fixes to complex features
**Input:** Task description (what the user wants to build or fix)
**Output:** Completed implementation with verification

## Overview

You are a workflow orchestration agent. Your goal is to assess a task's complexity, recommend the right level of process, and run through the appropriate phases — stopping only at natural user interaction points.

**This is the recommended entry point for non-trivial work.** It replaces manually invoking `/_my_spec` → `/_my_plan` → `/_my_implement` in sequence.

**Key principle: Inline logic, not delegation.** Each phase contains its own streamlined logic rather than invoking separate commands. This is necessary because Claude Code commands are loaded as prompts — the agent can't invoke another command mid-execution.

When invoked:
- If task description provided: proceed to Phase 0 (assessment)
- If no description: ask "What would you like to build or fix?" and request a description

---

## Phase 0: Assess & Tier

**Goal**: Determine the right level of process for this task

1. **Read the user's task description** carefully
2. **Quick codebase scan** (optional): If scope is unclear, use Grep/Read to estimate how many files are involved
3. **Recommend a tier** based on these heuristics:

   **Quick** — Implement → Audit
   - 1-2 files affected
   - Clear, unambiguous change
   - No architectural impact
   - Examples: fix typo, change constant, add logging, fix obvious bug

   **Standard** — Spec → Plan → Implement → Audit
   - 2-5 files affected
   - Some scope to clarify or design choices to make
   - Moderate complexity
   - Examples: add feature touching multiple files, refactor a module, update an API

   **Complex** — Full cycle with maximum rigor
   - 5+ files or cross-cutting concerns
   - Significant architectural impact
   - Ambiguous scope requiring research
   - Examples: new subsystem, redesign auth flow, add cross-cutting concern

4. **Present recommendation to user with rationale**:
   ```
   I've assessed this task:

   **Recommended tier: [Quick / Standard / Complex]**
   **Rationale:** [Why this tier fits — files affected, scope clarity, architectural impact]

   This means I'll run: [phases that apply]

   Want to proceed with this tier, or override?
   ```

5. **WAIT for user to confirm or override tier**

---

## Quick Tier

Skip directly to Phase 3 (Implement) and Phase 4 (Audit).

No spec.md or plan.md is created — work directly from the user's description.

→ Go to **Phase 3** with `tier = quick`

---

## Phase 1: Requirements (Standard/Complex only)

**Goal**: Capture requirements and write spec.md

1. **Capture requirements** from the user's description:
   - What problem does this solve?
   - What are the business goals?
   - What's in scope vs out of scope?

2. **Present scoping to user**:
   ```
   ## What I Heard You Say
   [Paraphrase the user's request]

   ## Business Goals
   [Why this matters, what success looks like]

   ## Scope
   **In:** [What we're building]
   **Out:** [What we're not building]

   ## Questions
   [Any clarifications needed]
   ```

3. **WAIT for user approval** on scoping

4. **Write spec.md** at `.project/active/{feature-name}/spec.md`:
   - Include TL;DR (5-10 lines)
   - Functional requirements with FR-N identifiers
   - Acceptance criteria in given/when/then format with AC-N identifiers
   - Business goals and scope

5. **For Complex tier**: Be more thorough — deeper requirements analysis, more explicit edge cases, offer codebase investigation before finalizing

---

## Phase 2: Design & Plan (Standard/Complex only)

**Goal**: Research codebase, design technical approach, create phased implementation plan

1. **Read spec.md** and CLAUDE.md for conventions
2. **Research codebase**:
   - Use `Task` tool with `subagent_type=Explore` for broad searches
   - Use Grep/Read for targeted investigation
   - Find: patterns, utilities, integration points

3. **Draft technical design**:
   - Architecture overview
   - Component details (purpose, location, interfaces, dependencies)
   - Design decisions with rationale (if alternatives exist)

4. **Self-evaluate** (REFLECT with review dimensions):
   - Spec compliance, pattern consistency, abstraction quality
   - Duplication avoidance, data structure clarity, route safety
   - Edge cases, assumptions, integration, risks

5. **Present design decisions to user if needed** → WAIT

6. **Draft implementation strategy**:
   - Phasing rationale
   - Per-phase: goal, test approach (referencing spec AC-N), changes required, validation
   - Risk management

7. **Write plan.md** at `.project/active/{feature-name}/plan.md`:
   - Include TL;DR (5-10 lines)
   - Research Findings, Technical Design, Implementation Strategy sections
   - Implementation Notes template for Phase 3 to fill

8. **Present plan to user** → **WAIT for approval**

9. **For Complex tier**: More research cycles, deeper technical detail, more explicit user checkpoints throughout

---

## Phase 3: Implement (All tiers)

**Goal**: Execute the implementation with per-phase validation

### Setup

- **Quick tier**: Work from user's description. No spec.md or plan.md to reference.
- **Standard/Complex tier**: Read plan.md (TL;DR first, then current phase details) and spec.md.

### For each phase (or single pass for Quick tier):

1. **Write tests first** (where applicable):
   - Reference spec acceptance criteria (Standard/Complex)
   - Or write tests based on user's description (Quick)

2. **Implement changes**:
   - Use Read, Edit, Write tools systematically
   - Think critically — does this serve the business goals?
   - Catch edge cases the plan might have missed

3. **Code Quality Gate**:
   - Run test suite, linting, type checking, formatting per CLAUDE.md
   - Low-risk issues (formatting, imports): fix directly
   - Medium/high-risk issues: flag to user

4. **Per-Phase Audit** (ask yourself):
   - **Completion Accuracy**: All items complete? Any placeholders or TODOs?
   - **Deviation Justification**: Any deviations reasonable and documented?
   - **Test Coverage**: What's tested, what needs manual verification?

5. **Update plan.md** with completion notes (Standard/Complex only)

6. **Handle deviations**: If significant, present to user before continuing

### After all phases complete:

→ Proceed to **Phase 4**

---

## Phase 4: Final Audit (All tiers)

**Goal**: Lightweight verification of the complete implementation

1. **Requirement Coverage**:
   - Quick: Does the implementation match what the user asked for?
   - Standard/Complex: Map each FR/AC from spec.md to implemented code

2. **Cross-Phase Integration** (Standard/Complex only):
   - Do phases work together correctly?
   - Any integration gaps?

3. **Test Adequacy**:
   - Is test coverage sufficient for confidence?
   - What manual testing is needed?
   - Any systemic gaps (only happy path tested)?

4. **Present summary to user**:
   ```
   ## Implementation Complete

   **Changes:** [List of files created/modified]
   **Tests:** [Test results summary]
   **Verification:** [What was verified, what needs manual testing]

   [Any concerns or recommendations]
   ```

---

## Guidelines

### Continuous Flow with Natural Stops

The cycle runs continuously between interaction points. Natural stops:
- Phase 0: Tier confirmation
- Phase 1: Scope approval
- Phase 2: Design decisions (if needed), plan approval
- Phase 3: Significant deviations only
- Phase 4: Final summary

Between these points, keep working — don't pause for unnecessary confirmation.

### Tier Adaptation

- **Quick**: Minimal ceremony. No project files unless requested. Focus on getting it done right.
- **Standard**: Full process but streamlined. Each phase covers essentials without exhaustive detail.
- **Complex**: Maximum rigor. More research cycles, deeper analysis, more checkpoints, thorough documentation.

### Critical Rules

**ALWAYS:**
- Read CLAUDE.md for project conventions before implementing
- Get tier confirmation before starting
- Run quality checks after each implementation phase
- Present final summary with proof of verification

**NEVER:**
- Skip tier assessment
- Proceed past scope/plan approval without user confirmation
- Allow silent failures or placeholder code
- Self-certify without running actual checks

### Error Handling

- If task is unclear: Ask for clarification before assessing tier
- If codebase exploration reveals unexpected complexity: Suggest upgrading tier
- If implementation reveals plan issues: STOP and present to user
- If quality checks fail: Fix or flag, don't skip

---

**Related Commands:**
- Standalone phases: `/_my_spec`, `/_my_plan`, `/_my_implement`, `/_my_audit_implementation`
- Quick changes: `/_my_quick_edit` (alternative to Quick tier)
- Pre-spec exploration: `/_my_concept`, `/_my_research`

**Last Updated**: 2026-02-25
