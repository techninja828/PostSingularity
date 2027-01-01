# AI Governance, Provenance, Collective Intelligence, and Public Legitimacy: Formalization Without Provenance or Legitimacy Guarantees
Tags: [research], [pending-review], [governance]

> **Status:** Non-canonical research draft pending human review.
> **Mode:** LIVE web research
> **Generated:** 2027-01-01
> **Model:** CrewAI/gpt-5.6-luna

## Research Question

AI governance, collective intelligence, provenance, regulation, and public legitimacy

## Executive Summary

During 2026-12-25 through 2027-01-01, the evidence shows a material expansion of formal AI disclosure, incident-reporting, specialized enforcement, and machine-readable marking obligations, especially through New York and EU measures. It does not show that these systems already deliver complete provenance, independent verification, reliable detection, or measurable public legitimacy. Watermark and deepfake-detector failures, incomplete algorithmic registries, security incidents, industry resistance to broad public disclosure, and research on AI-mediated deliberation qualify the strongest assumptions. PS-AI-003 is mixed: formal governance is strengthening while technical and institutional reliability remain unresolved. PS-GOV-001 is weakened: AI-assisted, sector-specific consultation may be useful, but procedural similarity and synthesis efficiency do not establish participant ownership or legitimacy. PS-NEURO-001, PS-NEURO-002, and PS-SPACE-001 remain insufficient-evidence. The recommended canon changes are conservative qualifications to Trust Fabrics, AI Trust, and Governance Systems; the assumption registry and canon remain unchanged pending human review.

## Research Scope

- Lane: `governance`
- Research window: 2026-12-25 through 2027-01-01
- Tracked assumptions: `PS-AI-003`, `PS-GOV-001`, `PS-NEURO-002`, `PS-NEURO-001`, `PS-SPACE-001`

## Observed Developments

### New York’s RAISE Act takes effect, creating a state-level frontier-AI disclosure and incident-reporting regime

- Event date: 2027-01-01
- Sources: `S1`, `S2`, `S3`
- Observed fact: New York’s Responsible Artificial Intelligence Safety and Education (RAISE) Act became effective on January 1, 2027. Official New York sources describe requirements for large AI developers to publicly disclose safety measures and rapidly report security and safety incidents. The state’s implementation apparatus includes the DIGIT Office and Attorney General enforcement capacity.
- Significance: This is a material shift from voluntary AI-safety commitments toward legally enforceable disclosure and incident-reporting duties for large frontier-model developers. It directly supports the signal that influential AI systems will require inspectable governance, documented safeguards, and escalation mechanisms. It also creates an institutional test of whether state-level transparency rules can generate public legitimacy without a unified federal framework.

### New York establishes a specialized AI enforcement unit before the RAISE Act’s effective date

- Event date: 2026-12-25 through 2027-01-01; operational preparation announced 2026-11-17
- Sources: `S2`
- Observed fact: New York’s Attorney General announced the AI Safety, Standards, Enforcement, and Transparency (ASSET) Unit on November 17, 2026. The unit is intended to oversee AI-related public safety, privacy, cybersecurity, consumer-protection, and transparency issues, and to enforce the RAISE Act when it takes effect on January 1, 2027.
- Significance: The development is evidence of governance capacity being built around AI rules, rather than regulation existing only on paper. The unit’s remit combines technical expertise, investigations, policy development, and enforcement, which is a concrete institutional response to the auditability and accountability problem posed by opaque or rapidly changing AI systems. It also offers an early test of whether specialized public bodies can become credible intermediaries between AI developers and affected communities.

### California’s insurance regulator uses a public survey and workshop to develop AI safeguards

- Event date: 2026-12-30
- Sources: `S4`, `S5`
- Observed fact: The California Department of Insurance launched a statewide effort to understand how insurers use AI and to collect input on transparency, fairness, privacy, human oversight, accountability, and third-party-vendor responsibility. The survey response deadline was December 30, 2026, placing the information-gathering process inside the priority window.
- Significance: This is a concrete example of issue-specific, participatory governance: the regulator is collecting operational evidence from industry while soliciting public concerns before deciding whether additional safeguards or guidance are needed. It supports the possibility that temporary or sector-specific human-AI governance processes may be more credible than generic rules when they are tied to a concrete public-risk domain. The emphasis on vendor responsibility is also relevant to provenance and audit trails across distributed AI supply chains.

### EU transparency implementation shifts from legal obligation toward interoperable marking and disclosure practice

- Event date: 2027-01-01; working groups scheduled to launch during January 2027
- Sources: `S6`
- Observed fact: The European Commission’s AI Act transparency work schedules additional implementation working groups for January 2027. These groups are intended to develop practical guidance for labelling deepfakes and public-interest text, interactive disclosure layers, an audio accessibility signal, and reproducible evaluation methods for marking and detection solutions.
- Significance: The development shows that provenance governance is moving beyond statutory language into implementation infrastructure: common labels, machine-readable marks, accessibility mechanisms, and evaluation benchmarks. This is directly relevant to the prediction that AI influence will drive verification rituals and inspectable provenance systems. The focus on reproducible benchmarking is particularly important because a legal marking requirement without reliable detection or interoperability may not produce meaningful public trust.

### EU guidance draws a boundary between AI-origin marking and full provenance history

- Event date: 2026-12-25 through 2027-01-01; guidance published 2026-11-12 and marking transition deadline 2026-12-02
- Sources: `S7`, `S8`, `S18`
- Observed fact: The European Commission’s Article 50 guidance states that providers must ensure machine-readable marking and detectability of AI-generated or manipulated content, but it does not require providers to maintain a complete provenance chain documenting content origin, every modification, or every historical assertion. The guidance recognizes cryptographic provenance and related methods as possible compliance techniques rather than universally mandatory infrastructure.
- Significance: This is a material qualification to the provenance signal. Regulation is advancing toward inspectable AI-origin indicators, but the legal baseline is weaker than end-to-end provenance. Public legitimacy may therefore depend on whether downstream platforms, auditors, publishers, and standards bodies voluntarily add richer chain-of-custody records. The distinction separates measured regulatory requirements from broader claims about authenticating the full history of digital content.

### Watermark validity degrades under distribution shift, creating a false-positive risk for high-stakes provenance decisions

- Event date: 2026-11; relevant during the priority window
- Sources: `S9`
- Observed fact: A November 2026 study reports that popular statistical watermarking schemes, including approaches associated with textGrain and SynthID, can fail to maintain their intended false-positive-rate guarantees when calibration and deployment data are not exchangeable. The study concludes that distribution shifts can cause significant rates of content to be incorrectly classified as AI-generated and recommends caution in high-stakes uses. ([arxiv](https://arxiv.org/abs/2611.41706?utm_source=openai))
- Significance: This directly narrows PS-AI-003. Legal or institutional requirements for machine-readable marking do not automatically produce reliable provenance evidence. If watermark detectors produce false accusations under ordinary distribution changes, their use in employment, education, journalism, elections, or legal disputes could reduce rather than increase public legitimacy. The finding also challenges the assumption that statistical validity established on calibration data will transfer to open-world deployment.

### Deepfake detectors do not reliably generalize across platforms and generation settings

- Event date: 2026-10-xx; relevant evidence available during the priority window
- Sources: `S10`
- Observed fact: A 2026 security and forensic evaluation of generative video platforms found that current systems can produce highly consistent facial and vocal identities, while no evaluated forensic detector consistently and reliably identified generated content across platforms and generation settings. The study describes a widening gap between synthetic-media realism and the forensic mechanisms intended to detect or control misuse. ([ittc.ku.edu](https://www.ittc.ku.edu/~bluo/pubs/lin2026acsac.pdf?utm_source=openai#page=1))
- Significance: This is counterevidence to the assumption that provenance regulation can rely on detection as a practical backstop when provider-side marking is absent, stripped, or disputed. A disclosure rule may identify compliant content, but it cannot by itself establish a dependable universal detector for noncompliant content. The result weakens claims that public verification rituals will become robust merely because standards mandate labels or detection interfaces.

### Governance implementation can lag far behind formal transparency requirements

- Event date: October 2026 review; report published during December 2026
- Sources: `S11`, `S12`
- Observed fact: The Internet Governance Forum’s 2026 implementation-gap report states that a central government had required public records of algorithmic tools since 2024, yet an October 2026 review found that only four of the fifteen systems believed to be in use appeared on the register. The report also documents cases in which assessments were voluntary or advisory and lacked independent checks. ([intgovforum.org](https://intgovforum.org/en/filedepot_download/282/32138?utm_source=openai#page=19))
- Significance: This is direct counterevidence to a strong version of PS-AI-003 and to optimistic interpretations of new audit or provenance rules. Formal disclosure duties can coexist with incomplete registries, weak reporting incentives, and no independent verification. The bottleneck is therefore not only the existence of standards but the administrative capacity, incentives, jurisdiction, and resources required to make them complete and trustworthy.

### AI-mediated deliberation can look procedurally comparable while producing different or less legitimate outcomes

- Event date: 2026-05-xx; relevant evidence available during the priority window
- Sources: `S13`
- Observed fact: A 2026 study comparing LLM-only multi-agent deliberation with human deliberation across twelve citizen-assembly topics reports that similar procedural-quality scores can mask outcome mismatches. The study identifies unresolved legitimacy costs and treats the ability of AI systems to represent or deliberate for citizens as an open design and alignment problem. ([polisim.net](https://polisim.net/assets/papers/accepted_papers/Procedural_Parity_Outcome_Mismatch_Evaluating_Human_vs_LLM_Deliberation.pdf?utm_source=openai#page=1))
- Significance: This challenges PS-GOV-001. Even if AI-assisted groups appear orderly, inclusive, or procedurally competent, those properties may not imply that participants recognize the resulting outcome as their own. A temporary human-AI decision group could therefore gain efficiency while losing authorization, contestability, or ownership—the very dimensions that make public institutions legitimate.

### AI-synthesized citizen input is not equivalent to a participant-owned collective voice

- Event date: 2026-05-xx; relevant evidence available during the priority window
- Sources: `S14`
- Observed fact: A 2026 European Parliament Research Service report states that AI-synthesized statements differ from collective voices developed by participants themselves because they remain machine-led syntheses. It warns that opaque processing can obscure the link between raw citizen input and final analysis, undermining perceived legitimacy, and concludes that current tools do not constitute a full replacement for human facilitators. ([site.unibo.it](https://site.unibo.it/hypermodelex/en/publications/2026-05-eprs-ai-policy-making.pdf/%40%40download/file/2026-05-EPRS-AI-POLICY%20MAKING.pdf?utm_source=openai#page=33))
- Significance: This narrows claims that AI can straightforwardly scale collective intelligence into more credible public governance. The central problem is not merely accuracy or aggregation efficiency; it is traceability from individual contributions to the authorized outcome. If participants cannot inspect how their statements were weighted, transformed, omitted, or synthesized, AI may increase participation volume while weakening procedural legitimacy.

### A Christmas-period theft of frontier-model code shows that safety governance remains vulnerable to ordinary security failures

- Event date: December 24–25, 2026; disclosed December 29–30, 2026
- Sources: `S15`, `S16`
- Observed fact: Google reported that an attacker used an employee credential to enter a standalone cloud testing environment on December 24–25, 2026 and steal code for Gemini 4 models. Google said it found no evidence of model tampering or user-data compromise, but the incident exposed model-development assets and required law-enforcement investigation and additional defensive measures. ([apnews.com](https://apnews.com/article/a51f30e04f8287febea1b03cefcbf938?utm_source=openai))
- Significance: The incident is counterevidence to the assumption that frontier-AI governance systems are already capable of reliably controlling high-impact model assets. It demonstrates that sophisticated safety frameworks can be undermined by credential compromise and operational security weaknesses outside the model-evaluation layer. This matters for provenance and auditability because stolen code, model artifacts, or evaluation infrastructure can be copied, modified, or redeployed outside the original developer’s accountability perimeter.

### Industry governance proposals resist broad public registries and mandatory disclosure of proprietary information

- Event date: December 2026
- Sources: `S17`
- Observed fact: TechNet’s 2027 state-policy principles recommend against requiring an AI registry and argue that participants in the AI value chain should not be forced to publicly share proprietary or security-sensitive information. The principles also recommend that transparency requirements be enforced by relevant state agencies rather than through private rights of action. ([technet.org](https://www.technet.org/wp-content/uploads/2026/12/TechNet-2027-State-Policy-Principles.pdf?utm_source=openai#page=10))
- Significance: This presents a regulatory and political constraint on PS-AI-003. Even where governments seek stronger audit trails and public transparency, industry policy positions may narrow disclosure to agency-facing or sector-specific requirements, limiting public inspectability. The result could be a governance regime in which regulators receive selected information while citizens, journalists, researchers, and affected communities cannot independently verify claims.

## Assumption Assessments

### PS-AI-003: AI influence drives stronger provenance and audit systems

- Proposed verdict: **mixed**
- Confidence: **high**
- Sources: `S1`, `S2`, `S3`, `S6`, `S7`, `S8`, `S9`, `S10`, `S11`, `S12`, `S17`, `S18`
- Evidence: Formal AI transparency, incident-reporting, specialized enforcement, and machine-readable marking requirements have materially expanded through New York and EU measures (S1, S2, S3, S6, S7, S8, S18). However, implementation evidence shows incomplete registries and weak independent verification (S11, S12), while watermarking and deepfake detection remain unreliable under distribution shifts and across platforms (S9, S10). Industry opposition to broad public registries and disclosure of proprietary information further constrains public inspectability (S17).
- Real-world implication: The evidence supports stronger formal provenance and audit obligations, but not the assumption that these systems will reliably produce complete, independently verifiable public accountability. Near-term governance is likely to combine agency-facing disclosures, sector-specific safeguards, and partial public labels with persistent enforcement, interoperability, and technical-reliability gaps.
- PostSingularity implication: A post-singularity society would likely need layered provenance, audit, and oversight institutions, but legal marking alone would be insufficient. Trust systems would require independent verification, resilient chain-of-custody records, secure model infrastructure, and mechanisms for contesting false or incomplete provenance claims.

### PS-GOV-001: Human-AI decision systems reshape public governance

- Proposed verdict: **weakened**
- Confidence: **high**
- Sources: `S4`, `S5`, `S13`, `S14`
- Evidence: California’s insurance consultation provides evidence for issue-specific and participatory AI governance (S4, S5). However, direct studies find that AI-mediated deliberation can produce outcome mismatches despite procedural similarity (S13), and that machine-led synthesis can obscure the connection between citizen input and authorized outcomes (S14). No evidence demonstrates that temporary human-AI decision groups are more credible than fixed institutions.
- Real-world implication: AI-assisted, sector-specific governance may be useful for information gathering and structured consultation, but current evidence weakens the claim that temporary human-AI groups will generally gain greater legitimacy. Efficiency or procedural order does not establish participant ownership, transparency, contestability, or public acceptance.
- PostSingularity implication: Post-singularity governance could use temporary human-AI bodies for complex or rapidly changing issues, but their legitimacy would depend on traceable input handling, human authorization, explainable synthesis, appeal rights, and demonstrated public acceptance. They should not displace fixed institutions solely because they process information more efficiently.

### PS-NEURO-002: Engineered mental states become a governance problem

- Proposed verdict: **insufficient-evidence**
- Confidence: **high**
- Sources: None
- Evidence: The supplied evidence contains no material priority-window evidence on reliable AI-mediated control of mood, reward, immersive experience, or associated collective governance effects. The packet explicitly identifies closed-loop mood control, immersive dependency, and neuro-rights policy as search-gap topics.
- Real-world implication: There is insufficient evidence to assess whether engineered mental states are becoming a broad governance problem rather than remaining primarily clinical, experimental, or platform-specific. No directional update is warranted.
- PostSingularity implication: The claim remains a plausible storyworld issue if reliable mental-state engineering emerges, but the supplied evidence does not establish its technological feasibility, scale, safety, or social consequences. Any post-singularity treatment should remain conditional rather than presented as an evidenced trajectory.

### PS-NEURO-001: High-bandwidth neural interfaces connect people and AI

- Proposed verdict: **insufficient-evidence**
- Confidence: **high**
- Sources: None
- Evidence: No supplied source provides material evidence on high-bandwidth bidirectional neural interfaces, durable sensory or emotional transmission, long-term implant safety, or sustained channel-count improvements. The packet explicitly excludes claims about high-bandwidth neural interfaces because no material priority-window evidence was found.
- Real-world implication: The evidence does not support strengthening or weakening the forecast that safe, rich neural communication with AI will eventually become practical. Current assessment should remain evidence-insufficient.
- PostSingularity implication: The assumption can function as a conditional post-singularity capability, but its safety, bandwidth, privacy, and social implications cannot be inferred from this evidence set. It should not be treated as an established technological direction.

### PS-SPACE-001: AI and abundant energy enable sustained off-world settlement

- Proposed verdict: **insufficient-evidence**
- Confidence: **high**
- Sources: None
- Evidence: The supplied evidence contains no material priority-window findings on launch economics, long-duration human health, closed-loop life support, in-space manufacturing, propulsion, or autonomous off-world settlement. The packet explicitly identifies off-world settlement as a search-gap topic.
- Real-world implication: There is insufficient evidence to determine whether autonomous systems, improved propulsion, and closed-loop infrastructure are making sustained orbital or off-world communities practically viable. No directional update is warranted.
- PostSingularity implication: The forecast remains a conditional possibility for a post-singularity setting, where autonomous operations and abundant energy could reduce current constraints. The supplied evidence does not establish that the necessary life-support, health, manufacturing, or economic thresholds have been crossed.

## Canon Implementation Plan

### `worldbible/technologies/trust-fabrics.md` -> 🔐 Verification Layers

- Priority: **medium**
- Recommendation: **revise**
- Evidence relationship: **qualifies**
- Assumptions: `PS-AI-003`
- Sources: `S1`, `S3`, `S6`, `S7`, `S8`, `S9`, `S10`, `S11`, `S12`, `S17`, `S18`
- Why this location: The evidence supports stronger disclosure, incident-reporting, and machine-readable marking obligations, but it directly limits the reliability of treating labels, watermarks, or detectors as complete and independently verified provenance. Formal requirements can coexist with incomplete registries, weak checks, distribution-shift false positives, and cross-platform detection failures.
- Proposed change: Add a qualification to the Verification Layers section stating that provenance indicators identify or disclose AI origin but do not by themselves prove creator identity, content truth, complete chain of custody, or absence of later tampering. Specify that high-stakes verification combines machine-readable marks with independent audits, resilient records, cross-platform evaluation, and a process for disputing false or incomplete labels.
- Implementation steps:
  1. Insert the qualification immediately after the existing provenance and transparency-layer descriptions under the Verification Layers heading.
  2. Retain the existing verification-layer claims, but distinguish provider-side marking from end-to-end provenance and detection from independent verification.
  3. Cross-reference the Oversight Systems section for audit, incident escalation, and dispute handling rather than presenting technical labels as self-sufficient trust mechanisms.
  4. Review terminology against the existing use of “Provenance Trails” so the new distinction does not imply that current trails are invalid or universally complete.
- Dependencies or conflicts:
  - The existing claim that every AI output carries an audit trail may conflict with the evidence that legal marking requirements do not require a complete provenance history; clarify whether the storyworld trail is stronger than the contemporary regulatory baseline.
  - The existing promise of public transparency must be reconciled with agency-facing or sector-specific disclosure regimes that may restrict proprietary or security-sensitive information.
  - False-positive and detector-failure findings should affect high-stakes verification scenes without eliminating the fictional existence of trust-fabric technology.

### `worldbible/technologies/trust-fabrics.md` -> 🛡 Oversight Systems

- Priority: **medium**
- Recommendation: **revise**
- Evidence relationship: **extends**
- Assumptions: `PS-AI-003`
- Sources: `S1`, `S2`, `S3`, `S11`, `S12`, `S15`, `S16`, `S17`
- Why this location: New York’s RAISE Act, ASSET Unit, and DIGIT Office show that AI oversight is acquiring enforceable duties and specialized institutional capacity. At the same time, implementation gaps, industry resistance to broad registries, and the theft of frontier-model code show that formal oversight remains dependent on administrative capacity, secure infrastructure, and limits on public disclosure.
- Proposed change: Add an oversight layer covering specialized public enforcement bodies, mandatory safety and incident disclosures, and secure handling of model-development assets. State that oversight can be agency-facing or sector-specific rather than universally public, and that trust fabrics require independent checks and escalation procedures because registries and developer assurances may be incomplete.
- Implementation steps:
  1. Insert the new oversight material after the existing Third-Mind Panels, Shadow Protocols, and Resonance Drift Alerts entries under Oversight Systems.
  2. Describe incident reporting and specialized enforcement as institutional complements to citizen review, not replacements for it.
  3. Add a cross-reference to Rogue AI Handling for active containment and to Verification Layers for provenance disputes.
  4. Review the terminology of “access contracts” and “Resonance Drift Alerts” against the contemporary distinction between model-behavior drift, credential compromise, and theft of development artifacts.
  5. No index or metadata change is required because the addition remains within the declared Trust Fabrics canon source and its existing governance tags.
- Dependencies or conflicts:
  - Rogue AI Handling already defines access revocation and tribunals; the proposed material must avoid making every security incident a Rogue Drift Event.
  - The Google incident involved code theft without reported model tampering or user-data compromise, so the addition must not imply that artifact theft automatically produces harmful deployment.
  - Public transparency in Trust Fabrics may conflict with the industry position favoring regulator-only disclosure of proprietary or security-sensitive information.

### `philosophy/ai-trust.md` -> Function

- Priority: **low**
- Recommendation: **revise**
- Evidence relationship: **qualifies**
- Assumptions: `PS-AI-003`
- Sources: `S1`, `S2`, `S4`, `S5`, `S11`, `S12`, `S17`
- Why this location: The file presents trust as emerging from public logs and open-thread review, while the audited evidence indicates that real governance commonly combines public labels with regulator-facing records, sector-specific safeguards, incomplete reporting, and disputed transparency. The existing cultural claim remains compatible with the evidence but should not imply that visibility alone guarantees accountability.
- Proposed change: Add a paragraph qualifying AI Trust: verification rituals depend on the scope, completeness, and independence of the records available to communities. Explain that public thread review may be supplemented by specialized regulators, confidential disclosures, vendor accountability, and appeal processes when information is proprietary, security-sensitive, missing, or technically disputed.
- Implementation steps:
  1. Place the qualification after the existing Function description under the Function heading.
  2. Cross-reference Trust Fabrics for the layered verification model and Governance Systems for human authorization and contestability.
  3. Preserve the existing claims about trust logs and open-thread gatherings, framing them as one layer of accountability rather than proof that all relevant system information is public.
  4. Check the Cultural Effects section for any later statement that agents are trusted solely because logs are visible; if present, align it with the new limitation without changing the established social practice.
- Dependencies or conflicts:
  - The Summary states that verification rituals keep power transparent; reviewers should decide whether “transparent” means publicly inspectable, regulator-auditable, or both.
  - Privacy Drift describes nuanced access control and optional visibility, which supports the proposed qualification but may conflict with any assumption that all key actions are openly replayable.
  - No evidence establishes measured changes in public trust, so the addition must not claim that these arrangements have demonstrably increased legitimacy.

### `worldbible/technologies/governance-systems.md` -> Function

- Priority: **medium**
- Recommendation: **revise**
- Evidence relationship: **challenges**
- Assumptions: `PS-GOV-001`
- Sources: `S4`, `S5`, `S13`, `S14`
- Why this location: The California insurance process supports issue-specific, participatory human-AI governance, but research finds that procedural similarity can conceal different outcomes and that machine-led synthesis can obscure how citizen input becomes an authorized decision. The current alignment-cluster model therefore needs explicit safeguards for ownership, traceability, contestability, and human authorization.
- Proposed change: Qualify the Function section so that Citizen-AI Clusters and affective weighting are not treated as inherently legitimate merely because they are orderly or efficient. Add requirements that participants can inspect how input was weighted or transformed, that a human-authorized body owns the final decision, and that affected people have appeal or contestation routes. State that temporary clusters supplement rather than automatically replace fixed institutions.
- Implementation steps:
  1. Insert the qualification after the existing Citizen-AI Clusters and Threshold Gates descriptions under Function.
  2. Retain the existing alignment-cluster and affective-weighting concepts, but identify traceable input handling, human authorization, explainable synthesis, and appeal rights as conditions of legitimacy.
  3. Add a cross-reference to AI Trust for public review rituals and to Communication Channels or Memory Threads where the repository already represents consent and decision records.
  4. Review the Story Use examples for scenes in which a cluster’s procedural success is treated as sufficient; revise only those implications that omit participant ownership or the possibility of challenge.
  5. No new file or metadata entry is required because Governance Systems is the declared canon source for PS-GOV-001.
- Dependencies or conflicts:
  - The existing statement that voting is augmented by affective weighting may conflict with the requirement that emotional clarity does not automatically confer political authorization.
  - The claim that there are no permanent councils should remain distinct from the need for fixed institutions or appeal bodies; temporary clusters can operate within a stable accountability framework.
  - The evidence does not establish that AI-mediated governance is more credible than existing institutions, so narrative outcomes should not present efficiency as measured legitimacy.

### Nearby Canon Used for Context

- [`worldbible/technologies/trust-fabrics.md`](../../worldbible/technologies/trust-fabrics.md) — declared canon source for PS-AI-003
- [`philosophy/ai-trust.md`](../../philosophy/ai-trust.md) — declared canon source for PS-AI-003
- [`worldbible/technologies/governance-systems.md`](../../worldbible/technologies/governance-systems.md) — declared canon source for PS-GOV-001
- [`philosophy/bliss-divergence.md`](../../philosophy/bliss-divergence.md) — declared canon source for PS-NEURO-002
- [`worldbible/technologies/neural-links.md`](../../worldbible/technologies/neural-links.md) — declared canon source for PS-NEURO-001
- [`worldbible/technologies/aerospace-systems.md`](../../worldbible/technologies/aerospace-systems.md) — declared canon source for PS-SPACE-001
- [`worldbible/technologies/communication-channels.md`](../../worldbible/technologies/communication-channels.md) — tags: governance; content: and, collective, consent, governance; governance directory preference
- [`worldbible/technologies/ai-agents.md`](../../worldbible/technologies/ai-agents.md) — tags: governance; content: and, audit, consent, governance; governance directory preference
- [`worldbible/technologies/privacy-drift.md`](../../worldbible/technologies/privacy-drift.md) — tags: governance; content: and, consent, governance, public; governance directory preference
- [`worldbible/technologies/emotional-feedback.md`](../../worldbible/technologies/emotional-feedback.md) — tags: governance; content: and, governance, public; governance directory preference
- [`worldbible/technologies/rogue-ai-handling.md`](../../worldbible/technologies/rogue-ai-handling.md) — tags: governance; content: and, governance, trust; governance directory preference
- [`worldbible/technologies/energy-systems.md`](../../worldbible/technologies/energy-systems.md) — tags: governance; content: and, governance; governance directory preference

## Uncertainties

- New York’s RAISE Act and ASSET Unit demonstrate formal governance capacity, but the packet provides no first reports, inspections, penalties, compliance rates, independent verification, or measured public-legitimacy outcomes.
- The California insurance process is a consultation and survey; response quality, representativeness, results, and any resulting binding policy are unknown.
- EU transparency working groups are planned implementation activity, not evidence of an adopted universal provenance standard or effective enforcement.
- Article 50 guidance supports machine-readable AI-origin marking but does not require a complete end-to-end provenance chain.
- Watermark and deepfake-detector findings cover selected methods, platforms, and evaluation settings; their generalization to all deployed systems is unresolved.
- The IGF implementation-gap evidence may reflect noncompliance, delayed publication, classification rules, or incomplete source data; the relative contribution of each is uncertain.
- The governance studies evaluate deliberation and synthesis mechanisms rather than long-duration, binding public institutions, so real-world legitimacy effects remain unmeasured.
- The Google incident is based on company-reported claims relayed by secondary sources; the full scope and downstream consequences of the code theft remain uncertain.
- No evidence measures changes in public trust, complaint rates, compliance behavior, participation, or acceptance of AI-mediated decisions.
- No material evidence was supplied for engineered mental states, high-bandwidth neural interfaces, or sustained off-world settlement.
- The evidence supports both a material increase in formal AI transparency and incident-reporting obligations and a substantial risk that implementation will remain incomplete, weakly verified, or administratively under-resourced.
- EU materials support machine-readable marking and detection obligations, while also stating that they do not require a complete end-to-end provenance chain. Any claim that the EU framework already establishes universal full-content provenance is contradicted by the cited guidance.
- The European Commission’s planned January 2027 working groups indicate implementation activity, but the watermark and deepfake-detector studies indicate that technical reliability across distribution shifts, platforms, and generation settings is not established.
- New York’s RAISE Act and ASSET Unit demonstrate formal governance capacity and organizational preparation, but the packets provide no first reports, inspections, penalties, compliance rates, or public-legitimacy outcomes.
- AI-mediated deliberation may achieve similar procedural-quality scores to human deliberation while producing different outcomes and weaker participant ownership; procedural parity therefore does not establish substantive legitimacy.
- The Google incident reporting indicates no evidence of model tampering or user-data compromise, while still documenting theft of model-development code and exposure of frontier-model assets. This is not evidence of harmful deployment or a confirmed model compromise.
- TechNet’s policy position favors agency-based enforcement and opposes broad public registries, whereas the New York and EU materials describe disclosure, transparency, or marking obligations. The industry document is a policy constraint, not evidence that enacted rules were repealed or ineffective.
- PS-NEURO-002 is assessed as insufficient-evidence. No supplied source addresses reliable AI-mediated mood or reward control, immersive dependency, or neuro-rights governance, so no repository edit is warranted. The existing The Bliss Divergence material should remain conditional rather than being strengthened by this packet.
- PS-NEURO-001 is assessed as insufficient-evidence. No supplied source provides material evidence on high-bandwidth bidirectional neural interfaces, durable sensory or emotional transmission, implant safety, or sustained channel improvements. Neural Links should not be revised on the basis of this evidence set.
- PS-SPACE-001 is assessed as insufficient-evidence. No supplied source addresses launch economics, long-duration human health, closed-loop life support, in-space manufacturing, propulsion, or autonomous off-world settlement. Aerospace Systems should remain unchanged pending relevant evidence.
- No supplied source measures public trust, complaint rates, compliance behavior, participation, or acceptance of AI-mediated decisions. The proposed AI Trust and Governance Systems changes therefore define institutional safeguards and uncertainty rather than claiming demonstrated legitimacy outcomes.
- The packet does not support a comprehensive federal U.S. AI audit or provenance regime during the stated window, so no federal-governance addition should be made to the supplied canon files.
- The California insurance consultation, EU working groups, New York enforcement bodies, and registry evidence support implementation and capacity questions, but do not establish final policy outcomes, universal standards, complete compliance, or independent verification.
- A claim that New York’s RAISE Act has already produced first reports, inspections, penalties, compliance rates, independent verification, or measurable public-trust effects is excluded.
- A claim that the ASSET Unit has completed investigations, achieved enforcement outcomes, demonstrated technical independence, or established formal participation for civil society, affected users, or independent experts is excluded.
- A claim that the California insurance survey or workshop is binding regulation, representative of the public, completed, or associated with a final policy outcome is excluded.
- A claim that the EU transparency working groups have already produced an adopted, universal, interoperable provenance standard or demonstrated effective enforcement is excluded.
- A claim that Article 50 requires a complete provenance chain documenting content origin, every modification, and every historical assertion is excluded.
- A claim that machine-readable marks or watermarks prove the identity of the creator, the truth of content, the integrity of all metadata, or the absence of later tampering is excluded.
- A claim that watermarking or deepfake detection is reliable across open-world distribution shifts, commercial platforms, transformations, adversarial manipulation, or high-stakes uses is excluded.
- A claim that formal audit, registry, or transparency requirements necessarily produce complete records, independent verification, or trustworthy public accountability is excluded.
- A claim that AI-mediated deliberation or AI synthesis has produced a binding public decision with greater legitimacy than an existing institution is excluded.
- A claim that procedural similarity between LLM-only and human deliberation establishes participant ownership, authorization, contestability, or substantive legitimacy is excluded.
- A claim that the Christmas-period Google incident involved a public release of model weights, model tampering, user-data compromise, or harmful deployment is excluded.
- A claim that TechNet’s policy principles represent all companies or legislators, establish enacted policy, or demonstrate the public-legitimacy effects of limiting registries or private enforcement is excluded.
- Claims about high-bandwidth neural interfaces, closed-loop mood control, neuro-rights regulation, off-world settlement, or other search-gap topics for which no material priority-window evidence was found are excluded.
- Claims of measurable public-legitimacy outcomes from AI transparency rules, including changes in trust, complaint rates, compliance behavior, or participation, are excluded because no such measurements were found.
- Claims that a comprehensive federal U.S. AI audit or provenance regime was enacted during December 25, 2026–January 1, 2027 are excluded because no clearly material evidence of such enactment was found.

## Watchlist

- New York RAISE Act compliance reports, inspections, enforcement actions, incident disclosures, and public assessments of the ASSET Unit.
- Whether state and EU provenance requirements produce independent verification, interoperable records, reliable detection, and meaningful remedies for false or disputed labels.
- Deployment performance of watermarking and synthetic-media detection under distribution shift, cross-platform transformation, adversarial manipulation, and high-stakes use.
- Completion and representativeness of California’s insurance AI consultation, including any binding safeguards and vendor-accountability requirements.
- Evidence from binding citizen assemblies or public decisions using AI-mediated deliberation, especially measures of participant ownership, contestability, and legitimacy.
- Implementation rates, audit quality, and independent oversight for public algorithmic-system registries.
- Security consequences of frontier-model code theft and whether developers improve credential, testing-environment, and artifact controls.
- Clinical and commercial evidence on closed-loop neurostimulation, neural-interface bandwidth, long-term implant safety, and neuro-rights regulation.
- Launch-cost trends, crewed mission duration, life-support closure rates, in-space manufacturing, and autonomous operations relevant to off-world settlement.

## Sources

- `S1` [Industry Alert: Attorney General James Urges Workers With Knowledge of Unsafe AI Development to File Whistleblower Complaints](https://ag.ny.gov/press-release/2026/industry-alert-attorney-general-james-urges-workers-knowledge-unsafe-ai) — New York State Office of the Attorney General; 2026-09-17; official-release; URL supplied in structured research output. Officially states that the RAISE Act takes effect on January 1, 2027 and requires large AI developers to disclose safety measures and report security and safety incidents.
- `S2` [Attorney General James Announces Creation of AI Safety, Standards, Enforcement, and Transparency Unit](https://ag.ny.gov/press-release/2026/attorney-general-james-announces-creation-ai-safety-standards-enforcement-and) — New York State Office of the Attorney General; 2026-11-17; official-release; URL supplied in structured research output. Documents the creation of an enforcement and technical-policy unit tasked with implementing the RAISE Act and other AI laws.
- `S3` [In Western New York, Governor Hochul Highlights First Statewide Moratorium on New Hyperscale Data Centers](https://documents.dps.ny.gov/public/Common/ViewDoc.aspx?DocRefId=%7BF0E1849F-0000-CD29-8D0E-0EF4D7525C22%7D&DocTitle=In+Western+New+York%2C+Governor+Hochul+Highlights+First+Statewide+Moratorium+on+New+Hyperscale+Data+Centers+as+Support+Continues+to+Grow) — New York State Department of Public Service; unknown; official-release; URL supplied in structured research output. Describes the state’s DIGIT Office and its planned role in regulating large frontier-AI developers, including transparency and critical-safety-incident reporting.
- `S4` [Commissioner Lara Launches Statewide Effort to Establish Consumer Safeguards for AI in Insurance](https://www.insurance.ca.gov/0400-news/0102-alerts/2026/Commissioner-Lara-statewide-AI-safety.cfm) — California Department of Insurance; 2026-11-xx; official-release; URL supplied in structured research output. Primary announcement of the AI-insurance workshop and survey, including the December 30, 2026 response deadline and governance topics.
- `S5` [Commissioner Lara Launches Statewide Effort to Establish Consumer Safeguards for AI in Insurance](https://www.insurance.ca.gov/0200-industry/0105-alert/upload/Commissioner-Lara-launches-statewide-effort-to-establish-consumer-safeguards-for-AI-in-insurance-3.pdf) — California Department of Insurance; unknown; official-release; URL supplied in structured research output. Provides additional details on the workshop, Responsible Use of Artificial Intelligence survey, human oversight, transparency, accountability, and third-party-vendor responsibility.
- `S6` [Signatory Task Forces of the Code of Practice on Transparency of AI-generated Content](https://digital-strategy.ec.europa.eu/en/policies/task-forces-code-transparency-ai-generated-content) — European Commission; 2026-11-09; official-release; URL supplied in structured research output. Officially describes the January 2027 launch of implementation working groups covering labelling, interactive disclosure, audio accessibility, sectoral practice, and evaluation benchmarks.
- `S7` [Communication from the Commission – Guidelines on the Implementation of the Transparency Obligations for Certain AI Systems under Article 50 of Regulation (EU) 2024/1689](https://eur-lex.europa.eu/legal-content/EN/TXT/PDF/?uri=OJ%3AC_202606005) — European Union / European Commission; 2026-11-12; regulatory; URL supplied in structured research output. Defines the machine-readable marking and detection obligations and clarifies that providers may use watermarks, metadata, cryptographic provenance methods, logging, fingerprints, or combinations of techniques.
- `S8` [Code of Practice on Transparency of AI-Generated Content](https://digital-strategy.ec.europa.eu/en/faqs/code-practice-transparency-ai-generated-content) — European Commission; 2026-06-xx; official-release; URL supplied in structured research output. Provides the implementation framework for labels, disclaimers, icons, deepfake disclosures, and the December 2, 2026 transition deadline for certain pre-existing systems.
- `S9` [Are AI Watermarks Valid?](https://arxiv.org/abs/2611.41706) — arXiv; 2026-11-xx; primary-research; URL supplied in structured research output. Primary study identifying failures of intended false-positive control under distribution shift in watermark detection methods relevant to AI provenance.
- `S10` [Seeing Is No Longer Believing: A Security and Forensic Evaluation of Generative Video Platforms](https://www.ittc.ku.edu/~bluo/pubs/lin2026acsac.pdf) — ACSAC 2026 / University of Kansas; 2026-10-xx; primary-research; URL supplied in structured research output. Empirical evaluation showing that forensic detectors fail to reliably identify synthetic video across platforms and generation settings.
- `S11` [Bridging the AI Governance Implementation Gap: Draft 2](https://intgovforum.org/en/filedepot_download/282/32138) — United Nations Internet Governance Forum; 2026-12-xx; reputable-secondary; URL supplied in structured research output. Documents the gap between a formal algorithmic-systems register requirement and the small fraction of systems appearing in the register, as well as limits of voluntary and advisory governance.
- `S12` [IGF 2026 PNAI Report – Bridging the AI Governance Implementation Gap](https://www.intgovforum.org/en/book/export/html/24710) — United Nations Internet Governance Forum; 2026-12-xx; reputable-secondary; URL supplied in structured research output. Provides implementation cases showing that governance arrangements often cannot achieve their informational purpose without independent checks and institutional capacity.
- `S13` [Procedural Parity, Outcome Mismatch: Evaluating Human vs LLM Deliberation](https://polisim.net/assets/papers/accepted_papers/Procedural_Parity_Outcome_Mismatch_Evaluating_Human_vs_LLM_Deliberation.pdf) — PoliSim / CHI 2026; 2026-05-xx; primary-research; URL supplied in structured research output. Directly evaluates AI-mediated deliberation and identifies a mismatch between procedural similarity and substantive outcomes in citizen-assembly topics.
- `S14` [EU Civic Engagement: The Use of Digital Tools and AI to Promote Citizen Participation in EU Policymaking](https://site.unibo.it/hypermodelex/en/publications/2026-05-eprs-ai-policy-making.pdf) — European Parliamentary Research Service; 2026-05-xx; reputable-secondary; URL supplied in structured research output. Assesses AI-supported citizen participation and explicitly identifies machine-led synthesis, opacity, and lack of human-facilitator equivalence as legitimacy constraints.
- `S15` [Hacker Stole Gemini 4 AI Code in Christmas Intrusion, Google Says](https://apnews.com/article/a51f30e04f8287febea1b03cefcbf938) — Associated Press; 2026-12-30; reputable-secondary; URL supplied in structured research output. Reports the Christmas-period credential compromise and theft of Gemini model code from a testing environment.
- `S16` [Google Says Hackers Stole Code from Two Key Gemini Models over Christmas](https://www.techradar.com/pro/security/google-says-hackers-stole-code-from-two-key-gemini-models-over-christmas-but-it-says-there-is-no-signs-of-model-tampering-and-user-and-customer-data-remains-safe) — TechRadar Pro; 2026-12-30; reputable-secondary; URL supplied in structured research output. Adds operational details about the compromised environment, the absence of confirmed tampering, and defensive responses.
- `S17` [TechNet 2027 State Policy Principles](https://www.technet.org/wp-content/uploads/2026/12/TechNet-2027-State-Policy-Principles.pdf) — TechNet; 2026-12-xx; reputable-secondary; URL supplied in structured research output. Primary industry-policy document opposing broad AI registries and public disclosure of proprietary or security-sensitive information.
- `S18` [Frequently Asked Questions | AI Act Service Desk](https://ai-act-service-desk.ec.europa.eu/en/faq) — European Commission; unknown; regulatory; URL supplied in structured research output. States the machine-readable marking requirement and its scope under Article 50 of the AI Act.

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
  "id": "research_2027-01-01_ai-governance-collective-intelligence-provenance",
  "type": "research_brief",
  "name": "AI Governance, Provenance, Collective Intelligence, and Public Legitimacy: Formalization Without Provenance or Legitimacy Guarantees",
  "tags": [
    "research",
    "pending-review",
    "governance"
  ],
  "introduced_in_cycle": 0,
  "related_characters": [],
  "impact": [
    "assumption tracking",
    "canon review"
  ],
  "tracked_assumptions": [
    "PS-AI-003",
    "PS-GOV-001",
    "PS-NEURO-002",
    "PS-NEURO-001",
    "PS-SPACE-001"
  ],
  "generated_by": "postsingularity-research",
  "mock": false
}
```
