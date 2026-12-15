# ESP32 SelfConfig Security Remediation Roadmap

## P1 — Provisioning and OTA trust boundary

- [ ] **Issue #5:** Replace the open setup access point with a unique per-device credential or physical-presence, short-lived provisioning flow.
- [ ] Authenticate configuration writes; protect against CSRF/replay and avoid reflecting stored Wi-Fi passwords in the portal.
- [ ] Remove every `WiFiClientSecure::setInsecure()` call. Implement a CA bundle or public-key pinning strategy with a tested rotation/recovery process.
- [ ] Sign OTA manifests with a modern asymmetric signature (e.g. Ed25519); verify publisher signature before trusting version, firmware URL, size or digest.
- [ ] Restrict release metadata and firmware downloads to the configured repository/release origin; define safe redirect handling.
- [ ] Add tests for invalid TLS chains, tampered signatures, replayed manifests, wrong repository, malformed size/hash and interrupted downloads.
- [ ] Document secure provisioning, key rotation, release signing, recovery and production rollout.
- [ ] Keep unattended OTA disabled for production devices until all gates pass.

## P2 — Firmware hardening

- [ ] Evaluate Secure Boot and Flash Encryption for supported ESP32 targets and manufacturing/provisioning constraints.
- [ ] Add firmware rollback/health confirmation and recovery tests.
- [ ] Ensure secrets are not printed to serial logs after provisioning; define secure device decommissioning and credential wipe.
- [ ] Add static analysis and dependency/license/security checks to CI.

## Evidence and status

- Source inspected: `main/main.ino`.
- `startSetupPortal()` calls `WiFi.softAP(ssid)` without a password.
- `fetchLatestRelease()`, `parseManifest()` and `updateFirmware()` call `setInsecure()`.
- SHA-256 compares downloaded firmware with a digest from the same unauthenticated metadata channel; it does not authenticate the publisher.
- Issue: https://github.com/binesheb/esp32-selfconfig/issues/5
- No firmware or device was changed by this audit. All remediation remains **open**.


## ESP32-SEC-001 — High — setup access point and configuration writes are unauthenticated
- **Status:** OPEN
- **Confidence:** High.
- **Evidence:** main/main.ino lines 109–145 starts a setup AP with WiFi.softAP(configurationApSsid().c_str()) and no password argument at line 112. The portal exposes POST /save at lines 129–141 and writes Wi-Fi credentials, GitHub owner/repository, update channel and auto-update state without authentication or physical-presence confirmation.
- **Impact / affected assets:** Anyone within radio range while the setup AP is active may change device network credentials and OTA source/channel settings, potentially taking over the device or redirecting its update flow.
- **Mapping:** CWE-306, CWE-862; NIST SSDF; Espressif secure provisioning guidance.
- **Remediation:** Use a unique per-device setup credential or short-lived physical-presence provisioning mode; require authentication and anti-CSRF/replay protection for writes; expire the setup AP after provisioning; do not expose saved Wi-Fi passwords.
- **Verification:** unauthenticated /save is rejected; per-device credentials are unique; setup mode expires; credential values are not reflected or logged; reset/recovery flow is documented and tested.

## ESP32-SEC-002 — High — TLS certificate validation disabled for release and firmware downloads
- **Status:** OPEN
- **Confidence:** High.
- **Evidence:** main/main.ino lines 181, 200 and 254 call WiFiClientSecure::setInsecure() in manifest parsing, release lookup and firmware download paths.
- **Impact / affected assets:** The device does not authenticate the HTTPS server. A network attacker may impersonate the release service and supply malicious update metadata or firmware.
- **Mapping:** CWE-295; OWASP IoT/transport security guidance; applicable Espressif TLS guidance.
- **Remediation:** Validate TLS with a maintained CA bundle or carefully managed public-key pinning, with documented key/CA rotation and recovery. Never silently fall back to insecure TLS.
- **Verification:** untrusted, expired and wrong-host certificates fail; valid release origin succeeds; rotation and time/NTP behavior are tested on target hardware.

## ESP32-SEC-003 — High — OTA integrity check is not publisher authentication
- **Status:** OPEN
- **Confidence:** High.
- **Evidence:** OTA parses a remote manifest and compares the downloaded firmware SHA-256 against the manifest-provided digest (main/main.ino lines 178–195 and 254–284). The reviewed update path does not verify a digital signature over the manifest with an embedded trusted publisher key.
- **Impact / affected assets:** If the remote manifest and firmware source are both compromised or intercepted, an attacker can supply a matching malicious firmware/checksum pair.
- **Mapping:** CWE-494; SLSA artifact integrity/provenance; NIST SSDF PW.4.
- **Remediation:** Sign canonical manifest bytes with a protected release key; embed only the verification public key in firmware; verify signature before trusting version, URL, size or digest; enforce HTTPS, origin allowlisting and anti-rollback.
- **Verification:** modified manifest, wrong key, modified firmware, wrong URL/origin, replay/downgrade and interrupted update all fail closed; signed release succeeds and rollback/recovery is tested on hardware.


## Engineering governance and implementation gates

### Scope and lifecycle

Reusable ESP32 provisioning and GitHub-release OTA firmware framework. Lifecycle: development/build, USB first-flash, device provisioning, stable/beta release selection, OTA update, recovery, credential reset and device decommissioning. Supported board/SoC variants and manufacturing constraints must be recorded per release; do not assume all ESP32 families support identical secure-boot/flash-encryption features.

### Requirements and architecture traceability

- README.md is the current user-facing setup and behavior guide; map each setup, network, release-channel, manifest, OTA and recovery requirement to source and automated/hardware tests before release.
- Current implementation entry point: main/main.ino; PlatformIO build configuration: platformio.ini; partition layout: partitions.csv; reusable application extension: AppHooks.h; dependency declaration: libraries.txt.
- Architecture trust boundaries: physical USB provisioning; temporary device AP and local HTTP portal; NVS-stored Wi-Fi/repository settings; Wi-Fi/TLS release lookup; manifest and firmware artifact; ESP32 OTA partition and reboot/recovery.
- Add ADRs when changing trust anchors, provisioning model, signing-key custody, partition layout, supported chips or rollback policy. Record decision, alternatives, compatibility and recovery impact.
- No separate PRD or ADR register was found in the paths inspected in this cycle; determine whether product requirements need a dedicated document rather than assuming one exists.

### Phased delivery, owners and dependencies

| Phase / task | Priority | Owner | Status | Dependencies | Acceptance gate |
|---|---|---|---|---|---|
| P0 — define supported boards, threat model and release lifecycle | High | NOT ASSIGNED | PLANNED | Product/platform scope | Board matrix, data-flow and threat model reviewed |
| P1 — ESP32-SEC-001 provisioning authentication | Critical | NOT ASSIGNED | OPEN | Per-device credential or physical-presence design | Unauthenticated setup writes denied; unique credentials and reset/recovery tests pass |
| P1 — ESP32-SEC-002 TLS server authentication | Critical | NOT ASSIGNED | OPEN | Trust-anchor and rotation design | Wrong-host, expired and untrusted certificates fail on hardware; no insecure fallback |
| P1 — ESP32-SEC-003 signed OTA manifest/artifact | Critical | NOT ASSIGNED | OPEN | Signing-key custody, canonical manifest format | Wrong-key/tamper/replay/downgrade/wrong-origin tests fail closed; valid signed release succeeds |
| P2 — secure boot, flash encryption and rollback | High | NOT ASSIGNED | NOT ASSESSED | Supported chip and manufacturing provisioning | Chip-specific evidence, recovery and rollback test |
| P2 — dependency, static and supply-chain gates | High | NOT ASSIGNED | NOT ASSESSED | Reproducible toolchain | Pinned toolchain/dependencies, SCA/license/secret scan, SBOM and provenance where feasible |
| P3 — release and operations readiness | High | NOT ASSIGNED | NOT ASSESSED | P1/P2 gates | Signed release, hardware test report, rollback/recovery and decommissioning runbook |

### Test strategy and release gates

- Reproducible clean build using documented Arduino IDE and PlatformIO toolchains; record compiler, board package and dependency versions.
- Unit tests for URL/origin validation, manifest parsing, signature verification, version comparison, digest/size checks and configuration validation.
- Hardware integration tests for setup AP expiry, provisioning authentication, NVS persistence, Wi-Fi loss, invalid TLS, OTA interruption, power loss, partition compatibility, rollback and factory reset.
- CI: build both supported documented paths where practical; static analysis, dependency/SCA, license and secret scans; least-privilege workflow permissions and immutable action pins; generate SBOM and signed/provenanced release artifacts where feasible.
- Release gate: no open critical/high provisioning, transport or OTA trust findings; signed publisher metadata; tested rollback/recovery; documented supported board matrix. Risk exceptions require named approver and review date.

### Deployment, operations and documentation

- USB first-flash remains the documented bootstrap path until a separately reviewed secure manufacturing flow exists.
- Keep unattended OTA disabled on production devices until all P1 controls are implemented and verified on representative hardware.
- Release operations must document signing-key custody/rotation, artifact publication, rollout cohorts, health confirmation, failed-update recovery, rollback, device credential rotation and decommissioning.
- Observe update outcome, firmware version, failure reason and device health without logging Wi-Fi passwords, tokens or other secrets. Define retention and privacy rules for device telemetry.
- Keep README.md, security roadmap, board compatibility matrix, provisioning guide, OTA release guide, recovery/troubleshooting and ADRs cross-linked; avoid duplicate roadmap documents.

### Standards mapping

NIST SSDF SP 800-218: secure design, implementation, verification and vulnerability response. CWE-306/CWE-862 for missing provisioning authorization; CWE-295 for disabled TLS peer verification; CWE-494 for unverified firmware publisher; CWE-345 for insufficient authenticity. SLSA/OpenSSF Scorecard apply to release workflow and artifact provenance. Use Espressif guidance for secure boot, flash encryption, NVS protection and OTA rollback. OWASP ASVS is not a primary firmware standard here; apply only to the HTTP provisioning surface where proportionate. No certification or compliance claim is implied.

### Review boundary — 2026-12-15

Fetched README.md, main/main.ino, platformio.ini and the existing security roadmap. The queried src/main.cpp, src/config.h, src/web_server.cpp and src/security.cpp paths do not exist; the project uses main/main.ino. No CI workflow contents, full directory tree, release signing workflow, hardware, serial logs or OTA production environment were inspected in this cycle. No firmware was built, no tests were run and no device/configuration was changed. All security remediations remain OPEN or NOT ASSESSED.


## ESP32-SEC-004 — High — unattended OTA is enabled by default before the update trust chain is authenticated
- **Status:** OPEN
- **Confidence:** High.
- **Evidence:** `main/main.ino` defines `Config::autoUpdate = true`; `loadConfig()` defaults the persisted `autoupdate` preference to true; the setup portal renders the auto-update checkbox checked when this value is true; and `setup()` calls `checkForUpdate()` automatically after Wi-Fi connection. The same OTA path uses `WiFiClientSecure::setInsecure()` and trusts an unsigned manifest whose SHA-256 digest is delivered through that unauthenticated channel (see ESP32-SEC-002 and ESP32-SEC-003).
- **Impact / affected assets:** Freshly provisioned or reset devices may automatically install firmware without authenticated server identity or publisher identity. This materially increases exposure to malicious update delivery if the network, release metadata or repository is compromised.
- **Mapping:** CWE-494, CWE-295, CWE-345; NIST SSDF PW.4; SLSA artifact authenticity/provenance principles; Espressif OTA/security guidance.
- **Remediation:** Default unattended OTA to disabled for new devices and after factory reset until a signed-manifest trust model is deployed. Require explicit owner opt-in and a documented recovery path. Do not treat the opt-in as a substitute for TLS peer validation and signed publisher metadata.
- **Verification:** Fresh NVS and factory-reset tests prove automatic OTA remains disabled; user opt-in is persisted; unsigned, invalid-signature, wrong-key, wrong-origin and replayed manifests fail closed; hardware tests verify rollback/recovery. Record reviewer/date and test evidence before VERIFIED.
- **Residual risk:** Devices already provisioned with `autoupdate=true` may retain that setting until a controlled migration or user action; inventory and migration behavior must be designed without unexpectedly bricking deployed devices.

## Reassessment — 2026-12-15
- Re-fetched `main/main.ino`, `README.md`, `platformio.ini`, `libraries.txt`, `.github/workflows/build.yml`, `.github/workflows/release.yml`, `partitions.csv`, `AppHooks.h` and the canonical implementation roadmap.
- Confirmed ESP32-SEC-001 (open setup AP and unauthenticated configuration POST), ESP32-SEC-002 (three `setInsecure()` TLS clients), and ESP32-SEC-003 (manifest digest without publisher signature) remain present in the current source.
- Added ESP32-SEC-004 for automatic OTA being enabled by default while the update trust chain remains unauthenticated.
- The build workflow is SHA-pinned and declares `contents: read`; the release workflow also scopes `contents: write` to its release job and validates tag syntax, but it does not sign the manifest or generate verifiable provenance/SBOM in the inspected workflow.
- `platformio.ini` pins ArduinoJson 7.4.2 but uses an unpinned `espressif32` platform; no `platformio.lock` exists at the checked path. The README's claim that ArduinoJson is the only external dependency needs to be reconciled with the PlatformIO platform/framework toolchain.
- The previously recorded QA-002 build failure was not rerun in this cycle; its present resolution state is therefore NOT ASSESSED, not closed.
- No firmware build, unit test, hardware test, OTA exercise, release signing test or secret scan was run. No device or production configuration was changed. All four security findings remain OPEN.
