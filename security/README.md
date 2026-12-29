# Security

Threat models, secure code review and supply-chain hardening.

| Skill | What it does |
|---|---|
| [plan-threat-model](skills/plan-threat-model/SKILL.md) | Threat-model a system or feature - scope, data-flow diagram with trust boundaries, STRIDE per element, abuse cases, LINDDUN privacy, likelihood x impact rating, mitigations, residual risk - as a threat table. |
| [secure-code-review](skills/secure-code-review/SKILL.md) | Security-review code or a diff by tracing untrusted input source to sink (injection, IDOR/authZ, authN/session, SSRF, deserialization, path traversal, XSS, CSRF, crypto, secrets, logging, races, mass assignment), proving reachability, rating severity and giving fixes. |
| [secure-supply-chain](skills/secure-supply-chain/SKILL.md) | Harden the software supply chain - lockfiles, dependency audits with reachability triage, pinning actions by SHA and images by digest, update bots, typosquatting and dependency confusion, SBOM, signing and provenance, CI hardening, leaked-secret response. |
