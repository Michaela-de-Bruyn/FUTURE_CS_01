# Risk Rating Method

Use a qualitative likelihood-and-impact model. Explain the rationale for every rating.

| Likelihood | Description |
|---|---|
| Low | Exploitation is difficult or requires unusual conditions and significant access. |
| Medium | Exploitation is feasible under plausible conditions but has meaningful constraints. |
| High | Exploitation is straightforward or likely under common conditions. |

| Impact | Description |
|---|---|
| Low | Limited effect on confidentiality, integrity, availability, or business operations. |
| Medium | Material but bounded impact, affecting a subset of users, data, or operations. |
| High | Significant compromise, sensitive data exposure, major disruption, or broad business impact. |

## Overall severity
| Impact  Likelihood | Low | Medium | High |
|---|---|---|---|
| Low | Informational | Low | Medium |
| Medium | Low | Medium | High |
| High | Medium | High | Critical |

This matrix is a qualitative prioritisation aid, not a substitute for CVSS. If CVSS is used, state the version, vector, score, and assumptions. Do not assign severity based solely on a scanner label.
