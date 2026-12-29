# Future Interns Cyber Security Task 1
## Website Vulnerability Assessment

**Repository:** [FUTURE_CS_01](https://github.com/Michaela-de-Bruyn/FUTURE_CS_01)  
**Author:** Michaela de Bruyn  
**Project type:** Read-only website security assessment  
**Status:** Preparation and scope validation

---

## 1. Project overview

This portfolio project documents a controlled, read-only website security assessment. It demonstrates a structured approach to defining scope, reviewing publicly observable security controls, recording evidence, assessing risk, and recommending remediation.

The assessment workflow is designed around:
- Scope definition and authorisation.
- Passive reconnaissance and publicly available information.
- Safe network/service review only where explicitly authorised.
- OWASP ZAP passive analysis only where explicitly authorised.
- Browser Developer Tools review.
- Evidence-based findings and risk ratings.
- Practical remediation recommendations.
- A final report suitable for a technical and non-technical audience.

## 2. Target and authorisation

The initially selected target is **YWO**: [https://ywo-za.com/](https://ywo-za.com/).

YWO publishes a vulnerability disclosure policy: [Vulnerability Disclosure Policy](https://ywo-za.com/legal/za/vulnerability-policy/). The policy states that automated or high-volume scanning tools are prohibited. Therefore, this project will not run Nmap, OWASP ZAP, or other automated scanning against YWO unless YWO provides explicit written permission covering the specific activity.

**No scan has been performed and no vulnerabilities are claimed in this repository at this stage.** Findings will only be added when supported by reproducible evidence and permitted testing.

If automated scanning permission is not available, the tool-based assessment will use an authorised training target or lab. Any lab results will be clearly separated from observations about YWO.

## 3. Repository structure

```text
FUTURE_CS_01/
├── README.md
├── scope/
│   ├── scope-and-authorisation.md
│   └── target-profile.md
├── methodology/
│   ├── assessment-methodology.md
│   ├── tool-safety-and-limitations.md
│   └── risk-rating-method.md
├── evidence/
│   ├── README.md
│   └── evidence-register.csv
├── findings/
│   ├── findings-register.csv
│   └── remediation-plan.md
├── report/
│   └── final-report-outline.md
└── references/
    └── references.md
```

## 4. Assessment workflow

1. Confirm the target, scope, exclusions, and written authorisation.
2. Review the target's security policy and permitted testing methods.
3. Record passive observations and relevant HTTP/browser security information.
4. Run only those tools and checks explicitly permitted by the target owner.
5. Capture dated, redacted evidence with reproducible steps.
6. Validate each potential finding and assess its impact and likelihood.
7. Recommend prioritised remediation.
8. Produce the final report and review it for accuracy.

## 5. Tools and techniques

- **Nmap:** Only for explicitly authorised host/service discovery. No Nmap scan against YWO unless written permission explicitly permits it.
- **OWASP ZAP:** Passive analysis only, and only where the target owner permits proxying/automated passive requests. No active scan, attack, fuzzing, or spidering unless separately authorised.
- **Browser Developer Tools:** For permitted, low-impact inspection of browser-visible behaviour, response headers, cookies, and client-side resources.
- **Canva:** For final report layout and visual presentation.

Tool output is evidence, not proof by itself. Each finding must be manually validated and described with its limitations.

## 6. Risk rating

This project uses a qualitative risk rating based on impact and likelihood. Ratings must be justified in the findings register. Where a recognised CVSS score is appropriate, the report should identify the CVSS version and vector and explain any assumptions.

## 7. GRC and assurance workstream\n\nThe project also links technical observations to governance, risk, and compliance activities. It includes a risk register, control assessment matrix, ISO/IEC 27001:2022 and NIST CSF 2.0 mapping, POPIA context where relevant, and a remediation/risk-treatment tracker. Framework mapping does not constitute a compliance audit or certification. Control ratings require evidence.\n\n## 8. Deliverables

- Defined scope and authorisation record.
- Assessment methodology and limitations.
- Evidence register and redacted supporting screenshots.
- Validated findings register.
- Prioritised remediation plan.
- Final vulnerability assessment report (PDF).

## 9. Responsible disclosure and safety

This project is limited to systems and activities that are explicitly authorised. It will not attempt exploitation, credential attacks, denial of service, destructive testing, data extraction, or access to non-public information. Do not publish secrets, personal information, tokens, session identifiers, or sensitive customer data.

---

**Current status:** Project and GRC templates created. Scope and target policy review pending. No testing has been conducted and no findings have been confirmed.
