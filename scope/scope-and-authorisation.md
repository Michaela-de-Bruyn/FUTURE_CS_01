# Scope and Authorisation

## Project
Future Interns Cyber Security Task 1: Website Vulnerability Assessment

## Proposed target
- Organisation: YWO
- Website: https://ywo-za.com/
- Vulnerability policy: https://ywo-za.com/legal/za/vulnerability-policy/

## Authorisation status
**Not yet authorised for automated scanning.**

The published YWO vulnerability disclosure policy prohibits automated or high-volume scanning tools. Public availability of a website does not grant permission to scan it.

Before any tool-based testing, obtain written permission from the site owner that clearly identifies:
- Exact hostname(s), IP address ranges (if relevant), and environments in scope.
- Permitted tools and configurations.
- Permitted request volume and testing window.
- Explicit approval or prohibition for Nmap, ZAP passive proxying, crawling, and any other proposed activity.
- Emergency contact and stop conditions.

## Permitted work pending clarification
- Review public policy and documentation.
- Record non-invasive, browser-visible observations only where consistent with the policy.
- Prepare methodology, templates, and report structure.
- Use an authorised training lab for tool practice and clearly label lab evidence as lab evidence.

## Prohibited without explicit authorisation
- Automated or high-volume scanning.
- Nmap probing or port scanning.
- ZAP spidering, active scanning, fuzzing, or attack modules.
- Authentication attacks, password testing, exploitation, denial of service, or destructive tests.
- Accessing, modifying, or downloading non-public information.

## Stop conditions
Stop immediately if testing causes service instability, reveals data belonging to other users, or falls outside confirmed scope. Preserve minimal evidence, do not further access or share exposed data, and follow the target owner's disclosure process.

## Status
Scope and written authorisation are pending. No technical scanning has been performed.
