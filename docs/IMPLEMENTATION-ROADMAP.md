# esp32-selfconfig — Implementation Roadmap

**Canonical roadmap** · Baseline: 2026-12-14 · State: **NOT ASSESSED**

Repository: `binesheb/esp32-selfconfig`. Derive scope, users, platforms, data sensitivity, integrations and lifecycle from actual repository evidence; do not invent details or imply completion.

## Standards and applicability

Use [NIST SSDF SP 800-218 v1.1](https://csrc.nist.gov/pubs/sp/800/218/final) as the secure SDLC baseline; [OWASP ASVS 5.0.0](https://asvs.owasp.org/), [OWASP Top 10](https://owasp.org/www-project-top-ten/) and [Cheat Sheets](https://cheatsheetseries.owasp.org/) for web/API security at a risk-selected level; [CWE](https://cwe.mitre.org/) for weakness classification; [SLSA v1.2](https://slsa.dev/spec/v1.2/) and [OpenSSF Scorecard](https://scorecard.dev/) for supply chain; and applicable [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) plus vendor hardening guidance. Adapt to mobile, embedded/firmware, network, infrastructure, data, library or documentation-only scope. This is not a certification claim.

## Requirements and architecture

- [ ] Identify PRD/product brief; if missing, record PRD NOT PRESENT and whether needed.
- [ ] Trace requirements to source/configuration, tests and acceptance evidence.
- [ ] Reconcile stale/contradictory docs and identify one authoritative source per topic.
- [ ] Document system context, interfaces, data classes, trust boundaries, threat model and failure modes.
- [ ] Maintain architecture diagrams and ADRs; link supporting project/security/operations plans here.

## Phases

| Phase | Deliverable / exit gate | Status |
|---|---|---|
| P0 Discovery | Inventory requirements, source, tests, dependencies, CI, deployment and docs | NOT ASSESSED |
| P1 Design | Architecture, threat model, data flows, ADRs, acceptance criteria | NOT ASSESSED |
| P2 Foundation | Reproducible build, secrets/config model, CI and test harness | NOT ASSESSED |
| P3 Delivery | Traceable implementation and acceptance tests | NOT ASSESSED |
| P4 Assurance | Security, SCA, static, integration, resilience and recovery checks | NOT ASSESSED |
| P5 Release | Versioning, release notes, SBOM, provenance/signing where feasible, deploy/rollback | NOT ASSESSED |
| P6 Operations | Monitoring, alerting, backups/restore, support and vulnerability response | NOT ASSESSED |

## Security and privacy workstream

- [ ] Threat model assets, entry points, trust boundaries and abuse cases.
- [ ] Review authentication, authorization, least privilege and isolation as applicable.
- [ ] Validate input/output, injection, file handling, rate limits and abuse controls.
- [ ] Scan secrets; protect credentials in source, logs, images, CI and artifacts; define rotation/incident response.
- [ ] Review encryption, key/certificate lifecycle, data minimization, retention, deletion and auditability.
- [ ] Review dependency provenance, licenses, patching, CI token permissions, protected branches and workflow pinning.
- [ ] Review host/container/network exposure, service accounts, filesystem permissions, backup/restore.
- [ ] For devices/firmware assess enrollment, debug ports, secure boot, signed updates and anti-rollback.
- [ ] Track findings with ID, severity, confidence, path/line evidence, impact, standard mapping, remediation, verification and residual risk.

## Quality and release gates

- [ ] Unit/integration/end-to-end and negative/authorization tests as relevant.
- [ ] Static analysis, lint/type checks, dependency/SCA, license and secret scans.
- [ ] IaC/container/device/configuration scanning where relevant.
- [ ] SBOM, artifact integrity/provenance and signing where feasible.
- [ ] Compatibility, performance, accessibility and resilience checks as relevant.
- [ ] Migration, backup restore, rollback and DR rehearsal for stateful systems.
- [ ] Release requires CI evidence and no unresolved release-blocking findings.

## Operations and documentation

Document prerequisites, supported environments, configuration, ports/network flows, secrets, persistent data, migrations, health checks, logging/metrics/alerts, backup, restore, upgrade, rollback, support and EOL. Maintain authoritative PRD, architecture/ADR, SECURITY, testing, install, operations/recovery and troubleshooting documents where justified; cross-link and avoid duplicate conflicting instructions.

## Work register

Statuses: **NOT ASSESSED, OPEN, PLANNED, IN PROGRESS, BLOCKED, FIXED—UNVERIFIED, VERIFIED, ACCEPTED RISK**. VERIFIED requires implemented change plus test/evidence, reviewer and date. Accepted risk needs rationale, approver and review date.

| ID | Task | Priority | Status | Acceptance evidence |
|---|---|---|---|---|
| ENG-001 | Repository and requirements baseline | High | NOT ASSESSED | Inventory and traceability |
| SEC-001 | Threat model and applicable security assessment | High | NOT ASSESSED | Threat model and mapped tests |
| QA-001 | Automated quality/security gates | High | NOT ASSESSED | Passing CI evidence |
| OPS-001 | Deployment, rollback and recovery validation | High | NOT ASSESSED | Rehearsal or justified N/A |

Each finding must include severity, confidence, exact path/line, evidence, impact, control mapping, remediation, verification, dependency, owner only if known and residual risk.

## Change control

Documentation-only improvements may proceed. Production, credentials, personal data, network exposure, firmware, destructive migrations and persistent storage changes require explicit approval, backup, change plan and rollback. Do not claim fixes without implementation and verification. Review each audit cycle and preserve history.

## Review log

| Date | Result |
|---|---|
| 2026-12-14 | Baseline created; project-specific state remains NOT ASSESSED pending evidence-based review |


## Security remediation register

See the canonical [Security Remediation Roadmap](../SECURITY-REMEDIATION-ROADMAP.md) for device provisioning, TLS validation, OTA signing, rollback and recovery findings. Keep production OTA disabled until those controls are verified.


## CI verification update — 2026-12-15

| ID | Finding | Priority | Status | Evidence / acceptance |
|---|---|---|---|---|
| QA-002 | ESP32 PlatformIO build fails against the current Espressif32 9.0.0 / Arduino ESP32 4.0.0 toolchain because `main/main.ino` includes `mbedtls/sha256.h`, which is not present in the selected framework package. | High | OPEN | GitHub Actions run [49354270974](https://github.com/binesheb/esp32-selfconfig/actions/runs/49354270974), job `build`, step `pio run`; compiler error at `main/main.ino:10`. Resolve using the supported SHA-256 API/header for the pinned framework or explicitly pin a compatible framework version; then rerun the complete build and record the exact toolchain versions. |

The latest recorded firmware CI result is **FAILED**, not a passing build. The build failure is separate from the open device security findings in the canonical security remediation roadmap. Do not release or deploy firmware until both the build gate and security release gates pass.


## Security reassessment — 2026-12-15

The canonical security register is the root [SECURITY-REMEDIATION-ROADMAP.md](../SECURITY-REMEDIATION-ROADMAP.md). The current source still contains ESP32-SEC-001 (unauthenticated setup AP/configuration writes), ESP32-SEC-002 (TLS peer verification disabled), and ESP32-SEC-003 (unsigned OTA manifest/publisher authenticity gap). New finding ESP32-SEC-004 records that unattended OTA is enabled by default while the update trust chain remains unauthenticated. All four remain **OPEN**; do not treat checksum comparison as publisher authentication.

The current CI build failure QA-002 from workflow run 49354270974 was not rerun in this cycle and remains **NOT ASSESSED for resolution**. The build workflow is read-only and uses SHA-pinned actions; the release workflow scopes contents write permission to its release job, but the inspected release process does not sign the manifest or emit SBOM/provenance evidence. PlatformIO's Espressif platform is not version-pinned in `platformio.ini`, and no `platformio.lock` was found at the checked path.

No build, test, scan, hardware/OTA exercise or device change was performed. Do not mark any finding VERIFIED without reproducible test evidence, reviewer and date.
