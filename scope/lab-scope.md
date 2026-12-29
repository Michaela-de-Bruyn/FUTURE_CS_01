# Training Lab Scope

## Purpose
This document will define the isolated practice environment used for tool-based exercises if the selected third-party target does not authorise automated testing.

## Lab selection
- Application: [To be selected]
- Source / official project page: [Add link]
- Version: [Record installed version]
- Hosting method: [Local container / local virtual machine]
- Local address and port: [Record after setup]
- Owner: Project author
- Environment: Local training lab

## Authorised activities
To be confirmed after the lab is installed and its configuration is reviewed:
- Browser-based observation of the lab application.
- OWASP ZAP passive analysis of ordinary lab browsing traffic.
- Narrowly scoped Nmap checks against the local lab host only.
- Evidence capture and controlled validation consistent with the exercise.

## Exclusions
- YWO and all other public third-party systems.
- Other devices on the home or corporate network.
- Public IP ranges and cloud infrastructure.
- Denial of service, destructive testing, or testing outside the local lab.

## Isolation checks
Before testing, confirm:
- The application is bound to localhost or otherwise firewalled from public access.
- No router port forwarding exposes the lab.
- Only the intended local host and port are in scope.
- The lab contains no real personal or customer information.

## Status
Not installed. No lab testing has been performed.
