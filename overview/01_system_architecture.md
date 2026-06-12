# DHS Container Screening at Seaports
## Comprehensive System Reference
*Sources: GAO-25-106953 (Jan 2025), GAO-08-187, GAO-04-557T, ATS PIA, SEACATS PIA, CBP documentation*

---

## 1. THE CORE PROBLEM

Every year, approximately **28,000+ oceangoing containers arrive daily at U.S. seaports** (FY 2007 baseline; higher today). These carry over 95% of non-North American trade by weight and 75% by value. CBP cannot physically inspect all of them — each intensive exam costs $500–$2,500+ and takes 5–14 days, which would paralyze trade.

The answer is **risk-based targeting**: use data to identify the ~2–5% of containers that pose elevated risk, and focus examination resources on those.

The threat model is specifically:
- Weapons of Mass Effect (WME) — nuclear, radiological, biological, chemical
- Narcotics and contraband
- Commercial fraud (undervaluation, mislabelling)
- Sanctions evasion and money laundering

---

## 2. THE LAYERED SECURITY ARCHITECTURE

DHS uses a **multi-layer, push-the-border-out** strategy. Security checks happen at three points: *before loading at foreign port → during transit → upon arrival at US port*.

```
LAYER 1 — BEFORE DEPARTURE (Foreign Port)
├── Container Security Initiative (CSI): CBP officers at 61 foreign ports
├── C-TPAT: Trusted-trader supply chain pre-vetting
└── 10+2 ISF: 24-hour advance manifest filing

LAYER 2 — DURING TRANSIT
├── National Targeting Center (NTC/NTCC): Continuous ATS re-scoring
├── Maritime Intelligence Fusion Centers (Atlantic + Pacific)
├── Coast Guard vessel tracking (STRAITREP, AIS monitoring)
└── Vessel Stow Plans: Container positions confirmed 48h before arrival

LAYER 3 — AT US PORT (Port of Entry)
├── ATS final score → examination decision
├── Radiation Portal Monitors (RPM) at terminal gates
├── VACIS/NII X-ray exams (non-intrusive)
├── Tailgate visual exams
└── Intensive CES exams (full devanning)
```

Lead agencies: **CBP** (cargo) and **US Coast Guard** (vessels/port facilities).

---

## 3. AUTOMATED TARGETING SYSTEM (ATS) — THE RISK ENGINE

### 3.1 What ATS Is
ATS is CBP's central decision-support engine. It ingests advance cargo data, runs it through hundreds of rules, produces a **risk score**, and recommends examination or clearance. It has been operational since the 1990s but expanded massively post-9/11.

### 3.2 ATS Modules
| Module | Function |
|---|---|
| **ATS-Inbound (ATS-N Cargo)** | Risk-scores all inbound sea/air cargo shipments |
| **ATS-Land** | Risk-scores trucks at land border crossings |
| **ATS-Passenger** | Risk-scores air/sea/land travellers |
| **ATS-Outbound** | Risk-scores exports for export enforcement |
| **ATS-TF (Targeting Framework)** | Research/analysis — shows entity relationships across datasets |
| **UPAX** | Upgraded subsystem integrating multiple databases |
| **TVS** | Facial recognition for traveller verification |

### 3.3 Data Sources That Feed ATS
ATS is a data aggregator — it pulls from dozens of government and commercial systems:

**Cargo-specific:**
- Automated Manifest System (AMS) — electronic bills of lading, cargo descriptions
- Importer Security Filing (ISF/10+2) — 10 data elements from importer + 2 from carrier
- Vessel Stow Plans — physical location of every container aboard
- Container Status Messages — real-time container movements
- Automated Commercial Environment (ACE) — entry summaries and import records
- Entry summaries and electronically filed bills of entry

**Law enforcement / intelligence:**
- TECS (Treasury Enforcement Communications System) — CBP's primary enforcement database
- SEACATS (Seized Assets and Case Tracking System) — prior seizure records and enforcement cases
- NCIC (National Crime Information Center, FBI) — criminal records, wanted persons
- IDENT/HART — biometric identity database
- Nlets — interstate law enforcement communications
- ICE/HSI databases — homeland security investigations history

**Trade / commercial:**
- State DMV records — vehicle/driver histories
- Commercial data aggregators — business registration, financial data
- CBP incident logs — prior examination results, violations
- Suspect and violator indices — known bad actors in trade

**Travel:**
- Passenger Name Records (PNR) — airline booking data
- Advance Passenger Information (API) — manifests for vessels/aircraft
- SEVIS — student/exchange visitor records

### 3.4 The Maritime National Security Weight Set
The core of ATS cargo scoring is the **maritime national security weight set**:
- A collection of **rules**, each assigned a **weighted value**
- Each rule tests one condition against the incoming cargo data
- A **rule "fires"** when its condition is met (e.g., shipper is on a watchlist; commodity is dual-use; routing passes through a high-risk country)
- All fired-rule weights are combined into a **total risk score**
- Score bucketed into: **LOW / MEDIUM / HIGH** risk

CBP classifies the exact rules and weights as **Law Enforcement Sensitive** — they are not publicly disclosed.

### 3.5 Score → Decision
| Score | Action |
|---|---|
| LOW | No examination; cleared for release |
| MEDIUM | Officer review of documents; may select for exam |
| HIGH | Mandatory examination; held at port pending inspection |

CBP officers at the port review the **rule firings** (which rules triggered, not the weights) to understand why a shipment scored high. They can override the recommendation with supervisor approval.

### 3.6 Known Weaknesses (GAO Findings)
- ATS **relies heavily on manifest data**, described by GAO as "one of the least reliable or useful types of information" — shippers can revise manifests up to 60 days after arrival
- Only **two known simulated terrorist tests** conducted on ATS as of 2004 (both without CBP approval — by ABC News)
- **No comprehensive risk characterisation** across cargo types
- **Limited external peer review** during ATS development
- **No national system** to track container inspection results by risk category — inspection data is inconsistent across ports
- ATS data retention: **15 years** minimum for most records

---

## 4. SEACATS — SEIZED ASSETS AND CASE TRACKING SYSTEM

### 4.1 What SEACATS Is
SEACATS is **not** a targeting system — it is the **post-interception case management system**. Once a container is seized or an enforcement action taken, SEACATS tracks the full lifecycle:
- Physical inventory of seized assets
- Disposition of assets (forfeiture, return, destruction)
- Administrative and criminal cases associated with seizures
- Integration with ICE/HSI enforcement cases

### 4.2 How SEACATS Feeds Back into ATS
SEACATS provides ATS with **seizure history**:
- A container, vessel, importer, shipper, or freight forwarder with a SEACATS record gets a higher ATS score on future shipments
- Creates a "reputation" layer — prior bad actors face elevated scrutiny
- Interface: modernised SEACATS pushes seizure data to TECS via automated feed, which ATS then queries

### 4.3 SEACATS Data Elements
- Case ID, enforcement type (narcotics, commercial fraud, WMD, IP violation, etc.)
- Seized asset description, value, weight, quantity
- Vessel/container/conveyance details
- Shipper, consignee, importer, carrier identifiers
- Arresting officer, port of seizure, date/time
- Disposition outcome (criminal referral, civil forfeiture, voluntary abandonment)
- Links to ICE/HSI case management records

---

## 5. CONTAINER SECURITY INITIATIVE (CSI)

### 5.1 Concept
CSI was established January 2002 post-9/11. The idea: **push the border outward** — screen containers at the foreign port of origin before they are loaded onto vessels bound for the US, not after they arrive.

### 5.2 Scale (as of 2024)
- **61 foreign seaports** participating (up from 58 in 2007)
- Covers approximately **72% of US-bound cargo by volume** (up from 73% in 2005 → 80% in 2006 → 86% in 2007 → 72%+ today)
- The remaining ~28% is targeted by the NTC from the US side

### 5.3 How CSI Works
1. CBP's ATS pre-scores all manifests for US-bound containers at that foreign port
2. High-risk containers are flagged and a **referral for examination** is sent to the host customs authority
3. Host customs uses **NII scanners** (X-ray, gamma-ray) and/or **radiation detection** to scan the flagged containers
4. If anomaly found: host authority and CBP officers jointly inspect; container may be stripped or denied loading
5. If clean: cleared for loading and flagged in ATS as "already examined" — US port usually does not re-examine

### 5.4 Performance (FY 2007 data)
| Metric | Value |
|---|---|
| High-risk containers examined | ~137,000 |
| Examination completion rate | ~96% |
| Failed referrals (denied/logistical) | ~4% (~5,600) |
| US-bound cargo covered | 86% |
| Annual DHS cost | $143–156M |
| Officers deployed overseas | 209 |

### 5.5 CSI Weaknesses (GAO Findings)
- No systematic collection of host country **equipment capabilities** — only 16 of 61 ports use US-loaned/verified equipment
- CBP **cannot observe examinations** at 6 CSI ports (host government restriction)
- **Hand-held radiation detectors prohibited** at 4 CSI ports
- Evaluation checklists are inconsistently completed
- No assessment of host government **integrity programs** (corruption risk)
- CSI cannot cover ports in countries that refuse to participate

---

## 6. 10+2 IMPORTER SECURITY FILING (ISF)

### 6.1 What It Is
The **24-hour advance manifest rule** extended: importers must electronically file 10 data elements; carriers must provide 2 additional elements. Filed via ACE (Automated Commercial Environment). Rule effective January 26, 2009.

### 6.2 The 10 Importer Data Elements
1. Manufacturer (or supplier) name and address
2. Seller name and address
3. Buyer name and address
4. Ship-to name and address
5. Container stuffing location
6. Consolidator (stuffer) name and address
7. Importer of record number / FTZ applicant ID
8. Consignee number
9. Country of origin
10. Commodity HTS-6 code (Harmonized Tariff Schedule)

### 6.3 The 2 Carrier Data Elements
1. Vessel stow plan (container positions aboard vessel)
2. Container status messages (gate-in, loaded, departed events)

### 6.4 Deadlines
- ISF must be filed **24 hours before vessel departure** from last foreign port
- Vessel stow plan: within **48 hours of departure** from last foreign port
- Container status messages: within **24 hours** of equipment system entry

### 6.5 Penalties for Non-Compliance
- Up to **$5,000 per violation** for late/inaccurate/incomplete ISF
- Liquidated damages
- **"Do Not Load"** holds placed on containers with missing ISF — carrier barred from loading
- Repeat violators flagged in ATS for elevated future scrutiny

### 6.6 Why This Matters for ATS
ISF data is the **primary cargo intelligence feed**. Before ISF (pre-2009), ATS had only the bill of lading, which shippers could falsify or leave incomplete. ISF adds:
- Who actually stuffed the container (consolidator, not just shipper)
- Exact commodity codes at 6-digit HTS level
- Country of origin (not just port of loading)
- Importer of record identity

These 10 elements are the core inputs to the maritime national security weight set.

---

## 7. C-TPAT (CUSTOMS-TRADE PARTNERSHIP AGAINST TERRORISM)

### 7.1 What It Is
Voluntary public-private partnership established 2002. Companies that join commit to implementing CBP-specified **supply chain security standards** in exchange for **reduced examination rates** and expedited processing.

### 7.2 Who Can Join
- Importers
- Customs brokers and freight forwarders
- Air, sea, and land carriers
- Contract logistics providers (3PLs)
- Foreign manufacturers (through a separate MRA tier)

### 7.3 C-TPAT Security Requirements
Companies must:
- Conduct supply chain security risk assessments
- Implement physical security controls (seals, container inspection procedures, access controls)
- Train personnel on security awareness
- Screen employees and business partners
- Maintain documentation of security procedures

CBP validates compliance through **annual validations** and **revalidates every 4 years**.

### 7.4 Benefits for C-TPAT Members
- **Reduced examination frequency** — lower ATS score weighting for known-good partners
- **Front of the line** at CES — if exam is ordered, container moves to front of queue
- Reduced demurrage/detention exposure from exam delays
- **Mutual Recognition Agreements** — C-TPAT membership recognised by customs authorities in the EU, Japan, Korea, New Zealand, Canada, Mexico, Jordan, Israel, and others → clearance benefits in both directions

### 7.5 Impact on ATS Score
A C-TPAT-certified importer, carrier, and customs broker on a single shipment each contribute **negative weight** to the ATS risk score. A fully C-TPAT supply chain can pull a medium-risk shipment down to low-risk, avoiding examination entirely.

---

## 8. WHAT HAPPENS WHEN A CONTAINER IS FLAGGED

### 8.1 Pre-Arrival (at CSI Port)
If ATS flags at the CSI foreign port:
1. CBP officer sends **referral for examination** to host customs
2. Host customs scans container with NII / radiation detector
3. If clean → container cleared for loading; ATS record updated
4. If anomaly → joint physical inspection; container may be:
   - Denied loading (stays in foreign port)
   - Seized by host government
   - Subject to joint US-foreign investigation

### 8.2 At US Port (NTC/Port Level)
If a container arrives at a US port with a high ATS score, or if it was not pre-screened at a CSI port:

**Step 1: Hold Notification**
- CBP places an electronic hold via Automated Broker Interface (ABI)
- Broker, carrier, and notify party on B/L are notified electronically
- Hold types:
  - **Manifest Hold** — missing/incorrect manifest data
  - **CET Hold** — Anti-Terrorism Contraband Enforcement Team
  - **PGA Hold** — FDA, USDA, EPA, or other agency requirement
  - **Commercial Enforcement Hold** — customs violations
  - **Statistical Validation Hold** — data discrepancy

**Step 2: Examination Selection**
CBP officer reviews rule firings and selects exam type:

| Exam Type | Trigger | Process | Timeline | Cost to Importer |
|---|---|---|---|---|
| **VACIS / NII X-ray** | Moderate ATS score; first-line check | Container driven through gamma-ray scanner at terminal; officer reviews image | 2–3 days | $150–$350 |
| **Tailgate / Backdoor** | Physical anomaly suspected from X-ray or manifest | CBP opens container doors, visual spot-check; seal broken | 2–3 days | $150–$350 |
| **Intensive / CES** | High ATS score; suspected WME, narcotics, or major fraud | Container trucked to off-port Customs Examination Station; fully devanned, piece-by-piece inspection | 5–14 days | $500–$2,500+ |
| **Radiation Scan** | Passive (always on at RPM gates) | Container passes through fixed RPM portal at terminal gate | Seconds (passive) | None |
| **USDA Inspection** | Agricultural commodity; wooden packing materials | USDA APHIS inspector checks for pests, fumigation compliance | 1–5 days | USDA fees |
| **FDA Hold** | Food, drugs, cosmetics, medical devices | FDA reviewer checks documents; may order sampling or physical inspection | 2–30 days | FDA fees |

**Step 3: Examination**
- All examination costs borne by **importer** (not government)
- Container may not move until CBP releases the hold
- CBP has up to **180 days** after release to recall goods with redelivery notice

**Step 4: Outcome**
| Result | What Happens |
|---|---|
| **Clean** | Hold released; container released for delivery; ATS record updated (clean examination) |
| **Contraband found** | Container seized; SEACATS case opened; criminal/civil referral; importer may face penalties or prosecution |
| **Violation found (non-criminal)** | Administrative action; liquidated damages; future shipments flagged in ATS |
| **Mislabelling / marking** | Conditional release; importer must re-label before delivery; SEACATS administrative case |

**Step 5: SEACATS Record Created (if violation)**
Once enforcement action is taken, SEACATS creates a permanent record linking:
- The container ID
- The shipment (IMO voyage, B/L number)
- The importer of record
- The shipper/consignee
- The freight forwarder
- The carrier
All future shipments from any of these parties will carry an elevated ATS score indefinitely (until record is adjudicated or aged out at 15+ years).

---

## 9. COAST GUARD VESSEL-LEVEL SECURITY

While CBP handles cargo, the **US Coast Guard** handles the vessel itself:

### 9.1 International Port Security (IPS) Program
- Assesses **123 maritime trading partners** for antiterrorism measures
- FY 2023–2024: visited 74 of 123 partners (78 total country visits)
- If a country is found **non-compliant**: CBP/Coast Guard establish **Conditions of Entry** for vessels arriving from that country
- As of October 2024: **21 countries** have active conditions of entry

### 9.2 Port State Control
- Inspects **foreign-flagged vessels** in US waters
- Verifies compliance with SOLAS, MARPOL, STCW, and ISPS Code
- Can detain vessels for deficiencies; bars re-entry if pattern of violations

### 9.3 Notice of Arrival (NOA)
Required **96 hours before arrival** at any US port:
- Vessel name, flag, call sign, IMO number
- Last 10 port calls (country, port, date)
- Cargo description
- Crew and passenger manifest
- Any dangerous cargo on board

### 9.4 ISPS Code (International Ship and Port Facility Security Code)
International framework (IMO, effective 2004):
- 3 security levels (MARSEC 1/2/3 in US terminology)
- Ship Security Plans, Port Facility Security Plans
- Security officers designated at ship and port level
- Continuous Synopsis Records tracking vessel history

---

## 10. NATIONAL TARGETING CENTER (NTC / NTCC)

### 10.1 What It Is
Established 2001, located in Sterling, Virginia. The NTC is CBP's **24/7 real-time intelligence hub** for risk assessment. Staffed by CBP, Coast Guard, and multiple other federal agencies.

### 10.2 Cargo Division (NTCC)
- Continuously re-scores **all US-bound cargo** using ATS as new intelligence arrives
- If new intelligence about a shipper, vessel, or container arrives after the ISF was filed but before the vessel arrives — NTCC can update the score and issue new examination orders mid-voyage
- Coordinates with CSI officers at foreign ports for pre-departure examinations
- Handles the ~28% of US-bound cargo **not covered by CSI** ports

### 10.3 Maritime Intelligence Fusion Centers
Two locations:
- **Atlantic**: Dam Neck, Virginia
- **Pacific**: Alameda, California
- Screen US-bound vessels; track global maritime movement
- Provide operational intelligence to field commanders
- In May 2023 pilot: Coast Guard at 9 sectors gained **direct access to CBP systems** for vessel/cargo risk assessment

---

## 11. PERFORMANCE — HOW WELL DOES THE SYSTEM WORK?

### 11.1 What the Numbers Say
| Metric | Value | Source |
|---|---|---|
| Containers arriving daily at US seaports | 28,000+ | GAO 2004 |
| US-bound cargo covered by CSI | 72% | GAO 2025 |
| High-risk containers examined at CSI ports FY2007 | ~137,000 | GAO 2008 |
| CSI examination completion rate | ~96% | GAO 2008 |
| Countries with conditions of entry (non-compliant) | 21 | GAO 2025 |
| Trading partners assessed | 123 | GAO 2025 |
| ATS data retention | 15+ years | ATS PIA |
| ISF non-compliance penalty | Up to $5,000/violation | CBP |
| Intensive exam cost to importer | $500–$2,500+ | Industry data |
| Intensive exam timeline | 5–14 days | Industry data |
| NII/VACIS exam timeline | 2–3 days | Industry data |

### 11.2 Critical Performance Gaps (GAO Findings)

**GAO-25-106953 (January 2025) — Most Recent Assessment:**
> "DHS had not fully assessed the effectiveness of its approach for securing vessels and maritime cargo."

Specific gaps:
1. **No objective, measurable, quantifiable performance goals** for the layered maritime security approach
2. **No performance measures** to assess progress — activities described qualitatively without numerical targets or timeframes
3. **No supply chain risk definitions** that are specific and actionable
4. Strategic goal exists ("enhance all-hazards preparedness...") but 2 of 5 associated activities still in progress as of June 2024

**GAO-04-557T (2004) — Foundational Weaknesses:**
1. Manifest data is "**one of the least reliable types of information**" — ATS relies on it heavily
2. ATS had only **2 simulated terrorist tests** before deployment
3. **No national tracking system** for container inspection results by risk category
4. **No comprehensive risk characterisation** across different cargo types
5. Targeting personnel lack **national training certification**

**GAO-08-187 (2008) — CSI-specific:**
1. CBP **cannot observe examinations** at 6 of 58 CSI ports
2. **Hand-held radiation detectors prohibited** at 4 CSI ports
3. Only **16 of 58 CSI ports** use verified-capability equipment
4. Evaluation checklists inconsistently completed
5. No assessment of **host government integrity programs** (corruption creates smuggling gaps)

### 11.3 The Fundamental Tension
The system faces an irreconcilable tradeoff:
- **Security**: Examine every container → 28,000 × 14 days × $2,500 = $980M/day in delays and costs → trade collapses
- **Trade**: Examine 2–5% → 95–98% of containers pass with minimal scrutiny → a determined adversary with knowledge of the weight set can engineer a clean-scoring shipment

CBP's response: keep the rules classified, layer multiple programs, and rely on intelligence to catch what targeting misses.

---

## 12. SYSTEMS REFERENCE MAP

```
DATA COLLECTION                    PROCESSING              ACTION
─────────────────────────────────────────────────────────────────────
ISF (10+2) ──────────────────────► ATS ──────────────────► NTCC Review
AMS (Manifest/B/L) ──────────────► │                        │
Vessel Stow Plan ────────────────► │   Maritime NSec         ├─► Cleared (LOW)
Container Status Messages ───────► │   Weight Set            ├─► Doc Review (MED)
SEACATS (Prior Seizures) ─────────► │   "Rules Firing"        └─► Exam Hold (HIGH)
TECS (CBP Enforcement DB) ───────► │                              │
NCIC (FBI Criminal DB) ──────────► │                              ▼
Commercial Data Aggregators ─────► │                        EXAM TYPE
Intelligence Feeds ──────────────► │                        ├─ VACIS (NII X-ray)
ACE (Entry Summaries) ───────────► ▼                        ├─ Tailgate
                                 Risk Score                  ├─ Intensive/CES
                                 LOW/MED/HIGH                └─ PGA Hold

IF VIOLATION FOUND:
Container Seized → SEACATS Case → ICE/HSI Referral → ATS Score Updated for all parties
```
