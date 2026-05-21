# Corporate Policy: Incident Response Governance
**Document ID:** POL-IR-2026-01  
**Version:** 1.0  
**Framework Alignment:** NIST SP 800-61 Rev. 2  

---

## 1. Purpose
This policy establishes the governance baseline for detecting, containing, and recovering from information security incidents to safeguard organizational information assets and maintain regulatory compliance.

## 2. Incident Response Team (IRT) Roles & Responsibilities
During a declared security incident, authority shifts directly to the IRT:
* **Incident Commander (GRC/Security Lead):** Manages the overall response lifecycle, logs milestones, and signs off on remediation steps.
* **Technical Lead (IT Security):** Executes containment commands, analyzes forensics, and eradicates threats.
* **Legal Counsel:** Evaluates data exposure to determine mandatory state and federal reporting timelines (e.g., HIPAA, state-level breach notification laws).

## 3. Incident Severity Classification Matrix

| Category | Severity Level | Definition / Criteria | Action Required |
| :--- | :--- | :--- | :--- |
| **Low** | Tier 3 | Isolated malware on a non-critical workstation; no data exfiltration detected. | Handled by standard IT helpdesk ticketing within 24 hours. |
| **Medium** | Tier 2 | Unauthorized access to an internal application containing proprietary operational data. | Escalate to Incident Commander; form IRT panel within 4 hours. |
| **High** | Tier 1 | Confirmed ransomware deployment on core servers or exposure of customer PII/PHI. | Immediate emergency declaration; mobilize full IRT within 30 minutes. |
