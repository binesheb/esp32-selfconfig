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
