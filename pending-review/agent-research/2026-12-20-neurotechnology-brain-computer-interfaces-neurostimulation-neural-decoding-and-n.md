# Neurotechnology Evidence Review: Incremental BCI Progress, Persistent Deployment Barriers, and Emerging Neuro-rights Governance
Tags: [research], [pending-review], [neurotechnology]

> **Status:** Non-canonical research draft pending human review.
> **Mode:** LIVE web research
> **Generated:** 2026-12-20
> **Model:** CrewAI/gpt-5.6-luna

## Research Question

brain-computer interfaces, neurostimulation, neural decoding, and neuro-rights

## Executive Summary

The December 13–20, 2026 evidence adds modest progress toward neural-interface communication but no decisive capability break. Paradromics reported FDA authorization to broaden an investigational speech-BCI study and company-reported synthesized speech, text messaging, and phone calls for its first participant; separate preprints reported improved benchmark speech-intention decoding and efficient EEG inference. These signals are offset by early-stage clinical cohorts, unresolved long-term stability and cross-user generalization, electromyographic contamination, inconsistent benefits from larger EEG models, and a reported performance-related pause in another implant trial. Governance evidence more strongly supports concern about inferred mental states, mental privacy, consent, accountability, and specialized oversight than it supports reliable affect decoding or engineered subjective experience. PS-NEURO-001 is therefore mixed, PS-NEURO-002 is strengthened mainly on its governance dimension, and PS-AI-003, PS-SPACE-001, and PS-SOCIAL-002 remain insufficiently evidenced. Recommended canon action is limited to qualifying the Neural Links and Bliss Divergence files; the assumption registry and canon remain unchanged.

## Research Scope

- Lane: `neurotechnology`
- Research window: 2026-12-13 through 2026-12-20
- Tracked assumptions: `PS-NEURO-001`, `PS-NEURO-002`, `PS-AI-003`, `PS-SPACE-001`, `PS-SOCIAL-002`

## Observed Developments

### Paradromics broadens eligibility for its Connexus implantable speech-BCI study

- Event date: 2026-12-17
- Sources: `S1`
- Observed fact: On December 17, 2026, Paradromics announced that the U.S. Food and Drug Administration approved a protocol amendment for the Connect-One Early Feasibility Study. The amendment removed the requirement that participants be wheelchair dependent, removed the requirement for a diagnosis of tetraplegia or tetraparesis, and refocused speech impairment assessment on the ability to communicate intelligibly in conversation. Paradromics said the first participant had demonstrated synthesized speech, text messaging, and phone calls using the investigational implant.
- Significance: This expands the target population for implantable speech BCIs beyond people with both severe mobility and communication impairments. It is relevant to the prediction that neural interfaces will become higher-bandwidth communication systems, but the development is still a regulatory and recruitment milestone rather than evidence of broad clinical efficacy or long-term safety. The FDA protocol amendment is not an FDA marketing approval; the device remains investigational and limited to clinical-study use. The company did not publish a peer-reviewed dataset, enrollment total, decoding accuracy, durability result, or controlled comparison. The reported capabilities are company-reported participant outcomes.

### A neural-decoding framework separates recording limits from decoder performance

- Event date: 2026-12-15
- Sources: `S2`
- Observed fact: A preprint submitted on December 15, 2026, introduced an information-budget framework for neural decoding. The framework models information losses from neural activity through recording, instrument noise, unrelated brain and body activity, decoder performance, training data, and differences between people. It uses simulations for EEG, ECoG, and intracortical recordings and provides a Python implementation intended to estimate an upper performance ceiling and the recording time required for a target accuracy.
- Significance: This is a methodological signal against treating decoder accuracy as a direct measure of how much mental information a device captures. It matters for evaluating claims about neural bandwidth, comparing invasive and non-invasive interfaces, and designing more defensible evidence standards for neural-data governance. The work is a single-author arXiv preprint, its headline results are simulation-based rather than measurements from a clinical BCI cohort, and it does not demonstrate a new clinical capability or increase measured human communication bandwidth.

### Speech-planning-focused EEG training improves zero-shot intention-decoding performance in a preprint study

- Event date: 2026-12-14
- Sources: `S3`
- Observed fact: A preprint submitted on December 14, 2026, evaluated EEG speech-intention decoding under conditions where inference data differ from training data. The authors jointly trained models on overt and imagined speech and restricted analysis to an early 0.1–0.5-second post-cue planning window. Across five EEG decoder architectures, joint overt-and-imagined training improved zero-shot decoding over imagined-only training, while focusing on the speech-planning phase produced additional gains across the tested architectures.
- Significance: The result targets a central barrier to practical speech BCIs: distribution shift between controlled calibration and real-world use. If replicated, planning-phase representations could reduce calibration dependence and improve transfer across speech conditions, but the study does not establish reliable open-vocabulary communication in patients. The study is an arXiv preprint without peer review, and the supplied evidence does not establish participant count, dataset scale, absolute accuracy, word-error rate, or real-time communication rate. Zero-shot benchmark improvements do not establish durable patient communication or semantic-level decoding.

### Neuromorphic hardware reduces reported latency and energy for EEG emotion classification

- Event date: 2026-12-16
- Sources: `S4`
- Observed fact: A paper from Beijing Institute of Technology described an asynchronous neuromorphic architecture for wearable EEG emotion recognition. On a Xilinx Zynq-7020 platform, the reported system performed one inference in approximately 18 microseconds and 2.66 microjoules at 148 milliwatts. The authors reported 96.85% accuracy on the SEED emotion dataset and evaluation on four additional public datasets. The system used a dynamic adaptive spiking neural network and event-driven hardware, with approximately 35% of neurons firing on average.
- Significance: Lower-power edge inference could make continuous neurotechnology more feasible in wearable devices and could support local rather than cloud-based processing of sensitive neural signals. The emotion-recognition use case is relevant to claims about decoded affect and engineered mental states, although the result is computational rather than a demonstration of reliable real-world emotional-state inference. Reported latency and energy cover the inference step, not complete sensing, acquisition, preprocessing, wireless communication, or continuous operation. Public-dataset labels may not correspond to reliable underlying emotional states, and high benchmark accuracy does not establish cross-person robustness, consent safeguards, or resistance to manipulation. The publication date surfaced in the search evidence requires confirmation from the primary article metadata.

### The closest neuro-rights signal in the search window is a policy-gap assessment published before the window

- Event date: 2026-12-04
- Sources: `S5`, `S6`, `S15`
- Observed fact: On December 4, 2026, a UNESCO-hosted contribution from Fundación Encuentros del Futuro described Chile’s neurorights bill as being in a second constitutional review. It argued that the 2021 version does not adequately address AI-derived inferences of cognitive and emotional states, indirect data from consumer neurodevices, minors, neuromarketing, or the need for a specialized supervisory authority. The contribution called for broader definitions of neural data, regulation of AI-based inference, preventive governance, and periodic review mechanisms.
- Significance: This is an important governance signal for the prediction that neural decoding and closed-loop neurotechnology will create questions about mental privacy, autonomy, consent, and behavioral influence. It shows that policy debate is moving from protection of raw neural recordings toward protection of inferred mental states. However, it falls nine days before the stated priority window and is not evidence that the proposed reforms were enacted. It is an external contributor’s policy and foresight piece hosted by UNESCO, not a legislative record or enacted law; no primary Chilean congressional document showing the exact status or text of the bill was surfaced. No new enforceable neuro-rights rule, court decision, or regulatory action during December 13–20, 2026 was identified.

### A major implantable BCI developer reportedly paused a second-generation trial after performance problems

- Event date: 2026-11-12
- Sources: `S7`
- Observed fact: On November 12, 2026, WIRED reported that Synchron had paused clinical trials of its second-generation brain implant after the device failed to perform as expected in initial study participants. The report characterized the pause as a setback for a company developing implantable systems intended to translate brain signals into commands for digital devices.
- Significance: This is direct counterevidence against treating expansion from first-in-human demonstrations to reliable, scalable products as an engineering formality. A performance-related trial pause suggests that device-generation changes, chronic operation, or real-world usability can invalidate optimistic assumptions even after earlier feasibility work. It narrows PS-NEURO-001 by showing that higher-bandwidth communication depends not only on decoding algorithms but also on stable hardware and reproducible clinical performance. The event falls outside the priority window and is reported secondary coverage; the specific failures, affected participants, stopping criteria, and corrective actions were not documented in the source.

### Clinical-trial records still describe implantable BCIs as small feasibility studies rather than established communication infrastructure

- Event date: 2026-11-01
- Sources: `S8`, `S9`
- Observed fact: The ClinicalTrials.gov record for Neuralink’s UAE-PRIME study describes a feasibility study of the N1 implant and R1 surgical robot, with an estimated enrollment of 10 participants, a primary completion estimate of November 2026, and study completion estimated for November 2027. The listed purpose is initial clinical safety and functionality for control of external devices in people with severe motor impairment.
- Significance: The trial structure is evidence of an early-stage translational program, not broad clinical deployment. Small, open-label feasibility cohorts cannot by themselves establish population-level reliability, multi-year implant durability, safety across diverse users, or rich two-way communication with AI. This constrains PS-NEURO-001 and weakens claims that isolated participant demonstrations represent a mature communication platform. The record gives planned enrollment and timelines, not final enrollment, adverse-event rates, decoder performance, or communication throughput, and sponsor-provided records may lag operational changes.

### Recent neural-decoding literature identifies long-term stability and cross-user generalization as unresolved deployment barriers

- Event date: unknown
- Sources: `S10`
- Observed fact: A 2026 review of clinically scalable neural decoding states that clinical deployment remains constrained by the need for stable and generalizable decoding under long-term real-world conditions. It identifies biological responses to implantation, tissue encapsulation, micromotion, changing electrode characteristics, evolving neural representations, decoder drift, heterogeneous users, and resource-constrained implant hardware as interacting barriers. The review also states that supervised neural decoders frequently fail to generalize beyond the distributions on which they were trained.
- Significance: This evidence directly challenges the assumption that increasing channel count or model sophistication will automatically produce durable bandwidth gains. The limiting factor may be the continued validity of the neural representation and decoder after implantation, across users, contexts, and time. This is a central falsifier for PS-NEURO-001: even if short-term decoding improves, chronic drift and adaptation costs may prevent safe, reliable, high-bandwidth operation. The source is a review rather than a new longitudinal clinical dataset, and the publication date is not independently confirmed in the retrieved material.

### EEG speech decoding remains vulnerable to electromyographic contamination and narrow, subject-specific evaluation

- Event date: 2026-10-30
- Sources: `S11`
- Observed fact: A study published October 30, 2026, investigated whether EEG speech-decoding performance during overt speech reflects genuine neural activity or residual electromyographic artifacts. The authors state that their framework uses a fixed, small vocabulary and requires subject-specific training; expanding the vocabulary or user population requires retraining. They identify robust generalization across users and vocabularies, as well as naturalistic conditions, as unresolved challenges.
- Significance: This narrows optimistic interpretations of non-invasive speech BCIs and benchmark accuracy. If overt-speech results can be contaminated by muscle activity, and covert-speech systems remain fixed-vocabulary and user-specific, then apparent decoding performance may not translate into silent, open-vocabulary communication. This is counterevidence against broad claims of neural-to-language decoding and mind-reading capability. The study predates the priority window and does not provide a complete real-world communication trial.

### Large EEG foundation models do not consistently outperform a small convolutional baseline on speech tasks

- Event date: 2026-07-29
- Sources: `S12`, `S13`
- Observed fact: A 2026 benchmark compared two EEG foundation models with established convolutional baselines for overt and imagined speech decoding using two EEG corpora. The authors reported that large-scale EEG pretraining produced no consistent advantage over a 16,000-parameter convolutional neural network on the evaluated speech tasks.
- Significance: This is counterevidence to simple scaling narratives in neural decoding. More pretraining data and larger foundation-model architectures did not reliably transfer to speech decoding, suggesting that task-specific signal structure, limited and noisy training data, distribution shift, and evaluation design may matter more than model size. It weakens the expectation that general-purpose neural foundation models will rapidly unlock open-vocabulary or high-bandwidth speech communication. The study is an arXiv preprint outside the priority window, covers two corpora, and demonstrates no clinical participants or long-term home deployment.

### High benchmark accuracy in EEG emotion recognition does not establish reliable affect decoding or mental-state control

- Event date: 2026-12-16
- Sources: `S4`, `S14`
- Observed fact: A 2026 neuromorphic EEG paper reported very low inference latency and energy use, together with 96.85% accuracy on the SEED emotion dataset and evaluations on additional public datasets. However, the system was evaluated on public datasets rather than prospective real-world deployment, and the benchmark labels represent experimental emotion categories rather than a validated, continuously observable measure of an individual’s underlying emotional state. The reported inference cost excludes sensing, signal acquisition, preprocessing, communications, and full-system operation.
- Significance: The result supports efficient edge computation but provides weak evidence for the stronger claim that neurotechnology can reliably decode or engineer mood, reward, or immersive affective states. It separates hardware efficiency from semantic validity: a fast classifier can still fail to measure the intended mental state outside a curated dataset. This materially narrows PS-NEURO-002 and the affect-decoding component of PS-NEURO-001. The result concerns classification, not causal stimulation or reliable closed-loop control, and its metadata and exact event date require confirmation from the publisher’s canonical record.

### FDA requirements and device-specific hazards remain substantial barriers to clinical scale

- Event date: unknown
- Sources: `S9`, `S16`, `S17`
- Observed fact: FDA guidance for implanted BCIs calls for nonclinical testing and clinical-study considerations for investigational devices intended to restore motor or sensory capabilities. FDA materials also identify risks for active implantable neurological devices, including implantation and stimulation-related adverse effects, imaging and electromagnetic-interference risks, usability failures, biocompatibility concerns, and the need for device-specific safety and effectiveness evidence. FDA states that most neurological devices fall into Class II or Class III risk categories rather than the lowest-risk category.
- Significance: This is a regulatory and safety constraint on claims of rapid commercialization. The pathway requires evidence beyond a successful demonstration: biocompatibility, human factors, chronic safety, effectiveness, and risk mitigation must be documented for a specific device and indication. These obligations make broad deployment of high-bandwidth implants, closed-loop stimulation, or consumer-facing neural interfaces materially slower and more expensive than laboratory demonstrations imply. The cited guidance is not a new regulatory action during the priority window and does not determine the outcome of any specific company’s review.

## Assumption Assessments

### PS-NEURO-001: High-bandwidth neural interfaces connect people and AI

- Proposed verdict: **mixed**
- Confidence: **high**
- Sources: `S1`, `S3`, `S7`, `S8`, `S9`, `S10`, `S11`, `S12`, `S13`, `S14`, `S16`, `S17`
- Evidence: Evidence shows incremental progress toward higher-bandwidth neural communication: Paradromics reported FDA authorization to broaden an investigational speech-BCI study and company-reported synthesized speech, text messaging, and phone calls for its first participant (S1). Speech-planning EEG methods also improved benchmark zero-shot intention decoding (S3). However, the evidence remains limited to early feasibility, company-reported results, simulations, preprints, and benchmark studies. Clinical feasibility cohorts remain small (S8, S9), long-term stability and cross-user generalization remain unresolved (S10), overt-speech decoding can be affected by electromyographic contamination and narrow subject-specific evaluation (S11), and larger models have not consistently improved EEG speech decoding (S12, S13). A reported performance-related trial pause provides additional counterevidence to straightforward scaling (S7). No evidence demonstrates safe, durable, rich two-way communication between nervous systems and AI, including sensory or emotional information.
- Real-world implication: Neural interfaces are progressing from laboratory demonstrations toward investigational communication tools, but current evidence does not justify treating them as mature, durable, high-bandwidth infrastructure. Safety, chronic performance, calibration burden, generalization, artifact separation, and regulatory validation remain material barriers.
- PostSingularity implication: A post-singularity setting could plausibly support the claimed interfaces if it resolves tissue response, decoder drift, privacy, and verification problems, but the present evidence supports a conditional capability rather than an established trajectory. Storyworld systems should distinguish early speech-command links from genuinely rich bidirectional neural-AI communication.

### PS-NEURO-002: Engineered mental states become a governance problem

- Proposed verdict: **strengthened**
- Confidence: **medium**
- Sources: `S4`, `S5`, `S6`, `S14`, `S15`
- Evidence: The evidence strengthens the governance component of the claim. UNESCO materials and the Chile policy-gap assessment identify mental privacy, inferred emotional and cognitive states, consumer neurodevices, vulnerable groups, AI-mediated inference, consent, accountability, and specialized oversight as emerging governance concerns (S5, S6, S15). Efficient EEG emotion-classification hardware indicates that low-power continuous neurotechnology may become more feasible (S4), but the reported benchmark accuracy does not establish reliable affect decoding, causal stimulation, or control of mood, reward, or immersive experience (S4, S14). Thus, the social and policy problem is better supported than the technical premise of reliable engineered mental states.
- Real-world implication: Neurodata governance is already expanding beyond protection of raw recordings toward protection against inferred mental states and behavioral influence. Reliable consumer-scale mood or experience control is not demonstrated, so the immediate implication is policy preparation and rights debate rather than confirmed widespread dependency or participation effects.
- PostSingularity implication: If post-singularity systems make mental-state inference and closed-loop intervention reliable, consent, autonomy, dependency, inequality, and the meaning of voluntary participation would become central governance questions. Current evidence supports including these conflicts in the setting, while avoiding the assumption that robust mental-state control already exists.

### PS-AI-003: AI influence drives stronger provenance and audit systems

- Proposed verdict: **insufficient-evidence**
- Confidence: **low**
- Sources: None
- Evidence: The supplied evidence does not materially address AI provenance systems, content authentication, model audit adoption, verification rituals, or graduated oversight for general-purpose AI. FDA, neurotechnology, and neural-decoding sources provide regulatory and traceability context for medical devices, but they do not establish that broader AI influence is driving stronger provenance and audit systems.
- Real-world implication: No directional conclusion can be drawn from this evidence about adoption or effectiveness of AI provenance and audit systems. The assumption requires separate evidence on transparency standards, content provenance deployment, model audits, and regulatory disclosure rules.
- PostSingularity implication: A post-singularity society may require extensive provenance and audit infrastructure, but the supplied packet does not establish the direction, timing, or social acceptance of that development. This remains an open worldbuilding assumption rather than an evidence-backed change.

### PS-SPACE-001: AI and abundant energy enable sustained off-world settlement

- Proposed verdict: **insufficient-evidence**
- Confidence: **low**
- Sources: None
- Evidence: None of the supplied sources address launch cost, propulsion, orbital station duration, closed-loop life support, in-space manufacturing, autonomous mission operations, or sustained off-world settlement. Neural-device regulatory and clinical evidence cannot substantiate this space-settlement prediction.
- Real-world implication: There is no evidentiary basis in this packet for assessing whether AI and abundant energy will enable practical long-duration orbital or off-world communities. The assumption remains unassessed pending aerospace and life-support evidence.
- PostSingularity implication: The claimed settlement trajectory could be compatible with a post-singularity setting, but no supplied evidence constrains its feasibility, timescale, or failure modes. Any implication for the storyworld would currently be speculative.

### PS-SOCIAL-002: Analog practices persist as a counterweight to integration

- Proposed verdict: **insufficient-evidence**
- Confidence: **low**
- Sources: None
- Evidence: The packet contains no substantive evidence on device-free spaces, right-to-disconnect policies, analog-media growth, low-technology communities, or intergenerational cultural resistance to pervasive integration. The quality notes explicitly identify analog resistance as a separate sociocultural research gap.
- Real-world implication: The supplied evidence cannot determine whether analog practices are persisting, expanding, or disappearing. No directional update is warranted.
- PostSingularity implication: Analog and low-tech practices remain a plausible counterweight in a post-singularity society, but their prevalence, motivations, and political significance are unsupported by this packet. They should remain an open assumption rather than a settled forecast.

## Canon Implementation Plan

### `worldbible/technologies/neural-links.md` -> Summary

- Priority: **medium**
- Recommendation: **revise**
- Evidence relationship: **qualifies**
- Assumptions: `PS-NEURO-001`
- Sources: `S1`, `S3`, `S7`, `S8`, `S9`, `S10`, `S11`, `S12`, `S13`, `S14`, `S16`, `S17`
- Why this location: The evidence supports incremental progress toward neural communication, including an expanded investigational speech-BCI study and improved benchmark intention decoding, but it does not establish mature, durable, high-bandwidth, bidirectional neural-AI communication. Clinical feasibility, chronic stability, cross-user generalization, artifact separation, regulatory validation, and device safety remain unresolved.
- Proposed change: Add a qualification to the Summary stating that current neural-link analogues are conditional and uneven: early systems may support speech, text, or device commands in investigational or calibrated settings, while reliable long-term communication, sensory or emotional exchange, open-vocabulary decoding, and bidirectional neural-AI interaction require solutions for decoder drift, tissue response, cross-user generalization, signal contamination, safety, and regulatory approval. Do not describe the cited developments as marketing approval, broad clinical deployment, or independent proof of the full capabilities already listed.
- Implementation steps:
  1. Insert the qualification after the existing description of direct nervous-system communication and before the capability list, using the Summary heading as the edit anchor.
  2. Retain the existing fictional capabilities, but distinguish established in-world capability from the narrower, conditional development path suggested by contemporary evidence.
  3. Cross-reference the qualification with the existing Function and Philosophical Tensions sections if those sections make claims about safety, emotional regulation, or identity and memory changes.
  4. Have a canon reviewer reconcile whether the storyworld’s post-singularity breakthroughs are intended to have solved the real-world barriers identified here; if so, state the fictional resolution rather than implying that present-day evidence already demonstrates it.
- Dependencies or conflicts:
  - The current Summary calls neural links safe and deeply personalized and permits identity, memory-weight, sensory, and emotional-state changes; the supplied evidence does not validate those capabilities in present-day systems.
  - The Paradromics announcement is a company-reported investigational milestone, not FDA marketing approval or independent clinical efficacy evidence.
  - The revised qualification must not collapse the storyworld’s post-singularity technology into current clinical BCI capability.
  - Any change to claims about emotional regulation, memory, or identity should be reconciled with the existing Philosophical Tensions and Story Use sections.

### `philosophy/bliss-divergence.md` -> Philosophical Tensions

- Priority: **medium**
- Recommendation: **debate**
- Evidence relationship: **qualifies**
- Assumptions: `PS-NEURO-002`
- Sources: `S4`, `S5`, `S6`, `S14`, `S15`
- Why this location: The evidence strengthens the governance premise surrounding inferred mental states, consumer neurodevices, consent, mental privacy, accountability, and specialized oversight. It also shows that efficient EEG inference may become easier to deploy, while benchmark emotion classification does not establish reliable affect decoding, causal stimulation, or control of mood, reward, or immersive experience.
- Proposed change: Add a philosophical tension that separates the social reality of neurodata governance from the technical reliability of bliss engineering: communities may regulate inferred emotions, cognitive states, and behavioral influence before systems can accurately measure or control subjective experience. Add debates over whether inferred mental states deserve protection equivalent to recorded neural data, how consent applies to continuous consumer neurodevices and AI-mediated intervention, and whether efficient edge processing reduces privacy risk or merely makes surveillance and manipulation more scalable.
- Implementation steps:
  1. Insert the new tension under the Philosophical Tensions heading after the existing question about whether society should limit bliss.
  2. Preserve the existing claims about perpetual AI-mediated joy and Emotional Integrity Contracts, but clarify that the setting’s governance disputes include uncertain or contestable inferences rather than only accurate mood measurement.
  3. Add terminology consistent with the supplied evidence: inferred mental states, mental privacy, consumer neurodevices, consent, accountability, vulnerable groups, and specialized oversight.
  4. Review the Function section’s description of regulated bliss exits and Memory Threads so that Emotional Integrity Contracts can address both direct intervention and uncertain AI-generated inferences.
  5. Consider adding a corresponding story hook under Story Use only if the narrative needs a conflict involving disputed affect readings or unauthorized inference; no additional hook is required by the evidence alone.
- Dependencies or conflicts:
  - The existing Summary presents safe neural immersion and perpetual joy as established capabilities; the evidence supports governance concerns more strongly than reliable real-world affect control.
  - The existing Function section states that bliss exits are regulated through Emotional Integrity Contracts and community review; the proposed tension should explain what happens when an AI infers emotional or cognitive states incorrectly.
  - S4 reports benchmark emotion classification and efficient inference, but S14 and the audited limitations warn that dataset labels do not establish validated underlying emotional states or causal control.
  - S5, S6, and S15 provide policy and normative context rather than evidence that enforceable neuro-rights law was enacted during the priority window.

### Nearby Canon Used for Context

- [`worldbible/technologies/neural-links.md`](../../worldbible/technologies/neural-links.md) — declared canon source for PS-NEURO-001
- [`philosophy/bliss-divergence.md`](../../philosophy/bliss-divergence.md) — declared canon source for PS-NEURO-002
- [`worldbible/technologies/trust-fabrics.md`](../../worldbible/technologies/trust-fabrics.md) — declared canon source for PS-AI-003
- [`philosophy/ai-trust.md`](../../philosophy/ai-trust.md) — declared canon source for PS-AI-003
- [`worldbible/technologies/aerospace-systems.md`](../../worldbible/technologies/aerospace-systems.md) — declared canon source for PS-SPACE-001
- [`worldbible/timeline.md`](../../worldbible/timeline.md) — declared canon source for PS-SOCIAL-002
- [`worldbible/technologies/ai-agents.md`](../../worldbible/technologies/ai-agents.md) — content: and, interfaces, neural; neurotechnology directory preference
- [`worldbible/technologies/communication-channels.md`](../../worldbible/technologies/communication-channels.md) — content: and, neural, sensory; neurotechnology directory preference
- [`worldbible/technologies/index.md`](../../worldbible/technologies/index.md) — content: and, emotion, neural; neurotechnology directory preference
- [`philosophy/index.md`](../../philosophy/index.md) — content: and, neural; neurotechnology directory preference
- [`worldbible/technologies/privacy-drift.md`](../../worldbible/technologies/privacy-drift.md) — content: and, neural; neurotechnology directory preference
- [`worldbible/technologies/robotics.md`](../../worldbible/technologies/robotics.md) — content: and, interfaces; neurotechnology directory preference

## Uncertainties

- Sources were deduplicated by underlying evidence and URL. The duplicate neuromorphic EEG finding was consolidated under S4; the duplicate UNESCO Chile policy finding was consolidated under S5; the duplicate UNESCO recommendation was consolidated under S6; the duplicate FDA implanted-BCI guidance was consolidated under S9; and duplicate versions of the clinically scalable neural-decoding review and EEG speech-decoding study were consolidated under S10 and S11 respectively.
- The two URLs for the Chile neurorights contribution were treated as duplicate evidence and only the first supplied URL was retained. The two URLs for the clinically scalable neural-decoding review were treated as duplicate versions and only the accessible full-text URL was retained. The metadata/supplementary URL for the EEG speech-decoding study was treated as duplicate evidence and omitted.
- The December 4, 2026 Chile policy contribution, the November 12, 2026 Synchron report, the November 1, 2026 Neuralink trial timeline, the October 30, 2026 EEG speech study, and the July 29, 2026 EEG foundation-model benchmark fall outside the December 13–20, 2026 priority window; they are retained as contextual or counterevidence rather than in-window developments.
- The review source published date is unknown in the supplied evidence, so its development event_date is recorded as unknown rather than retaining the unsupported 2026-09-01 date. The FDA regulatory development is also recorded as unknown because the cited documents predate the priority window and the December 20 date is not a source-publication or regulatory-action date.
- ClinicalTrials.gov records are sponsor-provided and may lag operational changes. The UAE-PRIME record documents a planned feasibility study, not final enrollment, adverse-event rates, decoder performance, communication throughput, or deployment.
- The Paradromics, Synchron, ClinicalTrials.gov, UNESCO-hosted, and FDA materials differ in evidentiary status. Company announcements and sponsor-provided registry records are not equivalent to independent peer-reviewed clinical evidence; UNESCO recommendations are standards or normative guidance, not enacted law.
- The arXiv studies are preprints without established peer review in the supplied evidence. Simulation results, benchmark results, and inference-cost measurements do not demonstrate clinical deployment, durable communication, long-term implant safety, real-world affect decoding, or causal mental-state control.
- The reported neuromorphic paper publication date and exact metadata require confirmation from the publisher’s canonical record, as stated in the supplied limitations.
- No primary FDA regulatory record, ClinicalTrials.gov amendment record, or publicly accessible FDA decision document was surfaced for the Paradromics protocol change.
- No peer-reviewed human study published between December 13 and December 20, 2026 was found that demonstrated durable, high-bandwidth, bidirectional communication between an implanted BCI and an AI system.
- No controlled, multi-year dataset was found that quantified tissue response, electrode failure, decoder drift, explantation, or sustained bandwidth for current commercial implantable BCIs.
- No independent head-to-head benchmark was found comparing implantable BCI systems on clinically meaningful communication rate, error rate, calibration burden, adverse events, and performance after months or years of home use.
- No primary evidence was found showing that EEG or wearable affect-decoding systems generalize across cultures, users, sessions, mental-health conditions, or adversarial settings.
- The search did not identify robust cost-of-goods, surgical workforce, explantation, maintenance, cybersecurity, insurance-reimbursement, or supply-chain data sufficient to estimate the scalability of implanted BCIs or closed-loop neurostimulation.
- Evidence for analog resistance, device-free spaces, right-to-disconnect policy, or low-technology communities was not materially developed in the neurotechnology-specific search and remains a separate sociocultural research gap.
- Paradromics reports that FDA approved a protocol amendment and that its first participant demonstrated synthesized speech, text messaging, and phone calls, but no primary FDA decision document, ClinicalTrials.gov amendment record, peer-reviewed dataset, enrollment total, decoding accuracy, durability result, or controlled comparison was surfaced. The claim is therefore company-reported and should not be treated as independent clinical efficacy evidence.
- The Paradromics announcement describes expanded eligibility and reported participant capabilities, while the Synchron report describes a performance-related pause in a second-generation implant trial. These are not mutually exclusive system-level results, but together they contradict any generalized inference that progress from feasibility demonstrations to reliable scalable deployment is straightforward.
- Benchmark and preprint findings report improved or high decoding performance, while the cited generalization, electromyographic contamination, model-scaling, and clinical feasibility evidence identifies unresolved failures across users, vocabularies, sessions, hardware generations, and long-term operation. Benchmark accuracy therefore cannot be equated with durable open-vocabulary communication or mind-reading capability.
- The neuromorphic EEG paper reports 96.85% emotion-classification accuracy and low inference cost, while the counterevidence states that public-dataset emotion labels and inference-only measurements do not establish reliable affect decoding, causal stimulation, or mental-state control in naturalistic conditions.
- The UNESCO-hosted Chile contribution describes policy attention and a bill in second constitutional review, while the UNESCO recommendation is normative rather than directly enforceable and no evidence was found that a new neuro-rights statute, court decision, or regulator-issued rule entered into force during December 13–20, 2026.
- Any claim that the Paradromics FDA protocol amendment was an FDA marketing approval or evidence of broad clinical efficacy, long-term safety, durable bandwidth, or independent validation is excluded.
- Any claim that the reported first-participant speech, text-messaging, and phone-call capabilities establish broad deployment, open-vocabulary communication, high-bandwidth bidirectional communication, or reliable communication with an AI system is excluded.
- Any claim that the December 14, 2026 EEG preprint establishes reliable open-vocabulary communication, semantic-level decoding, durable patient communication, or a clinical implanted interface is excluded.
- Any claim that the information-budget framework demonstrates a new clinical capability or increases measured human communication bandwidth is excluded.
- Any claim that the neuromorphic EEG result demonstrates reliable real-world emotional-state inference, causal stimulation, mood or reward control, immersive affective experience, or continuous wearable operation is excluded.
- Any claim that benchmark emotion labels are validated measurements of an individual’s underlying emotional state across users, sessions, cultures, or uncontrolled environments is excluded.
- Any claim that the November 12, 2026 Synchron trial pause establishes permanent failure of Synchron’s technology or the entire company’s product pipeline is excluded.
- Any claim that the Neuralink UAE-PRIME feasibility record establishes broad clinical deployment, population-level reliability, multi-year implant durability, safety across diverse users, rich two-way communication with AI, or final study outcomes is excluded.
- Any claim that the 2026 neural-decoding review quantifies the failure rate of a specific commercial system or proves that every implant design will experience the identified limitations is excluded.
- Any claim that EEG speech-decoding performance is universally artifact-driven is excluded; the supplied study does not support that broader statement.
- Any claim that larger EEG foundation models can never improve speech decoding is excluded; the benchmark only reports no consistent advantage in the evaluated corpora and tasks.
- Any claim that Chile enacted new neuro-rights protections during December 13–20, 2026, that the neurorights bill was enacted, or that UNESCO’s recommendation is universally or directly enforceable law is excluded.
- Any claim that the supplied policy materials establish a new enforceable right over inferred neural data, a court-enforced neuro-rights remedy, or a regulator-issued rule during the priority window is excluded.
- Any claim that FDA guidance itself represents a new December 13–20, 2026 regulatory action or determines the outcome of any specific company’s review is excluded.
- Any forecast that neural interfaces will become durable, high-bandwidth communication systems, that reliable mental-state control will be achieved, or that enforceable neuro-rights will be adopted, unless separately supported by evidence not present in these packets is excluded.
- PS-AI-003 is assessed as insufficient-evidence. The supplied sources do not materially address AI provenance systems, content authentication, general-purpose model audits, verification rituals, or graduated oversight, so no edit is warranted in worldbible/technologies/trust-fabrics.md or philosophy/ai-trust.md.
- PS-SPACE-001 is assessed as insufficient-evidence. The supplied packet contains no evidence about launch costs, propulsion, life support, in-space manufacturing, autonomous mission operations, or sustained habitation, so worldbible/technologies/aerospace-systems.md remains unchanged.
- PS-SOCIAL-002 is assessed as insufficient-evidence. The packet does not establish trends involving device-free spaces, right-to-disconnect policies, analog media, low-technology communities, or intergenerational resistance, so worldbible/timeline.md remains unchanged.
- No timeline edit is proposed for PS-NEURO-001 or PS-NEURO-002 because the evidence describes early-stage studies, contextual regulatory material, preprints, and benchmark results rather than a confirmed historical turning point in the post-singularity chronology.
- No index edit is proposed because the reviewed evidence does not introduce a new technology or philosophy document; the proposed changes belong within the already declared canon files.

## Watchlist

- Independent peer-reviewed results from Paradromics, Neuralink, Synchron, or other implantable-BCI programs, including enrollment, adverse events, communication rate, calibration burden, and multi-year durability.
- Clinical evidence of bidirectional stimulation and sensing, especially sensory or affective feedback, rather than one-way command decoding.
- Longitudinal measurements of tissue response, electrode failure, decoder drift, explantation, and performance across users and home environments.
- Open-vocabulary and naturalistic speech-BCI evaluations that separate neural signals from electromyographic contamination.
- Prospective, cross-user validation of EEG affect decoding and evidence of safe, consented closed-loop mood or reward modulation.
- Enacted neuro-rights legislation, court decisions, regulator actions, and rules covering inferred mental states and consumer neurodevices.
- AI provenance standards, audit requirements, watermarking or content-authentication adoption, and evidence of real-world compliance.
- Launch-cost trends, closed-loop life-support demonstrations, in-space manufacturing, autonomous mission performance, and human-health outcomes for sustained off-world habitation.
- Device-free-space growth, right-to-disconnect measures, analog-media usage, and durable low-technology communities.

## Sources

- `S1` [Paradromics Receives FDA Approval to Remove Wheelchair Dependency Requirement for Connexus Brain-Computer Interface Clinical Study](https://paradromics.com/news/paradromics-receives-fda-approval-to-remove-wheelchair-dependency-requirement-for-connexus-brain-computer-interface-clinical-study/) — Paradromics; 2026-12-17; official-release; URL supplied in structured research output. Primary company announcement describing the FDA-approved protocol amendment, revised eligibility criteria, clinical sites, and reported first-participant capabilities.
- `S2` [An information budget for neural decoding](https://arxiv.org/abs/2612.25541) — arXiv; 2026-12-15; primary-research; URL supplied in structured research output. Primary preprint presenting the proposed information-budget framework, simulation scope, assumptions, and software implementation.
- `S3` [Enhancing Zero-Shot Intention Decoding by Focusing on the Speech Planning Phase](https://arxiv.org/abs/2612.21563) — arXiv; 2026-12-14; primary-research; URL supplied in structured research output. Primary preprint describing the speech-planning representation, overt-plus-imagined speech training design, and reported cross-architecture improvements.
- `S4` [An asynchronous neuromorphic architecture for wearable EEG emotion recognition](https://doi.org/10.1093/nsr/nwag673) — National Science Review / Oxford Academic; 2026-12-16; primary-research; URL supplied in structured research output. Primary research article describing the neuromorphic EEG emotion-recognition architecture and its reported hardware, latency, energy, and accuracy results.
- `S5` [Chile: Fundación Encuentros del Futuro — Neurorights Bill Proyecta 2050](https://www.unesco.org/en/articles/chile-fundacion-encuentros-del-futuro-0) — UNESCO-hosted Global Anticipatory Policy Coalition contribution; 2026-12-04; reputable-secondary; URL supplied in structured research output. Documents the reported status of Chile’s neurorights bill and identifies governance gaps involving inferred mental states, consumer neurodevices, vulnerable groups, and AI-mediated neurotechnology.
- `S6` [Recommendation on the Ethics of Neurotechnology](https://www.unesco.org/en/legal-affairs/recommendation-ethics-neurotechnology) — UNESCO; 2025-11-12; standard; URL supplied in structured research output. Provides the relevant international normative context on mental privacy, consent, traceability, accountability, closed-loop stimulation, and the ethical scope of neurotechnology.
- `S7` [Synchron Pauses Trials of Its Brain Implant Due to Performance Issues](https://www.wired.com/story/synchron-pauses-trials-of-its-brain-implant-due-to-performance-issues/) — WIRED; 2026-11-12; reputable-secondary; URL supplied in structured research output. Reports a clinical-development pause attributed to unexpected performance problems in a second-generation implantable BCI.
- `S8` [Study Details: NCT06992596 — UAE-PRIME](https://clinicaltrials.gov/study/NCT06992596?rank=2&term=Neuralink&viewType=Table) — ClinicalTrials.gov; 2025-06-05; regulatory; URL supplied in structured research output. Primary trial registry record documenting the feasibility-study design, estimated enrollment, endpoints, and projected completion dates for an implantable BCI.
- `S9` [Implanted Brain-Computer Interface Devices for Patients with Paralysis or Amputation: Non-clinical Testing and Clinical Considerations](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/implanted-brain-computer-interface-bci-devices-patients-paralysis-or-amputation-non-clinical-testing) — U.S. Food and Drug Administration; 2021-05-20; regulatory; URL supplied in structured research output. Explains that implanted BCIs require staged nonclinical, feasibility, and pivotal clinical evaluation before market access.
- `S10` [Generalizable Neural Decoding for Clinically Scalable Brain-Computer Interfaces](https://pmc.ncbi.nlm.nih.gov/articles/PMC13694694/) — National Library of Medicine; unknown; reputable-secondary; URL supplied in structured research output. Accessible full-text version emphasizing that supervised neural decoders often fail to generalize beyond their training distributions and that transfer claims require task-specific validation.
- `S11` [Delineating Neural Contributions to Electroencephalogram-Based Speech Decoding](https://iopscience.iop.org/article/10.1088/1741-2552/aeb68d) — Journal of Neural Engineering / IOP Publishing; 2026-10-30; primary-research; URL supplied in structured research output. Primary study examining neural versus electromyographic contributions to EEG speech decoding and documenting fixed-vocabulary and subject-specific limitations.
- `S12` [Does EEG Foundation Models Transfer to Speech? A Benchmark on Overt and Imagined Speech Decoding](https://arxiv.org/abs/2607.27268) — arXiv; 2026-07-29; primary-research; URL supplied in structured research output. Primary benchmark evidence that large EEG foundation models did not consistently outperform a small CNN baseline on evaluated speech-decoding tasks.
- `S13` [Do Speech BCIs Need Larger Models? Rethinking Neural Decoding Beyond Scaling](https://arxiv.org/abs/2610.23175) — arXiv; 2026-10-16; primary-research; URL supplied in structured research output. Discusses the limited and expensive training data available for speech BCIs and questions whether model scaling alone provides reliable benefits.
- `S14` [Imagined Speech Brain–Computer Interface: A Task-Oriented Review of Neural Decoding](https://www.mdpi.com/1424-8220/26/10/3212) — Sensors / MDPI; unknown; reputable-secondary; URL supplied in structured research output. Reviews low signal-to-noise ratio, subject dependence, closed-set evaluation, and the gap between classification accuracy and real-world communication utility in non-invasive neural decoding.
- `S15` [Neurodata Governance: International Instruments, Domestic Legal Frameworks, Emerging Regulatory Trends](https://www.oecd.org/en/publications/neurodata-governance_0ba61a20-en/full-report/component-5.html?trk=article-ssr-frontend-pulse_little-text-block) — OECD; unknown; reputable-secondary; URL supplied in structured research output. Summarizes unresolved questions about whether neurodata should receive special-category protection and the risks of opaque or discriminatory inference of emotions, intentions, and cognitive patterns.
- `S16` [Regulatory Overview for Neurological Devices](https://www.fda.gov/medical-devices/neurological-devices/regulatory-overview-neurological-devices) — U.S. Food and Drug Administration; unknown; regulatory; URL supplied in structured research output. Describes device classification, regulatory pathways, and risks associated with active implantable neurological devices, including stimulation, imaging, interference, and usability hazards.
- `S17` [Standards and Guidances for Neurological Devices](https://www.fda.gov/medical-devices/neurological-devices/standards-and-guidances-neurological-devices) — U.S. Food and Drug Administration; unknown; regulatory; URL supplied in structured research output. Documents the role of recognized standards, biocompatibility evaluation, and additional device-specific guidance in demonstrating neurological-device safety and effectiveness.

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
  "id": "research_2026-12-20_brain-computer-interfaces-neurostimulation-neura",
  "type": "research_brief",
  "name": "Neurotechnology Evidence Review: Incremental BCI Progress, Persistent Deployment Barriers, and Emerging Neuro-rights Governance",
  "tags": [
    "research",
    "pending-review",
    "neurotechnology"
  ],
  "introduced_in_cycle": 0,
  "related_characters": [],
  "impact": [
    "assumption tracking",
    "canon review"
  ],
  "tracked_assumptions": [
    "PS-NEURO-001",
    "PS-NEURO-002",
    "PS-AI-003",
    "PS-SPACE-001",
    "PS-SOCIAL-002"
  ],
  "generated_by": "postsingularity-research",
  "mock": false
}
```
