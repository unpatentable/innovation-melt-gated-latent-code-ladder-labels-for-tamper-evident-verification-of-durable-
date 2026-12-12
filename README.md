# Melt-Gated Latent Code Ladder Labels for Tamper-Evident Verification of Durable Asset Use

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Social & Organizational Systems](https://unpatentable.org/innovation/?domain=social-organizational-systems)
**Subdomain:** [Social Impact Measurement](https://unpatentable.org/innovation/?domain=social-organizational-systems&subdomain=social-impact-measurement)

---

### Why We Invented This Technology
Aid funders and governments spend on the order of $200 billion a year in official aid, plus private philanthropy, yet most programs are judged on implementers' own reports of what was delivered, not on independent evidence that the pump still gives water, the stove is still used or the child still attends months later. Those who suffer are the hundreds of millions of low-income people who depend on these services: a commonly cited estimate is that about one in four rural handpumps in sub-Saharan Africa is broken at any time, and rigorous evaluations cost hundreds of thousands of dollars and take years, so only a small share of programs get one. With aid budgets cut sharply since 2025, money will keep flowing to well-reported failures instead of proven programs unless this changes. It is newly addressable because of cheap low-power usage sensors, satellite and phone-based ML outcome estimation, and privacy-preserving and tamper-evident data methods (figures are from memory, not checked by a search in this run).

### The Innovation
## Abstract
A passive adhesive label turns a delivered asset's own operating heat into unforgeable evidence of use. A fusible carrier migrates along a throttled wick only while the mount surface exceeds a melting threshold, progressively developing a ladder of latent, per-label cryptographic codes. A second, always-liquid track releases codes with calendar time. Anyone can text the newest code pair from any phone; a server checks the codes and classifies the asset by FMEA-derived rules as used, abandoned, lost or tampered. No electronics, identity data or trusted reporter is required. The primary embodiment targets improved cookstoves, giving census-scale durable-use measurement at an estimated label cost of cents.

## Background & Prior Work
Stove Use Monitors (SUMs) are cold-chain temperature dataloggers repurposed to record cooking events (Ruiz-Mercado et al., 2012). They are electronic, cost tens of dollars per unit (recall-based estimate), need retrieval and signal analysis, and are therefore deployed on samples. Survey-based usage has been linked to large over-crediting of cookstove offsets (Gill-Wiehl et al., 2024).

Chemical time-temperature indicators (vaccine vial monitors, 3M MonitorMark) integrate heat exposure as *abuse*. Wick indicators with windows showing incremental time above a critical temperature exist (US 5,709,472). Indicators revealing latent messages, patterns or barcodes after elapsed time also exist (US 5,862,101; US 5,667,303; EP 0454313A2), as does a threshold label carrying a dataform (US 12,140,480).

None of these uses a ladder of per-label unique codes released sequentially by gated operating dose and paired with a time-released ladder. None uses such codes for remote verification of cumulative asset function by untrusted readers.

## Competitive Landscape & Strategic Edge
Electronic monitoring vendors (Geocene, Berkeley Air's iButton and thermocouple SUMs, Nexleaf) compete on data richness, and their unit cost forces sampling. Verification bodies rely on surveys and audits. Indicator makers (Temptime/Zebra, 3M, SpotSee, Timestrip) serve logistics and treat heat only as damage.

The blind spot is that a verifier does not need a temperature trace. It needs a small number of unforgeable bits per asset per month. A chemical integrator that releases secrets, where existing ones only change colour, makes the reader's honesty irrelevant, so implementers or households can report without being trusted. The architecture is also inherently private: a report contains only two short codes.

## Core Concept
**Architecture and inversions.** The label carries three wick tracks laminated between polyimide or PET films with high-temperature acrylic adhesive, plus off-path canary cells. Three assumptions are inverted:
1. Heat dose is the desired signal, not abuse.
2. The indicator releases information rather than displaying state, so the reader need not be trusted.
3. Evidence expires by default: an asset is presumed failed unless a fresh code pair arrives, mirroring a vial monitor's discard point.

**Use track (melt-gated, linear).** A vented, compliant reservoir holds about 100 mg of fusible carrier with melting point T_m. It feeds a throttle strip and then a display wick carrying 26 code cells, each 2.5 mm wide. The carrier moves only when the mount temperature exceeds T_m.

- *Threshold selection:* T_soak,max + 10 K ≤ T_m ≤ T_op,P10 − 10 K. T_soak,max is the highest non-operating temperature at the mount, and T_op,P10 is the 10th-percentile operating temperature from a thermocouple survey of the stove model.
- *Candidate carriers (approximate melting points):* stearyl stearate (~62 °C), behenyl behenate (~72 °C), or the thermal-paper sensitiser 1,2-diphenoxyethane (~96 °C).
- *Why a throttle:* plain Lucas–Washburn wicking gives x ∝ √t, which shrinks late cells below legibility. A high-resistance throttle makes front velocity constant:

  v = k_t·A_t·P_c / (η(T)·L_t·φ_d·A_d), with P_c = 2γcosθ / r_d

- *Design point (estimate, to be calibrated):*

| Parameter | Value |
|---|---|
| Carrier surface tension γ | 0.026 N/m |
| Display pore radius r_d | 0.5 µm, giving P_c ≈ 1×10⁵ Pa |
| Melt viscosity η | 5 mPa·s |
| Display wick | 12 × 0.15 mm section, porosity φ_d = 0.7 |
| Throttle | 3 mm long, 3 × 0.025 mm section |
| Target | 65 mm in 2,600 gated hours (v ≈ 6.9×10⁻⁹ m/s) |
| Required throttle permeability k_t | ≈ 2×10⁻¹⁷ m² |

  This permeability corresponds to roughly 40 nm pores, the class of commercial microporous polyolefin battery-separator film. Display resistance stays below 1% of throttle resistance, so each cell represents about 100 operating hours.

**Clock track.** The geometry is identical, but the carrier is a non-volatile oil that is liquid at ambient temperature. Its viscosity is about 30–40 mPa·s at 30 °C (estimate), giving one cell per ~28 days for 24 months. It sits on a tear-off tab bonded to a cool part of the same asset, such as the handle or base (≤45 °C). Viscosity makes the clock temperature-sensitive, so the server does not trust its absolute rate. It applies *cohort clock consensus*: a submitted clock cell must lie within ±1 cell of the median clock cell reported that week by same-batch labels in the same locality, which share a thermal history.

**Latent codes.** Reveal uses carbonless-copy chemistry:
- Each carrier contains 1–3 wt% of a colourless leuco colour former (crystal violet lactone class).
- It also contains ~0.1 wt% of a heat-stable oil-soluble anthraquinone dye, which permanently tints the wetted length.
- Codes are deposited white-on-white on the wick as an acidic developer (zinc salicylate type). The alternative is a uniform developer coat with a digitally printed desensitiser negative.
- A code becomes dark and legible only when the carrier front crosses its cell.

Each cell holds four base-32 characters (20 bits): code = Trunc₂₀(HMAC-SHA-256(K_batch, serial‖track‖cell)). A reader sends the visible serial, the newest clock code and the newest use code by SMS or USSD. With three attempts per label per day, the chance of guessing a pair is 2⁻⁴⁰ per attempt. Pulling a barrier tab at installation activates all tracks, and the installer's first report enrols the label.

**FMEA-derived witness set and decision rules.** The design rule is that every failure mode with severity ≥7 receives a dedicated irreversible witness that brings its detection rank to ≤3.

| Failure mode | Witness | Server rule |
|---|---|---|
| FM1 abandonment | Clock advances, use stalls | Δn_C ≥ 2 and Δn_U = 0 → idle |
| FM2 label or asset lost | No fresh clock code | Silence for two clock cells → unknown, counted as failed |
| FM3 overheating, liner failure, oven or open-fire spoofing | Third short track with T_m2 ≈ T_op,max + 25 K, revealing void codes | Void code → audit flag |
| FM4 chemical forcing or delamination | Canary cells isolated from any wick; they develop only if colour former is applied externally | Canary code → tamper |
| FM5 implausible dose rate | Use hours per clock cell | ρ = Δn_U·100 h / (Δn_C·28 d) above 12 h/day → tamper |
| FM6 removal | Destructible facestock plus rivet | Found at audit |
| FM7 fabricated reports | Latent codes | Unrevealed codes cannot be supplied |

Verified use is H = 100 h × n_U. Payment or credit is issued only for intervals classified as used.

**Retrospective audit.** Fronts are irreversible and monotone. A single physical visit at any later date therefore validates the whole history: any previously reported cell beyond the physical front proves fraud. Random audits of a few percent of labels deter instrumental read-ahead of latent print.

**Optional embodiments.**
- *Electrically powered assets* (solar pumps, mills): a surface-mount resistor dissipating ~0.1 W while the load is energised sits under an insulated use track as the gate. Risk: the gate temperature depends on ambient temperature and needs per-design validation.
- *Low-sensitivity clock:* silicone oil clearing a microporous PVDF layer over conventionally printed codes. Risk: this adds a second chemistry.

## Physics & Logical Feasibility
- **Driving force.** Capillary pressure (~10⁵ Pa) exceeds the hydrostatic head across 65 mm (ρgh ≈ 500 Pa) by more than two orders of magnitude, so advance is independent of orientation.
- **Gating.** A solidified carrier cannot flow, and melting is a first-order transition, so gating is sharp. Nanopore confinement may depress T_m by a few kelvin (Gibbs–Thomson) and is absorbed in calibration.
- **No ratcheting.** Melt expansion (~10%) is reversible mass redistribution and the reservoir is vented, so the hot-state front position depends only on the mass that has passed the throttle.
- **Temperature weighting.** Above T_m, rate follows melt viscosity. For an activation energy of 15–20 kJ/mol, velocity changes about 1.6-fold between 80 and 110 °C (estimate). Use hours are therefore temperature-weighted, with an expected uncertainty of roughly ±25% before per-model calibration.
- **Prerequisites.** The mount surface must run between T_m + 10 K and about 150 °C during use. The developed colour must stay legible for at least one reporting interval; the stable tint dye preserves front position after that.

## Implementation Readiness & Key Constraints
All materials and processes exist today: fusible esters, leuco dye and developer coatings, microporous membranes, high-temperature label stock, digital variable printing, and SMS/USSD gateways.

Estimated 24–30 month programme, about US$0.9M:
1. Carrier and throttle formulation with oven calibration of v(T), months 0–8 (~$250k).
2. Pilot converting run of ~20,000 labels with a contract label converter, months 6–14 (~$200k).
3. Code server, USSD flow and classification rules, months 6–12 (~$100k).
4. Side-by-side field validation against electronic SUMs in ~300 households, months 12–26 (~$250k).
5. FMEA red-teaming and security testing (~$100k).

Key dependencies are reservoir sealing under thermal cycling, front sharpness (colour-former retention on the wick), latent-print invisibility, and thermocouple surveys for each stove model.

## Utility & Purpose
Funders, carbon-credit verifiers and governments currently pay for distributed stoves or surveyed claims. This label lets them pay for verified operating hours on every unit and distinguishes "abandoned" from "unreported". Label cost is estimated below US$0.50 at 100,000-unit volume (unvalidated), against tens of dollars for an electronic monitor.

Beneficiaries:
- **Households**, whose real use becomes creditable without surveillance.
- **Honest implementers**, who can prove performance.
- **Programme designers**, who can see when and where abandonment occurs.

Immediate use cases are results-based clean-cooking finance, stove carbon projects, institutional kitchens and biogas burners.

## Potential Applications & Impact
- **Research:** census-level adoption curves replace small SUM samples, with electronic loggers kept for calibration subsamples.
- **Industry:** verifiers can accept implementer-submitted codes because the chemistry bounds what can be claimed. This lowers monitoring cost per credit and enables small programmes that cannot afford formal evaluation.
- **Product makers:** labels can ship factory-applied.

The broader contribution is a reusable primitive, *kinetically released one-time codes*. Any asset whose function has a thermal signature, natural or resistor-induced, can produce offline, power-free, privacy-preserving proof of cumulative use. The same pattern could support warranty validation, maintenance contracts and durability-linked payments for solar thermal, e-cooking and powered community equipment. It moves social-impact measurement from sampled testimony toward physical evidence.

## Market/Adoption Feasibility (If Applicable)
- **Manufacturing:** standard label converting (coating, lamination, die-cutting, variable printing) means existing indicator or security-label converters can produce at scale.
- **Reporting:** needs only a basic phone. A small airtime reward per valid fresh pair (for example US$0.05–0.10) can drive reading without trusting the reader.
- **Barriers:** per-stove-model thermal surveys, acceptance by carbon standards and results-based financiers, and one field validation against SUMs.
- **Enablers:** ubiquitous SMS/USSD, mature carbonless and thermal-paper chemistries, and demand for credible usage data following the over-crediting findings.

Open publication prevents lock-in to a single indicator vendor.

## Risk & Counterarguments
- **Fading:** dyed-wax indicators can fade after months (noted in US 7,517,146). The mitigation is a heat-stable tint dye for front position, with codes needing legibility only for weeks.
- **Oven farms:** these can still spoof, but they need physical custody of labels and real-time heat dose, and they face the rate, over-temperature and audit witnesses. Spoofing becomes more costly, not impossible.
- **Read-ahead:** instrumental imaging of latent print is possible and is deterred by monotone audits.
- **Stove stacking:** concurrent traditional-stove use is not measured.
- **Mount variability:** temperature differences between stoves bias use hours.
- **Clock uncertainty:** rate error loosens freshness checks in small cohorts.
- **Safety and privacy:** bisphenol-free developers and sealed laminates are required. Serial-to-household mapping must be minimised and aggregated.

## Open Questions & Future Research Directions
- What is the achievable linearity and unit-to-unit variance of throttled melt wicking over thousands of thermal cycles?
- Which developer and colour-former pairs stay latent before reveal and legible after it at 80–120 °C?
- Can a cycle-counting witness (per-event rather than per-hour) improve resistance to oven spoofing?
- Can paired labels on traditional and improved stoves quantify stacking?
- How far does the resistor-gate embodiment extend to non-thermal assets, and can water points be covered with a different gate?
- What audit fraction is optimal as a function of FMEA risk priority numbers?
- Can phone-camera colourimetry of partially revealed cells add sub-cell resolution?

## Novelty Threshold Justification
**Medium Novelty.** The components are known: threshold wick indicators ([US 5,709,472](https://patents.google.com/patent/US5709472A/en)), time-revealed latent patterns and barcodes ([US 5,862,101](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/5862101); [US 5,667,303](https://patents.google.com/patent/US5667303); [EP 0454313A2](https://patents.google.com/patent/EP0454313A2/en)), and SUM dataloggers.

Three searches found nothing combining the following, which is what is claimed as new:
1. A ladder of per-label cryptographically derived codes released sequentially by function-gated dose.
2. A co-issued time-released ladder, with cohort consensus for freshness.
3. FMEA-assigned irreversible witnesses (canary, over-temperature, rate) feeding failure-by-elimination classification.
4. Remote verification by untrusted readers, with monotone retrospective audit.

Three searches cannot establish absence, so this is a combination claim, not a new framework.

## References & Prior Art Checks
- Ruiz-Mercado, Canuz, Smith (2012), SUMs field methods, Biomass & Bioenergy: https://www.sciencedirect.com/science/article/abs/pii/S096195341200342X
- Ruiz-Mercado et al. (2013), SUM adoption metrics: https://pmc.ncbi.nlm.nih.gov/articles/PMC4170739/
- Berkeley Air SUMs: https://berkeleyair.com/sums
- Gill-Wiehl, Kammen, Haya (2024), "Pervasive over-crediting from cookstove offset methodologies", Nature Sustainability (recall).
- WHO PQS vaccine vial monitors; 3M MonitorMark; Lucas–Washburn capillary law; carbonless-copy leuco dye and developer chemistry (recall).
- US 7,517,146: https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/7517146
- US 12,140,480: https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12140480
- SpotSee wax-melt labels: https://spotsee.io/technologies/wax-melts/

**Prior art searched:**
1. "passive chemical time-temperature indicator label cookstove usage monitoring low-cost alternative to stove use monitors SUMs". Used: Ruiz-Mercado 2012 and 2013, Berkeley Air. No chemical-indicator stove monitor was found.
2. "patent time-temperature indicator progressively reveals hidden codes over time authentication verification code elapsed time diffusion wick". Used: US 5,862,101, US 5,667,303, EP 0454313A2, US 5,709,472.
3. "threshold melt wax wicking indicator cumulative operating hours passive label latent one-time codes SMS verification durable outcome results-based financing". Used: US 7,517,146, US 12,140,480, SpotSee.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/melt-gated-latent-code-ladder-labels-for-tamper-evident-verification-of-durable-asset-use)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-melt-gated-latent-code-ladder-labels-for-tamper-evident-verification-of-durable-asset-use)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-melt-gated-latent-code-ladder-labels-for-tamper-evident-verification-of-durable-asset-use)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Melt-Gated-Latent-Code-Ladder-Labels-for-Tamper-Evident-Verification-of-Durable-Asset-Use.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Melt-Gated-Latent-Code-Ladder-Labels-for-Tamper-Evident-Verification-o.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Melt-Gated-Latent-Code-Ladder-Labels-for-Tamper-Evident-Verification.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/uov-A4aaHKzdKodmP6f4h6__8gCWqEc1wqeqvNCAbeo)
- [View Implementation Guide on Arweave](https://arweave.net/LfeZxjdJdmrOk4qDbNGhJw_PkV2_wNhBWMbNtZNSn8A)

**Suggested Citation:**
> Unpatentable.org (2026). *Melt-Gated Latent Code Ladder Labels for Tamper-Evident Verification of Durable Asset Use.* Defensive Publication Series.
> https://unpatentable.org/innovation/melt-gated-latent-code-ladder-labels-for-tamper-evident-verification-of-durable-asset-use

---

```json
{
  "domain": "Social & Organizational Systems",
  "subdomain": "Social Impact Measurement",
  "published": "2026-12-12",
  "arweave_main_tx": "uov-A4aaHKzdKodmP6f4h6__8gCWqEc1wqeqvNCAbeo",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "LfeZxjdJdmrOk4qDbNGhJw_PkV2_wNhBWMbNtZNSn8A",
  "value_unlocked": "$34B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
