# Baseline Application Observations

**Assessment target:** Local OWASP Juice Shop training instance  
**Date:** 30 December 2026 (SAST)  
**Endpoint:** `http://localhost:3000`  
**Assessment type:** Manual, non-intrusive baseline review

## Observations

| Check | Action | Observed result | Evidence | Status |
|---|---|---|---|---|
| Search | Searched for `banana` | Search results displayed Banana Juice (1000ml). | EVID-002 | Observed working |
| Account navigation | Opened Account menu | Account menu displayed a Login option. No login attempt was performed. | EVID-003 | Observed working |
| Main navigation | Opened hamburger menu | Side navigation opened and displayed menu sections including Contact, Customer Feedback, AI Chat, About Us, Photo Wall, Help getting started and GitHub. | EVID-004 | Observed working |

## Assessment notes

- These are baseline functional observations, not confirmed security findings.
- No authentication testing, account creation, checkout, input manipulation, or vulnerability exploitation was performed.
- Screenshots are retained in the ChatGPT Library under `/Future Interns Cybersecurity/evidence/`.
- The lab is bound to `127.0.0.1:3000`, restricting access to the local host.

## Next step

Continue with a controlled review of the local training application. Record each test objective, exact action, expected behaviour, actual result, evidence reference, and any limitations. Do not test the external YWO website without explicit written authorisation.
