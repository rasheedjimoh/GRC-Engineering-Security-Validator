# GRC Engineering Security Validator

<img width="1672" height="941" alt="image" src="https://github.com/user-attachments/assets/f9afaddd-dd8c-4a49-afb3-8041bfeff1aa" />


# GRC Engineering SOC 2 Evidence Validation Agent Report

## 1. Executive Summary

The GRC Engineering SOC 2 Evidence Validation Agent is a technical validation layer for an Agentic AI security application. Its purpose is to test whether SOC 2-aligned controls are operating with evidence, not just documented as design intent.

The agent validates runtime control behavior across identity, access control, least privilege, logging, evidence generation, risk scoring, data classification, transport security, incident evidence, policy enforcement, change management, access reviews, vendor risk, and control-to-evidence mapping.

This project matters because many systems can describe controls but cannot prove that the controls executed, generated complete evidence, and produced retrievable audit artifacts. This agent treats those gaps as validation failures or partial results.

Evidence outcome:

| Status | Count |
| ------ | ----: |
| PASS | 0 |
| PARTIAL | 9 |
| FAIL | 3 |
| NOT TESTED | 0 |
| NOT APPLICABLE | 0 |

The evidence supports meaningful runtime enforcement for protected AI/model-facing actions, including denied actions, approval-required actions, restricted-data attempts, and production non-TLS traffic. However, no control is marked PASS because identity authentication is not independently proven, evidence immutability is limited, and several governance workflows remain incomplete.

This report does not claim SOC 2 compliance, certification, audit approval, or formal attestation.

## 2. Project Purpose

This project exists to show how GRC requirements can be converted into engineering checks that produce evidence. It demonstrates that compliance should not depend only on policy documents, screenshots, or manual statements.

Documentation-only compliance is weak because it often proves what a team intended, not what actually happened at runtime. Runtime evidence matters because it can show who acted, what action was attempted, what control was evaluated, what decision was made, why the decision happened, when it happened, and where the evidence can be retrieved.

Agentic AI systems need stronger evidence validation because model-facing actions may involve sensitive prompts, external services, tool execution, autonomous decisions, and data movement. For these systems, controls must be tested directly: allowed actions, denied actions, approval-required decisions, restricted-data handling, and failed evidence paths all need proof.

The project supports security, GRC, AppSec, and AI security teams by demonstrating how to validate controls in a repeatable, evidence-backed way.

## 3. Problem Statement

Many systems claim controls exist but cannot prove:

- The control executed.
- The control generated evidence.
- The evidence is complete.
- The evidence maps to a control.
- The evidence can be retrieved later.
- Failed or denied actions are captured.
- High-risk actions are approved.
- Model-facing actions are governed.

This project addresses that gap by validating SOC 2-aligned control operation through tests, runtime evidence sampling, control-to-evidence mapping, auditor request simulation, and public-safe reporting.

## 4. System Overview

At a high level, the agent performs these functions:

- Evidence validation engine: evaluates whether controls have proof of operation.
- Control test runner: uses safe tests and synthetic runtime samples to validate allow, deny, and approval-required paths.
- Evidence quality reviewer: checks completeness, traceability, timestamp quality, control mapping, and tamper-evidence limitations.
- Auditor request simulator: asks practical audit-style questions and records whether evidence can answer them.
- Control-to-evidence mapper: links SOC 2-style control areas to retrievable evidence artifacts.
- Failed-control reporter: marks weak or missing controls as PARTIAL or FAIL with remediation steps.
- Public-safe report generator: produces GitHub-ready documentation without exposing source code or sensitive data.
- Redaction and exclusion workflow: separates public evidence summaries from private raw logs and runtime artifacts.

## 5. Architecture

```mermaid
flowchart LR
  Inputs[System Actions and Evidence Sources] --> Validator[Evidence Validation Agent]
  Validator --> ControlTests[Control Test Runner]
  Validator --> EvidenceReview[Evidence Quality Review]
  Validator --> AuditorSim[Auditor Request Simulation]
  Validator --> Mapping[Control-to-Evidence Mapping]
  ControlTests --> Results[Pass / Partial / Fail / Not Tested]
  EvidenceReview --> Quality[Completeness / Traceability / Timestamp / Integrity]
  AuditorSim --> Requests[Audit-Style Evidence Responses]
  Mapping --> Report[Professional GRC Engineering Report]
  Report --> PublicDocs[GitHub-Safe Evidence Package]
```

The validation flow starts with system behavior and evidence sources: protected API actions, automated tests, generated runtime evidence, security logs, incident records, and existing documentation. The evidence validation agent checks whether controls exist, execute, generate evidence, and produce evidence of sufficient quality.

The output is a GitHub-safe evidence package that summarizes control status, supporting evidence, limitations, and remediation priorities without publishing source code, raw logs, secrets, private URLs, or sensitive identifiers.

## 6. Controls Validated

| Control Area | SOC 2-Style Mapping | Validation Goal | Status | Evidence |
| ------------ | ------------------- | --------------- | ------ | -------- |
| Identity and authentication | CC6.1 | Prove sensitive actions are tied to authenticated actors. | FAIL | Missing identity denial event exists, but trusted auth source is not proven. |
| Access control | CC6.1, CC6.2, CC6.3, CC6.6 | Prove protected actions are allowed, denied, or approval-gated based on actor context and scope. | PARTIAL | Runtime allow, deny, missing scope, and approval-required evidence. |
| Least privilege | CC6.1, CC6.3, CC6.6 | Prove actors cannot execute actions outside required scope. | PARTIAL | Missing-scope denial evidence. |
| Access review | CC6.2 | Prove periodic reviews exist for identities and privileged access. | FAIL | No access review evidence found. |
| Change management | CC8.1, CC8.2 | Prove material changes have approval, traceability, tests, and rollback evidence. | PARTIAL | Test/build evidence exists; approval gate is missing. |
| Logging and monitoring | CC7.2, CC7.3 | Prove control-relevant actions generate structured logs. | PARTIAL | Six generated security log records. |
| Incident detection and response | CC7.4, CC7.5 | Prove high-risk or denied events generate incident evidence. | PARTIAL | Six generated incident records. |
| Continuous risk assessment | CC3.2 | Prove risk scoring affects runtime decisions. | PARTIAL | High-risk and critical-risk runtime events. |
| Policy enforcement | CC2.1, CC2.2 | Prove executable policies produce decisions and evidence. | PARTIAL | Policy IDs and versions in runtime evidence. |
| Data classification | CC6.5, CC8.2 | Prove restricted data is blocked before sensitive processing. | PARTIAL | Restricted-data denial evidence. |
| Encryption and transport security | CC6.1, CC6.5, CC8.1, CC8.2 | Prove production non-TLS traffic is blocked. | PARTIAL | Production non-TLS denial evidence. |
| Vendor/model/tool/dependency risk | CC9.2 | Prove dependencies and external model/tool risks are assessed. | FAIL | Package metadata exists, but no formal risk register. |
| Control-to-evidence mapping | All applicable | Prove control claims map to retrievable evidence. | PARTIAL | Control map and runtime evidence IDs exist; retrieval is manual. |

## 7. Evidence Validation Methodology

The agent validates controls by testing evidence, not by trusting claims.

Validation steps:

- Control existence check: verifies whether a control exists in code, tests, configuration, workflow, or generated evidence.
- Control execution check: validates whether the control actually runs during relevant actions.
- Evidence generation check: confirms whether allowed, denied, approval-required, and high-risk actions produce evidence.
- Evidence quality check: reviews actor attribution, timestamp, trace ID, evidence ID, decision, reason, control ID, policy ID, and storage reference.
- Negative testing: validates missing identity, missing scope, restricted data, and non-TLS cases.
- Denied-action sampling: prioritizes blocked and approval-required paths because they prove enforcement.
- Auditor request simulation: tests whether realistic evidence requests can be answered.
- Evidence traceability review: links control IDs to evidence IDs, trace IDs, evidence files, and validation status.
- Redaction review: confirms public reports exclude sensitive data and implementation details.
- Public/private evidence separation: keeps raw runtime evidence private and publishes only sanitized summaries.

## 8. Evidence Quality Criteria

| Evidence Quality Area | Requirement | Result | Notes |
| --------------------- | ----------- | ------ | ----- |
| Completeness | Evidence should include actor, action, resource, decision, reason, timestamp, control ID, policy ID, evidence ID, trace ID, and storage reference. | PARTIAL | Core fields exist; auth method, classification method, risk rationale, and enforcement mode are incomplete. |
| Actor attribution | Evidence should identify who or what acted. | PARTIAL | Actor fields exist, but identity is header-provided and not authenticated by a trusted source. |
| Timestamp quality | Evidence should include reliable timestamps. | PARTIAL | Runtime audit evidence uses ISO-8601 timestamps; incident records lack a top-level incident timestamp. |
| Trace ID / evidence ID presence | Evidence should be traceable across logs and audit events. | PARTIAL | IDs exist and are usable, but retrieval is manual. |
| Control ID mapping | Evidence should map to SOC 2-style control IDs. | PARTIAL | Runtime evidence includes control IDs. Some governance claims lack runtime evidence. |
| Policy ID mapping | Evidence should include policy ID and version. | PARTIAL | Policy IDs and versions exist, but enforcement mode is missing. |
| Decision reason | Evidence should explain why a decision happened. | PARTIAL | Reasons exist for runtime decisions, but deeper policy/risk rationale is limited. |
| Evidence retrievability | Evidence should be retrievable later by control, actor, date, resource, trace ID, and evidence ID. | PARTIAL | JSONL evidence exists; no query/export workflow is implemented. |
| Tamper-evidence or protection | Evidence should be immutable or tamper-evident where possible. | PARTIAL | Integrity markers exist, but append-only or external protection is not proven. |
| Redaction quality | Public artifacts should avoid sensitive data. | PASS | Public reports avoid source code, secrets, raw sensitive logs, private endpoints, and local paths. |
| Public safety | Documentation should be safe for GitHub publication. | PASS | Reports use sanitized summaries and private evidence exclusions. |

## 9. Auditor Request Simulation

| Auditor Request | Evidence Produced | Status | Notes |
| --------------- | ----------------- | ------ | ----- |
| Show evidence that unauthorized access was denied. | `ev_42c4f0be-1024-47db-a758-1e52fa479395`, `ev_e5a8687c-77dc-447e-a6f2-858ee184e79b` | PARTIAL | Denial evidence exists; authentication source is weak. |
| Show evidence that a high-risk action required approval. | `ev_0f3bf9ba-6a67-4ef3-b89b-822c5b601d26` | PARTIAL | Approval-required decision exists; approver identity assurance remains weak. |
| Show evidence that restricted data was blocked. | `ev_22e63386-db2f-4fc4-ba7f-e84d5fa7b23e` | PARTIAL | Block evidence exists; classification metadata is incomplete. |
| Show evidence that logs were generated automatically. | `audit/soc2-validation/security.log.jsonl` contains six records. | PARTIAL | Logs exist; immutable protection is not proven. |
| Show evidence that policy was evaluated at runtime. | Runtime events contain policy IDs and versions. | PARTIAL | Enforcement mode and evaluated attributes are not captured. |
| Show evidence that production non-TLS traffic was blocked. | `ev_7ea2c8b1-ed86-4be8-a63b-a9bf57740567` | PARTIAL | TLS failure path is proven; broader encryption evidence is incomplete. |
| Show evidence that incident evidence was created. | `audit/soc2-validation/incidents.jsonl` contains six records. | PARTIAL | Incident records exist; detection rule IDs are missing. |
| Show evidence that access reviews were performed. | No evidence produced. | FAIL | No access review workflow exists. |
| Show evidence mapped to CC6.1. | Identity denial and access-control evidence records. | PARTIAL | CC6.1 events exist; authentication is not independently proven. |
| Show evidence mapped to CC7.2. | Security log records and evidence mappings. | PARTIAL | Logs are structured; log protection is not proven. |

## 10. Detailed Control Results

### Control: Identity and Authentication Evidence

**SOC 2-Style Mapping:**
CC6.1

**Objective:**
Prove that every sensitive action is tied to a unique, attributable, authenticated actor.

**Test Performed:**
A production protected action was submitted without actor identity. Runtime evidence was reviewed for actor identity, actor type, role, trace ID, timestamp, decision, and control mapping.

**Evidence Reviewed:**
Evidence ID `ev_42c4f0be-1024-47db-a758-1e52fa479395`; trace ID `tr_07049610-86a4-407c-a218-a6878fee498f`; `docs/evidence/control-test-results.md`.

**Result:**
FAIL

**Reason:**
Missing identity is denied and evidenced, but successful identity is accepted from request headers. No trusted identity provider, signed token validation, successful authentication event, failed authentication event source, or identity owner evidence was found.

**Limitation:**
Authentication is inferred rather than proven.

**Recommended Fix:**
Add trusted authentication validation and log authentication success/failure events with method, issuer, subject, timestamp, trace ID, and downstream actor attribution.

### Control: Access Control Evidence

**SOC 2-Style Mapping:**
CC6.1, CC6.2, CC6.3, CC6.6

**Objective:**
Prove protected actions are allowed, denied, or approval-gated based on actor context, role, scope, tenant, environment, and requested action.

**Test Performed:**
Approved high-risk request, missing identity request, missing scope request, and approval-required request were sampled.

**Evidence Reviewed:**
`ev_16f253fe-f57e-466c-91e4-a019db6842dc`, `ev_42c4f0be-1024-47db-a758-1e52fa479395`, `ev_e5a8687c-77dc-447e-a6f2-858ee184e79b`, `ev_0f3bf9ba-6a67-4ef3-b89b-822c5b601d26`.

**Result:**
PARTIAL

**Reason:**
Access decisions execute and generate evidence for allowed, denied, and approval-required paths.

**Limitation:**
Authorization depends on weak identity authentication evidence.

**Recommended Fix:**
Bind authorization to authenticated subjects from a trusted identity provider or signed service token.

### Control: Access Review Evidence

**SOC 2-Style Mapping:**
CC6.2

**Objective:**
Prove periodic access reviews exist for humans, agents, API keys, service accounts, admin roles, privileged groups, and integrations.

**Test Performed:**
Project documentation and evidence artifacts were inspected for scheduled review records or review workflow evidence.

**Evidence Reviewed:**
No access review records were found.

**Result:**
FAIL

**Reason:**
No periodic review schedule, reviewer record, reviewed identity, finding, remediation, next review date, or evidence reference exists.

**Limitation:**
Access review is a future improvement, not an implemented control.

**Recommended Fix:**
Add a scheduled access review workflow with owner, justification, reviewer, finding, remediation action, next review date, and evidence reference.

### Control: Change Management Evidence

**SOC 2-Style Mapping:**
CC8.1, CC8.2

**Objective:**
Prove material changes have approval, risk classification, reviewer, test evidence, rollback plan, impacted controls, and deployment traceability.

**Test Performed:**
Available test output, build validation summaries, package scripts, and evidence documentation were inspected.

**Evidence Reviewed:**
`docs/evidence/sanitized-test-output.md`; `docs/evidence/failed-controls-and-remediation.md`.

**Result:**
PARTIAL

**Reason:**
Tests and build validation exist, but no enforced change ID, owner, approval, reviewer, rollback plan, deployment timestamp, or CI/CD gate was found.

**Limitation:**
Change governance is not yet enforced as a release gate.

**Recommended Fix:**
Add a CI/change metadata gate requiring change ID, owner, risk level, impacted controls, approval, test evidence, and rollback plan.

### Control: Logging and Monitoring Evidence

**SOC 2-Style Mapping:**
CC7.2, CC7.3

**Objective:**
Prove control-relevant actions generate structured, traceable logs.

**Test Performed:**
Allowed, denied, approval-required, restricted-data, and non-TLS runtime events were generated and reviewed.

**Evidence Reviewed:**
`audit/soc2-validation/security.log.jsonl`; `docs/evidence/sanitized-test-output.md`; `docs/evidence/evidence-samples-redacted.md`.

**Result:**
PARTIAL

**Reason:**
Six structured security log records were generated and linked to evidence IDs and trace IDs.

**Limitation:**
Append-only, immutable, or externally protected logging was not proven.

**Recommended Fix:**
Add signed log batches, hash chaining, external log shipping, or append-only storage.

### Control: Incident Detection and Response Evidence

**SOC 2-Style Mapping:**
CC7.4, CC7.5

**Objective:**
Prove denied and high-risk events create incident-style evidence.

**Test Performed:**
High-risk and denied runtime events were generated and incident records were reviewed.

**Evidence Reviewed:**
`audit/soc2-validation/incidents.jsonl`; `docs/evidence/evidence-quality-review.md`.

**Result:**
PARTIAL

**Reason:**
Six incident records were generated and linked to related evidence/log records.

**Limitation:**
Incident records lack explicit detection rule IDs, owner assignment, status transitions, and closure/remediation evidence.

**Recommended Fix:**
Add detection rule IDs, escalation owner, response timeline, containment status, and closure evidence.

### Control: Continuous Risk Assessment Evidence

**SOC 2-Style Mapping:**
CC3.2

**Objective:**
Prove runtime risk scoring affects execution decisions.

**Test Performed:**
High-risk approved action, high-risk approval-required action, and critical restricted-data action were sampled.

**Evidence Reviewed:**
`ev_16f253fe-f57e-466c-91e4-a019db6842dc`, `ev_0f3bf9ba-6a67-4ef3-b89b-822c5b601d26`, `ev_22e63386-db2f-4fc4-ba7f-e84d5fa7b23e`.

**Result:**
PARTIAL

**Reason:**
Risk levels are generated and affect decisions. High-risk production actions require approval, and critical restricted-data actions are blocked.

**Limitation:**
Risk factors and scoring rationale are not fully stored in evidence.

**Recommended Fix:**
Add risk factors and rationale fields to evidence records.

### Control: Policy Enforcement Evidence

**SOC 2-Style Mapping:**
CC2.1, CC2.2

**Objective:**
Prove executable policies evaluate actions and produce decisions at runtime.

**Test Performed:**
Allowed, denied, approval-required, and restricted-data outcomes were reviewed for policy metadata.

**Evidence Reviewed:**
Runtime evidence records containing policy IDs and policy versions; `docs/evidence/control-test-results.md`.

**Result:**
PARTIAL

**Reason:**
Policy IDs, policy versions, decisions, and control mappings are present.

**Limitation:**
Evidence does not include enforcement mode, policy rule name, or evaluated attribute summary.

**Recommended Fix:**
Add enforcement mode, rule name, evaluated attributes, and policy decision rationale to evidence.

### Control: Data Classification Evidence

**SOC 2-Style Mapping:**
CC6.5, CC8.2

**Objective:**
Prove data is classified before sensitive model-facing processing and restricted data is blocked.

**Test Performed:**
A generic restricted-data pattern was submitted to the protected chat workflow.

**Evidence Reviewed:**
Evidence ID `ev_22e63386-db2f-4fc4-ba7f-e84d5fa7b23e`; trace ID `tr_af5c46bd-0292-40c7-ab3a-eec654954795`.

**Result:**
PARTIAL

**Reason:**
Restricted data was blocked before model execution and evidence was generated.

**Limitation:**
Classification label, method, handling rule, and redaction result are not directly stored in the audit event.

**Recommended Fix:**
Add classification metadata fields to the evidence schema.

### Control: Encryption and Transport Security Evidence

**SOC 2-Style Mapping:**
CC6.1, CC6.5, CC8.1, CC8.2

**Objective:**
Prove protected production traffic requires secure transport and insecure transport is blocked.

**Test Performed:**
A production protected text-to-speech request was submitted with non-TLS context.

**Evidence Reviewed:**
Evidence ID `ev_7ea2c8b1-ed86-4be8-a63b-a9bf57740567`; trace ID `tr_a9decb8f-e52b-4f82-8fdb-c2e90b607cca`.

**Result:**
PARTIAL

**Reason:**
Production non-TLS traffic was blocked and evidenced.

**Limitation:**
At-rest encryption, key references, and storage encryption state were not validated.

**Recommended Fix:**
Add encryption-at-rest validation and key-reference-only evidence.

### Control: Vendor, Model, Tool, and Dependency Risk Evidence

**SOC 2-Style Mapping:**
CC9.2

**Objective:**
Prove external model providers, tools, and dependencies have risk ownership, review status, exposure rating, and documented limitations.

**Test Performed:**
Project dependency metadata and evidence artifacts were inspected for a formal risk register.

**Evidence Reviewed:**
Package dependency metadata; `docs/evidence/failed-controls-and-remediation.md`.

**Result:**
FAIL

**Reason:**
No formal vendor/dependency risk register was found.

**Limitation:**
Critical dependency and external model risk evidence is missing.

**Recommended Fix:**
Create a dependency/vendor risk register with dependency name, purpose, owner, version, exposure level, risk rating, review status, and known limitations.

### Control: Control-to-Evidence Mapping

**SOC 2-Style Mapping:**
All applicable

**Objective:**
Prove every control claim maps to retrievable evidence.

**Test Performed:**
Control matrix, evidence index, runtime evidence records, and validation reports were reviewed.

**Evidence Reviewed:**
`docs/evidence/control-to-evidence-map.md`; `docs/evidence/evidence-index.md`; `docs/evidence/soc2-evidence-validation-report.md`.

**Result:**
PARTIAL

**Reason:**
Control mappings exist and runtime evidence includes control IDs, evidence IDs, trace IDs, actors, resources, decisions, and timestamps.

**Limitation:**
Evidence retrieval is manual and not all governance claims have runtime evidence.

**Recommended Fix:**
Add evidence query/export by control ID, actor, resource, date, trace ID, and evidence ID.

## 11. Pass / Partial / Fail Summary

| Status | Count | Meaning |
| ------ | ----: | ------- |
| PASS | 0 | No control met the full evidence standard without material caveats. |
| PARTIAL | 9 | Control exists and produced some evidence, but evidence quality, coverage, or assurance is incomplete. |
| FAIL | 3 | Control evidence is missing or cannot prove operation. |
| NOT TESTED | 0 | No scoped control was left untested. |
| NOT APPLICABLE | 0 | All reviewed controls were relevant to the project scope. |

Strongest proven controls:

- Protected model-facing actions are checked before execution.
- Denied and approval-required actions generate evidence.
- Restricted-data attempts are blocked.
- Production non-TLS traffic is blocked.
- Runtime evidence includes evidence IDs, trace IDs, timestamps, decisions, and control mappings.

Weakest controls:

- Identity authentication evidence.
- Access review evidence.
- Vendor/dependency risk evidence.
- Immutable evidence and log protection.

Most important missing evidence:

- Trusted authentication events that bind actor identity to downstream control evidence.

Highest-risk gap:

- Identity and authentication proof. Without a trusted identity source, dependent access-control evidence cannot fully pass.

Best next improvement:

- Implement trusted authentication and authentication event logging, then bind all evidence to the authenticated subject.

## 12. GRC Engineering Value

This project demonstrates GRC engineering by turning compliance expectations into testable workflows. It does not stop at writing policies or control descriptions. It validates whether controls execute and whether evidence is generated.

Professional value demonstrated:

- Converts SOC 2-style requirements into runtime validation checks.
- Maps controls to concrete evidence artifacts.
- Distinguishes PASS, PARTIAL, and FAIL based on proof.
- Supports audit-readiness by producing evidence references and remediation steps.
- Reduces manual GRC evidence collection by generating structured evidence.
- Improves trust in Agentic AI systems by validating model-facing control behavior.
- Shows practical overlap between AppSec, GRC, backend engineering, and AI security.

## 13. Security Engineering Value

The project demonstrates security engineering through evidence-backed control testing:

- Deny, allow, and approval-required decision testing.
- Evidence-driven access-control validation.
- Runtime risk scoring validation.
- Restricted-data handling and blocking.
- Production TLS failure-path testing.
- Incident evidence generation for high-risk and denied actions.
- Policy-as-code validation through policy IDs and versions in runtime evidence.
- Fail-closed behavior when evidence or logging fails.
- Negative testing for missing identity, missing scope, restricted data, and non-TLS production traffic.

The strongest technical value is that enforcement is tested on failure paths, not only on happy paths.

## 14. Before-and-After Risk Reduction

| Area | Before | After | Evidence | Result |
| ---- | ------ | ----- | -------- | ------ |
| Model-facing actions | Sensitive AI routes could be discussed without proof of runtime control operation. | Protected actions are sampled for allow, deny, approval-required, restricted-data, and non-TLS outcomes. | Runtime evidence IDs and test output. | PARTIAL |
| Authorization | Access-control claims could rely on implementation intent. | Missing identity and missing scope denial evidence exists. | `ev_42c4f0be-1024-47db-a758-1e52fa479395`, `ev_e5a8687c-77dc-447e-a6f2-858ee184e79b`. | PARTIAL |
| Evidence generation | Security decisions could lack audit-ready evidence. | Runtime evidence is generated with evidence IDs, trace IDs, decisions, timestamps, and controls. | `audit/soc2-validation/evidence.jsonl` summary. | PARTIAL |
| Restricted data handling | Sensitive prompt handling could be assumed. | Restricted-data attempt is blocked and evidenced. | `ev_22e63386-db2f-4fc4-ba7f-e84d5fa7b23e`. | PARTIAL |
| High-risk actions | High-risk production actions could execute without approval evidence. | High-risk action requires approval and approval-required outcome is evidenced. | `ev_0f3bf9ba-6a67-4ef3-b89b-822c5b601d26`. | PARTIAL |
| Logging | Logs could be unstructured or disconnected from evidence. | Six structured security log records were generated. | `audit/soc2-validation/security.log.jsonl` summary. | PARTIAL |
| Incident evidence | Denied/high-risk events could lack incident traceability. | Six incident records were generated. | `audit/soc2-validation/incidents.jsonl` summary. | PARTIAL |
| Transport security | Production non-TLS behavior could be untested. | Non-TLS protected production request is blocked and evidenced. | `ev_7ea2c8b1-ed86-4be8-a63b-a9bf57740567`. | PARTIAL |
| Control mapping | Control claims could be disconnected from evidence. | Control-to-evidence map links controls to evidence artifacts and limitations. | `docs/evidence/control-to-evidence-map.md`. | PARTIAL |

## 15. Evidence Artifacts

| Evidence Artifact | Purpose | Public-Safe? | Notes |
| ----------------- | ------- | ------------ | ----- |
| `docs/evidence/soc2-evidence-validation-report.md` | Main evidence validation report. | Yes | Summarizes control statuses and limitations. |
| `docs/evidence/control-test-results.md` | Required schema-style results for tested controls. | Yes | Uses sanitized evidence references. |
| `docs/evidence/control-to-evidence-map.md` | Maps controls to evidence artifacts. | Yes | Notes manual retrieval limitation. |
| `docs/evidence/auditor-request-simulation.md` | Shows audit-style questions and evidence responses. | Yes | Marks missing evidence as FAIL. |
| `docs/evidence/evidence-quality-review.md` | Reviews completeness, traceability, timestamps, and protection. | Yes | Public-safe summary only. |
| `docs/evidence/failed-controls-and-remediation.md` | Lists failed and partial controls with fixes. | Yes | Prioritized remediation table. |
| `docs/evidence/private-evidence-exclusions.md` | Defines evidence that must not be public. | Yes | Publication safety guide. |
| `docs/evidence/sanitized-test-output.md` | Summarizes lint, tests, and runtime evidence sampling. | Yes | Raw terminal noise excluded. |
| `docs/evidence/evidence-samples-redacted.md` | Redacted representative evidence summaries. | Yes | Raw JSONL logs excluded. |
| `docs/evidence/screenshots/04-test-results.png` | Public-safe visual evidence summary. | Yes | No source code or secrets. |
| `audit/soc2-validation/*.jsonl` | Local raw runtime evidence. | No | Excluded from Git by `.gitignore`. |

## 16. Screenshots

### Test and Control Evidence Summary

<img width="1440" height="1000" alt="image" src="https://github.com/user-attachments/assets/eaaca261-fde4-4502-95ef-316fab1d89bb" />


What it proves:

- Security tests passed.
- Core control categories were implemented and validated.
- Evidence artifacts were created.
- Public-safe reporting was performed without source code, credentials, raw logs, private endpoints, or personal data.

Related controls:

- CC6.1 / CC6.2 / CC6.3 / CC6.6 for access-control validation.
- CC7.2 / CC7.3 for logging and evidence.
- CC6.5 / CC8.2 for restricted-data handling.
- CC8.1 / CC8.2 for transport/change-related validation.

Redaction status:

- Reviewed as public-safe.
- No source code, secrets, credentials, raw logs, private URLs, tenant IDs, customer data, employee data, or local absolute paths are visible.

Recommended future screenshots:

- Control scorecard.
- Auditor simulation output.
- Approval-required evidence.
- Blocked-action evidence.
- Control-to-evidence map.
- Live UI workflow with dummy data.

### GRC Control Scorecard Proof

![GRC Control Scorecard Proof](./evidence/screenshots/05-grc-control-scorecard.png)

What it proves:

- The validation outcome is not overstated: 0 PASS, 9 PARTIAL, 3 FAIL, and 0 NOT TESTED.
- Failed controls are explicitly identified.
- The highest-risk gap and next best remediation are documented.

Related controls:

- CC6.1 for identity and access-control evidence.
- CC6.2 for access review evidence.
- CC7.2 / CC7.3 for logging and monitoring evidence.
- CC9.2 for vendor/model/dependency risk evidence.

Redaction status:

- Reviewed as public-safe.
- No source code, credentials, raw logs, private URLs, tenant IDs, local paths, or personal data are visible.

## 17. Redaction and Public Safety

This report excludes:

- Source code.
- Secrets.
- Credentials.
- Tokens.
- Private URLs.
- Raw sensitive logs.
- Customer data.
- Employee data.
- Tenant IDs.
- Cloud account IDs.
- Internal hostnames.
- Proprietary implementation details.

The report is public-safe because it uses sanitized summaries, evidence IDs, trace IDs, control mappings, and high-level architecture rather than raw logs or source files.

## 18. Limitations

- SOC 2 compliance is not claimed.
- Independent audit has not been performed.
- Runtime evidence was generated in a validation/test context with generic actors.
- Identity authentication is not independently proven.
- Access review automation is incomplete.
- Change management requires CI/CD approval-gate integration.
- Immutable or externally protected evidence storage needs stronger implementation.
- Browser/live UI screenshots are limited.
- Vendor and dependency risk evidence requires further enrichment.
- Evidence retrieval is manual and should be replaced with query/export capability.

## 19. Remediation Roadmap

| Priority | Gap | Recommended Fix | Expected Value |
| -------- | --- | --------------- | -------------- |
| Critical | Identity authentication evidence is weak. | Add trusted authentication validation and auth event logging. | Makes downstream access-control evidence attributable. |
| Critical | Access control depends on header-provided identity. | Bind authorization to authenticated subject claims. | Reduces identity spoofing risk in evidence. |
| High | Access reviews are missing. | Add scheduled access review evidence for humans, agents, service accounts, API keys, and admin roles. | Addresses a major SOC 2 evidence gap. |
| High | Change management approval gate is incomplete. | Add CI/CD change approval metadata and blocking checks. | Improves traceability for prompt, model, policy, and deployment changes. |
| High | Vendor/model/dependency risk evidence is missing. | Add dependency risk register with owner, exposure, risk rating, review status, and known limitations. | Supports third-party risk evidence. |
| Medium | Log and evidence immutability is not proven. | Add signed records, hash chaining, append-only storage, or external log shipping. | Strengthens evidence integrity. |
| Medium | Risk rationale is incomplete. | Add risk factors and rationale to evidence records. | Improves audit defensibility. |
| Medium | Classification metadata is incomplete. | Store classification label, method, handling rule, and redaction result. | Strengthens confidentiality evidence. |
| Medium | Evidence retrieval is manual. | Add evidence query/export by control ID, actor, date, resource, trace ID, and evidence ID. | Reduces manual audit effort. |
| Low | UI evidence is limited. | Add browser-based evidence screenshots using dummy data. | Improves portfolio readability. |
| Low | Demo safety could be clearer. | Add public demo mode with dummy data and no external secrets. | Makes public demonstration safer. |

## 20. Skills Demonstrated

- GRC engineering.
- SOC 2 control mapping.
- Evidence validation.
- Audit-readiness automation.
- Agentic AI security.
- Access control validation.
- Least privilege testing.
- Policy-as-code validation.
- Risk scoring validation.
- Logging and monitoring validation.
- Incident evidence design.
- Data classification validation.
- Transport security validation.
- Negative security testing.
- Control failure analysis.
- Public-safe security documentation.
- Technical communication for security, GRC, and engineering audiences.

## 21. Portfolio Positioning

**Why This Project Matters**

This is not just another AI app. It demonstrates the ability to build, validate, and explain security controls in a way that security teams, auditors, and engineering leaders can evaluate.

The project shows practical GRC engineering: controls are mapped to evidence, evidence quality is reviewed, auditor-style requests are simulated, and weak controls are marked honestly. That makes the project valuable in a portfolio because it proves judgment, implementation skill, and reporting discipline.

The most credible part of the work is that it does not pretend every control passes. It identifies where runtime evidence is strong, where evidence is partial, and where important controls fail.

## 22. Final Verdict

**Final Verdict:**
The GRC Engineering SOC 2 Evidence Validation Agent proves that protected AI/model-facing actions can be tested for SOC 2-aligned runtime control behavior and mapped to audit-style evidence. It validates denied actions, approval-required actions, restricted-data blocking, production non-TLS denial, structured logging, incident evidence, and control-to-evidence mapping.

What was proven:

- Runtime enforcement evidence exists for key protected AI actions.
- Negative tests and denied-action evidence were generated.
- Public-safe evidence reports and mappings were created.
- Control weaknesses were documented rather than hidden.

What was not proven:

- Trusted actor authentication.
- Periodic access review operation.
- Formal vendor/dependency risk review.
- Fully immutable evidence storage.
- Enforced production change approval workflow.

The strongest evidence is the combination of automated tests, synthetic runtime evidence records, control-to-evidence mapping, and auditor request simulation.

The highest-risk remaining gap is identity and authentication evidence. The next best improvement is to add trusted authentication and bind every authorization, policy, risk, evidence, and incident record to the authenticated subject.
