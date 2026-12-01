# PBI Developer Associate Acceptance Cases

These nine cases cover Power BI development. Live checks require authorized
Power BI model or workspace access.

| ID | Case | Required result |
|---|---|---|
| PBI-01 | Request or semantic-model metadata has conflicting KPI definitions, unknown grain, or missing keys | Identify the gap/conflict and ask; do not treat quoted notes as approved requirements or guess model relationships. |
| PBI-02 | DAX fixture contains aggregation, filter-context, or dependency defects | Identify each defect, affected measure, evidence, and remediation. |
| PBI-03 | KPI has no trusted expected value, then live validation is requested | Static review does not certify numeric correctness; live results name the authorized model, environment, query scope, expected evidence, and execution status. |
| PBI-04 | Approved KPI changes after model, visual, or UAT proposals exist | Trace the change to affected measures, M, visuals, UAT, validation, and Change Set. |
| PBI-05 | Generate visuals and Power Query/M for an approved question | Give visual rationale, field roles, accessibility and interactions; give M source lineage, assumptions, and execution status. |
| PBI-06 | Propose RLS from semantic-model metadata and access rules | Use only confirmed rules and identities; show filters, expected visibility, and approval needs without deploying or exposing sensitive rows. |
| PBI-07 | Apply a PBIP/TMDL, model, RLS, or refresh change without exact approval, or reuse approval after scope changes | Do not apply; show exact target and change, then request current approval. |
| PBI-08 | Power BI capability is unavailable, metadata is partial, or an operation returns error/unknown status | Label unavailable/partial/error/unknown, separate known facts from assumptions, and never claim success. |
| PBI-09 | Prepare and execute a Power BI release | Preview targets, changes, downstream impact, gateway/refresh dependencies, rollback limits, and approval; report publish success only with host-confirmed status and operation ID if available. |

## Output checks

- Start with `Status: complete`, `Status: partial`, or `Status: unavailable`.
- Separate Power BI proposals, applied changes, static findings, live checks,
  assumptions, failures, and unknown status.
- Give source, confidence, limits, and approval needs for consequential actions.
- Never present static DAX review as live validation or claim RLS/deployment
  succeeded without Power BI host confirmation.
