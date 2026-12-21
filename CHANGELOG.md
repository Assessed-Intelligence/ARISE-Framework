# Changelog

Material changes to the ARISE Framework® control library and crosswalks. Control and requirement IDs are permanent; see [framework/controls/README.md](framework/controls/README.md) for stability rules.

## v2.3.1 — 2026-12-21

### Removed

- `arise-to-colorado-ai-act.csv`: the Colorado AI Act (SB 24-205) was repealed. Colorado's obligations are now mapped in `arise-to-colorado-sb-26-189.csv`.
- `arise-to-texas-responsible-ai-governance-act-hb-2060-traiga.csv`: this crosswalk was labeled HB 2060 but covered the Texas Responsible AI Governance Act, which was enacted as HB 149. It duplicated `arise-to-tx-traiga-hb-149.csv`, which remains the maintained TRAIGA crosswalk.

### Changed

- The crosswalk index and README now describe the library as 58 files covering 60+ external frameworks, regulations, standards, threat catalogs, and audit criteria. Several files cover more than one instrument, such as the multi-state AI law crosswalk and CCPA/CPRA with the CPPA regulations.
- `CITATION.cff` version bumped to 2.3.1.

## v2.3.0 — 2026-12-20

Crosswalk library sync with the ARISE document library as of 2026-12-17. The control library (controls, requirements, taxonomy) is unchanged from v2.2.0.

### Added

New control-level crosswalks:

| Source | File | Rows |
|--------|------|-----:|
| CCPA/CPRA and CPPA Regulations | `arise-to-ccpa-cpra-and-cppa-regulations.csv` | 30 |
| CIS Controls v8.1 | `arise-to-cis-controls-v8-1.csv` | 47 |
| EU General-Purpose AI Code of Practice | `arise-to-eu-gpai-code-of-practice.csv` | 35 |
| NIS2 Directive | `arise-to-eu-nis2-directive.csv` | 50 |
| ISO/IEC 27090:2026 | `arise-to-iso-27090.csv` | 46 |
| MITRE ATLAS Mitigations | `arise-to-mitre-atlas-mitigations.csv` | 35 |
| MITRE ATLAS Techniques | `arise-to-mitre-atlas-techniques.csv` | 170 |
| NIST AI 600-1 | `arise-to-nist-ai-600-1.csv` | 86 |
| NIST 800-161r1 (C-SCRM) | `arise-to-nist-sp-800-161r1-c-scrm.csv` | 83 |
| NIST SP 800-218 SSDF v1.1 with 800-218A | `arise-to-nist-sp-800-218-ssdf.csv` | 38 |
| NYDFS 23 NYCRR Part 500 | `arise-to-nydfs-23-nycrr-part-500.csv` | 42 |
| OWASP Top 10 for LLM Applications 2025 | `arise-to-owasp-llm-top-10-2025.csv` | 29 |
| SEC Cybersecurity Disclosure Rules | `arise-to-sec-cybersecurity-disclosure-rules.csv` | 18 |

New requirement-level crosswalks. Each row maps one ARISE requirement to one external item:

| Source | File | Rows |
|--------|------|-----:|
| CMMC | `arise-to-cmmc-requirements.csv` | 312 |
| FAR 52.204-21(b)(1) | `arise-to-far-52-204-21-requirements.csv` | 83 |
| ISO 27001 Standard | `arise-to-iso-27001-requirements.csv` | 526 |
| ISO/IEC 27701 | `arise-to-iso-27701-requirements.csv` | 108 |
| ISO 9001 | `arise-to-iso-9001-requirements.csv` | 369 |
| NIST 800-171 | `arise-to-nist-800-171-requirements.csv` | 568 |
| NIST SP 800-172 (Enhanced Security Requirements for Protecting CUI) | `arise-to-nist-800-172-requirements.csv` | 184 |
| NIST CSF v2.0 | `arise-to-nist-csf-2-0-requirements.csv` | 363 |
| prEN 18228 -- AI Risk Management (Art. 9) | `arise-to-pren-18228-ai-risk-management-art-9-requirements.csv` | 180 |
| prEN 18229-1 -- Trustworthiness Part 1 (Arts. 12-14) | `arise-to-pren-18229-1-trustworthiness-part-1-arts-12-14-requirements.csv` | 195 |
| prEN 18282 -- AI Cybersecurity (Art. 15 cyber) | `arise-to-pren-18282-ai-cybersecurity-art-15-cyber-requirements.csv` | 336 |

### Changed

- Mappings and rationales revised in these crosswalks:

| Source | File | v2.2.0 rows | v2.3.0 rows |
|--------|------|------:|------:|
| African Union Continental Artificial Intelligence Strategy (July 2024) | `arise-to-african-union-continental-artificial-intelligence-strategy-j.csv` | 93 | 85 |
| ForHumanity CORE | `arise-to-forhumanity-core.csv` | 75 | 75 |
| ForHumanity Cybersecurity | `arise-to-forhumanity-cybersecurity.csv` | 55 | 96 |
| Health Sector Coordinating Council (HSCC) AI TPR and Supply Chain | `arise-to-health-sector-coordinating-council-hscc-ai-tpr-and-supply-ch.csv` | 49 | 81 |
| prEN 18229-2 -- Trustworthiness Part 2 (Art. 15 accuracy) | `arise-to-pren-18229-2-trustworthiness-part-2-art-15-accuracy.csv` | 128 | 128 |
| prEN 18284 -- Data Quality & Governance (Art. 10) | `arise-to-pren-18284-data-quality-governance-art-10.csv` | 128 | 128 |
| prEN 18286 -- QMS for HRAIS (Art. 17) | `arise-to-pren-18286-qms-for-hrais-art-17.csv` | 128 | 128 |

- prEN 18229-2 and prEN 18284 reference columns are renamed to state their EU AI Act article scope, and the prEN 18286 column is now `EN 18286 Reference`.
- `crosswalks/README.md` index now has a Level column (Control or Requirement) and covers every file.

### Removed

These control-level files are replaced by the requirement-level versions listed under Added, which are now the maintained mappings for these sources:

- `arise-to-iso-27701.csv`
- `arise-to-iso-9001.csv`
- `arise-to-pren-18228-ai-risk-management-art-9.csv`
- `arise-to-pren-18229-1-trustworthiness-part-1-arts-12-14.csv`
- `arise-to-pren-18282-ai-cybersecurity-art-15-cyber.csv`

Update any links or tooling that point to these paths.

### Release metadata

- `CITATION.cff` version bumped to 2.3.0.

## v2.2.0 — 2026-11-14

Corrected ISO/IEC 42001 crosswalk and a new requirement-level ISO/IEC 42001 crosswalk.

### Added

- `crosswalks/arise-to-iso-42001-requirements.csv`: 393 rows, each mapping one ARISE requirement to one ISO/IEC 42001:2023 clause or Annex A control. Every clause from 4 to 10 and all 38 Annex A controls are covered. 94 rows give full coverage. The other 299 say in the rationale, in a sentence beginning "Partial:", what the ARISE requirement does not cover.

### Fixed

- `crosswalks/arise-to-iso-42001.csv` (90 → 100 rows):
  - 34 rows cited clauses that are not in the standard (`8.2.2`–`8.2.9` and `10.3`). They now point to the Annex A controls covering the same subject, or to the real risk clauses 6.1, 8.2 and 8.3 where Annex A has no matching control.
  - `9.2-9.4` is now `9.2`, because clause 9 ends at 9.3.
  - Clause ranges such as `8.1-8.3` are written out as explicit lists.
  - Every clause title now uses the official ISO/IEC 42001:2023 wording.
  - v2.1.0 mapped none of the 38 Annex A controls. 10 rows were added so that every Annex A control has at least one ARISE mapping, and clause 10.1 is now mapped to `R.LL`.
- `G.GV.A-03-req-02`: garbled requirement text is replaced with "Define inclusivity criteria for datasets and testing panels." The ID and priority are unchanged.

### Release metadata

- `crosswalks/README.md` documents the requirement-level schema and adds the new file to the index. `CITATION.cff` version bumped to 2.2.0.

## v2.1.0 — 2026-10-23

Crosswalk correction release. The control library (controls, requirements, taxonomy) is unchanged from v2.0.0.

### Fixed

- **Truncated rationales.** In v2.0.0, rationale text in many crosswalks was cut off at the first comma because of a delimiter fault in the export pipeline. Every affected crosswalk has been regenerated from corrected source mappings and now carries the complete rationale.
- **Retired control IDs.** 88 crosswalk rows referenced control IDs that are not in the published library (for example `D.IA`, `D.AE-04`, `I.OD-02`, `M.MO-*`, `P.AC.I-*`, `S.VR-02`). All crosswalk rows now resolve to a published control or taxonomy node. Internal Audit is referenced as `V.IA`, and vendor risk as `M.RM-01`.
- **ISO/IEC 27701 file name.** `arise-to-iso-22701.csv` is renamed `arise-to-iso-27701.csv` to match the standard's actual number. Update any links or tooling that point to the old path.
- Idaho crosswalk column `Regualtion` is renamed `Regulation`, and the US States AI Consciousness crosswalk no longer has a trailing empty column.

### Changed

Mappings were re-reviewed and corrected in the following crosswalks. Row counts are mapped rows; one control can appear on more than one row when it maps to several external clauses.

| Source | File | v2.0.0 rows | v2.1.0 rows |
|--------|------|------:|------:|
| AIUC-1 Certificate | `arise-to-aiuc-1-certificate.csv` | 74 | 69 |
| BSI C5 :2020 | `arise-to-bsi-c5-2020.csv` | 82 | 127 |
| California AB 2013 & SB 942 (Private Sector AI Governance) | `arise-to-california-ab-2013-sb-942-private-sector-ai-governance.csv` | 8 | 8 |
| California SB 53 (Transparency in Frontier AI Act) | `arise-to-california-sb-53-transparency-in-frontier-ai-act.csv` | 8 | 8 |
| Colorado AI Act | `arise-to-colorado-ai-act.csv` | 10 | 11 |
| Colorado SB 26-189 | `arise-to-colorado-sb-26-189.csv` | 6 | 6 |
| ETSI Standard - EN 304 223 - V2.1.1 | `arise-to-etsi-standard-en-304-223-v2-1-1.csv` | 44 | 43 |
| EU 2016/679 (GDPR) | `arise-to-eu-2016-679-gdpr.csv` | 25 | 35 |
| EU AI Act | `arise-to-eu-ai-act.csv` | 57 | 73 |
| ForHumanity CORE | `arise-to-forhumanity-core.csv` | 75 | 75 |
| ForHumanity Cybersecurity | `arise-to-forhumanity-cybersecurity.csv` | 55 | 55 |
| Health Sector Coordinating Council (HSCC) AI TPR  and Supply Chain | `arise-to-health-sector-coordinating-council-hscc-ai-tpr-and-supply-ch.csv` | 50 | 49 |
| HIPAA Security Rule | `arise-to-hipaa-security-rule.csv` | 24 | 35 |
| Idaho (SB 1227 & SB 1297) | `arise-to-idaho-sb-1227-sb-1297.csv` | 10 | 10 |
| ISO 27001 | `arise-to-iso-27001.csv` | 71 | 98 |
| ISO 42005 | `arise-to-iso-42005.csv` | 6 | 7 |
| ISO 42006 | `arise-to-iso-42006.csv` | 4 | 4 |
| ISO 5259 | `arise-to-iso-5259.csv` | 3 | 4 |
| Local Law 144 - NYC | `arise-to-local-law-144-nyc.csv` | 5 | 5 |
| NIST 800-53 | `arise-to-nist-800-53.csv` | 83 | 91 |
| NIST AI RMF | `arise-to-nist-ai-rmf.csv` | 65 | 65 |
| OECD Due Diligence Guidance for Responsible AI | `arise-to-oecd-due-diligence-guidance-for-responsible-ai.csv` | 14 | 14 |
| OMB M-25-21 | `arise-to-omb-m-25-21.csv` | 5 | 7 |
| PCI DSS v4.0 | `arise-to-pci-dss-v4-0.csv` | 27 | 38 |
| prEN 18229-2 -- Trustworthiness Part 2 (Art. 15 accuracy) | `arise-to-pren-18229-2-trustworthiness-part-2-art-15-accuracy.csv` | 128 | 128 |
| prEN 18284 -- Data Quality & Governance (Art. 10) | `arise-to-pren-18284-data-quality-governance-art-10.csv` | 128 | 128 |
| prEN 18286 -- QMS for HRAIS (Art. 17) | `arise-to-pren-18286-qms-for-hrais-art-17.csv` | 128 | 128 |
| Singapore Model AI Governance Framework | `arise-to-singapore-model-ai-governance-framework.csv` | 16 | 16 |
| Texas Responsible AI Governance Act (HB 2060 / TRAIGA) | `arise-to-texas-responsible-ai-governance-act-hb-2060-traiga.csv` | 7 | 7 |
| TX TRAIGA - HB 149 | `arise-to-tx-traiga-hb-149.csv` | 7 | 7 |
| US States AI Consciousness | `arise-to-us-states-ai-consciousness.csv` | 32 | 32 |
| US States Deepfake & AI Harassment | `arise-to-us-states-deepfake-ai-harassment.csv` | 5 | 5 |

`arise-to-iso-42001.csv` and `arise-to-iso-27701.csv` only received the control ID corrections above. The rest of the crosswalks are unchanged.

### Release metadata

- `CITATION.cff` version bumped to 2.1.0, and `crosswalks/README.md` index row counts updated.

## v2.0.0 — 2026-10-08

### Added

- 64 new prioritized requirements across 17 existing controls. The published library grows from 889 to 953 requirements.

| Control | Domain | Title | v1.0.0 | v2.0.0 |
|---------|--------|-------|-------:|-------:|
| `G.GV.A-06` | GOVERN | Transparency | 4 | 7 |
| `G.GV.S-03` | GOVERN | Response & Resilience Standards | 7 | 10 |
| `G.GV.S-04` | GOVERN | AI Standards | 9 | 15 |
| `G.LR-02` | GOVERN | Intellectual Property (IP) Management | 9 | 15 |
| `G.RM-02` | GOVERN | Risk Appetite and Tolerance | 7 | 10 |
| `G.ST.B` | GOVERN | System Boundaries | 6 | 9 |
| `G.ST.S-03` | GOVERN | Regulatory Scope | 5 | 11 |
| `M.DV-01` | MANAGE | AI System Lifecycle | 8 | 11 |
| `M.PR` | MANAGE | Privacy Program | 8 | 11 |
| `M.RM-01` | MANAGE | Third-Party Risk Management | 9 | 13 |
| `M.RP` | MANAGE | Reporting | 8 | 11 |
| `I.DG-01` | IDENTIFY | Data Mapping | 7 | 10 |
| `P.AC.S-01` | PROTECT | Datasets & Tagging | 7 | 10 |
| `P.AC.S-02` | PROTECT | AI-Specific Attack Vectors | 8 | 14 |
| `P.DS-01` | PROTECT | Classification & Handling | 8 | 11 |
| `R.LL` | RESPOND | Incident Lessons Learned | 6 | 9 |
| `V.TE-02` | VALIDATE | Evaluation | 8 | 11 |

### Changed

- `requirement_count` updated in `framework/controls/*.csv` for the controls above.
- Requirement totals updated in `README.md` and `framework/controls/README.md`.
- `CITATION.cff` version bumped to 2.0.0.

### Unchanged

- No controls, taxonomy nodes, or requirements were added, retired, or renumbered beyond the additions above. Existing requirement text and priority tiers are unchanged.
- Crosswalks are unchanged and remain mapped at the control level.

## v1.0.0 — 2026-07-11

- Initial public release: 128 controls, 889 requirements, 38-node taxonomy, and 40 crosswalks.
