# Framework Mapping

## Purpose
This mapping links website security assessment themes to selected governance and security frameworks. It helps explain why an observation matters from a control-assurance perspective.

**Important:** Mapping a topic to a framework control does not demonstrate compliance. Applicability, control implementation, evidence, ownership, and operating effectiveness require separate assessment.

## ISO/IEC 27001:2022

| Assessment theme | Indicative Annex A reference | GRC relevance |
|---|---|---|
| Threat and vulnerability management | A.8.8 Management of technical vulnerabilities | Defined identification, evaluation, and treatment process |
| Secure configuration | A.8.9 Configuration management | Approved and maintained secure configurations |
| Information deletion / masking | A.8.11 Data masking | Reduce exposure of sensitive data in appropriate contexts |
| Data leakage prevention | A.8.12 Data leakage prevention | Prevent unauthorised disclosure |
| Logging | A.8.15 Logging | Generate and protect relevant event records |
| Monitoring | A.8.16 Monitoring activities | Detect anomalous activity |
| Cryptography | A.8.24 Use of cryptography | Define appropriate cryptographic use |
| Secure development lifecycle | A.8.25 Secure development life cycle | Integrate security throughout development |
| Application security requirements | A.8.26 Application security requirements | Define and implement application security requirements |
| Secure architecture and engineering | A.8.27 Secure system architecture and engineering principles | Apply security principles in system design |
| Secure coding | A.8.28 Secure coding | Reduce implementation weaknesses |
| Security testing in development and acceptance | A.8.29 Security testing in development and acceptance | Test security requirements and controls |

## NIST Cybersecurity Framework 2.0

| Assessment theme | Indicative CSF 2.0 outcome | GRC relevance |
|---|---|---|
| Governance and accountability | GV.RR Roles, responsibilities, and authorities | Assign ownership and accountability |
| Policy and oversight | GV.PO Policy | Establish and communicate cybersecurity policy |
| Risk management | ID.RA Risk Assessment | Identify, validate, and prioritise risk |
| Asset context | ID.AM Asset Management | Maintain visibility of assets and services |
| Access management | PR.AA Identity Management, Authentication, and Access Control | Restrict access appropriately |
| Data security | PR.DS Data Security | Protect data confidentiality, integrity, and availability |
| Platform security | PR.PS Platform Security | Secure platforms and manage technical weaknesses |
| Continuous monitoring | DE.CM Continuous Monitoring | Detect relevant security events |
| Incident response | RS.MA Incident Management | Coordinate response to security incidents |
| Improvement | ID.IM Improvement | Use findings and lessons to improve controls |

## South African privacy context: POPIA

Where personal information is in scope, consider the Protection of Personal Information Act (POPIA), particularly:
- Section 19: Security measures on integrity and confidentiality of personal information.
- Section 20: Information processing by an operator.
- Section 21: Security measures regarding information processed by an operator.
- Section 22: Notification of security compromises.

A website observation alone cannot establish a POPIA breach. The assessment would need facts about personal information processing, safeguards, responsibilities, and incident circumstances. This project is not a legal opinion or a POPIA compliance audit.

## How to use this mapping
1. Identify a specific, evidence-backed observation.
2. Determine which control objective is relevant.
3. Record the exact evidence and assessment limitations.
4. Assess whether the control is designed appropriately and operating effectively, where evidence allows.
5. Record a gap only when the evidence supports that conclusion.
6. Link the gap to a risk and proportionate remediation action.
