# Playbook: Suspected DNS Beaconing / Tunneling

## Scope
Synthetic or sanitized lab DNS query logs showing repeated lookups or unusually long subdomain labels.

## Triage Steps
1. Verify source host IP, timestamp window, and resolver context.
2. Check if the domain is on an approved allowlist or CDN/update infrastructure.
3. Measure subdomain label length and query repetition count (correlate with `dns-beacon-analyzer`).

## Containment & Evidence
- Isolate the test host only if authorized by lab/incident policy.
- Preserve raw log snapshot, resolver config, and analyst notes with UTC timestamps.
- Escalate with IOC list and false-positive assessment.
