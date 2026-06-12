# Flaws and Gaps in the US Container Inspection System
## Documented with Primary Sources

*Compiled from: GAO-25-106953 (Jan 2025), GAO-08-187 (Nov 2007), GAO-04-557T (2004),
ATS Privacy Impact Assessment (CBP), SEACATS PIA (CBP), EPIC.org ATS analysis,
Flexport customs documentation, Shapiro customs guide*

---

## Part I â€” Officially Reported Flaws (Government's Own Findings)

These are weaknesses that the US Government Accountability Office (GAO), DHS Inspector General, or
CBP's own Privacy Impact Assessments have formally documented.

---

### Flaw 1: No Measurable Performance Goals for the Entire Layered System

**Source:** GAO-25-106953, *Maritime Security: Actions Needed to Better Assess Effectiveness of
Layered Approach*, January 2025, pp. 1â€“3, 28â€“34.

**Finding (verbatim):**
> "DHS had not fully assessed the effectiveness of its approach for securing vessels and maritime
> cargo... DHS has not established objective, measurable, quantifiable performance goals for its
> layered maritime security approach, nor performance measures to assess progress."

**Detail:**
- The DHS strategy contains a qualitative goal ("enhance all-hazards preparedness and resilience")
  but no numerical targets, no timeframes, and no way to determine if the strategy is succeeding
- As of June 2024, 2 of 5 strategic activities associated with the maritime security goal were
  still listed as "in progress" with no completion date
- GAO issued **2 formal recommendations** to DHS (both accepted; neither implemented as of Jan 2025):
  1. Develop objective, measurable, quantifiable performance goals
  2. Establish performance measures to assess progress toward those goals

**Why this matters:** The government has spent over $143M/year on CSI alone since 2002 â€” over
$3 billion in 23 years â€” without ever defining what success looks like or measuring whether it
is achieving it.

---

### Flaw 2: Primary Data Input (Manifest) Is the Least Reliable Data Source

**Source:** GAO-04-557T, *Container Security: A Flexible Staffing Model and Minimum Equipment
Requirements Would Improve Overseas Targeting and Inspection*, March 26, 2004, pp. 4â€“6.

**Finding (verbatim):**
> "Manifest data â€” the primary data that CBP uses in ATS to target containers for inspection â€”
> is one of the least reliable and useful types of information available."

**Why manifests are unreliable (from GAO-04-557T and industry documentation):**
- Carriers and shippers are legally permitted to amend manifests for up to **60 days after vessel
  arrival** â€” meaning the document CBP uses for targeting can be changed after the container
  has already been cleared
- Commodity descriptions are routinely vague: "machine parts," "general merchandise,"
  "household goods" â€” all technically legal but providing minimal targeting signal
- Country of origin on the manifest is frequently the last port of transshipment, not the
  actual country of manufacture
- No independent verification of manifest accuracy exists at the time of filing

**Partial fix (and why it didn't fully solve it):**
The ISF 10+2 rule (effective January 26, 2009) added 10 importer-supplied data elements
including manufacturer name/address and HTS-6 commodity code. However, all 10 elements remain
self-reported by the importer with no independent verification at filing time. A bad actor can
file a technically complete, plausible ISF containing a real-sounding but fictitious manufacturer.

---

### Flaw 3: No National System to Track Inspection Outcomes by Risk Category

**Source:** GAO-04-557T, March 2004, pp. 8â€“9.

**Finding (verbatim):**
> "There is no national system in place to track the results of container inspections on a
> risk-category basis."

**Detail:**
- Each port uses different data systems and inconsistent categorisation schemes for recording
  examination outcomes
- CBP cannot determine, at a national level:
  - What percentage of HIGH-scored containers are actually found to contain contraband
    (true positive rate)
  - What percentage of LOW-scored containers that were examined incidentally were actually
    found to contain contraband (false negative rate)
  - How the false positive rate varies by rule set, commodity type, or port of origin

**Why this is a structural problem:**
Without outcome data, the ATS maritime national security weight set cannot be empirically
validated. Rules are assigned weights based on historical judgement and intelligence analysis,
not on measured detection rates. There is no feedback loop between "what ATS flagged" and
"what was actually found." The system cannot self-correct or be independently audited.

---

### Flaw 4: ATS Was Deployed With Minimal Adversarial Testing

**Source:** GAO-04-557T, March 2004, pp. 7â€“8.

**Finding:**
As of the 2004 testimony, ATS had been subjected to only **2 known simulated terrorist tests**.
Both tests were conducted by **ABC News** â€” not by DHS, CBP, or any government body. Neither test
was authorised or coordinated with CBP in advance.

**No evidence of structured government red-teaming:**
- No record in any public GAO report of CBP running structured adversarial tests (seeding
  known-positive containers into the system and measuring whether ATS scores them HIGH)
- No published false-positive or false-negative rate for ATS cargo scoring
- CBP's position: the weight set is classified Law Enforcement Sensitive, and testing
  methodology is not publicly disclosed

**Implication:** After 23+ years of operation and billions of dollars in investment, there is
no publicly available evidence that ATS reliably detects what it is designed to detect.

---

### Flaw 5: CBP Cannot Observe Examinations at 6 CSI Ports

**Source:** GAO-08-187, *Container Security: CBP Has Taken Steps to Improve Examination
Referrals and Resolve Incomplete Examinations*, November 2007, pp. 13â€“15.

**Finding:**
> "CBP officers could not observe examinations at 6 of the 58 CSI ports because of host
> government restrictions."

**Additional equipment restrictions:**
- Hand-held radiation detectors are **prohibited** at 4 CSI ports by host government policy
- CBP must accept the host customs authority's representation that an examination was
  completed and was clean â€” with no independent verification capability

**Why this matters:**
A corrupt or politically pressured customs official at a restricted port can mark a CBP referral
as "examined/clean" without physically scanning the container. CBP has no way to detect this.
GAO found no CBP program to assess host government integrity or corruption risk at CSI ports.

---

### Flaw 6: Only 16 of 61 CSI Ports Use Verified-Capability Equipment

**Source:** GAO-08-187, November 2007, pp. 16â€“18.

**Finding:**
> "CBP had not systematically collected data on the examination equipment capabilities at CSI
> ports. Of the 58 CSI ports [at that time], only 16 used US-loaned or otherwise
> verified-capability equipment."

**Detail:**
- The remaining 45 ports (78%) use host government NII equipment of unknown or unverified
  capability
- CBP has no standardised minimum equipment specification that CSI ports must meet
- A host port with outdated or poorly maintained X-ray equipment may generate images that
  appear clean even when anomalies are present
- GAO recommended CBP develop minimum equipment requirements for CSI ports; as of the
  2025 GAO report, coverage gaps in equipment standards persist

---

### Flaw 7: 28% of US-Bound Cargo Receives No Pre-Departure Physical Screening

**Source:** GAO-25-106953, January 2025, p. 9; GAO-08-187, November 2007, p. 4.

**Finding:**
CSI covers **72% of US-bound cargo** (as of 2024). The remaining 28% originates from or routes
through ports that are not CSI members.

**Scale:**
- ~28,000 containers/day arrive at US seaports (GAO-04-557T baseline)
- 28% = approximately **7,800 containers per day** with no pre-departure CBP physical screening
- These containers are scored only by ATS using self-reported manifest/ISF data

**Coverage trend (declining):**
- 2006: ~80% covered
- 2007: ~86% covered (GAO-08-187)
- 2024: ~72% covered (GAO-25-106953)

The decline reflects new trade routes and new ports that have not joined CSI, while total
container volumes have grown. The program has not kept pace with global shipping expansion.

---

### Flaw 8: Targeting Personnel Lack National Training Standards

**Source:** GAO-04-557T, March 2004, pp. 9â€“10.

**Finding:**
> "CBP had not yet established national training standards or certification requirements for
> personnel who conduct targeting at CSI ports overseas."

**Detail:**
- Officers posted at 58 (now 61) CSI ports worldwide apply ATS recommendations using their
  own judgement and locally developed procedures
- No standardised certification verifying that a CBP targeting officer is qualified to interpret
  ATS rule firings, override recommendations, or conduct image analysis
- Inconsistent application means that the same container could be cleared at one CSI port and
  referred for examination at another

---

### Flaw 9: 4% of High-Risk Referrals Go Unexamined at CSI Ports

**Source:** GAO-08-187, November 2007, pp. 10â€“12.

**Finding:**
Approximately **4% of CBP examination referrals** (~5,600 containers in FY2007) were not
examined before the vessel departed. Reasons included:
- Container was loaded before host customs could complete the examination
- Host customs lacked equipment or personnel at time of referral
- Host government denied or delayed the referral for political or logistical reasons
- Container was transferred to a different vessel mid-transshipment

**CBP response at time of report:**
CBP implemented a "failed referral" tracking system and committed to not crediting a container
as "pre-screened" in ATS if the examination was incomplete. However, the 4% gap represents
~5,600 high-risk containers per year that were scored HIGH by ATS, referred for physical exam,
and loaded onto US-bound vessels anyway.

---

## Part II â€” Structural Flaws Derivable From System Design

These are weaknesses not explicitly called out in a single GAO finding but which follow directly
from the documented architecture of the system.

---

### Flaw 10: Classification of Rules Protects CBP from Accountability, Not Just From Adversaries

**Source basis:** ATS Privacy Impact Assessment (CBP, publicly available); GAO-04-557T p. 7;
EPIC.org ATS analysis; abolishdatacrim.org/resources/ats/

**The argument:**
ATS rules and weights are classified as Law Enforcement Sensitive. CBP's stated rationale:
publishing the rules would allow bad actors to engineer shipments that score LOW.

**The counterargument:**
- Nation-state actors, major cartels, and sophisticated smuggling organisations have 23+ years
  of operational data on what gets examined and what doesn't. They have effectively reverse-
  engineered the weight set through trial and error.
- Legitimate importers, on the other hand, have **zero right** to know why their shipment was
  held, what rules fired, or how to avoid future false positives.
- Classification prevents independent academic or legislative audit of whether the rules are
  effective, proportionate, or racially/nationally biased.

**Documented effect (EPIC.org / ATS PIA):**
Importers receive only a "hold" notification with no explanation. CBP officers see which rules
fired but not the weights. No external party can evaluate whether the weight set produces
accurate results. The system is self-referential and immune to outside scrutiny.

---

### Flaw 11: C-TPAT Trusted-Lane Can Be Exploited Through Supply Chain Compromise

**Source basis:** C-TPAT program structure (CBP documentation); GAO-08-187 noting CSI relies on
trusted partner integrity; industry security analyses.

**The design:**
C-TPAT members (certified importers, carriers, brokers) each contribute negative weight to ATS
scores. A fully C-TPAT supply chain can suppress a shipment from MEDIUM to LOW, bypassing
examination.

**The vulnerability:**
A threat actor needs only to compromise **one** certified entity â€” not all three â€” to gain
significant score suppression. Options:
- Establish or acquire a shell company, operate it cleanly for 2â€“3 years, obtain C-TPAT
  certification, then use it for a single high-value shipment
- Bribe or extort an employee at a certified carrier or broker
- Use a legitimate certified company unknowingly (freight forwarder used by a bad actor without
  the forwarder's knowledge)

**Validation frequency:**
C-TPAT members are revalidated every **4 years**. A compromised or corrupt member can operate
for up to 4 years before CBP revisits their security posture.

**No source documents this specific attack scenario** â€” CBP does not publish C-TPAT
compromise incident data â€” but it follows directly from the documented program architecture.

---

### Flaw 12: Transshipment Origin Laundering Is Structurally Difficult to Detect

**Source basis:** GAO-04-557T pp. 5â€“6 (manifest unreliability); ISF 10+2 rule text (HTS-6 and
country of origin are self-reported); GAO-08-187 pp. 14â€“15 (transshipment routing flags).

**The mechanism:**
1. Cargo originates in a sanctioned, high-risk, or flagged country (fires multiple ATS rules)
2. Cargo is shipped to a neutral, trusted transshipment hub
3. At the transshipment hub, cargo may be re-consolidated, re-labelled, or simply re-manifested
4. ISF is filed listing the transshipment hub as the port of lading
5. ATS scores the shipment against the transshipment hub's profile, not the true origin

**Why this is hard to catch:**
- ISF Element 1 (manufacturer name and address) and Element 9 (country of origin) are
  self-reported. CBP has no independent verification mechanism at filing time.
- ATS does apply a transshipment routing flag, but it depends on the manifest correctly naming
  the original port â€” which a fraudulent filer will not do.
- Physical examination of the container reveals the goods but not necessarily their true origin;
  country-of-origin markings on goods are also routinely falsified.

---

### Flaw 13: Examination Cost Falls Entirely on the Importer â€” Including False Positives

**Source basis:** Flexport customs holds guide; Shapiro customs inspection guide; CBP regulations
19 CFR 151; GAO-04-557T p. 3 (no redress mechanism described).

**The cost structure:**
| Exam Type | Cost to Importer |
|---|---|
| VACIS/NII X-ray | $150â€“$350 |
| Tailgate | $150â€“$350 |
| Intensive/CES | $500â€“$2,500+ |
| Terminal storage (per day) | ~$100â€“$200/day |
| Demurrage | Variable; $100â€“$500/day |

All of these costs are borne by the importer regardless of outcome. If the examination finds
nothing, the importer receives:
- No refund
- No explanation of what rule triggered the hold
- No guarantee their next shipment won't be held again for the same reason
- A record in ATS that an examination was conducted (which future scoring may interpret as
  a signal, depending on the rule set)

**Effect on trade behaviour:**
Industry sources (Flexport, Shapiro) document that importers facing repeated holds with no
explanation often route cargo through intermediaries or freight consolidators to obscure the
supply chain â€” which is exactly the behaviour ATS is supposed to detect.

---

### Flaw 14: 15-Year Data Retention With No Correction Mechanism

**Source:** ATS Privacy Impact Assessment (CBP); EPIC.org ATS analysis; abolishdatacrim.org.

**The policy:**
All ATS records â€” including rule firing histories, examination records, and enforcement flags â€”
are retained for a **minimum of 15 years**. Records associated with active enforcement cases
are retained until adjudication plus 15 years.

**The problem:**
- There is **no statutory right** for an importer, shipper, or carrier to view, challenge, or
  correct their ATS record
- A company flagged due to a data error (e.g., name-matching a watchlist entity, address
  shared with a prior bad actor) carries that flag for up to 15 years
- A company fully cleared of all charges after a seizure still has the seizure record in
  SEACATS â†’ TECS â†’ ATS â€” only an adjudication note is appended, the underlying record remains
- CBP's Trusted Traveler/DHS TRIP redress process applies to **travellers** and does not
  extend to cargo targeting records

**Privacy concern documented in ATS PIA:**
> "ATS creates risk profiles that persist for extended periods and may affect individuals
> without their knowledge or opportunity to contest the profile."

---

### Flaw 15: Radiation Detection Covers One Threat Type Only

**Source basis:** GAO-04-557T pp. 3â€“4 (threat model description); DHS RPM deployment program
documentation; DNDO (Domestic Nuclear Detection Office) annual reports.

**What RPM gates detect:** Radioactive and nuclear material â€” specifically relevant to dirty bomb
or nuclear weapon threats.

**What RPM gates cannot detect:**
- Misdeclared commodity types (commercial fraud, IP theft, dual-use equipment)
- Undervaluation (customs fraud)
- Narcotics and chemical threats (not reliably, without additional sensor types)
- Biological threats (no current passive detection technology for containerised bio-threats)
- Sanctions evasion (a data problem, not a physical detection problem)
- Human trafficking (passive monitoring only, thermal imaging is a separate system)

**Scale of the gap:**
CBP's enforcement statistics show that **commercial fraud and narcotics** represent the
overwhelming majority of enforcement actions by case volume. RPM gates address the
lowest-frequency, highest-consequence threat (nuclear) but provide no coverage for the
threats that make up 99%+ of actual enforcement cases.

---

## Part III â€” Systemic / Policy-Level Flaws

---

### Flaw 16: The Fundamental Tradeoff Has No Resolution

**Source basis:** GAO-04-557T p. 1 (scale of problem); all GAO reports on cost/throughput balance.

**The irreconcilable tension:**

| Scenario | Security | Trade Impact |
|---|---|---|
| Examine 100% of containers | Maximum coverage | ~$980M/day in delays and costs; trade halts |
| Examine 2â€“5% (current) | Risk-based coverage | ~95â€“98% of containers pass with 0â€“3 days delay |
| Examine 0% | None | Maximum trade flow |

CBP's chosen solution â€” classify the rules, layer programs, rely on intelligence â€” is rational
given the tradeoff. But it means a sophisticated adversary with operational security and
knowledge of the general targeting logic can engineer a LOW-scoring shipment. This is not a
fixable bug; it is a structural consequence of the decision to keep trade flowing.

**No source "admits" this** â€” but it follows from every GAO report's description of the gap
between ambition and capability.

---

### Flaw 17: Inter-Agency Data Sharing Remains Incomplete

**Source:** GAO-25-106953, January 2025, p. 22; Coast Guard-CBP integration pilot (May 2023
mentioned in GAO-25-106953).

**Finding:**
A May 2023 pilot gave Coast Guard officers at 9 sectors direct access to CBP cargo and vessel
risk data. As of the January 2025 report, this integration was still described as a "pilot" and
had not been scaled to all Coast Guard sectors or made permanent.

**Implication:**
Coast Guard officers conducting vessel boardings or port security operations did not routinely
have access to CBP's ATS cargo scores â€” meaning the officer on a vessel could not see that the
vessel's cargo included a HIGH-scored container. These two agencies, responsible for vessel
security and cargo security respectively, operated with separate data until 2023 and the
integration is still not complete.

---

## Summary Table

| # | Flaw | Category | Primary Source | Status |
|---|---|---|---|---|
| 1 | No measurable performance goals | Reported | GAO-25-106953 (2025) | Unresolved |
| 2 | Manifest data is least reliable ATS input | Reported | GAO-04-557T (2004) | Partially mitigated (ISF 2009) |
| 3 | No national outcome tracking by risk category | Reported | GAO-04-557T (2004) | Unresolved |
| 4 | ATS deployed with only 2 adversarial tests | Reported | GAO-04-557T (2004) | No public resolution |
| 5 | CBP can't observe exams at 6 CSI ports | Reported | GAO-08-187 (2007) | Unresolved |
| 6 | Only 16/61 CSI ports have verified equipment | Reported | GAO-08-187 (2007) | Unresolved |
| 7 | 28% of US-bound cargo has no pre-departure screen | Reported | GAO-25-106953 (2025) | Unresolved (declining) |
| 8 | No national training standards for targeting officers | Reported | GAO-04-557T (2004) | Partially addressed |
| 9 | 4% of high-risk referrals go unexamined | Reported | GAO-08-187 (2007) | Tracking improved; gap persists |
| 10 | Rule classification prevents independent audit | Structural | ATS PIA; EPIC.org | By design |
| 11 | C-TPAT trusted lane exploitable via supply chain compromise | Structural | Program architecture | By design; known risk |
| 12 | Transshipment origin laundering | Structural | GAO-04-557T; ISF rule text | By design; partially mitigated |
| 13 | False positive exam cost falls on innocent importer | Structural | Flexport; Shapiro; CBP regs | By design; no redress |
| 14 | 15-year retention with no correction mechanism | Structural | ATS PIA; EPIC.org | By design |
| 15 | RPM gates cover only radiological threats | Structural | GAO-04-557T; DNDO | By design |
| 16 | Fundamental tradeoff: security vs. trade flow | Systemic | All GAO reports | Inherent / no resolution |
| 17 | Inter-agency data sharing incomplete (CBP â†” USCG) | Systemic | GAO-25-106953 (2025) | Pilot underway (incomplete) |

---

## Government's Stated Next Priorities (from GAO-25-106953, January 2025)

GAO's two outstanding recommendations â€” both accepted by DHS, neither implemented:

1. **Develop objective, measurable, quantifiable performance goals** for the layered maritime
   security strategy
2. **Establish performance measures** to assess progress toward those goals

These are prerequisite to fixing anything else. Without a measurement baseline, no intervention
can be evaluated. Until these two recommendations are implemented, the government cannot
determine whether any of the 17 flaws listed above are getting better or worse.

---

## Source Documents

| File | Source |
|---|---|
| `sources/GAO-25-106953_summary.md` | GAO, January 2025 â€” most recent maritime security assessment |
| `sources/GAO-08-187_summary.md` | GAO, November 2007 â€” CSI examination referrals and completions |
| `sources/GAO-04-557T_summary.md` | GAO, 2004 â€” foundational ATS and manifest weaknesses |
| `sources/ATS_data_sources.md` | ATS PIA + EPIC.org â€” complete data source list and privacy analysis |

