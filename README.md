# DHS Container Security — Research Repository

A structured reference on how the US Department of Homeland Security (DHS) screens
maritime cargo containers: the systems involved, how risk scoring works, known flaws,
the computer science problems those flaws present, and how DHS components share data
with each other.

All content is derived from publicly available primary sources: GAO reports, CBP/ICE
Privacy Impact Assessments, DHS policy documents, and industry documentation.
Full citations are in each document and in the `/references` folder.

---

## Repository Structure

```
dhs-container-security/
├── overview/          How the system works
├── analysis/          What is broken and how to fix it
├── data/              Machine-readable structured data
└── references/        Primary source documents (GAO, CBP PIAs)
```

---

## Overview

*How the system works — read these in order.*

| File | Contents |
|---|---|
| [01_system_architecture.md](overview/01_system_architecture.md) | End-to-end container security architecture: ATS, SEACATS, CSI, C-TPAT, ISF 10+2, NTC, Coast Guard, exam types, hold types, vendor flagging, performance numbers |
| [02_risk_scoring_workflow.md](overview/02_risk_scoring_workflow.md) | Step-by-step ATS risk scoring: timeline, rule firing mechanics, three worked scenarios (clean / flagged / admin hold), vendor flagging consequence table |
| [03_inter_component_data_sharing.md](overview/03_inter_component_data_sharing.md) | How DHS components share data: legal framework (Privacy Act, One DHS memo), seven shared systems (TECS / ATS / AFI / EID / LEIS / HART / IBIS), ISAA process, barriers, access matrix |

---

## Analysis

*What is broken and what can be done about it.*

| File | Contents |
|---|---|
| [01_system_flaws_and_gaps.md](analysis/01_system_flaws_and_gaps.md) | 17 documented flaws across three tiers — officially reported (GAO), structural, and systemic — each with primary source citations and resolution status |
| [02_cs_problems_and_datasets.md](analysis/02_cs_problems_and_datasets.md) | 7 CS-addressable problems derived from the flaws: techniques, required datasets, full dataset catalogue (free / commercial / internal CBP), what can be built externally vs. requires CBP access |

---

## Data

*Machine-readable structured reference.*

| File | Contents |
|---|---|
| [systems_reference.json](data/systems_reference.json) | All DHS container security systems as structured JSON: ATS, SEACATS, CSI, C-TPAT, ISF 10+2, NTC, USCG IPS — with data sources, exam types, hold types, workflow, performance gaps |

---

## References

*Primary source documents.*

### GAO Reports

| File | Report | Published | Key Finding |
|---|---|---|---|
| [GAO-25-106953.md](references/gao/GAO-25-106953.md) | Maritime Security: Actions Needed to Better Assess Effectiveness of Layered Approach | January 2025 | No measurable performance goals; 72% CSI coverage; 21 countries with conditions of entry |
| [GAO-08-187.md](references/gao/GAO-08-187.md) | Container Security: CBP Has Taken Steps to Improve Examination Referrals | November 2007 | 137k exams/year; 96% completion rate; equipment gaps at 45 of 61 CSI ports |
| [GAO-04-557T.md](references/gao/GAO-04-557T.md) | Container Security: Flexible Staffing Model and Minimum Equipment Requirements Needed | 2004 | Manifest data is "least reliable" ATS input; only 2 adversarial tests; no national outcome tracking |

### CBP Privacy Impact Assessments

| File | Contents |
|---|---|
| [ATS_data_sources.md](references/pia/ATS_data_sources.md) | Complete list of 20+ data sources feeding ATS (compiled from ATS PIA, EPIC.org, industry); 15-year retention; privacy concerns |

---

## Key Numbers at a Glance

| Metric | Value | Source |
|---|---|---|
| US-bound containers per day | 28,000+ | GAO 2004 |
| CSI participating ports | 61 | GAO 2025 |
| US-bound cargo covered by CSI | 72% | GAO 2025 |
| High-risk containers examined annually (FY2007) | ~137,000 | GAO 2008 |
| Countries with active conditions of entry | 21 | GAO 2025 |
| ATS data retention | 15 years | ATS PIA |
| Measurable performance goals for the system | **0** | GAO 2025 |
| Intensive exam cost to importer | $500–$2,500+ | Industry |
| Intensive exam timeline | 5–14 days | Industry |

---

## Flaws Summary (17 Total)

| Category | Count | Top Example |
|---|---|---|
| Officially reported (GAO) | 9 | No measurable performance goals (2025, still unresolved) |
| Structural (design) | 6 | 15-year ATS retention with no correction mechanism |
| Systemic (policy) | 2 | Security / trade tradeoff has no resolution |

---

## CS Problems Summary (7 Total)

| # | Problem | Key Technique | Data Available Externally? |
|---|---|---|---|
| 1 | Outcome feedback database | Data pipeline, star schema | Partial (aggregate CBP stats only) |
| 2 | ISF/manifest text quality | NLP, entity resolution | Yes (OpenCorporates, GLEIF, Census) |
| 3 | Transshipment origin laundering | Supply chain KG, graph embedding | Yes (ImportYeti, AIS, OFAC, OpenOwnership) |
| 4 | ML risk scoring model | XGBoost, online learning | Input features yes; labels (outcomes) no |
| 5 | Adversarial red-teaming | Constrained adversarial generation | Proxy only (no ATS weight set) |
| 6 | Explainability / due process | SHAP, DiCE counterfactuals | No new data needed |
| 7 | CBP ↔ Coast Guard integration | Event streaming, federated learning | AIS + NOA data public |

---

## Sources and Further Reading

**GAO reports (full text):**
- GAO-25-106953: https://www.gao.gov/products/gao-25-106953
- GAO-08-187: https://www.gao.gov/products/gao-08-187
- GAO-04-557T: https://www.gao.gov/products/gao-04-557t

**CBP Privacy Impact Assessments:**
- ATS PIA: https://www.dhs.gov/publication/automated-targeting-system-ats-update
- TECS PIA: https://www.dhs.gov/publication/dhscbppia-021-tecs-system-platform
- AFI PIA: https://www.dhs.gov/publication/analytical-framework-intelligence-afi

**ICE documents:**
- LEIS PIA: https://www.dhs.gov/publication/dhsicepia-051-law-enforcement-information-sharing-service-leis-service
- EID PIA: https://www.dhs.gov/publication/dhsicepia-015h-enforcement-integrated-database-eid-criminal-history-information-sharing
- ISAA Handbook: https://www.ice.gov/doclib/foia/policy/4006.1_DevApprovalInfoSharingAccessAgreements_Handbook.pdf

**DHS policy:**
- DHS Information Sharing Strategy: https://www.dhs.gov/xlibrary/assets/dhs_information_sharing_strategy.pdf
- System of Records Notices (SORNs): https://www.dhs.gov/system-records-notices-sorns
- All CBP PIAs: https://www.dhs.gov/privacy-documents-us-customs-and-border-protection

**Key datasets (free):**
- US import records: https://www.importyeti.com
- OFAC SDN list: https://ofac.treasury.gov/sanctions-list-service
- BIS lists: https://www.bis.doc.gov/index.php/policy-guidance/lists-of-parties-of-concern
- OpenCorporates: https://opencorporates.com
- GLEIF: https://www.gleif.org/en/lei-data
- OpenOwnership: https://www.openownership.org
- HTS database: https://hts.usitc.gov
- AIS stream: https://aisstream.io
