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
