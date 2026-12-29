# Tool Safety and Limitations

## Nmap
Nmap sends network probes. Even basic discovery is active testing and can violate a policy that prohibits automated scanning.

Use it only where the owner explicitly authorises the target, scan type, timing, and rate. Keep the command and output in the evidence log. Do not infer that a website's public IP is automatically in scope.

## OWASP ZAP
ZAP passive scanning analyses requests and responses observed through the proxy. It is less intrusive than active scanning, but it still involves directing browser traffic through an automated security tool and may generate additional requests.

Obtain permission before using it against a third-party site. Do not enable active scan, attack, fuzzing, or automated crawling unless explicitly authorised.

## Browser Developer Tools
Developer Tools can support low-impact inspection of ordinary browser traffic and client-side behaviour. Follow the target policy and avoid restricted functionality or personal data.

## Evidence limitations
- A missing header in one response does not prove every page lacks it.
- A scanner alert is not automatically a confirmed vulnerability.
- A TLS or browser warning may depend on environment and client version.
- A visible technology fingerprint is not itself a vulnerability.
- A finding must state the affected endpoint, evidence, impact, validation, and limitations.

## This project
YWO's published policy prohibits automated or high-volume scanning tools. Do not run Nmap or ZAP against YWO without explicit written permission. Use an authorised training target for tool practice where needed.
