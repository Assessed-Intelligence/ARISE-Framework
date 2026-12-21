# ARISE Crosswalks

60 crosswalk files map ARISE Framework® controls to external frameworks, regulations, threat catalogs, and audit criteria. Most sources have one file; ISO/IEC 27001 and ISO/IEC 42001 have both a control-level and a requirement-level file. Each row links an ARISE control or requirement to the corresponding clause, article, control, or technique in the external source, usually with a mapping rationale.

These mappings indicate conceptual alignment; they are not certifications of compliance with any external standard. Evidence requirements and supplemental control guidance per mapping are available through Assessed Intelligence engagements and commercial licensing. External standards remain the property of their respective publishers; adopters must consult the authoritative source documents.

## Schema

Most files contain `arise_control_id`, the external reference column(s) from the source standard, and `rationale` describing why the mapping holds. The MITRE ATLAS files are keyed by ATLAS ID instead (see the note under Index).

Requirement-level files (suffix `-requirements`, Level "Requirement" in the index) add `arise_requirement_id`, so each row maps one ARISE requirement to one clause or control in the external standard. Where a requirement covers only part of the external item, the rationale says so in a sentence beginning "Partial:".

## Index

Control-level files map whole ARISE controls; some also list the supporting ARISE requirement IDs in an `ARISE Requirement IDs` column. The two MITRE ATLAS files are keyed by ATLAS technique or mitigation ID and list the ARISE controls and requirements that protect against, detect, or respond to each one.

| Source | Type | Level | File | Mapped Rows |
|--------|------|-------|------|------------:|
| African Union Continental Artificial Intelligence Strategy (July 2024) | Framework | Control | `arise-to-african-union-continental-artificial-intelligence-strategy-j.csv` | 85 |
| AIUC-1 Certificate | Criteria | Control | `arise-to-aiuc-1-certificate.csv` | 69 |
| BSI C5 :2020 | Criteria | Control | `arise-to-bsi-c5-2020.csv` | 127 |
| California AB 2013 & SB 942 (Private Sector AI Governance) | Regulation | Control | `arise-to-california-ab-2013-sb-942-private-sector-ai-governance.csv` | 8 |
| California FEHA Revisions (Automated-Decision Systems) | Regulation | Control | `arise-to-california-feha-revisions-automated-decision-systems.csv` | 5 |
| California SB 53 (Transparency in Frontier AI Act) | Regulation | Control | `arise-to-california-sb-53-transparency-in-frontier-ai-act.csv` | 8 |
| CCPA/CPRA and CPPA Regulations | Framework | Control | `arise-to-ccpa-cpra-and-cppa-regulations.csv` | 30 |
| CIS Controls v8.1 | Framework | Control | `arise-to-cis-controls-v8-1.csv` | 47 |
| CMMC | Criteria | Requirement | `arise-to-cmmc-requirements.csv` | 312 |
| Colorado AI Act | Regulation | Control | `arise-to-colorado-ai-act.csv` | 11 |
| Colorado SB 26-189 | Regulation | Control | `arise-to-colorado-sb-26-189.csv` | 6 |
| ETSI Standard - EN 304 223 - V2.1.1 | Framework | Control | `arise-to-etsi-standard-en-304-223-v2-1-1.csv` | 43 |
| EU 2016/679 (GDPR) | Framework | Control | `arise-to-eu-2016-679-gdpr.csv` | 35 |
| EU AI Act | Regulation | Control | `arise-to-eu-ai-act.csv` | 73 |
| EU General-Purpose AI Code of Practice | Criteria | Control | `arise-to-eu-gpai-code-of-practice.csv` | 35 |
| FAR 52.204-21(b)(1) | Regulation | Requirement | `arise-to-far-52-204-21-requirements.csv` | 83 |
| ForHumanity CORE | Criteria | Control | `arise-to-forhumanity-core.csv` | 75 |
| ForHumanity Cybersecurity | Criteria | Control | `arise-to-forhumanity-cybersecurity.csv` | 96 |
| Health Sector Coordinating Council (HSCC) AI TPR and Supply Chain | Framework | Control | `arise-to-health-sector-coordinating-council-hscc-ai-tpr-and-supply-ch.csv` | 81 |
| HIPAA Security Rule | Regulation | Control | `arise-to-hipaa-security-rule.csv` | 35 |
| Idaho (SB 1227 & SB 1297) | Regulation | Control | `arise-to-idaho-sb-1227-sb-1297.csv` | 10 |
| ISO 27001 | Framework | Control | `arise-to-iso-27001.csv` | 98 |
| ISO 27001 Standard | Standard | Requirement | `arise-to-iso-27001-requirements.csv` | 526 |
| ISO 42001 | Framework | Control | `arise-to-iso-42001.csv` | 100 |
| ISO 42001 Standard | Standard | Requirement | `arise-to-iso-42001-requirements.csv` | 393 |
| ISO 42005 | Framework | Control | `arise-to-iso-42005.csv` | 7 |
| ISO 42006 | Framework | Control | `arise-to-iso-42006.csv` | 4 |
| ISO 5259 | Framework | Control | `arise-to-iso-5259.csv` | 4 |
| ISO 9001 | Framework | Requirement | `arise-to-iso-9001-requirements.csv` | 369 |
| ISO/IEC 27090:2026 | Framework | Control | `arise-to-iso-27090.csv` | 46 |
| ISO/IEC 27701 | Standard | Requirement | `arise-to-iso-27701-requirements.csv` | 108 |
| Local Law 144 - NYC | Regulation | Control | `arise-to-local-law-144-nyc.csv` | 5 |
| MITRE ATLAS Mitigations | Framework | Control | `arise-to-mitre-atlas-mitigations.csv` | 35 |
| MITRE ATLAS Techniques | Framework | Control | `arise-to-mitre-atlas-techniques.csv` | 170 |
| NIS2 Directive | Regulation | Control | `arise-to-eu-nis2-directive.csv` | 50 |
| NIST 800-161r1 (C-SCRM) | Framework | Control | `arise-to-nist-sp-800-161r1-c-scrm.csv` | 83 |
| NIST 800-171 | Framework | Requirement | `arise-to-nist-800-171-requirements.csv` | 568 |
| NIST 800-53 | Framework | Control | `arise-to-nist-800-53.csv` | 91 |
| NIST AI 600-1 | Framework | Control | `arise-to-nist-ai-600-1.csv` | 86 |
| NIST AI RMF | Framework | Control | `arise-to-nist-ai-rmf.csv` | 65 |
| NIST CSF v2.0 | Framework | Requirement | `arise-to-nist-csf-2-0-requirements.csv` | 363 |
| NIST SP 800-172 (Enhanced Security Requirements for Protecting CUI) | Framework | Requirement | `arise-to-nist-800-172-requirements.csv` | 184 |
| NIST SP 800-218 SSDF v1.1 with 800-218A | Framework | Control | `arise-to-nist-sp-800-218-ssdf.csv` | 38 |
| NYDFS 23 NYCRR Part 500 | Regulation | Control | `arise-to-nydfs-23-nycrr-part-500.csv` | 42 |
| OECD Due Diligence Guidance for Responsible AI | Framework | Control | `arise-to-oecd-due-diligence-guidance-for-responsible-ai.csv` | 14 |
| OMB M-25-21 | Regulation | Control | `arise-to-omb-m-25-21.csv` | 7 |
| OWASP Top 10 for LLM Applications 2025 | Criteria | Control | `arise-to-owasp-llm-top-10-2025.csv` | 29 |
| PCI DSS v4.0 | Framework | Control | `arise-to-pci-dss-v4-0.csv` | 38 |
| prEN 18228 -- AI Risk Management (Art. 9) | Standard | Requirement | `arise-to-pren-18228-ai-risk-management-art-9-requirements.csv` | 180 |
| prEN 18229-1 -- Trustworthiness Part 1 (Arts. 12-14) | Standard | Requirement | `arise-to-pren-18229-1-trustworthiness-part-1-arts-12-14-requirements.csv` | 195 |
| prEN 18229-2 -- Trustworthiness Part 2 (Art. 15 accuracy) | Framework | Control | `arise-to-pren-18229-2-trustworthiness-part-2-art-15-accuracy.csv` | 128 |
| prEN 18282 -- AI Cybersecurity (Art. 15 cyber) | Standard | Requirement | `arise-to-pren-18282-ai-cybersecurity-art-15-cyber-requirements.csv` | 336 |
| prEN 18284 -- Data Quality & Governance (Art. 10) | Framework | Control | `arise-to-pren-18284-data-quality-governance-art-10.csv` | 128 |
| prEN 18286 -- QMS for HRAIS (Art. 17) | Criteria | Control | `arise-to-pren-18286-qms-for-hrais-art-17.csv` | 128 |
| SEC Cybersecurity Disclosure Rules | Regulation | Control | `arise-to-sec-cybersecurity-disclosure-rules.csv` | 18 |
| Singapore Model AI Governance Framework | Framework | Control | `arise-to-singapore-model-ai-governance-framework.csv` | 16 |
| Texas Responsible AI Governance Act (HB 2060 / TRAIGA) | Regulation | Control | `arise-to-texas-responsible-ai-governance-act-hb-2060-traiga.csv` | 7 |
| TX TRAIGA - HB 149 | Regulation | Control | `arise-to-tx-traiga-hb-149.csv` | 7 |
| US States AI Consciousness | Regulation | Control | `arise-to-us-states-ai-consciousness.csv` | 32 |
| US States Deepfake & AI Harassment | Regulation | Control | `arise-to-us-states-deepfake-ai-harassment.csv` | 5 |

---

ARISE™ – Assurance of Responsible, Innovative & Secure Environments © Assessed Intelligence LLC