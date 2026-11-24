# Home-Based Employment Preservation Accommodation (HBEPA) Wiki

Welcome to the official documentation hub for the **HBEPA Framework (Governance Suite v6.0)**—an open-source public policy proposal and technical reference architecture exploring voluntary, auditable remote workforce retention.

* **Zenodo Open-Access Archive (DOI):** https://zenodo.org/records/24278485
* **Main Code & Policy Repository:** https://github.com/Adamsa30/HBEPA-Framework

---

## Project Status & Roadmap
* **Governance Suite v6.0:** Published on Zenodo (`10.5281/zenodo.24278485`) with 11 administrative instruments (`HBEPA-101` through `HBEPA-606`), Indiana statutory alignment (`HBEPA-505`), and model legislative text (`HBEPA-LEG-01`).
* **Legislative & Institutional Archiving:** Submitted to state and federal legislative offices and academic HR repositories for policy review.
* **CI / Test Suite Alignment (In Progress):** Aligning `test_database_constraints.py` UUID string assertions and `VARCHAR(64)` SHA-256 column lengths (tracked in [Issue #1](https://github.com/issues/1)).

---

## Core Architecture Overview
1. **Gate 1 — Medical Validation:** Isolated clinical verification handled exclusively by an Occupational Health Liaison (`OHL`), maintaining strict HIPAA/ADA data segregation.
2. **Gate 2 — Network Security & Presence:** NIST-aligned Multi-Factor Authentication (`MFA`) and corporate `VPN` tunnel persistence without invasive keystroke or video surveillance.
3. **Gate 3 — Wage-and-Hour Compliance:** Auditable timecard logging under dedicated code `HBEPA-PRES` to prevent false work certification.

---

## Quick Repository Guide
* **Policy & Legislative Briefs:** `legislative_brief_flsa.md`, `academic_abstract.md`, `ohl_operations_manual.md`, `risk_mitigation_matrix.md`
* **Database & Backend Validation:** `database_schema.sql`, `database_rollback.sql`, `process_hbepa_validation_gate.py`, `gate4_recertification_daemon.py`
* **Security & Testing:** `SECURITY_HARDENING.md`, `EMERGENCY_RECOVERY.md`, `test_database_constraints.py`, `test_integration_pipeline.py`
