# ATS Data Sources Reference
## Compiled from: ATS Privacy Impact Assessment (PIA), EPIC.org documentation, abolishdatacrim.org analysis
## URL references: 
##   https://abolishdatacrim.org/resources/ats/
##   https://www.dhs.gov/sites/default/files/publications/privacy-pia-cbp060-ats.pdf (CBP PIA — may be blocked externally)

---

## Complete ATS Data Source List

ATS is a **data aggregation** system. It does not collect data itself — it queries other systems in real time and at batch intervals. Below is the comprehensive list of systems it draws from, grouped by category.

### Trade and Cargo Data

| System | Full Name | What It Provides to ATS |
|---|---|---|
| **AMS** | Automated Manifest System | Electronic bills of lading; commodity descriptions; shipper/consignee; vessel/voyage details |
| **ISF/10+2** | Importer Security Filing | 10 importer elements (manufacturer, seller, buyer, ship-to, stuffing location, consolidator, IOR#, consignee, country of origin, HTS-6) + vessel stow plan + container status messages |
| **ACE** | Automated Commercial Environment | Entry summaries; prior import history; classification decisions; penalties |
| **AES** | Automated Export System | Export declarations; for outbound scoring |
| **ITDS** | International Trade Data System | Cross-agency trade data sharing hub |

### Law Enforcement and Intelligence

| System | Full Name | What It Provides to ATS |
|---|---|---|
| **TECS** | Treasury Enforcement Communications System (now Treasury Enforcement Communications System II / ICM) | CBP's primary enforcement database; lookouts, seizure history, alert subjects, violations |
| **SEACATS** | Seized Assets and Case Tracking System | History of seizures, enforcement cases, asset dispositions; ties entities to prior violations |
| **NCIC** | National Crime Information Center (FBI) | Criminal records; wanted persons; stolen vehicles; gang information |
| **IDENT/HART** | Automated Biometric Identification System / Homeland Advanced Recognition Technology | Biometric identity verification (fingerprints, face); traveller matching |
| **Nlets** | National Law Enforcement Telecommunications System | State and local law enforcement records; criminal history interstate exchange |
| **IBIS** | Interagency Border Inspection System (legacy/merged into TECS) | Watch list queries; now part of TECS/ICM |
| **HSI databases** | Homeland Security Investigations internal databases | ICE criminal investigations; human trafficking, financial crimes, narcotics |

### Travel and Persons Data

| System | Full Name | What It Provides to ATS |
|---|---|---|
| **PNR** | Passenger Name Records | Airline booking records; travel history; payment method; contact info |
| **API** | Advance Passenger Information | Manifests for vessels and aircraft (name, DOB, passport, nationality) |
| **SEVIS** | Student and Exchange Visitor Information System | Non-immigrant student/exchange visa records; school attendance |
| **I-94** | Arrival/Departure Records | Non-immigrant entry/exit history |

### Commercial and External Data

| System | Full Name | What It Provides to ATS |
|---|---|---|
| **State DMV** | Department of Motor Vehicles (all 50 states) | Vehicle registration; driver license history; plate lookups |
| **Commercial aggregators** | LexisNexis, Equifax, Acxiom, TransUnion, etc. | Business registration; financial history; corporate ownership; address history; phone records |
| **Business intelligence** | D&B (Dun & Bradstreet) | Corporate structure; ownership; credit; sector classification |
| **OFAC SDN** | Office of Foreign Assets Control — Specially Designated Nationals | Sanctions list; blocked persons and entities |
| **BIS denied party lists** | Bureau of Industry and Security | Export control denied parties; entity list; unverified list |

### Biometric / Identity

| System | Full Name | What It Provides to ATS |
|---|---|---|
| **IDENT/HART** | (see above) | Biometric identity; matches traveller records across systems |
| **TSC TSDB** | Terrorist Screening Center — Terrorist Screening Database | Consolidated watchlist (TIDE → TSDB → No-Fly/SSSS/watchlist tiers) |
| **TIDE** | Terrorist Identities Datamart Environment (NCTC) | Intelligence community's consolidated terrorist identity records |

---

## Data Retention in ATS

| Record Type | Retention Period |
|---|---|
| All ATS records (cargo, passenger, targeting) | **15 years** minimum |
| Active enforcement-related records | Until case adjudication + 15 years |
| Rule firing history (why a shipment was scored) | 15 years |
| Examination results | 15 years |

**Implication**: A shipper or importer flagged by ATS today carries that signal for 15 years minimum, even if no violation is ultimately found.

---

## What ATS Does NOT See

- **Contents of encrypted communications** — ATS only sees filed data, not cargo negotiations or private comms
- **Actual container contents** — ATS scores risk; NII/CES examination reveals actual contents
- **Sub-6-digit HTS codes** — ISF requires HTS-6 only; more specific classification happens at entry
- **Real-time GPS container tracking** — ATS uses manifest-based routing, not live GPS
- **Port of Singapore internal yard movements** — PSA's Navis N4 TOS data is not shared with CBP

---

## Privacy Concerns (from ATS PIA and EPIC analysis)

1. **Persistent scores**: ATS generates risk scores that follow individuals/entities for 15 years regardless of outcome
2. **No notification**: Importers and travellers are not informed when they are scored or what their score is
3. **No correction mechanism**: No statutory right to challenge or correct ATS records
4. **Aggregation risk**: Combining DMV + commercial + law enforcement creates profiles beyond individual system authorizations
5. **Opaque algorithm**: "Black box" — CBP declines to publish rules or weights on national security grounds
6. **False positives**: High-risk scores that lead to clean examinations still create a negative record in ATS (the examination result updates the record, but the original rule firing is retained)
