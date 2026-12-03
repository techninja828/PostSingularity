# Robotics Evidence Review: Fleet Trials, Dexterity, Learning, and Logistics Constraints
Tags: [research], [pending-review], [robotics]

> **Status:** Non-canonical research draft pending human review.
> **Mode:** LIVE web research
> **Generated:** 2026-12-03
> **Model:** CrewAI/gpt-5.6-luna

## Research Question

general-purpose robotics, dexterity, robot learning, and autonomous logistics

## Executive Summary

Evidence from November 26 through December 3, 2026 shows general-purpose robotics moving from demonstrations toward bounded fleet and workplace trials, including a reported 45-humanoid China Post test and Volvo’s imitation-learning validation in a live factory. However, the evidence does not establish mature, reliable, general-purpose autonomy or broad commercial deployment. Supplier-reported metrics remain largely unaudited; independent verification found no completed deep audits or sustained-runtime validation in its surveyed cohort; two of six robots failed a retail trial’s final evaluation; benchmark saturation and cross-benchmark incomparability weaken claims of generalization; and commercial, regulatory, safety, supply-chain, and unit-economic risks remain unresolved. The robotics assumption is therefore mixed, not cleanly confirmed. No directional update is warranted for the supplied space, AI-trust, neurotechnology, or singularity assumptions.

## Research Scope

- Lane: `robotics`
- Research window: 2026-11-26 through 2026-12-03
- Tracked assumptions: `PS-ROBOTICS-001`, `PS-SPACE-001`, `PS-AI-003`, `PS-NEURO-001`, `PS-AI-001`

## Observed Developments

### ROBOTERA reports a 45-humanoid parcel-induction trial at China Post

- Event date: 2026-11-26
- Sources: `S1`
- Observed fact: On November 26, 2026, ROBOTERA announced that 45 humanoid robots were being tested at China Post’s Hangzhou Postal District Center. The company says the robots pick, reorient, reject irregular parcels, place parcels onto induction platforms, and handle operational exceptions. ROBOTERA reported throughput rising from approximately 500–600 parcels per hour early in testing to approximately 1,200 parcels per hour during specific test periods, with operational accuracy above 90%. These figures are supplier-reported rather than independently audited. ([whyhumanoid.com](https://whyhumanoid.com/companies/china-post-hangzhou/?utm_source=openai))
- Significance: This is a material scale signal for autonomous logistics because it describes coordinated fleet operation in an existing postal facility rather than a single-robot demonstration. It directly bears on the prediction that embodied AI will automate material coordination, while exposing the operational metrics needed to test that prediction: sustained throughput, exception handling, fleet coordination, and integration with existing sorting infrastructure.

### Volvo begins imitation-learning validation of AEON humanoids at its Ghent plant

- Event date: 2026-11-26
- Sources: `S2`
- Observed fact: On November 26, 2026, Volvo Cars announced that AEON humanoid robots from Hexagon Robotics were being trained and validated on real industrial tasks at its Ghent, Belgium, manufacturing plant. The first task is precise placement of components into two fixtures using imitation learning. Volvo said the robots are learning alongside employees and existing automation ahead of a factory pilot planned for 2027; future task expansion is expected to include multiple parts, movement through the production area, and interaction with automated systems. ([volvocars.com](https://www.volvocars.com/uk/media/press-releases/5B712552CE36E240/?utm_source=openai))
- Significance: The development is a concrete example of robot learning being introduced into a live industrial workflow through human demonstration rather than only laboratory training. It is relevant to dexterity and general-purpose robotics because the stated expansion path moves from a constrained placement task toward multi-part handling, navigation, and interaction with factory systems.

### China places export controls on specified legged-robot hardware, software, and technologies

- Event date: 2026-11-30
- Sources: `S3`, `S11`
- Observed fact: On November 30, 2026, China’s Ministry of Commerce and General Administration of Customs issued Announcement No. 63, imposing export controls effective December 29, 2026, on specified legged robots and related items. The listed controls include certain high-performance legged robots, integrated joints, dedicated software such as robot operating systems and model-training systems, and technologies covering dexterous hands, flexible joints, multimodal sensing, control, task decision-making, navigation, and multi-robot coordination. Exporters must apply for licenses for controlled items. ([fec.mofcom.gov.cn](https://fec.mofcom.gov.cn/article/ggfw/zcfg/zcfgdwmy/zcfgdwmyxx/202612/9697.html?utm_source=openai))
- Significance: This is a major institutional signal that advanced robotics capabilities are being treated as strategically sensitive dual-use technology. The scope explicitly includes dexterity, sensing, robot learning infrastructure, control, and fleet coordination, linking commercial robotics development to export compliance, supply-chain risk, and national-security policy.

### EU member states advance a 22-country cross-border autonomous-vehicle testbed

- Event date: 2026-11-27
- Sources: `S4`
- Observed fact: A Council of the European Union note dated November 27, 2026, reported that the joint declaration concerning a cross-border testbed for automated vehicles had expanded from 18 to 22 participating countries. The note identified harmonized vehicle approval, safety frameworks, and predictable conditions for automated road-transport services as remaining deployment requirements. ([data.consilium.europa.eu](https://data.consilium.europa.eu/doc/document/ST-16395-2026-REV-1/en/pdf?utm_source=openai#page=1))
- Significance: This is an infrastructure and governance signal for autonomous logistics rather than a robot-performance result. Cross-border testing and harmonized approval are prerequisites for autonomous freight and passenger systems to move beyond geographically isolated pilots; the note also shows that regulatory coordination remains a bottleneck alongside technical capability.

### HoloMotion-1.5 reports a lower-compute recipe for humanoid motion tracking

- Event date: 2026-11-30
- Sources: `S5`
- Observed fact: On November 30, 2026, the Horizon Robotics HoloMotion repository reported HoloMotion-1.5, a sparse mixture-of-experts Transformer with 0.4 billion parameters, trained on more than 10,000 hours of motion data in under 100 GPU-hours. The repository describes the system as a whole-body humanoid motion tracker and states that SuperMimic-inspired updates and a three-stage training recipe reduce training requirements. ([github.com](https://github.com/HorizonRobotics/HoloMotion?utm_source=openai))
- Significance: If reproducible, the result would lower the compute and data barrier for training humanoid control policies and could make robot-learning experimentation more accessible. It is relevant to the general-purpose robotics signal because efficient motion-policy training is a prerequisite for scaling beyond bespoke, manually engineered behaviors.

### Independent verification remains almost nonexistent across surveyed humanoid robots

- Event date: 2026-11-27
- Sources: `S6`
- Observed fact: A November 27, 2026 verification baseline reviewed 25 selected humanoid models using manufacturer materials and technical documentation. It reported zero completed deep audits, zero physical performance replications, zero audited claims, zero validated loaded-runtime protocols, and zero validated sustained bilateral-payload protocols. Thirty of 39 recorded attribute claims were classified as manufacturer claims, while only two had third-party corroboration. The review explicitly stated that no physical testing, performance replication, or complete operational audit had been performed.
- Significance: This is a direct challenge to optimistic interpretations of humanoid capability announcements. The available evidence base is dominated by supplier claims rather than independently reproduced measurements of runtime, payload, autonomy, reliability, or cost. That makes it difficult to infer that demonstrations or pilot announcements represent durable general-purpose capability or scalable deployment economics.

### Robot-learning benchmark scores are becoming difficult to compare and may saturate before real-world generalization is demonstrated

- Event date: 2026-11-30
- Sources: `S7`
- Observed fact: A November 30, 2026 meta-analysis covering 44 robot policies, 212 test cases, and 395,092 trials found that older manipulation benchmarks saturate within 7 to 21 months. It reported that every benchmark in its comparison except RoboDojo was already saturated, while most policies scored in the single digits on newer benchmarks. The study also stated that policies evaluated on different benchmarks cannot be directly compared because benchmark difficulty varies substantially.
- Significance: Rapid benchmark improvement does not necessarily show equivalent progress in open-ended physical work. Saturation, narrow task suites, and cross-benchmark incomparability can produce misleading progress narratives, especially when benchmark results are used to support claims about dexterity, transfer, or general-purpose autonomy. The authors identify randomized scenes and open-ended tasks as the remaining hard regime, which is closer to deployment conditions than many existing evaluations.

### A real-world convenience-store trial ended with two of six robots failing evaluation

- Event date: 2026-11-02 to 2026-11-03
- Sources: `S8`
- Observed fact: A report published during the priority window described a 24-hour AGIBOT convenience-store test in Shanghai conducted from November 2 to November 3, 2026. Six robots reportedly completed 1,730 collective tasks, including customer interactions, coffee orders, cleaning, shelf checks, and restocking. Two of the six robots failed the final evaluation.
- Significance: The result is counterevidence against treating a multi-robot trial as proof of reliable general-purpose operation. A two-in-six final-evaluation failure rate in an open retail environment indicates that task breadth, human interaction, and long-duration operation can expose reliability problems even when aggregate task counts appear impressive. It also illustrates why fleet-level totals can conceal per-unit failure rates and uneven task performance.

### Commercial rollout plans remain conditional, non-binding, and future-dated

- Event date: 2026-11-27
- Sources: `S8`
- Observed fact: The same November 27, 2026 report described a GXO-Apptronik memorandum of understanding under which testing would begin in 2027 and up to 1,000 Apollo robots could be deployed over four years if agreed performance metrics were met. The report explicitly characterized 1,000 robots as an upper limit rather than a firm order, with the first deployment scheduled for late 2027. It also described planned 2027 testing of Boston Dynamics Atlas at GlobalFoundries and planned 2027 practical experience with humanoids in German power-grid operations.
- Significance: Large numerical deployment headlines can overstate present adoption when they refer to conditional ceilings, memoranda of understanding, or future pilots. Within the priority window, the strongest evidence remains prospective rather than evidence of completed commercial-scale deployment. This weakens the inference that humanoid systems are already coordinating a growing share of logistics or industrial work.

### A leading humanoid company’s regulatory filing identifies unresolved unit economics, reliability, safety, and commercialization risks

- Event date: 2026-11-10
- Sources: `S9`
- Observed fact: Agility Robotics’ 2026 SEC registration materials state that the company has limited experience commercializing its products, that humanoid robots have not achieved broad commercial deployment or widespread customer acceptance, and that customers may prefer fixed industrial robots or autonomous mobile robots with longer track records. The filing warns that expected unit economics may not materialize, that defects or unintended AI behavior could injure workers, and that evolving robotics, AI-governance, industrial-safety, and privacy requirements could restrict deployment or increase costs. It also states that near-term commercial revenue is concentrated in Digit deployments and a limited number of customers.
- Significance: This is unusually direct counterevidence from a company seeking public investment. It indicates that the commercial case depends on unproven cost reductions, reliability, customer adoption, regulatory compliance, and concentration risk. The filing narrows optimistic claims that technical demonstrations automatically translate into profitable, safe, and broadly deployable logistics systems.

### Physical-agent safety evaluations still show residual unsafe behavior and deployment constraints

- Event date: 2026-11
- Sources: `S10`, `S8`
- Observed fact: Google DeepMind’s robotics safety release describes ASIMOV-Jailbreak, an open benchmark for prompts that disguise unsafe requests across scenes. Gemini 4 Argon reportedly achieved 99.5% jailbreak resistance, compared with 82% for the previous reference model. The release also reports that the system was evaluated using inference-time safety guidance around obstacles and nearby people. A contemporaneous report noted that the system runs on cloud servers, creating latency concerns, and was available only to robotics partners.
- Significance: A 99.5% resistance result still implies residual failures in a benchmark explicitly designed around unsafe physical actions. More importantly, cloud dependence and partner-only availability constrain deployment in environments where latency, connectivity, privacy, and fail-safe behavior matter. Stronger semantic refusal scores therefore do not by themselves establish safe, autonomous, long-horizon operation around people.

## Assumption Assessments

### PS-ROBOTICS-001: Embodied AI automates material coordination

- Proposed verdict: **mixed**
- Confidence: **high**
- Sources: `S1`, `S2`, `S3`, `S4`, `S5`, `S6`, `S7`, `S8`, `S9`, `S10`, `S11`
- Evidence: Evidence strengthens the claim that embodied AI is entering coordinated logistics and industrial trials: ROBOTERA reports a 45-humanoid China Post test, Volvo reports imitation-learning validation in a live factory, and autonomous-vehicle policy work addresses deployment infrastructure. However, the strongest performance figures are supplier-reported and unaudited. Independent verification found no completed deep audits or sustained-runtime validation across its surveyed humanoids; two of six robots failed a retail trial’s final evaluation; commercial rollout plans remain conditional; and Agility’s filing identifies unresolved reliability, unit-economics, safety, regulatory, and adoption risks. Benchmark saturation and cross-benchmark incomparability also weaken claims of general-purpose transfer.
- Real-world implication: Embodied AI is progressing from demonstrations toward bounded fleet and workplace trials, especially in logistics and manufacturing, but the evidence does not yet show that general-purpose robots coordinate a growing share of transport, maintenance, construction, or care work. Near-term adoption is more plausibly selective, supervised, and task-specific, with regulation, verification, reliability, and cost remaining major constraints.
- PostSingularity implication: A post-singularity setting can plausibly contain mature fleets coordinating material flows, but the current evidence does not justify treating that capability as an automatic or near-term consequence. The storyworld should preserve possible bottlenecks around physical reliability, maintenance, safety oversight, supply chains, and the transition from pilots to durable autonomous operations.

### PS-SPACE-001: AI and abundant energy enable sustained off-world settlement

- Proposed verdict: **insufficient-evidence**
- Confidence: **high**
- Sources: None
- Evidence: The supplied evidence concerns humanoid robotics, autonomous road-vehicle governance, robot-learning benchmarks, and robotics export controls. It provides no audited evidence on launch cost, orbital station duration, closed-loop life support, in-space manufacturing, autonomous space missions, or human-health limits in off-world habitats.
- Real-world implication: No directional update is warranted on whether AI and abundant energy will make sustained orbital or off-world settlement practical. The assumption remains unassessed against the supplied evidence.
- PostSingularity implication: The post-singularity setting may retain this assumption as an open possibility, but the supplied record does not establish settlement feasibility, timing, or the degree to which AI and energy abundance overcome biological, life-support, transportation, and economic constraints.

### PS-AI-003: AI influence drives stronger provenance and audit systems

- Proposed verdict: **insufficient-evidence**
- Confidence: **high**
- Sources: `S6`, `S9`, `S10`
- Evidence: The supplied evidence includes robotics safety benchmarks, export controls, autonomous-vehicle regulatory coordination, and corporate risk disclosures, but it does not report AI transparency standards, content-provenance adoption, model-audit uptake, verification rituals, or AI-specific regulatory disclosure rules. Robotics verification gaps show a broader demand for independent validation, but they do not establish the claimed societal response to AI influence.
- Real-world implication: No directional update is warranted on whether societies are broadly adopting provenance, audit trails, or graduated oversight in response to AI influence. The evidence supports the existence of governance and verification concerns in adjacent robotics contexts, not the full assumption.
- PostSingularity implication: A post-singularity society could plausibly rely on strong provenance and audit institutions, but the supplied evidence does not determine whether such systems become widespread, effective, ritualized, or resistant to opaque high-impact AI.

### PS-NEURO-001: High-bandwidth neural interfaces connect people and AI

- Proposed verdict: **insufficient-evidence**
- Confidence: **high**
- Sources: None
- Evidence: No supplied source addresses brain-computer-interface channel count, bidirectional neural implants, long-term implant safety, decoded speech or affect, tissue response, or neural privacy tradeoffs. Robotics and AI safety evidence does not provide a valid proxy for high-bandwidth neural communication.
- Real-world implication: No directional update is warranted on the feasibility or timing of safe, rich two-way communication between nervous systems and AI.
- PostSingularity implication: The assumption remains available as a possible post-singularity development, but the supplied evidence does not justify claims about sensory or emotional exchange, durable bandwidth, safety, or social adoption.

### PS-AI-001: Recursive AI progress can create a societal discontinuity

- Proposed verdict: **insufficient-evidence**
- Confidence: **high**
- Sources: None
- Evidence: The supplied evidence contains no direct measurements of AI research automation, recursive self-improvement, frontier capability acceleration, or institutional adaptation speed. Robotics progress and model-training efficiency are not sufficient evidence that recursive AI improvement will create a societal discontinuity.
- Real-world implication: No directional update is warranted on whether recursive or tightly coupled AI development will advance rapidly enough to make existing institutions and expectations lose relevance. The assumption remains unassessed against the supplied evidence.
- PostSingularity implication: The assumption can remain a foundational scenario possibility, but the record does not establish a discontinuity mechanism, rate, threshold, or institutional failure mode. Any post-singularity treatment should distinguish this unresolved premise from demonstrated evidence.

## Canon Implementation Plan

### `worldbible/technologies/robotics.md` -> Summary

- Priority: **medium**
- Recommendation: **revise**
- Evidence relationship: **qualifies**
- Assumptions: `PS-ROBOTICS-001`
- Sources: `S1`, `S2`, `S5`, `S6`, `S7`, `S8`, `S9`
- Why this location: The evidence supports bounded fleet and workplace trials, but it does not establish mature general-purpose autonomy. Supplier-reported throughput, training results, and aggregate task counts remain limited by absent independent audits, short trial durations, benchmark-comparability problems, per-unit failures, and unresolved commercial economics.
- Proposed change: Add a qualification after the existing summary stating that embodied robotics has entered supervised logistics and manufacturing trials, including coordinated fleets and imitation-learning workflows, but reported performance remains task-specific and unevenly verified. Explicitly distinguish supplier-reported throughput or accuracy, aggregate fleet task counts, and training-efficiency claims from independently validated sustained operation, cross-embodiment transfer, long-horizon reliability, and cost competitiveness.
- Implementation steps:
  1. Insert the qualification at the end of the existing "Summary" section so it frames the current claims before the existing functional details.
  2. Name the China Post and Volvo examples as trials or validation activities rather than confirmed production deployment.
  3. State that HoloMotion’s reported training efficiency does not by itself establish physical-robot transfer or general-purpose capability.
  4. Retain the existing claims about adaptive robots and human collaboration, but ensure the new language marks mature autonomous coordination as a storyworld capability rather than a directly demonstrated present-day baseline.
  5. Review the resulting wording against the "Cultural Effects" and "Philosophical Tensions" sections to avoid duplicating or contradicting reliability and oversight implications.
- Dependencies or conflicts:
  - The existing summary presents adaptive robots as capable of sensing emotional and ecological context; the new qualification should not imply that the supplied evidence independently validates those specific capabilities.
  - The China Post announcement reports a test rather than confirmed production deployment, and its throughput and accuracy figures are supplier-reported without sustained-runtime, intervention, maintenance, or cost data.
  - The Volvo account concerns training and validation for a future pilot, not completed factory deployment.
  - The verification baseline covers a selected cohort and measures evidence quality rather than robot capability itself; its findings should not be phrased as proof that no independent audits exist anywhere.

### `worldbible/technologies/robotics.md` -> Cultural Effects

- Priority: **medium**
- Recommendation: **revise**
- Evidence relationship: **qualifies**
- Assumptions: `PS-ROBOTICS-001`
- Sources: `S3`, `S6`, `S8`, `S9`, `S10`, `S11`
- Why this location: Robotics adoption is accompanied by institutional constraints that materially shape culture and deployment: export licensing, safety and liability exposure, weak independent verification, short-trial failures, and uncertainty over unit economics. These pressures qualify any implication that fleet coordination automatically produces broad social replacement of human labor.
- Proposed change: Add a subsection or paragraph under "Cultural Effects" describing verification and governance as part of everyday robotics adoption. Include independent-performance auditing, per-unit failure visibility, safety and liability review, deployment-cost scrutiny, and export-control compliance as social and institutional practices. Specify that China’s controls cover selected legged-robot hardware, software, and technologies and require licensing rather than constituting a blanket ban; also note that benchmarked safety resistance does not equal complete mechanical safety or reliable long-horizon autonomy.
- Implementation steps:
  1. Place the new paragraph after the existing cultural-effects material and before the next existing section.
  2. Describe the six-robot retail trial as evidence that aggregate fleet task counts can conceal individual evaluation failures, without asserting an unreported cause.
  3. Add the December 29, 2026 effective date for China’s controls and frame their immediate significance as preparation and compliance planning rather than already-measured deployment reduction.
  4. Mention that safety benchmarks and corporate risk disclosures increase scrutiny but do not establish complete physical safety, low-latency operation, or safe operation around people.
  5. Cross-reference the existing "Philosophical Tensions" section for debates about autonomy, liability, and human oversight if that section already addresses those themes.
  6. Review terminology against "Trust Fabrics" and "AI Trust" so verification language remains compatible with the repository’s established oversight concepts.
- Dependencies or conflicts:
  - The export-control announcement is not a blanket export ban, and the supplied evidence does not quantify license denials, shipment reductions, price changes, or deployment effects.
  - The AGIBOT report is company-reported and does not specify why two of six robots failed final evaluation.
  - The ASIMOV-Jailbreak result is a benchmark of semantic safety behavior, not a comprehensive measure of mechanical safety, injury risk, latency, or long-horizon autonomy.
  - Agility Robotics’ filing identifies possible risks and limited commercialization experience but does not prove that every identified risk will materialize.
  - The existing worldbuilding may portray mature post-singularity oversight as more effective than current evidence supports; the added language should frame these constraints as transition-era precedent unless the story timeline intentionally carries them forward.

### `worldbible/technologies/drone-logistics.md` -> Cultural Effects

- Priority: **low**
- Recommendation: **revise**
- Evidence relationship: **extends**
- Assumptions: `PS-ROBOTICS-001`
- Sources: `S1`, `S3`, `S4`, `S11`
- Why this location: The evidence extends the logistics model beyond autonomous fleet coordination by showing that deployment depends on facility integration, cross-border approval, strategic export controls, and compliance infrastructure. These developments are relevant to the existing claim that drone logistics enables rapid and equitable distribution, but they do not invalidate the established worldbuilding.
- Proposed change: Add a qualification explaining that automated logistics networks operate within regulatory and supply-chain boundaries: cross-border autonomous transport requires harmonized approval and safety frameworks, while advanced robotic components and coordination technologies may require export licenses. Preserve the existing claims about rapid response and equitable distribution, but note that access and routing can become uneven where approvals, controlled components, or interoperability requirements constrain deployment.
- Implementation steps:
  1. Insert the qualification at the end of the existing "Cultural Effects" section, after the listed social responses to drone corridors and traditional courier rituals.
  2. Keep the new material focused on logistics consequences rather than replacing the existing drone-network description with humanoid-robot content.
  3. Reference the 22-country autonomous-vehicle testbed as a governance signal, making clear that participation in a declaration does not establish commercial operation in every country.
  4. Use the China controls as an example of supply-chain and licensing friction, without claiming measured reductions in shipments or deployment counts.
  5. Review the "Function" section for consistency between globally coordinated routing and the newly acknowledged regional approval or component constraints.
- Dependencies or conflicts:
  - The Council document concerns automated road vehicles broadly, not humanoid or dexterous robots specifically; its relevance here is infrastructure and governance rather than direct evidence of drone performance.
  - The existing summary states that drone logistics networks coordinate movement across the globe; the added qualification should explain conditional access without removing that canon claim.
  - The evidence does not establish actual export-control effects on prices, delivery schedules, research collaboration, or deployment counts.
  - Any later chronology must reconcile the December 29, 2026 effective date of China’s controls with the timing of mature global logistics access.

### Nearby Canon Used for Context

- [`worldbible/technologies/robotics.md`](../../worldbible/technologies/robotics.md) — declared canon source for PS-ROBOTICS-001
- [`worldbible/technologies/drone-logistics.md`](../../worldbible/technologies/drone-logistics.md) — declared canon source for PS-ROBOTICS-001
- [`worldbible/technologies/aerospace-systems.md`](../../worldbible/technologies/aerospace-systems.md) — declared canon source for PS-SPACE-001
- [`worldbible/technologies/trust-fabrics.md`](../../worldbible/technologies/trust-fabrics.md) — declared canon source for PS-AI-003
- [`philosophy/ai-trust.md`](../../philosophy/ai-trust.md) — declared canon source for PS-AI-003
- [`worldbible/technologies/neural-links.md`](../../worldbible/technologies/neural-links.md) — declared canon source for PS-NEURO-001
- [`worldbible/singularity-event.md`](../../worldbible/singularity-event.md) — declared canon source for PS-AI-001
- [`worldbible/timeline.md`](../../worldbible/timeline.md) — declared canon source for PS-AI-001
- [`worldbible/technologies/index.md`](../../worldbible/technologies/index.md) — content: and, drone, logistics, robotics; robotics directory preference
- [`locations/analog-haven.md`](../../locations/analog-haven.md) — content: and, embodied; robotics directory preference
- [`locations/orbital-sanctuary.md`](../../locations/orbital-sanctuary.md) — content: and, logistics; robotics directory preference
- [`worldbible/technologies/ai-agents.md`](../../worldbible/technologies/ai-agents.md) — content: and, learning; robotics directory preference

## Uncertainties

- The China Post throughput and accuracy figures are supplier-reported, with no independent audit, sustained-runtime data, intervention rate, maintenance cost, labor comparison, or cost-per-parcel evidence.
- The causes of the two AGIBOT trial failures are unspecified, so their implications for perception, manipulation, navigation, hardware, software, or operator procedures cannot be separated.
- No independently replicated physical benchmark in the supplied window demonstrates reliable transfer to arbitrary objects, unseen layouts, and long-horizon work in live logistics facilities.
- The robotics verification baseline covers a selected cohort and measures evidence quality rather than capability itself; zero audits in that cohort does not prove that no independent audits exist elsewhere.
- The HoloMotion training-efficiency report lacks sufficient independent evaluation of physical transfer, embodiment robustness, task success, and generalization.
- Export-control effects on shipment volumes, license outcomes, prices, research collaboration, and deployment counts are not quantified.
- The supplied evidence does not address off-world settlement, provenance systems, neural interfaces, or recursive AI progress directly.
- No prior ledger state was supplied, so changes relative to a previous assessment cannot be independently measured.
- ROBOTERA reports a 45-humanoid China Post trial with throughput of approximately 1,200 parcels per hour and operational accuracy above 90%, while the independent verification baseline reports zero completed deep audits, zero physical performance replications, zero audited claims, and zero validated sustained-runtime protocols across its surveyed humanoid models. These claims are not necessarily mutually exclusive, but the supplier-reported metrics are not independently validated.
- The China Post and Volvo announcements describe active testing or training in operational facilities, while the evidence does not establish production deployment, sustained uptime, intervention rates, maintenance burden, or cost competitiveness.
- The AGIBOT trial reports 1,730 collective tasks completed by six robots, but two of six robots failed final evaluation. Aggregate fleet task counts therefore do not establish uniform per-robot reliability or general-purpose capability.
- The reported potential deployment of up to 1,000 Apollo robots is conditional on future testing and agreed performance metrics, whereas the evidence packet distinguishes this from a firm order or completed commercial deployment.
- The HoloMotion repository reports a lower-compute training recipe, but the surfaced material does not establish comparable task success, robustness across embodiments, or transfer to physical hardware.
- Google DeepMind reports 99.5% jailbreak resistance for Gemini 4 Argon, while the same result implies residual benchmark failures and does not establish complete mechanical safety, low-latency operation, or safe long-horizon deployment around people.
- China’s export-control announcement is a primary regulatory source defining controls and licensing requirements; the Associated Press source adds national-security framing and potential scaling risk, but neither source provides measured effects on shipments, prices, licenses, or deployment counts.
- The claim that the China Post trial constitutes confirmed production deployment or commercial operation was excluded.
- The claim that supplier-reported China Post throughput and accuracy figures are independently audited was excluded.
- The claim that the Volvo robots completed a 2027 production pilot within the priority window was excluded.
- The claim that the Volvo imitation-learning result establishes transfer across workers, parts, fixtures, or shifts was excluded.
- The claim that China’s export controls constitute a blanket export ban was excluded.
- The claim that the export controls had already caused quantified reductions in shipments, research collaboration, licensing outcomes, component prices, robot prices, delivery schedules, or deployment counts was excluded.
- The claim that participation in the 22-country autonomous-vehicle declaration establishes commercial autonomous operation in all 22 countries was excluded.
- The claim that HoloMotion-1.5’s reported training efficiency establishes physical-robot deployment, embodiment transfer, robustness, or superior task performance was excluded.
- The claim that zero audits in the Why Humanoid? cohort proves that no independent audits exist anywhere was excluded.
- The claim that benchmark saturation proves robot learning has stopped improving was excluded.
- The claim that 1,730 AGIBOT collective tasks demonstrate reliable general-purpose operation was excluded.
- The claim that the two AGIBOT failures can be attributed to a specific technical cause was excluded because the report does not specify the causes.
- The claim that the GXO-Apptronik memorandum represents a firm order or completed commercial-scale deployment of 1,000 robots was excluded.
- The claim that planned Boston Dynamics Atlas testing or planned German power-grid experience occurred within the priority window was excluded.
- The claim that Agility Robotics’ risk disclosures prove that the identified risks will materialize was excluded.
- The claim that a 99.5% ASIMOV-Jailbreak resistance result establishes complete mechanical safety, absence of unsafe behavior, low-latency operation, or safe long-horizon autonomy around people was excluded.
- The claim that export controls have already demonstrated a decline in international robotics deployment was excluded.
- The claim that the surfaced evidence demonstrates general-purpose robot operation in unstructured construction, maintenance, healthcare, domestic, or care environments was excluded.
- PS-SPACE-001 was assessed as insufficient-evidence. The supplied sources address humanoid robotics, autonomous road-vehicle governance, robot-learning benchmarks, and export controls, but none provide direct evidence on launch cost, orbital settlement, closed-loop life support, in-space manufacturing, autonomous space missions, or human-health limits. No edit is warranted in worldbible/technologies/aerospace-systems.md or locations/orbital-sanctuary.md.
- PS-AI-003 was assessed as insufficient-evidence. Sources S6, S9, and S10 support the existence of verification, safety, and governance concerns in adjacent robotics contexts, but they do not establish widespread AI provenance systems, model-audit adoption, disclosure rules, or ritualized oversight. No edit is warranted in worldbible/technologies/trust-fabrics.md or philosophy/ai-trust.md.
- PS-NEURO-001 was assessed as insufficient-evidence. The supplied record contains no evidence on neural-interface bandwidth, bidirectional implants, decoded speech or affect, long-term tissue safety, or neural privacy. No edit is warranted in worldbible/technologies/neural-links.md.
- PS-AI-001 was assessed as insufficient-evidence. Robotics progress and the HoloMotion training-efficiency report do not directly measure AI research automation, recursive self-improvement, frontier capability acceleration, or institutional adaptation speed. No edit is warranted in worldbible/singularity-event.md or worldbible/timeline.md.
- worldbible/technologies/index.md does not require an edit because the assessed evidence changes qualification and governance context for existing robotics and logistics entries, not the technology-file inventory or navigation structure.
- The evidence does not justify adding a new technology, location, character, cycle, or metadata record. In particular, the China Post activity, Volvo activity, AGIBOT trial, and prospective 2027 pilots are not sufficient grounds for treating current demonstrations as established canon entities or completed deployments.

## Watchlist

- Independent audits of humanoid fleet throughput, uptime, intervention frequency, payload performance, maintenance burden, and cost per productive hour.
- Long-duration deployments in logistics, manufacturing, construction, maintenance, healthcare, and care environments, including per-unit failure rates rather than aggregate task counts.
- Whether conditional 2027 humanoid pilots become completed deployments with publicly reported performance and economics.
- Replication of HoloMotion and related robot-learning results on physical hardware, unseen layouts, arbitrary objects, and cross-embodiment tasks.
- Implementation and measurable effects of China’s legged-robot export controls after the December 29, 2026 effective date.
- Launch cost, closed-loop life-support reliability, crew-health outcomes, autonomous mission performance, and in-space manufacturing milestones.
- Adoption of AI provenance standards, model-audit requirements, disclosure rules, and independent verification practices.
- Neural-interface bandwidth, bidirectional control, long-term implant safety, decoded speech or affect, and privacy safeguards.
- AI research automation, capability-evaluation trends, evidence of recursive improvement, and the speed of institutional adaptation.

## Sources

- `S1` [ROBOTERA Puts 45 Humanoid Robots into Large-Scale Fleet Operations at China Post](https://www.prnewswire.com/news-releases/robotera-puts-45-humanoid-robots-into-large-scale-fleet-operations-at-china-post-302951216.html) — ROBOTERA via PR Newswire; 2026-11-26; official-release; URL supplied in structured research output. Primary supplier announcement describing the named China Post site, fleet size, task scope, throughput claims, and accuracy claim.
- `S2` [Volvo Cars trains Hexagon Robotics’ humanoids for manufacturing](https://www.volvocars.com/uk/media/press-releases/5B712552CE36E240/) — Volvo Cars; 2026-11-26; official-release; URL supplied in structured research output. First-party account of the Ghent trial, the AEON robot, the imitation-learning method, and the initial industrial task.
- `S3` [Ministry of Commerce and General Administration of Customs Announcement No. 63 of 2026](https://fec.mofcom.gov.cn/article/ggfw/zcfg/zcfgdwmy/zcfgdwmyxx/202612/9697.html) — Ministry of Commerce of the People’s Republic of China and General Administration of Customs; 2026-11-30; regulatory; URL supplied in structured research output. Primary regulatory text defining controlled legged-robot hardware, software, technology categories, licensing requirements, and effective date.
- `S4` [Accelerating harmonised deployment of autonomous vehicles across Europe](https://data.consilium.europa.eu/doc/document/ST-16395-2026-REV-1/en/pdf) — Council of the European Union; 2026-11-27; regulatory; URL supplied in structured research output. Official policy document describing the 22-country cross-border testbed effort and the approval, safety, and service-regulation barriers to autonomous transport.
- `S5` [HoloMotion: A Foundation Model for Whole-Body Humanoid Control](https://github.com/HorizonRobotics/HoloMotion) — Horizon Robotics; 2026-11-30; official-release; URL supplied in structured research output. First-party repository update reporting the HoloMotion-1.5 model size, training-data scale, compute requirement, and intended humanoid-control use.
- `S6` [Verification coverage baseline: November 2026](https://whyhumanoid.com/reports/verification/) — Why Humanoid?; 2026-11-27; reputable-secondary; URL supplied in structured research output. Documents the lack of independent physical testing, complete operational audits, sustained-runtime validation, and third-party corroboration across a sample of humanoid models.
- `S7` [How Much Has Embodied AI Progressed? A Meta-Analysis on Robot Manipulation Benchmarks vs. VLA, WAM, and LLM Agents](https://arxiv.org/abs/2611.37509) — arXiv; 2026-11-27; primary-research; URL supplied in structured research output. Provides quantitative evidence on benchmark saturation, narrow score ranges, cross-benchmark comparability, and the gap between standardized tests and open-ended manipulation.
- `S8` [Humanoids on Probation](https://www.hannovermesse.de/en/news/humanoids-on-probation) — Hannover Messe; 2026-11-27; reputable-secondary; URL supplied in structured research output. Reports the six-robot Shanghai convenience-store trial, aggregate task count, failure of two robots during final evaluation, conditional deployment ceilings, future pilots, and practical deployment constraints.
- `S9` [Agility Robotics, Inc. Form S-1/A registration statement](https://www.sec.gov/Archives/edgar/data/2074973/000121390026120832/ea0312345-s1a1_agility.htm) — U.S. Securities and Exchange Commission; 2026-11-10; regulatory; URL supplied in structured research output. Provides first-party public-company disclosures on limited commercialization experience, uncertain unit economics, safety and liability exposure, regulatory barriers, customer concentration, and supply-chain dependence.
- `S10` [Gemini Robotics 2.5: Accelerating Physical Intelligence](https://deepmind.google/blog/gemini-robotics-2-5-accelerates-real-world-physical-intelligence/) — Google DeepMind; unknown; official-release; URL supplied in structured research output. Primary source for the ASIMOV-Jailbreak benchmark and reported safety-resistance results.
- `S11` [What to know as China tightens export controls on advanced robots, citing national security](https://apnews.com/article/5c50feae62b29f1343907cf921716242) — Associated Press; 2026-12-01; reputable-secondary; URL supplied in structured research output. Documents the national-security framing of advanced robotics export controls and the resulting international scaling and supply-chain risk.

## Human Review Checklist

- [ ] Open every source and verify the cited claim and date.
- [ ] Confirm demonstrations are not described as deployments.
- [ ] Check for contradictory evidence and missing primary sources.
- [ ] Accept, revise, or reject each proposed assumption verdict.
- [ ] Verify every target file and heading still exists.
- [ ] Accept, revise, or reject each proposed repository edit.
- [ ] Move accepted changes through the normal contribution workflow.

```json
{
  "id": "research_2026-12-03_general-purpose-robotics-dexterity-robot-learnin",
  "type": "research_brief",
  "name": "Robotics Evidence Review: Fleet Trials, Dexterity, Learning, and Logistics Constraints",
  "tags": [
    "research",
    "pending-review",
    "robotics"
  ],
  "introduced_in_cycle": 0,
  "related_characters": [],
  "impact": [
    "assumption tracking",
    "canon review"
  ],
  "tracked_assumptions": [
    "PS-ROBOTICS-001",
    "PS-SPACE-001",
    "PS-AI-003",
    "PS-NEURO-001",
    "PS-AI-001"
  ],
  "generated_by": "postsingularity-research",
  "mock": false
}
```
