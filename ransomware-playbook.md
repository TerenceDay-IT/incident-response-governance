# Operational Playbook: Ransomware Response Workflow
**Target Framework:** NIST SP 800-61 Phase Workflow  

---

## Phase 1: Identification & Escalation
1. **Trigger:** Automated endpoint alerts signal mass file extension modifications or a user submits a screenshot of a ransom note.
2. **Analysis:** Technical staff confirm malicious file encryption activity.
3. **Escalation:** Immediately notify the Incident Commander to declare a Tier 1 High-Severity Event.

## Phase 2: Containment
1. **Network Isolation:** Disconnect infected hosts from local networks immediately. **Do not power down servers** (preserves volatile memory for digital forensics).
2. **Credential Revocation:** Disable compromised user accounts and administrative service accounts associated with the infected vectors via Entra ID.

## Phase 3: Eradication
1. **Malware Removal:** Deploy updated endpoint detection and response (EDR) signatures to scan and scrub residual components.
2. **Vulnerability Patching:** Identify the root cause exploit (e.g., unpatched VPN endpoint) and apply immediate patches before reconnecting systems.

## Phase 4: Recovery
1. **Backup Verification:** Test the integrity of offline, immutable backups.
2. **System Restoration:** Re-image systems from validated clean states and restore structural data.

## Phase 5: Post-Incident Activity
1. **Lessons Learned Meeting:** Hold a mandatory meeting with stakeholders within 7 days of incident closure to identify control failures and update the System Security Plan (SSP).
