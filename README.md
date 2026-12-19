# ISC2 CISSP Study Guide, CAT Rules & Quick-Reference Notes

Concise, practitioner-written study notes, official 8-domain CBK weights, CAT 100–150 stopping rules, must-know formulas, and look-alike traps for the **ISC2 CISSP** certification.

---

## Exam Snapshot & Official Experience Rules

| Metric | Official ISC2 Value |
| :--- | :--- |
| **Exam Format** | 100 – 150 Questions (Computerized Adaptive Testing — no backtracking or skipping) |
| **Pretest Items** | 25 unscored pretest questions mixed into the first 100 items |
| **Time Limit** | 3 Hours (180 Minutes) — budget ~1.2 min/question for a full 150-question run |
| **Passing Score** | 700 / 1000 across all 8 domains combined |
| **Experience Requirement** | 5 years cumulative paid full-time work across 2+ of the 8 CISSP domains |
| **Waiver Rule** | Qualifying degree OR approved credential (e.g. CCSP, Security+, CISM) waives **1 year max** (cannot stack) |

---

## 8 CBK Domains & Official Weights

| Domain | Topic Area | Weight | Core Focus |
| :--- | :--- | :---: | :--- |
| **Domain 1** | Security and Risk Management | **16%** | ISC2 Code of Ethics, governance, BIA/BCP, SLE/ALE risk math, legal & privacy |
| **Domain 2** | Asset Security | 10% | Classification, ownership roles, retention, NIST SP 800-88 sanitization |
| **Domain 3** | Security Architecture and Engineering | 13% | Security models (Bell-LaPadula, Biba), cryptography, PKI, physical security |
| **Domain 4** | Communication and Network Security | 13% | OSI/TCP-IP, IPsec/TLS, segmentation, Zero Trust, wireless & SDN |
| **Domain 5** | Identity and Access Management (IAM) | 13% | MFA, SSO, SAML/OIDC/OAuth, Kerberos, RBAC/ABAC, identity lifecycle |
| **Domain 6** | Security Assessment and Testing | 12% | Vulnerability scans vs. pen testing, SOC 2 Type II audits, SAST/DAST/SCA |
| **Domain 7** | Security Operations | 13% | Incident response, SIEM/SOAR, forensics (RFC 3227), DR testing, backups |
| **Domain 8** | Software Development Security | 10% | Secure SDLC, DevSecOps, OWASP Top 10, threat modeling, API security |

---

## The Three CISSP CAT Stopping Rules

| Stopping Rule | When It Triggers | Pass vs. Fail Condition |
| :--- | :--- | :--- |
| **95% Confidence Interval Rule** | Q100 – Q149 | Ends early once your 95% ability band sits completely above 700 (pass) or below 700 (fail) |
| **Maximum-Length Exam Rule** | Q150 | Confidence band is ignored; final ability estimate at Q150 is compared directly against 700 |
| **Run-Out-of-Time (ROOT) Rule** | 180 Minutes | Under 100 answered = automatic fail; 100+ answered = checks whether your last 75 operational items stayed above passing |

---

## Must-Know Formulas & Look-Alike Traps

| Concept / Pair | Exam Takeaway |
| :--- | :--- |
| **SLE & ALE** | `SLE = Asset Value x EF` • `ALE = SLE x ARO` • `Control ROI = ALE(before) - ALE(after) - Annual Cost` |
| **Availability & MTD** | `Availability = MTBF / (MTBF + MTTR)` • `MTD >= RTO + WRT` |
| **Bell-LaPadula vs. Biba** | Bell-LaPadula = Confidentiality (No Read Up, No Write Down); Biba = Integrity (No Read Down, No Write Up). |
| **Due Care vs. Due Diligence** | Due Care = acting responsibly / putting controls in place; Due Diligence = researching and verifying controls work. |
| **RADIUS vs. TACACS+** | RADIUS uses UDP and encrypts passwords only; TACACS+ uses TCP 49, encrypts the full packet, and separates AAA. |
| **Clear vs. Purge (NIST SP 800-88)** | Clear = logical overwrite; Purge = degaussing (HDDs only) or cryptographic erase (SSDs and cloud storage). |

---

## Risk-Advisor Golden Rules

1. **Human life and safety** always beat equipment, data, and cost.
2. **ISC2 Code of Ethics priority:** 1. Protect society & infrastructure -> 2. Act honorably & legally -> 3. Diligent service to principals -> 4. Advance the profession.
3. Choose **policy, governance, BIA, or risk assessment** before buying ad-hoc technical point fixes.
4. Never bypass formal **Change Control (CAB)** or management approval.

---

## Free Interactive Practice & Deep-Dive Guides (No Login Required)

- [Free 20-Question CISSP Adaptive CAT Diagnostic](https://xecureking.com/resources/cissp) — Timed non-backtracking IRT CAT diagnostic with 700/1000 score and 8-domain report.
- [CISSP 1-Day Before Exam Cheat Sheet (All 8 Domains)](https://xecureking.com/resources/cissp-cheat-sheets) — Complete 24-hour final review covering formulas, ports, look-alikes, and rapid triggers.
- [CISSP CAT 100 vs. 150 Questions: Stopping Rules & Pacing](https://xecureking.com/blog/cissp-cat-100-vs-150-questions-explained)
- [Adaptive CAT vs. Static CISSP Practice Tests](https://xecureking.com/blog/best-cissp-practice-tests-2026)
- [CISSP Certification Guide & 10-Week Study Plan](https://xecureking.com/blog/cissp-certification-guide-study-plan)

---

## Contributing

Pull requests adding verified notes, study tables, or errata fixes are welcome.

*Disclaimer: Independent open-source educational notes maintained by [XecureKing](https://xecureking.com). Not affiliated with, sponsored by, or endorsed by ISC2, Inc.*
