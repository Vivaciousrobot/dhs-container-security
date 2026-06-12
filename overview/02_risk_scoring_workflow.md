# ATS Risk Scoring: Step-by-Step Walkthrough
## How a Container Gets Scored, Held, and Released

---

## Timeline Overview

```
T-24h before vessel departs foreign port
    └── Importer submits ISF (10+2) via ACE
    
T-24h to T-48h before departure
    └── Carrier submits Vessel Stow Plan
    └── Carrier transmits Container Status Messages
    
T-96h before US port arrival
    └── Vessel operator submits Notice of Arrival (NOA)
    
Continuously during transit
    └── NTC/NTCC re-scores using real-time intelligence
    └── Rule firings updated if new watchlist hits or intelligence arrives
    
At foreign CSI port (concurrent with above)
    └── CBP ATS scores US-bound manifest
    └── High-risk → referral to host customs for NII scan
    └── Clean at CSI port → note added to ATS record
    
T-0: Vessel arrives at US port
    └── ATS final score confirmed
    └── HIGH score → hold placed before container can leave terminal
    └── LOW/MED score → released to broker
```

---

## ATS Rule Firing: How the Score Is Built

Each rule in the maritime national security weight set tests ONE condition.
When the condition is true, the rule "fires" and its weight is added to the total.

### Example Rule Categories (inferred from public documentation; exact rules classified)

**Shipper/Consignee/Carrier identity:**
- Shipper appears in TECS enforcement database (+W₁)
- Shipper has prior SEACATS seizure record (+W₂)
- Carrier is on CBP "at-risk" list (+W₃)
- Importer has never shipped this commodity before (+W₄)
- C-TPAT certified importer (-W₅)
- C-TPAT certified carrier (-W₆)

**Routing / origin:**
- Originates from or transships through a country of concern (+W₇)
- Transshipped through non-CSI port (+W₈)
- Country of loading ≠ country of origin on ISF (+W₉)
- Last port before US is a Condition-of-Entry country (+W₁₀)

**Commodity:**
- HTS code matches dual-use / export-controlled item (+W₁₁)
- HTS code matches historically smuggled commodity (+W₁₂)
- Commodity weight/value ratio is anomalous vs historical baseline (+W₁₃)
- Dangerous goods declaration present (+W₁₄)

**Data quality:**
- ISF filed late (after 24-hour deadline) (+W₁₅)
- Manifest data amended post-arrival (+W₁₆)
- Container stuffing location ≠ manufacturer location (+W₁₇)
- ISF manufacturer address in different country than ISF country of origin (+W₁₈)

**Intelligence:**
- Vessel IMO number appears in NTC intelligence feed (+W₁₉)
- Voyage includes port call in country under US sanctions (+W₂₀)
- Container number appears in prior enforcement record (+W₂₁)

**Pre-screening credit:**
- Container pre-screened at CSI port with clean result (-W₂₂)
- Shipper is C-TPAT or MRA-equivalent certified (-W₂₃)

**Total Score = Σ(fired_rule_weights)**

Score → LOW / MEDIUM / HIGH bucket → CLEARED / REVIEW / HOLD

---

## Scenario A: Clean Shipment (Taiwan → Los Angeles)

```
Shipper:    Apex Electronics Co. Ltd (Kaohsiung, Taiwan — C-TPAT MRA certified)
Carrier:    Evergreen (EGLV, C-TPAT certified)
Commodity:  Consumer electronics (HTS 8471.30)
Importer:   BestBuy USA Inc (C-TPAT certified)
Route:      TWKHH → USLAX (direct)

Rule firings:
  + Consumer electronics: no dual-use flag (0)
  - Evergreen C-TPAT carrier: -W₆
  - BestBuy C-TPAT importer: -W₅
  - Apex Electronics C-TPAT MRA certified shipper: -W₂₃
  - Pre-screened at TWKHH CSI port: -W₂₂
  
Net score: LOW → CLEARED → container released at USLAX without examination
```

---

## Scenario B: Flagged Shipment (Transshipment via Non-CSI Port)

```
Shipper:    Unknown exporter (Karachi, Pakistan)
Carrier:    Small feeder (no C-TPAT)
Commodity:  "Machine parts" (vague HTS 8479.89)
Importer:   First-time importer, no history
Route:      PKPQQ (non-CSI) → AEJEA (non-CSI hub) → USLAX

Rule firings:
  + Transshipment via non-CSI port: +W₈
  + Country of loading ≠ country of origin: +W₉
  + First-time importer of this commodity: +W₄
  + Vague HTS code matches historically underspecified category: +W₁₂
  + No C-TPAT on carrier: (0, no negative)
  + No C-TPAT on importer: (0, no negative)
  
Net score: HIGH → HOLD placed before container released
```

**What happens next (Scenario B):**

1. CBP issues hold notice to broker via ABI system
2. Broker notifies importer: "Your container MSCU1234567 is on CBP hold at USLAX"
3. CBP officer reviews rule firings (sees routing and commodity flags)
4. Decision: **VACIS/NII X-ray exam** ordered (moderate exam — check stow before escalating)
5. Container moved to NII scanner queue at terminal — **2 days delay**
6. X-ray image reviewed: contents match manifest (machine parts visible) but density anomaly in one layer
7. CBP escalates to **Intensive/CES exam** — container trucked to off-port CES facility
8. Full devanning: 450 cartons unloaded, piece-by-piece inspection
9. Find: 20 cartons of machine parts, 1 false-bottom pallet with 15kg contraband
10. Container **seized**; SEACATS case #2026-LAX-00847 opened
11. Shipper, carrier, importer, freight forwarder all flagged in ATS via SEACATS feed
12. Future shipments from ALL these parties: permanently elevated ATS score

**Importer's costs (Scenario B):**
- NII exam: ~$250
- Intensive CES exam: ~$1,500
- Terminal storage (14 days): ~$2,800
- Demurrage on delayed delivery: variable
- Attorney fees (if criminal referral): $50,000+
- Total direct: ~$4,550 before legal

---

## Scenario C: Administrative Hold (ISF Discrepancy)

```
Importer files ISF 23 hours before departure (technically on time) but:
  - ISF manufacturer = "Generic Factory, China" (insufficient)
  - Actual container stuffing location ≠ manufacturer address
  - HTS code mismatch with prior entries for same product
```

1. ATS fires ISF quality rules → MEDIUM score
2. CBP issues **Statistical Validation Hold** — requests document review
3. Broker submits corrected ISF + commercial invoice
4. CBP officer reviews → satisfied with explanation
5. Hold released — **1 day delay**
6. No examination ordered, but rule firings recorded for future scoring
7. Importer notified: compliance issue logged; recommend ISF accuracy improvement

---

## Vendor Flagging: What Triggers It and What Happens

### Triggers
Any of the following creates a TECS/SEACATS record that feeds back into ATS:

| Event | System | Impact |
|---|---|---|
| Seizure (any enforcement) | SEACATS | All associated parties flagged |
| CBP penalty | ACE | Importer/broker record updated |
| Commercial fraud finding | TECS | Importer + shipper flagged |
| ISF violation (late or inaccurate) | ACE | Importer flagged, $5k penalty |
| Export violation | BIS/EAR database | Crosses over into ATS |
| Sanctions violation | OFAC → TECS | Shipper/carrier blacklisted |

### Consequence Levels
| Level | ATS Effect | Duration |
|---|---|---|
| ISF late filing | +1 rule weight | 1 year (then decays) |
| Commercial enforcement hold | +several weights | 3-5 years |
| Seizure with admin resolution | +significant weights | 7-10 years |
| Seizure with criminal conviction | Potential permanent flag | 15+ years (SEACATS retention) |
| SDN list (OFAC sanctions) | Container cannot enter US | Until removed from SDN list |

### Clearing a Flag
- **SEACATS record**: Cannot be deleted; adjudication note can be appended after case disposition
- **ACE penalty**: Petitions possible; mitigation can reduce severity in ATS
- **TECS record**: Must go through CBP Ombudsman or legal process; extremely difficult to remove
- **Best practice**: Flag is permanent; importers mitigate by building other positive signals (C-TPAT, clean exam history) to offset flagged rules

---

## Performance Metrics: Known Data Points

| Metric | Value | Year | Source |
|---|---|---|---|
| US-bound containers/day | 28,000+ | 2004 | GAO-04-557T |
| CSI ports | 61 | 2024 | GAO-25-106953 |
| US-bound cargo covered | 72% | 2024 | GAO-25-106953 |
| High-risk containers examined at CSI ports | 137,000 | FY2007 | GAO-08-187 |
| CSI exam completion rate | 96% | FY2007 | GAO-08-187 |
| Failed referrals (logistics/denied) | ~4% (~5,600) | FY2007 | GAO-08-187 |
| DHS annual CSI cost | $143–156M | FY2007 | GAO-08-187 |
| Officers deployed at CSI ports | 209 | FY2007 | GAO-08-187 |
| Countries with conditions of entry | 21 | FY2024 | GAO-25-106953 |
| Trading partners assessed (IPS) | 74/123 | FY2023-24 | GAO-25-106953 |
| ATS data retention | 15 years | Current | ATS PIA |
| Measurable performance goals for maritime security | 0 | 2025 | GAO-25-106953 |
| Simulated terrorist tests on ATS before deployment | 2 | 2004 | GAO-04-557T |

### GAO Recommendations Outstanding (2025)
1. **DHS should develop objective, measurable, quantifiable performance goals** for the layered maritime security strategy — *as of Jan 2025, not yet implemented*
2. **DHS should establish performance measures** to assess progress toward goals — *as of Jan 2025, not yet implemented*

Both recommendations were made in GAO-25-106953 (January 2025) and represent the most recent formal assessment of system effectiveness.
