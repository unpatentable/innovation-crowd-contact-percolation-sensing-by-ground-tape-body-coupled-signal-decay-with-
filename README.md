# Crowd Contact Percolation Sensing by Ground-Tape Body-Coupled Signal Decay with Rear Hold Lines

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Digital Media & Entertainment](https://unpatentable.org/innovation/?domain=digital-media-entertainment)
**Subdomain:** [Cultural Exchange](https://unpatentable.org/innovation/?domain=digital-media-entertainment&subdomain=cultural-exchange)

---

### Why We Invented This Technology
People attending festivals, pilgrimages, concerts and victory parades keep dying in crowd crushes: Itaewon 2022 (159 dead), Kanjuruhan stadium 2022 (135), Hathras 2024 (121), Maha Kumbh 2025 (at least 30 by official count), Karur 2025 (41), Bengaluru 2025 (11). These figures are from memory, not checked by a search for this run. That is on the order of several hundred deaths and thousands of injuries a year, mostly among poorer attendees at free, unticketed events in South Asia, Africa and the Middle East. Current tools (CCTV head-counting, ticket gates, steward radio) measure how many people are present, not the compressive pressure and shock waves that actually kill. They fail in darkness and occlusion, and give no warning in the 5-10 minutes between a crowd turning dangerous and people asphyxiating, so the pattern repeats every few months.

### The Innovation
## Abstract
A crowd nearing crush density stops being separate people and becomes a continuous network of touching bodies. This concept measures that transition electrically. Adhesive foil tapes stuck across a street inject a sub-milliamp, 100–500 kHz signal through shoe soles into whoever stands on them. Parallel receiver tapes 1–3 m away measure how fast the signal decays from body to body. The decay length grows sharply once torsos press together, giving a direct reading of contact percolation that is independent of cameras and lighting. The same tapes also yield occupancy and gait mobility. An edge controller tracks the percolation front as it moves rearward and triggers pole-mounted hold-line beacons and loudspeakers upstream, where people can still turn.

## Background & Prior Work
Current crowd monitoring counts heads: CCTV and drone analytics, Wi-Fi/Bluetooth probe counting, and LiDAR. Helbing, Johansson and Al-Abideen (2007) defined video-derived "crowd pressure" as density times velocity variance. Above roughly 5 people/m², heads occlude and tracking degrades, and density is a weak proxy for body-to-body force. Instrumented barriers and laboratory pressure vests measure force only at fixed boundaries or on recruited volunteers. Capacitive floors (SensFloor; [US 10,416,331](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/10416331)) locate individuals, not coupling between them.

Body-channel-communication research has characterised inter-body capacitive coupling, but as a leakage and security problem ([Scientific Reports 2021](https://www.nature.com/articles/s41598-020-79788-9)). It has also modelled chains of touching people as a periodic transmission line for data transfer ([Lodi et al.](https://www.researchgate.net/publication/343926533_A_Periodic_Transmission_Line_Model_for_Body_Channel_Communication)). My searches found no work that uses multi-body decay length as a crowd-compaction measure, and none that links it to rearward warning.

## Competitive Landscape & Strategic Edge
Vision-analytics and drone vendors, telecom-based counting, and crowd-simulation consultancies all sell density estimation from above. Their shared blind spot is that density saturates as a signal exactly where danger begins: 6 and 8 people/m² look alike from overhead, yet contact forces differ greatly. They also route alerts to a control room, whereas Fruin (1993) identified the lack of front-to-rear communication as the core failure.

This concept senses from below, using the crowd's own bodies as the measurement medium. It needs no tickets, phones, wearables, line of sight or identity data. Its response is steepest in the touching-to-compressed regime, and its alarm authority sits at the edge. The hardware is foil tape plus commodity electronics, deployable in under an hour per chokepoint (estimate).

## Core Concept
**Physical principle.** At 100–500 kHz a human body is a conductor of roughly 0.5 kΩ. It is tied to ground through shoe soles by C_g, about 100 pF (the human-body-model value used in ESD standards). It is tied to each neighbour by a contact capacitance C_c. Rows of people across a street therefore form a capacitive ladder with series C_c and shunt C_g. A voltage injected into one row decays per row by a factor e^(−γ), where cosh γ = 1 + C_g/(2C_c). The spatial decay length is ξ = a/γ, where a = ρ^(−1/2) is the body spacing at density ρ.

C_c is set by contact geometry. The parallel-plate estimate is C_c ≈ ε₀ε_r·A/d, with A the torso contact area and d the clothing gap. The figures below are estimates from that formula, not measurements.

| Crowd state | C_c | Spacing a | Decay | ξ |
|---|---|---|---|---|
| Not touching | ~5 pF | 0.7 m | ~38 dB/m | ≈ 0.23 m |
| Shoulder contact | ~100 pF | 0.5 m | ~17 dB/m | ≈ 0.52 m |
| Pressed torso-to-back (A ≈ 0.2 m², d ≈ 3 mm, ε_r ≈ 2) | ~1 nF | 0.4 m | ~7 dB/m | ≈ 1.27 m |

The decay length therefore changes about five-fold across the regime where head counts barely change. Compression increases A and reduces d, so C_c rises monotonically with contact pressure. It saturates at ξ ≈ 5a, where body resistance takes over.

**Hardware (all existing components).** A "sensing ladder" is seven parallel tapes laid across the full walkway width at 1.0 m pitch. One transmit (TX) tape sits in the centre, with three receive (RX) tapes on each side.
- **Tape construction.** Each tape is a 100 mm wide, two-layer aluminium-foil/PET laminate, 3 mm or less thick with bevelled edges. The top foil is the electrode and the bottom foil is a driven shield at the same potential, which cancels pavement parasitics. A 1 mm or thicker anti-slip floor-graphics overlaminate (R10 or better) insulates the electrode. Tapes are segmented every 1 m.
- **Transmit side.** A direct-digital-synthesis source drives two tones at 5 V rms, f₁ ≈ 125 kHz and f₂ ≈ 400–480 kHz. Each segment is fed through a 330 pF series limiting capacitor. This caps segment current at about 1.3 mA (f₁) and 4.7 mA (f₂) even into a short. That is at least four times below the ICNIRP 1998 public contact-current reference level of 20 mA for 100 kHz–110 MHz.
- **Receive side.** RX segments feed transimpedance amplifiers and a digital lock-in on a microcontroller, with about 10 Hz bandwidth.
- **Signal levels.** Expected RX currents are tens of µA per person when pressed at 1 m and about 1 µA when not touching (estimates). The 1 m pitch stops one standing person bridging TX and RX.
- **Node.** Each node is battery powered (LiFePO₄) and linked by sub-GHz LoRa or RS-485.

**Three observables from one electrode set.**
1. **Occupancy.** Each segment's self-capacitance loading is 50–100 pF per person (estimate). This gives line density, hence ρ and a.
2. **Mobility M.** Footfalls modulate the loading at gait cadence. Power in the 1–2.5 Hz band per occupant collapses when people are immobilised.
3. **Contact coupling κ.** With RX currents I₁ and I₂ at distances x₁ and x₂, ξ = (x₂ − x₁)/ln(|I₁|/|I₂|). This ratio cancels sole-thickness and injection variability. Then κ = C_c/C_g = 1/[2(cosh(a/ξ) − 1)]. From the estimates above, κ is about 0.05 when not touching, 1 at shoulder contact and 10 when pressed.

The two tones separate coupling types. Capacitive contact gives a frequency-independent κ. Galvanic paths (bare skin, rain-soaked clothing) give κ proportional to 1/f, so the ratio κ(f₁)/κ(f₂) flags wet conditions and applies a correction. An empty-site baseline sweep is subtracted phase-coherently.

**Turbulence and front tracking.** A contact-turbulence index T is the variance of ln κ in the 0.05–1 Hz band. Lagged cross-correlation between the upstream and downstream RX triplets, and between successive ladders, shows travelling compression waves and their direction. A node is "percolated" when κ ≥ κ* (default 3, an estimate to be calibrated), M is at or below 20% of the free-flow baseline, and ρ ≥ 5 m⁻², all sustained for 10 s. Smaller three-tape "sentinel ladders" sit every 10–25 m along approach routes. The controller estimates the rearward speed of the percolation front as v_f = Δx/Δt between successive ladder crossings.

**Rear hold line.** This inverts the warn-the-front convention. The controller selects the nearest upstream sentinel that still has M ≥ 50% of baseline and lies at least v_f·T_lead beyond the front (T_lead default 60 s). That node's pole-mounted beacon, a 3 m or higher LED bar on existing lamp-posts visible over heads, turns red. An upstream-facing horn loudspeaker plays a pre-recorded local-language message giving the reason and an alternative route. Nodes further back display diversion arrows. Action is autonomous at the edge, with steward override. Loss of link defaults to a local alarm.

**Knowledge-management layer.** The crowd's tacit bodily knowledge of pressure is externalised and pushed to the point of decision at the rear. Every deployment writes a structured case to an open "Crowd Impedance Atlas". The schema covers site width and slope, surface, footwear and clothing class, weather, κ/ρ/M/T trajectories, actions and outcomes. Case-based retrieval over the metadata pre-sets κ* and message playbooks for new sites. This preserves knowledge that annual events lose through staff turnover.

## Physics & Logical Feasibility
The mechanism is electro-quasistatic circuit theory, since the wavelength at 125 kHz is 2.4 km. Inter-body capacitive coupling below 1 MHz and multi-person transmission chains are independently documented in body-channel-communication literature. The currents are comparable to existing body-coupled devices and far below public contact-current reference levels. Lock-in detection at 10 Hz bandwidth resolves the required 60 dB or more of dynamic range. The practical floor is direct tape-to-tape leakage, handled by shielding and baseline subtraction.

Critical assumptions:
- C_g is roughly uniform within a row. Ratio-metric ξ tolerates person-to-person spread.
- The street-wide tapes make decay quasi-one-dimensional.
- κ measures contact state, not force in newtons. It is a monotonic proxy needing empirical calibration.
- Barefoot crowds on damp earth have much larger shunt admittance, which shortens ξ. This requires 0.5 m pitch and heavier reliance on occupancy and mobility.

## Implementation Readiness & Key Constraints
- **Months 0–6.** Bench ladder with 2–12 volunteers. Measure κ against commercial pressure-mapping vests at safe, ethically approved loads, across footwear, clothing and wetting.
- **Months 6–12.** Ruggedised tapes at controlled dense standing events, with LiDAR or camera ground truth for ρ. Tune κ*, M and T thresholds.
- **Months 12–24.** Pilots at festivals and pilgrimage approach routes with hold-line actuation and steward integration. Publish the Atlas schema and open firmware.

Dependencies are short-range-device emission compliance for sub-490 kHz operation, slip and trip certification of the tapes, and adhesive performance on dusty or wet paving. The estimated bill of materials is $2,000–4,000 per chokepoint ladder with sentinels. Estimated development to pilot stage is $3–8 M, far below the cost ceiling.

## Utility & Purpose
Organisers of open, unticketed gatherings currently have no instrument that reports when a crowd has locked into a force-transmitting mass. They also have no channel to the people at the rear, who cause compression without knowing it. This system gives both using tape, poles and loudspeakers that a municipal crew can install on the morning of an event. Beneficiaries include pilgrimage authorities, city festival and parade organisers, transit operators at station approaches, stadium concourse managers and police event planners. Immediate uses are narrow alleys, ramps, bridges, gates and temple approaches, the geometries where most fatal crushes occur.

## Potential Applications & Impact
Beyond live warning, the κ, M and T time series are a new empirical quantity for pedestrian-dynamics research. They give a field-measurable order parameter for the crowd jamming transition, which could validate or falsify simulation models now tuned on video alone. Venue designers could commission spaces by measuring contact percolation during test events. Insurers and licensing authorities could require logged κ traces as evidence of safe operation.

Permanent installations under floor finishes at metro platforms and stadium vomitories are a natural extension. The Atlas could become a shared, open evidence base across cultures and event types. This would improve transfer of crowd-safety knowledge between, for example, Hajj, Kumbh Mela and European festival organisers. Open publication also keeps the body-coupled decay-length principle free of proprietary lock-in.

## Market/Adoption Feasibility (If Applicable)
The materials are commodity items: foil laminate, floor-graphics film, microcontrollers, LoRa radios, horn speakers and LED bars. Per-site cost is comparable to renting a few CCTV towers (estimate), with no analytics licence and no personal data, which eases privacy approval. Scaling is linear in the number of chokepoints, and a city can prioritise the ten to twenty riskiest. The main barriers are validation credibility, regulator acceptance of autonomous hold-line triggering, and tape durability under hundreds of thousands of footfalls. Adoption is helped by existing event-safety licensing regimes, crowd-manager familiarity with barrier and signage logistics, and compatibility with existing camera systems as a complementary input.

## Risk & Counterarguments
- **Benign contact.** A calm audience standing shoulder to shoulder can raise κ. Requiring low M and high ρ, with T as an escalator, reduces false alarms but does not eliminate them.
- **Environment.** Rain, sweat and bare feet compress the usable range.
- **Calibration limits.** Lethal pressures cannot be reproduced ethically, so thresholds remain extrapolations.
- **Installation.** Tapes can lift and become trip hazards, or be damaged.
- **Rear response.** A hold line can move the queue elsewhere or be ignored. Messaging quality matters.
- **Implants and emissions.** Injected currents are small, but implant compatibility and national emission rules must be verified, not assumed.
- **Overtrust.** Reliance on the system could reduce steward vigilance, and liability for missed alarms needs clear governance.

## Open Questions & Future Research Directions
- How does κ map to measured contact pressure across clothing types, and is the relation stable enough for absolute thresholds, or only for trend-based ones?
- Does T correlate with video-derived crowd pressure in the Helbing sense?
- Can two-dimensional tape grids localise compression hot-spots tomographically?
- What tape pitch and frequency pair suit barefoot crowds on soil?
- How do people respond to hold-line beacons across cultures and languages, and which message formats work best? The Atlas should record this.
- Could a steward-worn belt receiver serve as a mobile probe inside the crowd?
- Could permanent under-surface electrodes be specified in building codes?

## Novelty Threshold Justification
**Medium Novelty**, as a cross-domain synthesis with a new central measurement. The closest prior art is body-channel-communication work that treats inter-body coupling as leakage ([Sci. Rep. 2021](https://www.nature.com/articles/s41598-020-79788-9)) or models chains of touching people as a transmission line for data ([Lodi et al.](https://www.researchgate.net/publication/343926533_A_Periodic_Transmission_Line_Model_for_Body_Channel_Communication)). Capacitive floors that sense individuals are the other neighbour ([US 10,416,331](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/10416331)). Three things are new relative to these:
1. Ratio-metric decay length between ground tapes, used as a contact-percolation measure of a crowd.
2. Fusion with self-capacitance occupancy and gait-band mobility from the same electrodes.
3. Percolation-front tracking that places an autonomous hold line upstream.

Three searches and recall found no disclosure of these. That is not proof that none exists.

## References & Prior Art Checks
- Helbing, Johansson, Al-Abideen, "Dynamics of crowd disasters: an empirical study," Phys. Rev. E 75, 046109 (2007).
- Fruin, "The causes and prevention of crowd disasters" (1993).
- Zimmerman, "Personal Area Networks: near-field intrabody communication," IBM Systems Journal (1996).
- ICNIRP guidelines (1998), contact-current reference levels.
- ANSI/ESDA/JEDEC JS-001 human-body model.
- [Inter-body coupling in EQS-HBC](https://www.nature.com/articles/s41598-020-79788-9)
- [Periodic transmission line model for BCC](https://www.researchgate.net/publication/343926533_A_Periodic_Transmission_Line_Model_for_Body_Channel_Communication)
- [Human-structure-human interaction in the EQS regime](https://www.nature.com/articles/s44172-024-00333-x)
- [US 10,416,331](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/10416331)
- [An early warning method for crush](https://arxiv.org/pdf/1008.2160)
- [Crowd Sensing Systems: A Mini Review](https://www.researchgate.net/publication/333684070_Crowd_Sensing_Systems_A_Mini_Review)

**Prior art searched:**
1. "crowd crush detection capacitive coupling between human bodies body-coupled signal transmission through crowd density sensing". Used: the Sci. Rep. inter-body coupling paper. No crowd-sensing hit.
2. "inter-body capacitive coupling chain of people signal attenuation "body channel communication" touch multiple persons measurement electrode floor". Used: Lodi et al. and the human-structure-human paper. No floor-electrode chain measurement found.
3. "crowd density OR stampede early warning capacitive floor electrode mutual capacitance through standing people body-to-body contact sensing patent OR paper". Used: US 10,416,331, the crowd-sensing mini review and arXiv 1008.2160. No direct hit.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/crowd-contact-percolation-sensing-by-ground-tape-body-coupled-signal-decay-with-rear-hold-lines)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-crowd-contact-percolation-sensing-by-ground-tape-body-coupled-signal-decay-with-rear-hold-lines)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-crowd-contact-percolation-sensing-by-ground-tape-body-coupled-signal-decay-with-rear-hold-lines)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Crowd-Contact-Percolation-Sensing-by-Ground-Tape-Body-Coupled-Signal-Decay-with-Rear-Hold-Lines.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Crowd-Contact-Percolation-Sensing-by-Ground-Tape-Body-Coupled-Signal-D.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Crowd-Contact-Percolation-Sensing-by-Ground-Tape-Body-Coupled-Signal.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/RcinPtJO80zHDj8XWdAqxE4P1qhGcPl93MGccCTYgCM)
- [View Implementation Guide on Arweave](https://arweave.net/2G9_KNwKv3zLfdAJBBsJhURC8Wfqqp3wt_Gsxhg7UGA)

**Suggested Citation:**
> Unpatentable.org (2026). *Crowd Contact Percolation Sensing by Ground-Tape Body-Coupled Signal Decay with Rear Hold Lines.* Defensive Publication Series.
> https://unpatentable.org/innovation/crowd-contact-percolation-sensing-by-ground-tape-body-coupled-signal-decay-with-rear-hold-lines

---

```json
{
  "domain": "Digital Media & Entertainment",
  "subdomain": "Cultural Exchange",
  "published": "2026-12-13",
  "arweave_main_tx": "RcinPtJO80zHDj8XWdAqxE4P1qhGcPl93MGccCTYgCM",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "2G9_KNwKv3zLfdAJBBsJhURC8Wfqqp3wt_Gsxhg7UGA",
  "value_unlocked": "$35B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
