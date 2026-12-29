# Project Execution Plan

This is the working sequence for completing the Future Interns Cyber Security Task 1 portfolio project with a GRC assurance workstream.

## Stage 1 — Scope, authorisation, and ethics
- [ ] Read the target's vulnerability disclosure policy.
- [ ] Record exact in-scope assets and exclusions.
- [ ] Obtain written permission for any activity not clearly permitted.
- [ ] Separate the YWO case study from any training-lab testing.
- [ ] Record assessment dates, roles, and stop conditions.

**Exit criteria:** Scope and permitted activities are clear. No testing begins on a third-party system without authorisation.

## Stage 2 — Prepare an authorised practice environment
- [ ] Select a deliberately vulnerable local training application.
- [ ] Record its source, version, setup method, and local-only scope.
- [ ] Confirm it is not exposed to the public internet.
- [ ] Prepare Nmap and OWASP ZAP for approved, limited exercises.
- [ ] Record tool versions and safe configurations.

**Exit criteria:** The lab is isolated and the permitted test scope is documented.

## Stage 3 — Baseline and passive review
- [ ] Record baseline application behaviour.
- [ ] Review ordinary browser requests and responses.
- [ ] Inspect relevant security headers, cookie attributes, and HTTPS behaviour.
- [ ] Use ZAP passive analysis only within the authorised lab.
- [ ] Save redacted evidence with unique evidence IDs.

**Exit criteria:** Observations are documented with dates, endpoints, and evidence references.

## Stage 4 — Network and service review
- [ ] Confirm the exact local lab host and port in scope.
- [ ] Perform a narrowly scoped Nmap review of the local lab only.
- [ ] Record command, tool version, output, and limitations.
- [ ] Do not scan YWO or unrelated public infrastructure.

**Exit criteria:** Tool output is reproducible and linked to the lab scope.

## Stage 5 — Validate and document findings
- [ ] Review each candidate observation manually.
- [ ] Separate confirmed findings from informational observations and false positives.
- [ ] Record impact, likelihood, affected asset, and evidence.
- [ ] Assign severity using the project risk method.
- [ ] Draft proportionate remediation advice.

**Exit criteria:** Every reported finding has supporting evidence and a clear limitation statement.

## Stage 6 — GRC assurance analysis
- [ ] Link each confirmed finding to a business risk.
- [ ] Map relevant controls to ISO/IEC 27001:2022 and NIST CSF 2.0.
- [ ] Consider POPIA only where personal information processing is relevant.
- [ ] Assess control design and operating effectiveness separately.
- [ ] Record treatment, owner, due date, and residual risk.
- [ ] Avoid compliance claims unsupported by evidence.

**Exit criteria:** The risk register, control matrix, and treatment tracker reconcile with the technical findings.

## Stage 7 — Final report and portfolio review
- [ ] Write the executive summary.
- [ ] Include scope, methodology, results, evidence, risk, and remediation.
- [ ] Explain limitations and what was not tested.
- [ ] Create a clear PDF report.
- [ ] Check screenshots for secrets and personal data.
- [ ] Update this repository's status and README.

**Exit criteria:** The report is accurate, readable, reproducible, and safe to publish.

## Working rule
Complete one stage at a time. Do not tick a task until you have performed it and saved the supporting evidence.
