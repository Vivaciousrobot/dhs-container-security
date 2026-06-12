# DHS Inter-Component Data Sharing
## How DHS Wings Access Each Other's Data for Container Security
*Sources: DHS Privacy Impact Assessments, GAO-24-106896, GAO-25-106953, OIG-20-74,
ICE ISAA Handbook, DHS Information Sharing Strategy (2007), TECS PIA (2022),
ATS PIA (2021/2024), AFI PIA (2024), HART PIA (2024), EID PIA (2019), LEIS PIA (2019)*

---

## 1. THE BASELINE PROBLEM

DHS was created in 2003 by merging 22 separate agencies. Each brought its own data systems,
legal authorities, and institutional cultures. The core tension:

- **Security mandate**: Share data freely across components to prevent threats slipping
  through the gaps between agencies
- **Privacy mandate**: The Privacy Act of 1974 restricts sharing of personally identifiable
  information (PII) without legal authority; each system has defined purposes and limits

The post-9/11 finding was that intelligence failures were not about collection — agencies
had relevant data — but about **sharing**. The 9/11 Commission found that CIA, FBI, and
INS each had partial information that together would have flagged the hijackers. DHS was
explicitly designed to break down those silos.

---

## 2. LEGAL FOUNDATION FOR INTER-COMPONENT SHARING

### 2.1 Statutory Authorities

| Law | What It Authorises |
|---|---|
| **Homeland Security Act of 2002** (6 U.S.C. § 121) | Authorises DHS to receive, analyse, and disseminate homeland security information across components and with state/local/tribal governments |
| **Intelligence Reform and Terrorism Prevention Act of 2004** | Mandates information sharing across the intelligence community; creates the Director of National Intelligence; requires agencies to share terrorism information |
| **Implementing the 9/11 Commission Act of 2007** | Strengthens information sharing; creates the Information Sharing Environment (ISE); requires interoperability |
| **Privacy Act of 1974** | The primary limit — agencies may only share PII through "routine uses" published in a System of Records Notice (SORN); inter-component sharing must be an authorised routine use |
| **E-Government Act of 2002** | Requires Privacy Impact Assessments (PIAs) before deploying systems that collect PII; PIA must describe all data sharing |
| **Executive Order 13388 (2005)** | Directed all agencies to share terrorism information; created a framework for information sharing agreements |

### 2.2 The "One DHS" Policy (2007)

On **February 1, 2007**, DHS Secretary Chertoff issued the *Policy for Internal Information
Exchange and Sharing*, known as the "One DHS" memorandum.

Key provisions:
- **Default: share** — within DHS, the default posture is to share relevant information across
  components, not to protect it within silos
- Components must have a documented reason to *withhold* information from other DHS components
- The policy specifically covers "potential terrorism, homeland security, law enforcement and
  related information"
- Establishes the Information Sharing Review Board (ISRB) to adjudicate disputes and
  approve formal sharing agreements

### 2.3 Privacy Act Routine Uses — The Legal Mechanism for Sharing

Every DHS data system has a **System of Records Notice (SORN)** published in the Federal
Register. The SORN lists "routine uses" — the specific purposes for which the data can be
shared without the subject's consent.

Standard DHS-wide routine use for inter-component sharing (from multiple SORNs):

> "Consistent with DHS's information sharing mission, information stored in DHS systems of
> records may be shared with other DHS Components that have a need to know the information
> to carry out their national security, law enforcement, immigration, intelligence, or other
> homeland security functions."

This single boilerplate routine use in almost every DHS SORN is the legal gate that enables
most inter-component data sharing. It does not require a separate agreement for *intra-DHS*
sharing — it is blanket authorisation, subject to the "need to know" limitation.

---

## 3. THE FORMAL AGREEMENT PROCESS (ISAA)

When sharing involves bulk data transfers, system interconnections, or access by non-DHS
entities, a formal **Information Sharing and Access Agreement (ISAA)** is required.

*Source: ICE ISAA Handbook (Directive 4006.1, April 2024); DHS DPIAC ISAA Whitepaper (2009)*

### 3.1 ISAA Process Steps

```
STEP 1 — Request
  Requesting component identifies data need
  Submits formal request to data-owning component's privacy office

STEP 2 — Information Sharing Threshold Analysis (ISTA)
  Component Chief Privacy Officer conducts ISTA
  Determines: Does legal authority exist? What PII is involved? Is sharing proportionate?

STEP 3 — ISRB Review
  Information Sharing Review Board evaluates the ISTA
  Members: Privacy Office, Office of General Counsel, Office for Civil Rights & Civil Liberties,
           relevant component representatives
  ISRB can: approve, refuse, require additional information

STEP 4 — ISAA Drafted
  If ISRB approves: formal ISAA (or MOU for bulk/system interconnection) is drafted
  Specifies: data elements, permitted uses, retention periods, access controls, audit requirements

STEP 5 — Review and Sign
  All ISAAs with PII: reviewed by DHS Privacy Office, OGC, CRCL before signing
  Signed by authorised officials at both components

STEP 6 — Compliance Monitoring
  ISRB monitors ongoing compliance
  Annual review cycle; revocation if terms are violated
```

### 3.2 Types of Agreements

| Agreement Type | When Used | Example |
|---|---|---|
| **ISAA** | Standard inter-component or external agency data sharing involving PII | CBP sharing ATS data with ICE analysts |
| **MOU (Memorandum of Understanding)** | Bulk data transfers, system interconnections, or complex multi-component sharing | TECS system access for ICE; EID access for CBP |
| **ISA (Interconnection Security Agreement)** | System-to-system technical connections involving data transfer | CBP's interconnection with FBI NCIC |
| **Routine Use** | One-off queries or read access within existing authority (no formal agreement needed) | CBP officer querying NCIC for a specific subject |

---

## 4. THE SHARED DATA SYSTEMS

These are the systems that multiple DHS components (and some external agencies) share access to.
Ownership indicates which component built and operates the system; access indicates who can query it.

---

### 4.1 TECS — Treasury Enforcement Communications System

**Owner:** CBP  
**Type:** Information sharing platform + enforcement database  
**PIA:** DHS/CBP/PIA-021, April 2022

TECS is the backbone of DHS enforcement data sharing. It is simultaneously:
- A **platform** (a network/portal through which users query other systems)
- A **system of records** (containing CBP's own enforcement and inspection records)

**Who has access:**
- CBP (primary operator) — all officers and analysts
- ICE / HSI — law enforcement queries and investigations
- US Secret Service — financial crimes, counterfeit, protection details
- US Coast Guard — maritime law enforcement queries
- TSA — aviation security lookups
- USCIS — immigration benefit adjudication
- State Department — visa vetting
- DOJ / FBI — federal law enforcement
- State, local, tribal law enforcement — via Nlets and specific agreements
- Foreign customs authorities — bilateral information sharing agreements

**What TECS contains:**
- Lookout records (persons, vessels, aircraft, vehicles of interest)
- Enforcement records (seizures, violations, penalties)
- Inspection records (primary/secondary screening outcomes at ports)
- Crossing history (who entered/exited when, through which port)
- Subject files (consolidated enforcement history per entity)

**Access control:**
Role-based; each user class has access to specific TECS modules. A TSA officer cannot
see the same TECS records as an ICE HSI agent. Access is tied to mission role.

---

### 4.2 ATS — Automated Targeting System

**Owner:** CBP  
**Type:** Risk scoring / decision support  
**PIA:** DHS/CBP/PIA-006, May 2021 + December 2024 appendix update

**Who has access (documented in PIA):**

> "ATS-P is used within CBP by various personnel and within DHS by DHS agents, analysts,
> and officers in the **Office of Intelligence and Analysis (I&A), ICE, U.S. Coast Guard,
> and TSA**."

Access tiers:
| User Class | Access Level |
|---|---|
| CBP targeting officers (ports) | Full — scores, rule firings, examination decisions |
| NTC/NTCC analysts | Full — all modules including real-time re-scoring |
| ICE/HSI agents | Query-level — can submit queries, receive risk assessments on subjects under investigation |
| Coast Guard officers | Limited — cargo/vessel risk tier for vessels in their sector (pilot since May 2023) |
| TSA | Passenger-focused modules (ATS-P, UPAX); not cargo modules |
| DHS Office of Intelligence and Analysis (I&A) | Analytical access — aggregated intelligence products, not individual targeting decisions |

**Bulk sharing:**
Any bulk data transfer from ATS to another component or external agency requires a specific
ISAA:
> "Bulk information sharing agreements are covered by their own, specific information sharing
> access agreements (ISAA), such as a Memorandum of Understanding (MOU), which typically
> detail a records retention requirement tailored to that specific agreement."

---

### 4.3 AFI — Analytical Framework for Intelligence

**Owner:** CBP  
**Type:** Intelligence analysis and cross-system search  
**PIA:** DHS/CBP/PIA-010, June 2024 appendix update

AFI is the analytical layer *above* TECS and ATS. Where TECS stores records and ATS scores
risk, AFI enables analysts to discover **non-obvious relationships** across all of these
systems simultaneously.

**What AFI does:**
> "AFI augments DHS's ability to gather and develop information about persons, events, and
> cargo of interest by creating an index of the relevant data in existing operational systems
> and providing DHS AFI analysts with tools that assist in identifying non-obvious
> relationships."

Prior to AFI, an analyst investigating a suspicious shipper had to run dozens of separate
queries across individual systems (TECS, NCIC, ATS, commercial databases) and manually cross-
reference results. AFI federates all of these into a single query with visualisation tools.

**Systems AFI can query (federated search):**
- All TECS records
- ATS scoring history
- State Department visa databases
- DOJ/FBI databases (NCIC, etc.)
- Publicly and commercially available data sources
- Classified data sources (planned)

**Users:** DHS analysts (primarily CBP and I&A); requires AFI-specific access approval
in addition to underlying system access.

---

### 4.4 EID — Enforcement Integrated Database

**Owner:** ICE  
**Type:** Shared immigration enforcement database  
**PIA:** DHS/ICE/PIA-015, May 2019

EID is the shared repository for immigration enforcement data across CBP, ICE, and USCIS.
It captures arrest, booking, detention, and removal records.

**Who has access:**
- ICE (primary operator) — full access via ENFORCE suite
- CBP — immigration status checks, enforcement data lookups
- USCIS — immigration history research for benefit adjudication
- US Coast Guard — immigration enforcement at sea
- US-VISIT (now OBIM) — identity verification

**Relevance to container security:**
EID is primarily an immigration database, but it is relevant for:
- Verifying the identity and immigration status of vessel crew members
- Cross-referencing importer/shipper principals who may have immigration enforcement records
- ICE HSI investigations that cross from cargo fraud into human trafficking or immigration fraud

---

### 4.5 LEIS Service — Law Enforcement Information Sharing Service

**Owner:** ICE  
**Type:** Query router / inter-agency data highway  
**PIA:** DHS/ICE/PIA-051, July 2019

LEIS is described as a "back-end super highway data sharing system." It is the technical
infrastructure that allows:
1. **Inbound**: External law enforcement agencies to query DHS systems (NCIC integration,
   state systems, Nlets)
2. **Outbound**: DHS users (via CBP's AFI) to query external law enforcement data sources

**How it works with AFI:**
> "The LEIS Service facilitates the same query/response capability in the opposite direction,
> specifically the delivery of queries made by DHS users via CBP's AFI, with responses
> received from Information Sharing Services for any matching records."

This means: a CBP analyst using AFI can query FBI (NCIC), state DMV, and other external
systems — LEIS is the routing layer that makes that happen.

**DHS's designated ICE lead:**
> "DHS designated ICE as the lead for law enforcement information sharing, which includes
> those programs that involve biometrics, for DHS and for all DHS law enforcement
> component agencies."

This is why ICE, not CBP, owns the LEIS infrastructure even though CBP generates the most
cargo-relevant data.

---

### 4.6 IDENT / HART — Biometric Identity Database

**Owner:** OBIM (DHS Office of Biometric Identity Management)  
**Type:** Centralised biometric store  
**PIA:** DHS/OBIM/PIA-004, August 2024 update

HART (Homeland Advanced Recognition Technology) is the modernisation of the legacy IDENT
system. It consolidates biometric records — fingerprints, iris scans, facial photographs —
for all persons encountered by DHS.

**Data providers (agencies that submit biometrics to HART/IDENT):**
CBP, ICE, USCG, USCIS, TSA, FEMA, DHS Office of Chief Security Officer.

**Data consumers (agencies that query IDENT/HART):**
Same list — all DHS components with a law enforcement or immigration mission.

**Sharing agreements:**
DHS did not create new sharing agreements for HART. The department uses the existing IDENT
ISAAs, extending them to cover HART.

**Container security relevance:**
- Vessel crew biometric verification at US ports
- Identity matching when a person associated with a flagged shipment is encountered
- Cross-referencing importer/broker principals

---

### 4.7 IBIS — Interagency Border Inspection System

**Owner:** CBP (resides on TECS infrastructure)  
**Type:** Watchlist query system at ports of entry  
**PIA:** DHS/PIA-095, November 2022

IBIS provides law enforcement at ports of entry with access to:
- FBI NCIC (criminal records, wanted persons)
- All 50 US state records via Nlets
- Treasury enforcement files
- Immigration records
- DHS watchlists

**Scale:** 24,000+ IBIS terminals at ports of entry (borders, airports, seaports).

**Container security relevance:**
When a truck driver delivers or picks up a container at a marine terminal gate, the gate
officer queries IBIS. The driver's identity triggers checks across NCIC, state records,
and DHS watchlists — connecting the cargo data layer (container-level) to the person
data layer (driver/courier-level).

---

## 5. DATA FLOWS RELEVANT TO CONTAINER SECURITY

This maps which systems communicate for container security specifically:

```
FOREIGN PORT (Pre-Loading)
────────────────────────────────────────────────────────────────────
ISF (10+2) filed by importer ──────────────────────────────► ACE
Vessel manifest (AMS) filed by carrier ────────────────────► AMS
                                                              │
                                                              ▼
                                                    NTC/NTCC analysts
                                                    query ATS + AFI
                                                              │
                                                    ATS scores using:
                                                    TECS, SEACATS,
                                                    NCIC, commercial
                                                    data, sanctions
                                                              │
                                              HIGH score ─────►  CSI referral to
                                                                  host customs

IN TRANSIT
────────────────────────────────────────────────────────────────────
New intelligence arrives ──────────────────────────────────► NTC re-scores
Coast Guard sector command ─────────────(May 2023 pilot)───► queries ATS
                                                              for vessel
                                                              cargo risk tier

AT US PORT
────────────────────────────────────────────────────────────────────
Vessel arrives ────────────────────────────────────────────► TECS NOA check
Crew manifests ────────────────────────────────────────────► IBIS biometric query
Container gate-in ─────────────────────────────────────────► RPM passive scan
ATS final score confirmed
  LOW/MED: released
  HIGH: CBP hold ─────────────────────────────────────────► Exam ordered
Exam outcome ──────────────────────────────────────────────► ATS record updated
Violation found ───────────────────────────────────────────► SEACATS case opened
SEACATS → TECS → ATS ──────────────────────────────────────► future scores elevated
ICE/HSI investigation ─────────────────────────────────────► EID / LEIS / AFI
```

---

## 6. THE COAST GUARD ACCESS GAP — DOCUMENTED CASE STUDY

The incomplete CBP ↔ USCG integration (Flaw 17 from `system_flaws_and_gaps.md`) is the
most extensively documented inter-component sharing failure in the cargo security space.

**What GAO-25-106953 (January 2025) found:**

In May 2023, CBP and Coast Guard initiated a **pilot** in which selected Coast Guard
personnel at 9 sectors gained direct access to one of CBP's systems for cargo and maritime
information sharing.

Key problems this pilot revealed:
1. Before May 2023, Coast Guard officers conducting vessel boardings had **no direct access**
   to ATS cargo scores for the vessel's containers — two agencies sharing the same maritime
   security mission operated with completely separate data
2. As of January 2025, the pilot had **not been scaled** beyond 9 sectors and was not yet
   permanent — meaning the majority of Coast Guard sectors still lacked direct CBP system access
3. The GAO described this as still being in the "pilot" phase — meaning the underlying
   bureaucratic/technical barriers to full integration remain unresolved

**Why it took until 2023:**
The ISAA/MOU process is the bureaucratic barrier. For Coast Guard to get read access to ATS:
- A formal ISAA must be negotiated between CBP and USCG
- The ISAA must specify exactly which ATS data elements Coast Guard can access
- The Privacy Office, OGC, and CRCL must review
- Access control changes must be implemented in the ATS system
- Users must be trained and access provisioned

This process, for a straightforward read-access request between two DHS components with
overlapping maritime missions, took until 2023 — 22 years after DHS was created.

---

## 7. KNOWN BARRIERS TO INTER-COMPONENT SHARING

### 7.1 Bureaucratic Friction (ISAA Process)

The ISAA process is thorough but slow. Every new sharing relationship — even between DHS
components — requires:
- Legal review (Privacy Act routine use authority)
- Privacy impact assessment update
- Civil liberties review
- Information security review (ISA for system connections)
- Negotiation of retention periods and permitted uses

A 2009 DHS Privacy and Data Integrity Advisory Committee (DPIAC) whitepaper noted that
the ISAA process created significant delays and that components sometimes avoided formal
sharing requests because the process was too burdensome.

### 7.2 System Incompatibility

TECS, ATS, EID, and LEIS were built by different contractors at different times using
different data models. Data that means one thing in ATS (a "subject" record) maps
imperfectly to what EID calls a "case" record. Data integration requires field-level
mapping decisions that have policy implications (e.g., what constitutes a "match"
between a name in ATS and a name in EID).

### 7.3 Classification and Sensitivity Levels

Some ATS data incorporates classified intelligence feeds. Components without appropriate
clearances (e.g., a port health inspector) cannot receive ATS output that is derived from
classified intelligence, even if the final risk score would be useful to them.

### 7.4 Need-to-Know Enforcement

The Privacy Act routine use for inter-component sharing requires a "need to know." In
practice, this is interpreted narrowly by each component's privacy office. Data that
CBP would share with ICE HSI (because both have law enforcement missions) would not be
shared with FEMA or USCIS for most purposes — even though they are all DHS.

### 7.5 OIG Findings on Limited Progress

The DHS Office of Inspector General (OIG-20-74, September 2020) found that:
- DHS made **limited progress** improving information sharing under the Cybersecurity Act
  in 2017–2018
- Shortcomings were attributed to: limited system functionality, inadequate staffing,
  and external coordination failures
- Notably, this finding applied to cybersecurity threat information — a domain where
  DHS explicitly mandated sharing — suggesting structural barriers persist even when
  political will exists

---

## 8. IMPLICATIONS FOR CS PROBLEMS (from cs_problems_and_datasets.md)

| CS Problem | Data Sharing Pathway Available | Barrier |
|---|---|---|
| **Outcome feedback DB** (Flaw 3) | CBP internal; ATS → SEACATS linkage exists in TECS | No external access; needs CBP inter-agency agreement |
| **ISF quality / entity verification** (Flaw 2) | ACE data stays within CBP; AFI can cross-reference externally | AFI is analyst tool, not an API; no programmatic external access |
| **Supply chain KG / transshipment detection** (Flaw 12) | Public B/L data (ImportYeti/Panjiva) + OFAC/BIS lists | Most valuable data (ATS scores, ISF raw) is internal CBP only |
| **ML risk model** (Flaw 16) | Outcome labels are internal CBP; input features partially public | Labels inaccessible externally; supervised ML blocked without CBP partnership |
| **CBP ↔ USCG integration** (Flaw 17) | ISAA pathway exists; pilot underway | Pilot limited to 9 sectors; not permanent; ISAA process not completed at scale |
| **Adversarial red-teaming** (Flaw 4) | Synthetic data can use public B/L data as proxy | Real ATS weight set classified; full fidelity simulation impossible externally |
| **Explainability** (Flaw 10) | Applies to any model; no inter-component sharing needed | Political — CBP must agree to expose rule firings to importers |

### The Realistic Access Path for an External Research Project

If you are building the supply chain KG externally (not as a CBP contractor):

**Accessible via public/commercial data:**
- Supply chain relationships (ImportYeti / Panjiva B/L records)
- Vessel movements (aisstream.io / MarineTraffic)
- Sanctioned entity matching (OFAC SDN, BIS lists)
- Beneficial ownership (OpenOwnership, OpenCorporates, FinCEN BOI)
- Country risk signals (FATF, TI CPI, US State Dept)

**Accessible via formal agreement with DHS:**
- If CBP enters a research partnership (CRADA — Cooperative Research and Development Agreement):
  access to anonymised ATS scores + exam outcomes for model training
- Coast Guard can share NOA data and vessel inspection records under MOU
- ICE/HSI can share de-identified seizure patterns under ISAA

**Not accessible without classified clearance:**
- ATS weight set (Law Enforcement Sensitive)
- NTC intelligence feeds (classified)
- Individual ISF raw filings (protected trade information)

---

## 9. REFERENCE: KEY PIAS AND SORNS

| System | PIA Reference | SORN Reference |
|---|---|---|
| ATS | DHS/CBP/PIA-006 (May 2021, Dec 2024 update) | DHS/CBP-006 |
| TECS Platform | DHS/CBP/PIA-021 (April 2022) | DHS/CBP-011 |
| AFI | DHS/CBP/PIA-010 (June 2024 update) | DHS/CBP-017 |
| LEIS Service | DHS/ICE/PIA-051 (July 2019) | DHS/ICE-009 |
| EID | DHS/ICE/PIA-015 (May 2019) | DHS/ICE-011 |
| IDENT/HART | DHS/OBIM/PIA-004 (August 2024 update) | DHS/OBIM-004 |
| IBIS | DHS/PIA-095 (November 2022) | DHS-wide |
| SEACATS | DHS/CBP/PIA-011 | DHS/CBP-003 |
| ICM (TECS for ICE) | DHS/ICE/PIA-045 | DHS/ICE-009 |

All PIAs are available at: dhs.gov/privacy-documents (by component)
All SORNs are available at: dhs.gov/system-records-notices-sorns
ICE ISAA Handbook (Directive 4006.1): ice.gov/doclib/foia/policy/

---

## Summary: Who Can Access What

| Component | TECS | ATS (Cargo) | ATS (Passenger) | AFI | EID | IDENT/HART | LEIS |
|---|---|---|---|---|---|---|---|
| **CBP** | Full (owner) | Full (owner) | Full (owner) | Full (owner) | Read | Full provider | Via AFI |
| **ICE/HSI** | Full (co-operator) | Query/LES | Query | Read | Full (owner) | Full provider | Full (owner) |
| **Coast Guard** | LE queries | Limited pilot | No | No | Immigration queries | Read | Via LEIS |
| **TSA** | Aviation only | Passenger (UPAX) | Full | No | No | Read | No |
| **USCIS** | Immigration only | No | No | No | Read | Read | No |
| **DHS I&A** | Read | Analytical | Analytical | Full | No | No | No |
| **Secret Service** | Financial/protection | No | Partial | No | No | Read | No |
| **State Dept** | Visa queries | No | Partial | No | No | Read | No |
| **FBI** | Via NCIC link | No | No | Federated via LEIS | No | Separate system | Via LEIS |

*"Limited pilot" = May 2023 pilot, 9 sectors, not yet permanent or full*
*"LES" = Law Enforcement Sensitive access tier*
