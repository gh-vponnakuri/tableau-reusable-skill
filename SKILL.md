---
name: tableau-reusable-skill
description: Create, refactor, and document reusable Tableau analytics components such as calculated fields, parameter-driven logic, level-of-detail (LOD) expressions, table calculations, and dashboard conventions. Use when Codex needs to help design maintainable Tableau workbooks, standardize KPI definitions, debug calculation behavior, or generate reusable templates/checklists for Tableau development.
---

# Tableau Reusable Skill

Follow this workflow when helping with Tableau authoring tasks.

## 1) Clarify the target outcome

Ask for the workbook goal and business metric definition before proposing formulas.
Capture:
- Grain of analysis (row-level, customer-level, order-level, date-level)
- Required dimensions and filters
- Required output format (number, percent, label, bucket)
- Whether logic must be reusable across dashboards/workbooks

If requirements are missing, state assumptions explicitly.

## 2) Design reusable building blocks first

Prefer composable calculated fields over one monolithic formula.
Use this decomposition pattern:
1. Base measures (atomic metrics)
2. Standardized filters/flags (eligibility conditions)
3. Derived KPIs (ratios, rates, period deltas)
4. Presentation fields (labels, colors, bands)

Name fields predictably (for example: `m_`, `f_`, `kpi_`, `viz_` prefixes) and keep one purpose per field.

## 3) Choose the right Tableau computation type

Select expression type intentionally:
- Use **row-level calculations** for per-record transformations.
- Use **aggregate calculations** for worksheet-level metrics.
- Use **LOD expressions** (`FIXED`, `INCLUDE`, `EXCLUDE`) when metric grain differs from viz grain.
- Use **table calculations** for post-aggregate window logic.
- Use **parameters** for user-controlled branching and what-if analysis.

When suggesting a formula, include one sentence explaining why this computation type is appropriate.

## 4) Guard for correctness and edge cases

For every KPI, include safeguards:
- Prevent divide-by-zero (`NULLIF`-style pattern in Tableau form).
- Handle null behavior intentionally (`IFNULL`, `ZN`, or explicit null pass-through).
- Clarify filter-order implications, especially with `FIXED` LODs.
- Validate date logic for fiscal vs calendar periods.

Always provide a short test matrix with at least 3 scenarios (normal, null/zero edge, filtered context).

## 5) Provide implementation-ready output

When delivering a solution, provide:
1. Field list in dependency order
2. Exact Tableau formula for each field
3. Validation steps in worksheet order
4. Reuse notes (where else the field can be applied)
5. Performance notes (cardinality, expensive table calcs, extract considerations)

Keep formulas copy/paste ready.

## 6) Refactor and documentation pass

If updating existing logic:
- Preserve outward field contracts where possible.
- Note any breaking change in semantics.
- Provide migration notes from old field names to new names.

Add concise documentation per field:
- Purpose
- Grain
- Inputs
- Output type
- Known caveats

## Output template

Use this response structure unless the user asks otherwise:

1. **Assumptions**
2. **Calculated Fields (in order)**
3. **Why this works**
4. **Validation checklist**
5. **Reuse + performance notes**

## Practical defaults

If the user does not specify conventions:
- Default to explicit null handling.
- Default to separate base and presentation calculations.
- Prefer `FIXED` LOD for reusable KPI denominators, then explain filter behavior.
- Keep each field under ~8 logical branches before splitting.
