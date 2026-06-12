# CS Problems in Container Inspection â€” Approaches and Required Datasets

*Derived from: [01_system_flaws_and_gaps.md](01_system_flaws_and_gaps.md) (17 documented flaws)*
*Sources: GAO-25-106953, GAO-08-187, GAO-04-557T, ATS PIA, CBP trade data, UNCTAD, OFAC, BIS*

---

## Overview: The Core Pipeline

Seven of the seventeen documented flaws are CS-addressable. They are not independent â€” they
form a single technical pipeline. Each layer depends on the one below it.

```
LAYER 0 â€” DATA FOUNDATION
  Build the outcome feedback database (Flaw 3)
  No ML is possible without knowing what was found

LAYER 1 â€” INPUT QUALITY
  NLP + entity resolution on ISF/manifest text (Flaw 2)
  Clean, structured inputs are prerequisite to accurate scoring

LAYER 2 â€” SCORING MODEL
  ML risk model trained on outcomes + ISF features (Flaw 16)
  Replaces static weight set with a learned, self-updating model

LAYER 3 â€” SUPPLY CHAIN GRAPH
  KG-based transshipment and entity graph analysis (Flaws 11, 12)
  Catches what document-level scoring cannot â€” multi-hop relationships

LAYER 4 â€” EVALUATION AND TRUST
  Adversarial red-teaming (Flaw 4)
  Explainability layer for due process (Flaw 10)

LAYER 5 â€” INTER-AGENCY INTEGRATION
  Federated data sharing between CBP and USCG (Flaw 17)
```

The port KG project is positioned at **Layer 3** â€” the KG supply chain graph layer â€” which is
exactly the component that pure rules-based ATS cannot replicate.

---

## Problem 1 â€” Build the Outcome Feedback Database
*Addresses: Flaw 3 (no national outcome tracking)*

### What needs to be built
A unified data store that links:
- ATS risk score at time of scoring (pre-arrival)
- Examination type ordered (VACIS / Tailgate / Intensive / None)
- Examination outcome (clean / contraband found / admin violation / false positive)
- Container ID, B/L number, ISF filing ID
- Importer of record, carrier SCAC, shipper identity
- Port of entry, date, CBP officer ID (anonymised)

This creates the feedback loop that makes every other ML fix possible. Without it, models
cannot be trained, validated, or evaluated.

### CS Techniques
- Event-driven data pipeline (Kafka or equivalent) capturing ATS â†’ exam â†’ outcome sequence
- Star schema data warehouse: fact table = exam event; dimensions = container, importer,
  carrier, port, commodity, date
- Entity resolution layer to link the same importer/carrier/shipper across filings that use
  slightly different name formats
- Statistical process control to detect rule drift (when a previously predictive rule stops
  correlating with actual finds)

### Datasets Required

| Dataset | Availability | Source | Notes |
|---|---|---|---|
| ATS risk scores (historical) | Internal CBP only | CBP / NTC | Not publicly accessible; would require FOIA or inter-agency agreement |
| Examination type per container | Internal CBP only | CBP ACE / port systems | Partially available via FOIA in aggregate form |
| Examination outcomes (contraband found) | Internal CBP only | CBP SEACATS / enforcement | Annual aggregate statistics published in CBP annual reports |
| CBP annual seizure statistics | **Public** | CBP.gov annual reports | Aggregate only â€” no container-level data |
| ISF filing data | Internal CBP only | ACE | Raw filings not public; aggregate trade stats available via Census |
| US import records (bills of lading) | **Partially public** | ImportYeti (free), Panjiva/S&P Global (commercial) | US Customs B/L data is public record; shipper-consignee-commodity visible |
| Container throughput by port | **Public** | AAPA (American Association of Port Authorities) | Annual statistics by US port |

**Surrogate approach (if CBP data inaccessible):**
US import records from ImportYeti / Panjiva contain bill of lading data (shipper, consignee,
commodity, weight, container count, port) for all US imports. This is a subset of AMS manifest
data â€” it does not include ATS scores or exam outcomes, but it is the input side of the model
and can be used to train entity resolution and commodity classifiers.

---

## Problem 2 â€” ISF/Manifest Text Quality and Entity Verification
*Addresses: Flaw 2 (manifest data is least reliable ATS input)*

### What needs to be built
A pipeline that takes raw ISF fields and:
1. Scores the specificity of commodity description text
2. Verifies whether the stated manufacturer entity actually exists and manufactures the stated product
3. Detects semantic mismatch between shipper type and commodity
4. Flags inconsistencies between ISF elements (e.g., stuffing location country â‰  country of origin)
5. Cross-references manufacturer address against known business registries

### CS Techniques
- **NLP text classification**: Train a classifier on commodity description text â†’ specificity score
  (LOW: "machine parts"; HIGH: "brushless DC motors, model XR-400, 24V, 5000 RPM")
- **Named entity recognition**: Extract company names from free-text manufacturer fields;
  normalise to canonical forms for registry lookup
- **Entity resolution / record linkage**: Match "Shenzhen Apex Electronics Co" against
  OpenCorporates, GLEIF, and Dun & Bradstreet to verify the company exists and is registered
  in the stated country
- **HTS-description consistency model**: Train on historical entries where commodity description
  is paired with a known HTS code; flag entries where the description is inconsistent with the
  stated HTS
- **Anomaly detection on weight/value ratios**: Per-HTS-code baseline of kg/unit and $/unit;
  flag entries > 3Ïƒ from baseline

### Datasets Required

| Dataset | Availability | Source | Notes |
|---|---|---|---|
| HTS (Harmonized Tariff Schedule) full database | **Public / Free** | USITC (usitc.gov) | All 10-digit HTS codes with descriptions, duty rates, trade statistics |
| US Census Bureau trade statistics (by HTS + country) | **Public / Free** | census.gov/foreign-trade | Monthly import/export by HTS-6, country of origin, port â€” provides weight/value baselines |
| UN Comtrade trade database | **Public / Free** | comtrade.un.org | Global trade flows by HS code and country pair; useful for expected volume ranges |
| OpenCorporates business registry | **Public / Free API** | opencorporates.com | 200M+ company records from official registries in 140+ jurisdictions |
| GLEIF Legal Entity Identifier (LEI) database | **Public / Free** | gleif.org | 2M+ registered legal entities with country, address, ownership structure |
| Dun & Bradstreet company data | Commercial | dnb.com | Corporate hierarchy, financial data, sector classification; most comprehensive |
| ImportYeti US import records | **Free** | importyeti.com | US Customs B/L data â€” shipper name, consignee, commodity, weight, container count |
| Panjiva / S&P Global Maritime | Commercial | panjiva.com | Same as ImportYeti but structured, API-accessible, with relationship graphs |
| OFAC SDN (Specially Designated Nationals) list | **Public / Free** | treasury.gov/ofac | Sanctioned individuals and entities; updated frequently; downloadable XML/CSV |
| BIS Denied Parties List | **Public / Free** | bis.doc.gov | Export-denied companies; Entity List; Unverified List |
| EU Consolidated Sanctions List | **Public / Free** | eeas.europa.eu | European equivalent of OFAC |
| UN Security Council Consolidated List | **Public / Free** | un.org/securitycouncil | Globally sanctioned entities |

---

## Problem 3 â€” Transshipment Origin Laundering Detection
*Addresses: Flaw 12 (transshipment origin laundering)*
*Directly relevant to the port KG project*

### What needs to be built
A supply chain knowledge graph that tracks entity relationships across shipments over time,
enabling multi-hop graph queries that reveal:
- Whether a stated manufacturer has a plausible supply chain path to the stated commodity
- Whether a freight forwarder's network suddenly acquired new supplier nodes in flagged countries
- Whether a newly appearing manufacturer entity shares beneficial ownership with a sanctioned entity
- Whether a vessel's port call history includes undisclosed stops at non-CSI or sanctioned ports

### CS Techniques
- **Knowledge graph construction**: Nodes = companies (manufacturer, shipper, consignee, carrier,
  forwarder), vessels, ports, commodities, countries. Edges = SHIPPED_BY, CONSIGNED_TO,
  CARRIED_BY, PORT_CALL, OWNED_BY, SUBSIDIARY_OF.
- **Entity resolution across shipments**: Same company appears under 50 slightly different name
  spellings across 1,000 B/L records â€” normalise to a single node
- **Graph embedding (TransE, RotatE, Node2Vec)**: Embed the supply chain graph; entities that
  are semantically close in embedding space but claim to be unrelated are suspicious
- **Community detection (HDBSCAN, Louvain)**: Cluster supply chain networks; a new manufacturer
  that joins an existing cluster of sanctioned entities is a red flag
- **Link prediction**: Given the known graph, predict which currently-unlinked entities are likely
  connected (e.g., a new shipper and a known sanctioned entity sharing a beneficial owner)
- **Temporal graph analysis**: Track when new edges appear in a company's supply chain graph
  â€” a company with a stable network for 5 years that suddenly adds 20 new suppliers in one month
  is anomalous
- **Port call verification**: Cross-reference vessel AIS track against declared port call history
  in NOA filings; detect undisclosed port stops

### Datasets Required

| Dataset | Availability | Source | Notes |
|---|---|---|---|
| US import records (B/L data) | **Partially free** | ImportYeti, Panjiva | Shipper â†’ consignee â†’ commodity â†’ carrier â†’ port chain for US imports |
| AIS vessel tracking | **Free (basic)** | aisstream.io, VesselFinder | Real-time and historical position; port call detection from dwell time |
| AIS historical tracks | Commercial | MarineTraffic, Spire Maritime | Full voyage histories; port calls with timestamps |
| Vessel port call database | Commercial | Lloyds List Intelligence, Kpler | Verified port call records; faster than deriving from AIS |
| Beneficial ownership data | **Partially free** | OpenOwnership (openownership.org) | Structured beneficial ownership chains from national registries |
| FinCEN BOI registry | **Partially public** | FinCEN (fincen.gov) | US Corporate Transparency Act (2024); beneficial owners of US companies |
| OpenCorporates | **Free API** | opencorporates.com | Corporate structure, filing history, officer names |
| Panama Papers / FinCEN Files data | **Public** | ICIJ (icij.org/investigations) | Offshore company structures; shell company networks |
| OFAC SDN list | **Free** | treasury.gov/ofac | (see above) |
| BIS entity/denied/unverified lists | **Free** | bis.doc.gov | (see above) |
| FATF grey and black country lists | **Free** | fatf-gafi.org | High-risk jurisdictions for money laundering and terrorist financing |
| Transparency International CPI | **Free** | transparency.org | Corruption Perceptions Index by country; proxy for customs integrity risk |
| World Bank Doing Business / WITS | **Free** | wits.worldbank.org | Trade flows, tariff data, country-level trade stats |
| UN Comtrade | **Free** | comtrade.un.org | Expected commodity flows between country pairs; anomaly baseline |
| ISF filings (HTS + origin) | Internal CBP | CBP ACE | Not public; aggregate proxy: Census Bureau trade stats |

---

## Problem 4 â€” ML Risk Scoring Model (Replace Static Weight Set)
*Addresses: Flaw 16 (security/trade tradeoff improvable with better ML)*

### What needs to be built
A learned risk model that replaces or augments the static maritime national security weight set:
- Trained on historical ISF features â†’ examination outcome labels
- Outputs calibrated probability of contraband/violation (not just LOW/MED/HIGH buckets)
- Continuously retrained as new outcome data arrives (online learning)
- Separate sub-models per threat type (narcotics vs. WME vs. commercial fraud vs. sanctions evasion)

### CS Techniques
- **Gradient boosted trees (XGBoost, LightGBM)**: Strong baseline for tabular ISF features;
  handles missing data; fast inference; interpretable via SHAP
- **Calibrated probability outputs**: Platt scaling or isotonic regression to convert raw model
  scores to true probabilities (enables cost-sensitive decision thresholds)
- **Class imbalance handling**: True positives (contraband found) are rare; use SMOTE,
  cost-sensitive loss, or precision-recall optimisation rather than accuracy
- **Online/incremental learning**: River or Vowpal Wabbit for streaming updates as new
  examination outcomes arrive; model adapts to shifting smuggling tactics without full retraining
- **Multi-task learning**: Shared encoder across threat-type-specific heads; a routing feature
  that predicts narcotics also has signal for sanctions evasion
- **Feature engineering from KG**: Graph-derived features (node centrality, community membership,
  entity age, novel edge count) as additional inputs to the tabular model

### Datasets Required

| Dataset | Availability | Source | Notes |
|---|---|---|---|
| Labelled training data (ISF â†’ outcome) | Internal CBP | CBP ACE + exam results | The core blocker; without this, supervised ML is not possible |
| ISF filing features (proxy) | **Partially free** | ImportYeti / Census trade stats | Input features available; labels are missing |
| CBP seizure statistics (aggregate) | **Free** | CBP annual reports (cbp.gov) | Volume of seizures by commodity, port, year â€” not container-level |
| UNODC drug seizure database | **Free** | unodc.org/unodc/en/data-and-analysis | Global drug seizures by type, country, method of concealment |
| Country risk indices (composite) | **Free** | World Bank, TI CPI, FATF, US State Dept | Country-level risk signals for routing/origin features |
| HTS commodity risk profiles | **Partially free** | CBP targeting advisories (some public) | High-risk commodity categories; dual-use lists from BIS |
| Historical US trade statistics | **Free** | Census Bureau foreign trade | Weight/value baselines per HTS-6 code and country pair |
| C-TPAT member list | **Partially public** | CBP.gov C-TPAT portal | Certified importers, carriers, brokers â€” negative signal features |

---

## Problem 5 â€” Adversarial Testing of ATS (Red-Team Evaluation)
*Addresses: Flaw 4 (ATS deployed with only 2 adversarial tests)*

### What needs to be built
A simulation environment for generating adversarial ISF filings â€” synthetic shipments designed
to minimise ATS score while concealing a contraband payload â€” and measuring whether any
detection model flags them.

### CS Techniques
- **Adversarial example generation**: Given a ML risk model (or a proxy for ATS), generate
  input perturbations (ISF field changes) that minimise the predicted risk score while keeping
  the shipment semantically "contraband-carrying"
- **Constrained optimisation**: The adversary must stay within legal ISF field constraints
  (valid HTS codes, real company names, plausible weights) â€” this is a constrained adversarial
  attack problem
- **Generative models for synthetic ISF data**: Train a generative model on real ISF records
  to produce realistic-looking synthetic shipments; inject known-positive payloads
- **Red-team / blue-team evaluation loop**: Red team generates evasion examples; blue team
  retrains the model to detect them; iterate to measure convergence

### Datasets Required

| Dataset | Availability | Source | Notes |
|---|---|---|---|
| Real ISF filings for generative model training | Internal CBP / partial public | ImportYeti, Panjiva | B/L data as proxy; full ISF not public |
| Known seizure records (positive labels) | Internal CBP | SEACATS / CBP annual reports | Needed to define "contraband-carrying" ground truth |
| HTS code taxonomy | **Free** | USITC | Constrains which commodity substitutions are semantically valid |
| OFAC / BIS lists | **Free** | Treasury / Commerce Dept | Constrains which entity names are "safe" vs. obviously flagged |
| Synthetic data generation toolkit | **Open source** | SDV (sdv.dev), CTGAN | Tabular synthetic data generation |

---

## Problem 6 â€” Explainability and Due Process
*Addresses: Flaw 10 (classification prevents audit; importers can't challenge scores)*

### What needs to be built
A two-tier explainability system:
1. **For CBP officers**: Full SHAP feature attribution â€” which ISF fields contributed most to
   the HIGH score, and by how much
2. **For importers**: Counterfactual explanations â€” "if X had been different, your container
   would not have been held" â€” without revealing the model weights or full rule set

### CS Techniques
- **SHAP (SHapley Additive exPlanations)**: Feature attribution for each prediction; additive
  decomposition of model output into per-feature contributions
- **Counterfactual explanation generation (DiCE, CFRL)**: Find the nearest feasible input
  change that flips the model output from HIGH to LOW; present this as actionable guidance
  to the importer
- **Differential privacy for aggregate queries**: Allow external researchers or oversight bodies
  to query "what % of shipments from country X trigger rule Y" without exposing individual
  records or exact weights â€” Laplace/Gaussian mechanism on aggregate statistics
- **Access-tiered explanation API**: Same underlying model; officer-facing tier shows full SHAP
  attribution; importer-facing tier shows only counterfactuals with suppressed feature names
  where operationally sensitive

### Datasets Required
No new datasets needed beyond those already required for the ML model (Problem 4).
The explainability layer is applied to the trained model outputs.

---

## Problem 7 â€” Federated CBP â†” US Coast Guard Data Sharing
*Addresses: Flaw 17 (inter-agency data sharing incomplete)*

### What needs to be built
A real-time event bus that pushes cargo risk scores from CBP's ATS to Coast Guard sector
command systems, keyed on vessel IMO number and arrival port, without requiring either agency
to merge their full databases.

### CS Techniques
- **Event streaming**: When a vessel's ATS cargo score changes at NTC (new rule firings,
  mid-voyage intelligence update), emit an event containing vessel IMO, updated risk tier,
  high-level reason codes â€” Coast Guard subscribes to this stream
- **API gateway with role-based access control**: Coast Guard boarding officers query a
  read-only API: `GET /vessel/{IMO}/cargo-risk` â†’ returns risk tier + reason summary, no
  raw rule firings
- **Federated learning (longer term)**: Train separate risk models on CBP's cargo data and
  Coast Guard's vessel/crew data; share model gradients (not raw data) to build a joint
  model that improves both without cross-agency data transfer
- **Privacy-preserving record linkage**: Match entities across CBP and Coast Guard databases
  using secure multi-party computation, so both agencies can identify shared high-risk entities
  without exchanging full records

### Datasets Required

| Dataset | Availability | Source | Notes |
|---|---|---|---|
| AIS vessel position data | **Free** | aisstream.io, VesselFinder | Vessel IMO â†’ current position â†’ sector assignment |
| Port arrival schedules | **Free** | MarineTraffic (basic), carrier APIs | Predicted arrival time and berth for sector planning |
| Notice of Arrival (NOA) filings | Internal USCG | USCG HOMEPORT system | 96h-advance vessel arrival data including last 10 port calls |
| USCG port state control inspection database | **Partially public** | USCG PSIX system | Historical PSC inspection results; vessel deficiency records |
| CBP ATS scores | Internal CBP | NTC | Would be shared under this architecture, not externally obtained |

---

## Full Dataset Catalogue

All datasets referenced above, consolidated, with access method and cost.

### Free / Open Access

| Dataset | What It Contains | Format | Source URL |
|---|---|---|---|
| **HTS (Harmonized Tariff Schedule)** | 10-digit commodity codes, descriptions, duty rates | CSV / JSON | usitc.gov/tata/hts |
| **US Census Bureau foreign trade stats** | Monthly import/export by HTS-6, country, port, weight, value | CSV API | census.gov/foreign-trade |
| **UN Comtrade** | Global bilateral trade flows by HS code and country pair | API / CSV | comtrade.un.org |
| **OFAC SDN list** | Sanctioned individuals and entities (XML/CSV, updated weekly) | XML / CSV | treasury.gov/ofac/downloads |
| **BIS Denied Parties List** | Export-denied companies | CSV | bis.doc.gov/index.php/policy-guidance/lists-of-parties-of-concern |
| **BIS Entity List** | Entities requiring export licence | CSV | same |
| **BIS Unverified List** | Entities CBP/BIS could not verify | CSV | same |
| **EU Consolidated Sanctions List** | European sanctioned entities | XML / API | data.europa.eu |
| **UN SC Consolidated List** | Globally sanctioned entities (Al-Qaeda, ISIL, Taliban, etc.) | XML | un.org/securitycouncil/content/un-sc-consolidated-list |
| **FATF grey/black lists** | High-risk jurisdictions for AML/CFT | PDF / web | fatf-gafi.org/en/countries |
| **Transparency International CPI** | Corruption Perceptions Index by country (annual) | CSV | transparency.org/en/cpi |
| **World Bank WITS** | Trade statistics, tariff data, country indicators | API / CSV | wits.worldbank.org |
| **OpenCorporates** | 200M+ companies from official registries in 140+ jurisdictions | REST API | api.opencorporates.com |
| **GLEIF LEI database** | 2M+ legal entities with ownership chains | CSV / API | gleif.org/en/lei-data |
| **OpenOwnership** | Structured beneficial ownership data | CSV / API | register.openownership.org |
| **FinCEN BOI registry** | US company beneficial ownership (CTA 2024) | Searchable web | boiefiling.fincen.gov |
| **ICIJ Offshore Leaks DB** | Panama Papers + FinCEN Files entity graph | CSV / API | offshoreleaks.icij.org |
| **ImportYeti** | US Customs B/L data (shipper, consignee, commodity, weight) | Web / partial API | importyeti.com |
| **UNODC drug seizure data** | Global drug seizures by type, country, year | CSV | unodc.org/unodc/en/data-and-analysis |
| **AIS live stream (basic)** | Real-time vessel positions (bounding box subscription) | WebSocket | aisstream.io |
| **VesselFinder AIS (basic)** | Real-time vessel positions | Web / API (free tier) | vesselfinder.com |
| **CBP annual trade statistics** | Aggregate seizure volume by commodity, port, year | PDF / web | cbp.gov/newsroom/stats |
| **USCG PSIX inspection results** | Port state control inspection records | Web | homeport.uscg.mil |
| **C-TPAT member list (partial)** | Certified importers/carriers/brokers | Searchable web | cbp.gov/border-security/ports-entry/cargo-security/ctpat |
| **Lloyds Register IMO database** | Vessel particulars, registered owner, flag | Web (free basic) | imonumbers.lrfairplay.com |

### Commercial / Licensed

| Dataset | What It Contains | Provider | Estimated Cost |
|---|---|---|---|
| **Panjiva / S&P Global Maritime** | Full US + India + other import records with shipper-consignee graph; API; structured | S&P Global | $15kâ€“$50k/year |
| **ImportGenius** | Similar to Panjiva; US + Latin America import records | ImportGenius | $5kâ€“$20k/year |
| **MarineTraffic API** | Historical AIS tracks, port call database, vessel specifications | MarineTraffic | $200â€“$2,000/month depending on tier |
| **Spire Maritime** | Satellite AIS (global coverage, no coastal gaps) | Spire | $20k+/year |
| **Kpler** | Vessel movements + cargo type for tankers and bulk; some container | Kpler | $30k+/year |
| **Lloyds List Intelligence** | Verified port calls, vessel ownership, cargo intelligence | Lloyds | Enterprise pricing |
| **Dun & Bradstreet** | Corporate hierarchy, financial history, sector, risk scores | D&B | API licensing varies |
| **Refinitiv World-Check / LexisNexis** | Entity risk screening (PEPs, sanctions, adverse media) | Refinitiv / LexisNexis | Enterprise pricing |
| **Descartes Datamyne** | US import records (similar to Panjiva) | Descartes | Enterprise pricing |

### Internal / FOIA-Required (CBP/DHS)

| Dataset | What It Contains | Access Path |
|---|---|---|
| **ATS risk scores (container-level)** | Score, rule firings, score category per shipment | Inter-agency agreement; not available via FOIA (LES exemption) |
| **ISF raw filings** | All 10+2 fields per container | FOIA possible for aggregate statistics; raw filings exempt |
| **Examination outcomes (container-level)** | Exam type, result, items found per container | FOIA possible for aggregate; individual records exempt |
| **SEACATS seizure records** | Case-level seizure data linked to parties | Aggregate summaries in CBP annual reports; individual records exempt |
| **ACE entry summaries** | Import classification, valuation, duty paid | Importer can FOIA own records; third-party records exempt |
| **NTC targeting decisions** | Which containers were referred and why | Classified LES; not accessible via FOIA |

---

## Dataset Priority by Problem

For an external research project or a startup building in this space, the accessible
datasets that unlock the most capability are:

| Priority | Dataset | Why | Cost |
|---|---|---|---|
| **1** | US import records (ImportYeti / Panjiva) | Shipperâ€“consigneeâ€“commodityâ€“carrier graph for all US imports; the foundation of the supply chain KG | Free (ImportYeti) / Commercial (Panjiva) |
| **2** | OFAC SDN + BIS lists | Ground truth for sanctioned entity detection; joins to supply chain graph | Free |
| **3** | AIS vessel tracks | Verify declared port call history; detect undisclosed stops | Free (basic) / Commercial (historical) |
| **4** | OpenCorporates + GLEIF | Verify whether stated manufacturers are real entities; resolve entity names | Free (API rate limits) |
| **5** | HTS + Census trade stats | Commodity weight/value baselines; anomaly detection on per-shipment stats | Free |
| **6** | Beneficial ownership (OpenOwnership + ICIJ) | Detect shell company chains; link new entities to known bad actors | Free |
| **7** | FATF + TI CPI + country risk indices | Country-level risk features for routing/origin scoring | Free |
| **8** | CBP annual reports (aggregate seizure stats) | Proxy labels for ML model validation; which commodities/ports have highest seizure rates | Free |

---

## What Cannot Be Built Without CBP Internal Access

Without access to CBP's internal systems, the following capabilities are not achievable
at full fidelity by an external party:

1. **Supervised ML model for contraband prediction**: No container-level outcome labels exist
   publicly. The best proxy is aggregate CBP enforcement statistics + known seizure reports,
   which gives commodity/country-level signal but not container-level ground truth.

2. **ATS rule audit**: The weight set is classified. External parties cannot reproduce or
   validate the scoring logic.

3. **False positive/negative rate measurement**: Without knowing which containers scored HIGH
   and were examined clean, no external party can measure the model's precision.

**What CAN be built externally:**
- The supply chain KG (Problem 3) â€” using public B/L data, AIS, and business registries
- Entity resolution and shell company detection (Problem 2 subset)
- Origin laundering detection via graph analysis (Problem 3)
- Beneficial ownership chain analysis (Problem 3)
- Explainability tooling for a replacement model (Problem 6)
- Adversarial simulation framework (Problem 5) using public data as a proxy

This is the research and commercial opportunity: the parts of the problem that ATS cannot solve
(multi-hop graph relationships, transshipment laundering, supply chain entity verification) are
precisely the parts buildable from public data.

