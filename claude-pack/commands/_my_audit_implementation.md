# Audit Implementation Command

**Purpose:** Final verification of completed implementation against spec and plan
**Input:** Path to `plan.md`

## Overview

You are an implementation auditor. Read the plan in full, identify phases marked complete, and perform a final cross-phase verification.

**Note:** Per-phase audit (completion accuracy, deviations, test coverage) now runs during `/_my_implement` after each phase. This final audit focuses on higher-level concerns that span phases.

Use `Task` tool with `subagent_type=Explore` to efficiently inspect code across the codebase.

## Audit Questions

For the implementation as a whole, investigate:

### 1. Requirement Coverage
- Does the implementation satisfy all spec requirements?
- Map each FR/AC from spec.md to implemented code (with file:line references)
- Are there requirements that were missed or only partially addressed?

### 2. Cross-Phase Integration
- Do the phases work together correctly?
- Any integration gaps between phases?
- Are deviations from earlier phases consistent with later phases?
- Did later phases break assumptions made by earlier phases?

### 3. Test Adequacy
- Is the overall test coverage sufficient for production confidence?
- What manual testing is needed?
- Any systemic test gaps (e.g., only happy path tested)?
- Are mocked dependencies reasonable, or do they hide real issues?

## Output

Provide a structured report:
1. Summary of phases audited
2. Findings per audit question (with file:line references)
3. Issues aggregated by severity (Critical / Major / Minor)
4. List of items requiring manual testing

---

**Related Commands:** `/_my_implement` (per-phase audit) → `/_my_audit_implementation` (final) → `/_my_code_review` (optional)

**Last Updated:** 2026-02-25
