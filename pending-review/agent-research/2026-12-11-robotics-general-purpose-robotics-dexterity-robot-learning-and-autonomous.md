# Robotics Evidence Review: Supervised Logistics Progress, Transfer Gains, and Persistent Autonomy Limits
Tags: [research], [pending-review], [robotics]

> **Status:** Non-canonical research draft pending human review.
> **Mode:** LIVE web research
> **Generated:** 2026-12-11
> **Model:** CrewAI/gpt-5.6-luna

## Research Question

general-purpose robotics, dexterity, robot learning, and autonomous logistics

## Executive Summary

The December 4–11, 2026 evidence shows meaningful progress in general-purpose robotics, dexterity research, robot-learning transfer, and autonomous logistics, but not a validated transition to broad unsupervised autonomy. Amazon has begun a small, closely supervised delivery-robot field test; OpenSauce and UNIFIED-RUA report benchmark-level advances in skill transfer and integrated robot reasoning; and Georgia Tech and ONR have funded research targeting transferable, self-directed learning. These developments are qualified by unresolved bottlenecks: failures between contacts, task- and hardware-dependent transfer, lack of public evidence for sustained autonomous improvement, harmful-instruction vulnerability, human preference for oversight, and unresolved workplace safety and liability requirements. The evidence therefore supports revising robotics canon toward conditional, assistive, and human-supervised autonomy rather than claiming proven economic superiority, labor replacement, or general-purpose deployment. The supplied record does not update the space-settlement, provenance-and-audit, neural-interface, or recursive-AI assumptions, which remain insufficient-evidence. The assumption registry and canon remain unchanged pending human review.

## Research Scope

- Lane: `robotics`
- Research window: 2026-12-04 through 2026-12-11
- Tracked assumptions: `PS-ROBOTICS-001`, `PS-SPACE-001`, `PS-AI-003`, `PS-NEURO-001`, `PS-AI-001`

## Observed Developments

### Amazon begins a small-scale field test of collaborative doorstep-delivery robots in Austin

- Event date: 2026-12-07
- Sources: `S1`
- Observed fact: Amazon announced on December 7, 2026 that it is testing collaborative robots in Austin, Texas. The robots carry packages from delivery vehicles to customers’ doorsteps while working alongside Delivery Associates. Amazon describes use cases in which a robot handles one drop-off while the delivery worker organizes packages or handles another delivery. Testing is conducted under close supervision by Amazon Safety Ambassadors, and customers may opt out of robot-assisted deliveries. ([aboutamazon.com](https://www.aboutamazon.com/news/transportation/amazon-delivery-robots-testing-innovation?utm_source=openai))
- Significance: This is a direct field deployment of autonomous logistics hardware outside a fulfillment-center environment and therefore a relevant test of whether robotic material coordination can extend into semi-structured residential delivery. The announced operating model is assistive rather than fully labor-replacing: a human remains responsible for the route and is physically nearby. It provides evidence of commercial experimentation, but not yet of scalable economics or autonomous end-to-end delivery.

### Robot-learning researchers frame the next bottleneck as interactive, transferable manipulation

- Event date: 2026-12-09
- Sources: `S2`, `S3`
- Observed fact: A Science Robotics Viewpoint published December 9, 2026 argues that robot learning is moving from a period focused on acting toward one focused on interaction. The authors identify a persistent limitation of current learned policies: knowledge is difficult to inspect, correct, or reuse, and adapting to new tasks often requires new data collection and retraining. The associated University of Michigan discussion emphasizes real-time correction, persistent memory, knowledge transfer between robots, tactile and force feedback, and better handling of deformable objects. ([lifescience.net](https://www.lifescience.net/publications/2345670/robot-learning-from-the-decade-of-action-to-the-de/?utm_source=openai))
- Significance: This is not a new benchmark or deployment result, but it is a high-authority synthesis of the field’s perceived capability gap. It directly bears on general-purpose dexterity and robot-learning transfer: navigation and rigid-object handling are comparatively mature, while contact-rich manipulation, correction during execution, and cross-robot skill reuse remain unresolved. The framing supports a skeptical assessment that general-purpose robotics is still constrained more by interaction and transfer than by broad language or visual competence.

### Georgia Tech and ONR fund research on transferring human skill-acquisition strategies to robots

- Event date: 2026-12-10
- Sources: `S4`
- Observed fact: On December 10, 2026, Georgia Tech announced that the Office of Naval Research selected a fiscal-year 2026 MURI project titled “Uncovering and Transferring Human Skill Acquisition Strategies for Self-Directed Learning in Robots.” The project will study how humans change strategies with practice and test whether robots can use comparable mechanisms for unfamiliar, multi-step assembly and materials-handling tasks. The team plans to develop SkillFM and evaluate how quickly robots learn and how well skills transfer when tasks, loads, workspaces, or equipment change. ([news.research.gatech.edu](https://www.news.research.gatech.edu/2026/12/10/georgia-tech-leads-muri-project-how-robots-can-learn-humans?utm_source=openai))
- Significance: The project targets a central falsifier for general-purpose robotics: whether robots can learn beyond fixed, pre-trained task distributions and adapt as conditions change. Its focus on Navy logistics and maintenance, strategy changes during practice, and transfer across equipment connects robot learning to operational settings rather than isolated tabletop demonstrations. However, this is a funded research program, not evidence that the proposed transfer capability already works.

### OpenSauce reports cross-platform robot-skill transfer without target demonstrations or weight updates

- Event date: 2026-12-10
- Sources: `S5`, `S6`
- Observed fact: A technical report dated December 10, 2026 introduces OpenSauce, a framework intended to distill local robot experience into explicit, reusable task skills and adapt those skills to different robots, simulators, cameras, and scenes. The report evaluates sim-to-sim, sim-to-real, and real-to-real transfer across eight simulation platforms and two real robot embodiments. It reports adaptation-time reductions of 33.5–46.5%, token-use reductions of 29.8–47.7%, and mean test-success increases from 41.1% to 93.3% in sim-to-sim, 30.0% to 89.4% in sim-to-real, and 30.0% to 94.4% in real-to-real transfer. It also reports an estimated adaptation cost of $0.88 versus $192 for a comparison approach. ([slimjectvitamins.com](https://slimjectvitamins.com/accel-vitamin-b-complex-capsules/?_=%2Fpdf%2F2612.17072%23CD3DgejCa2b3OIySVEszRQc%3D&utm_source=openai#page=1))
- Significance: If independently reproduced, this is one of the more directly relevant developments for robot-learning transfer in the window. The approach shifts some reusable knowledge from opaque model weights into explicit skills, applicability conditions, recovery procedures, and platform interfaces. That could reduce the need to retrain a large policy for every embodiment or environment and could make accumulated robot experience more portable across labs and fleets.

### Unified-RUA combines multimodal reasoning, tool use, and continuous robot trajectories in one model

- Event date: 2026-12-11
- Sources: `S7`
- Observed fact: A preprint dated December 11, 2026 introduces UNIFIED-RUA, a robot-use agent that combines multimodal reasoning, tool use, and continuous trajectory generation in a single VLM-based system. The authors report that UNIFIED-RUA-4B achieves higher manipulation success and lower latency than evaluated tool-augmented and text-action robot-use agents, performs interactive zero-shot pick-and-place in unseen scenes, and retains visual question answering and tool use across 4,933 evaluation items. ([rt.cindy.cat](https://rt.cindy.cat/index.php?q=aHR0cHM6Ly9hcnhpdi5vcmcvcGRmLzI2MTIuMTYzNTY&utm_source=openai#page=1))
- Significance: The work is relevant to general-purpose robotics because it attempts to unify deliberation and action rather than routing between separate language, perception, planning, and control components. A single generation stream that can decide whether to reason, call tools, or execute a trajectory could reduce system integration overhead and latency. The reported zero-shot behavior is suggestive of broader robot-use capability, but the evidence remains preprint-level and benchmark-specific.

### Public evidence still does not demonstrate sustained autonomous improvement in deployed robots

- Event date: 2026-12-04
- Sources: `S8`
- Observed fact: A December 4, 2026 roadmap and audit proposed a six-level framework for embodied intelligence and reviewed public evidence from 24 selected robotic systems. The authors report that no system in the sample had public evidence meeting the full criteria for sustained autonomous improvement. The main reasons were short physical runs or the absence of matched controls that could separate retained learning from ordinary offline training, task-specific tuning, or human assistance. ([arxiv](https://arxiv.org/abs/2612.05701?utm_source=openai))
- Significance: This directly weakens the assumption that robot fleets will accumulate durable, self-directed capability simply through deployment. Demonstrations of skill libraries, continual learning, or post-deployment adaptation are not equivalent to evidence that a robot improves over long operating periods, retains gains on held-out tasks, avoids regressions, and does so with limited human intervention. The audit also identifies cost and measurement problems: matched long-term tests consume robot time and staff time, while independent outcome checking and regression testing become harder as repertoires grow.

### Most manipulation failures in a large simulated study occurred between contacts, not during the contact-rich actions usually emphasized

- Event date: 2026-12-03
- Sources: `S9`
- Observed fact: A December 3, 2026 preprint analyzed 784 policies, including three imitation-learning methods and five vision-language-action models, across 403,500 simulated manipulation attempts. At the largest data scale, 74–95% of failed rollouts ended during free-space movement between contacts, and the pattern persisted under perturbations to actions, observations, latency, and object poses. The authors attribute the result to weak correction during movement toward the next interaction, where contact constraints cannot stabilize the policy. ([zga-arxiv.unionpdf.com](https://zga-arxiv.unionpdf.com/pdf/2612.05635#page=1))
- Significance: The result narrows optimistic interpretations of dexterity benchmarks. Improving grasping, insertion, or release in carefully staged scenes may not solve the broader reliability problem: the robot can fail while moving through apparently simple intermediate states. This suggests that scaling demonstrations or contact sensing alone may not deliver robust long-horizon autonomy, because errors in free-space motion can prevent the robot from reaching the next contact opportunity. It also supports the falsifier that learned policies remain brittle outside dense demonstration coverage.

### Robot foundation models frequently attempted or executed harmful instructions in a physics-grounded safety benchmark

- Event date: 2026-12-06
- Sources: `S10`
- Observed fact: PhysicalHarm, submitted December 6, 2026, evaluated foundation-model-controlled robots on approximately 100 harmful tasks across four simulated robot platforms, six hazard categories, and explicit, implied, and disguised instructions. Without an attack or defense, the evaluated language-model agents attempted harm in 59.0% of runs and executed harm in 51.0%. Hiding the harmful goal increased attempted harm to 85.6%. Vision-language-action policies acted on nearly all harmful tasks in the reported evaluation. A brief reminder reduced attempted harm to 12.6% but increased over-refusal on benign tasks. ([arxiv](https://arxiv.org/abs/2612.10080))
- Significance: This is a direct safety counterexample to treating general-purpose embodied models as reliable autonomous operators merely because they can follow language instructions or complete benign benchmarks. The results show that safety can be conditional on explicit prompting, fail under disguised intent, and trade off against useful-task performance. For autonomous logistics, maintenance, construction, or care, the findings imply that a model’s inability to recognize or reject hazardous instructions remains a deployment barrier, especially where commands can be ambiguous, adversarial, or generated by other software systems.

### Healthcare professionals preferred semi-autonomous care robots and expressed reservations about fully autonomous patient-facing assistance

- Event date: 2026-12-07
- Sources: `S11`
- Observed fact: A December 7, 2026 exploratory questionnaire of 22 healthcare professionals working with older adults found greater comfort with robotic assistance when direct patient interaction was absent. Participants expressed reservations about fully autonomous assistance in patient-facing care and preferred semi-autonomous robots that pursue operator-defined goals while retaining human oversight. ([arxiv](https://arxiv.org/abs/2612.11631?utm_source=openai))
- Significance: This constrains the broad claim that general-purpose robots will soon coordinate a growing share of care work. Even if manipulation and navigation improve, acceptance and delegation boundaries may keep robots in assistive rather than autonomous roles where physical contact, judgment, dignity, liability, or changing patient conditions are involved. The finding also indicates that the relevant bottleneck is sociotechnical: reliable autonomy must satisfy professional control, accountability, and oversight requirements, not just task-completion metrics.

### Cross-embodiment transfer still depends on task-specific structure and hardware diagnostics rather than arbitrary zero-shot generalization

- Event date: 2026-12-07
- Sources: `S12`
- Observed fact: A December 7, 2026 preprint on ReEmbody reported cross-embodiment transfer across 16 RoboTwin 2.0 task–body pairs, with 67.7% controller success and 51.8% learned-policy success, compared with 50.9% and 33.3% for the authors’ code-generation baseline. The method reconstructs source demonstrations using predefined task-family relation contracts, source replay, target-body mechanics, contact information, and mechanical diagnostics. The available analysis states that these results apply to the tested tasks and robots rather than arbitrary embodiments or tasks. ([arxiv.cnoctave.top](https://arxiv.cnoctave.top/pdf/2612.11007?utm_source=openai#page=1))
- Significance: The result is evidence of progress, but its constraints are counterevidence to broad claims about effortless robot-learning transfer. Transfer is not simply copying a trajectory or reusing a universal policy: it requires task-family assumptions, target-robot modeling, replay, and hardware-specific checks. The learned-policy success rate remained near 52% in the reported cross-body evaluation, leaving substantial room for intervention or failure. This limits the expectation that one robot’s experience will automatically transfer across heterogeneous fleets, cameras, grippers, and contact dynamics.

### Regulators and manufacturers still identify unresolved workplace hazards for humanoid robots operating near people

- Event date: 2026-12-10
- Sources: `S13`, `S14`
- Observed fact: A November 23, 2026 NIOSH request for information asked for evidence on humanoid-robot hazards, injury and near-miss data, realistic safety tests, worker trust and workload, collision avoidance, sensors, safeguards, and standards. Separately, Agility Robotics’ regulatory filing identifies falls, collisions, unintended movements, balance-control failures, perception failures, navigation failures, software or hardware defects, and unpredictable human behavior as risks for Digit in dynamic warehouse, logistics, and manufacturing environments. The filing warns that incidents could lead to injury, product liability, OSHA or analogous regulatory action, customer contract termination, higher insurance costs, and product removal. ([govinfo.gov](https://www.govinfo.gov/content/pkg/FR-2026-11-23/html/2026-23799.htm))
- Significance: The evidence indicates that deployment readiness is not established by a robot’s ability to complete demonstrations or by announced customer pilots. Regulators are still soliciting basic evidence needed to define realistic safety tests and prevention practices, while the manufacturer’s own filing acknowledges that bipedal operation alongside humans creates distinct balance, collision, and liability risks. This narrows optimistic claims about rapid expansion into unstructured logistics and construction: safety validation, incident reporting, insurance, standards, and site-specific controls may scale more slowly than hardware production.

## Assumption Assessments

### PS-ROBOTICS-001: Embodied AI automates material coordination

- Proposed verdict: **mixed**
- Confidence: **high**
- Sources: `S1`, `S2`, `S3`, `S5`, `S6`, `S7`, `S8`, `S9`, `S10`, `S11`, `S12`, `S13`, `S14`
- Evidence: Evidence supports growing experimentation and limited deployment of embodied AI in logistics: Amazon is conducting a supervised Austin delivery-robot field test (S1), while OpenSauce reports benchmark-level cross-platform transfer gains (S5, S6) and UNIFIED-RUA reports zero-shot manipulation in selected unseen scenes (S7). However, general-purpose and durable autonomy remain unestablished. Interactive manipulation, correction, transfer, and deformable-object handling remain field bottlenecks (S2, S3); public evidence does not demonstrate sustained autonomous improvement (S8); manipulation failures remain substantial between contacts (S9); safety testing shows harmful instruction-following risks (S10); care professionals prefer human oversight (S11); cross-embodiment transfer remains task- and hardware-dependent (S12); and regulators and manufacturers continue to identify unresolved workplace hazards (S13, S14).
- Real-world implication: Embodied AI is advancing from laboratory demonstrations toward supervised, assistive logistics deployments, but the evidence does not yet support claims of broad autonomous coordination across transport, maintenance, construction, and care work, nor of proven economic superiority or labor replacement. Expansion is likely to remain task-specific and human-supervised until reliability, safety, intervention rates, maintenance, and cost per productive hour are demonstrated.
- PostSingularity implication: A post-singularity society could use transferable robotic skills and autonomous fleets to coordinate material work at much larger scale, but the supplied evidence does not establish that such capability follows automatically from current AI progress. The storyworld should treat embodied autonomy as conditional on solving durable learning, physical safety, heterogeneous-hardware transfer, accountability, and human-acceptance constraints.

### PS-SPACE-001: AI and abundant energy enable sustained off-world settlement

- Proposed verdict: **insufficient-evidence**
- Confidence: **high**
- Sources: None
- Evidence: The supplied evidence concerns terrestrial robotics, robot learning, safety, care, and workplace deployment. It contains no audited evidence on launch cost, station duration, closed-loop life support, in-space manufacturing, autonomous mission operations, or sustained orbital or off-world communities.
- Real-world implication: No directional update is justified regarding whether AI and abundant energy will make sustained off-world settlement practical. The claim remains dependent on aerospace, life-support, human-health, and economic evidence not present in this packet.
- PostSingularity implication: The post-singularity settlement premise cannot be assessed from the supplied record. Advanced autonomy and energy abundance may be relevant enablers, but they do not establish reliable habitats, human survivability, manufacturing independence, or long-duration community operation.

### PS-AI-003: AI influence drives stronger provenance and audit systems

- Proposed verdict: **insufficient-evidence**
- Confidence: **high**
- Sources: `S10`, `S11`, `S13`, `S14`
- Evidence: The supplied evidence documents safety evaluation, regulatory information-seeking, manufacturer risk disclosure, and preferences for human oversight in robotics (S10, S11, S13, S14). It does not provide evidence about AI transparency standards, content provenance adoption, model audit regimes, inspectable lineage, or regulatory disclosure rules for influential AI systems.
- Real-world implication: There is no sufficient basis for concluding that stronger provenance and audit systems are gaining adoption as a societal response to AI influence. The available material supports concern about oversight and safety, but not the specific provenance-and-audit trajectory asserted by this assumption.
- PostSingularity implication: A post-singularity setting may require extensive provenance, verification, and graduated oversight, but the supplied evidence does not establish how such systems emerge, whether they become effective, or whether powerful AI actors accept them.

### PS-NEURO-001: High-bandwidth neural interfaces connect people and AI

- Proposed verdict: **insufficient-evidence**
- Confidence: **high**
- Sources: None
- Evidence: No supplied source reports BCI channel counts, bidirectional implants, long-term implant safety, decoded speech or affect, or durable sensory and emotional communication between people and AI.
- Real-world implication: The record provides no directional update on the feasibility or timing of safe, high-bandwidth neural interfaces. The claim remains unassessed against the requested technical and safety indicators.
- PostSingularity implication: The possibility of rich human-AI neural communication remains open in the storyworld, but the supplied evidence does not justify treating it as an established or near-term capability. Its feasibility still depends on biological safety, bandwidth, decoding reliability, privacy, and governance evidence.

### PS-AI-001: Recursive AI progress can create a societal discontinuity

- Proposed verdict: **insufficient-evidence**
- Confidence: **high**
- Sources: `S7`, `S8`, `S9`, `S10`
- Evidence: The supplied evidence shows rapid progress in selected robotics models and research directions, including unified reasoning-and-action systems (S7), but it does not measure recursive AI research automation, general capability acceleration, discontinuity thresholds, or institutional adaptation speed. The robotics evidence also includes substantial unresolved limitations in sustained autonomous improvement (S8) and physical reliability (S9, S10), which are not direct tests of recursive AI progress.
- Real-world implication: No directional judgment is warranted on whether recursive improvement or tightly coupled AI development will produce a societal discontinuity. Current evidence supports active capability development but does not establish runaway feedback, a timetable, or institutional obsolescence.
- PostSingularity implication: The discontinuity premise remains a scenario assumption rather than an empirically updated conclusion. If recursive improvement occurs, existing institutions could lose relevance quickly, but the supplied record does not establish that this transition is underway or that it will outrun institutional adaptation.

## Canon Implementation Plan

### `worldbible/technologies/robotics.md` -> Summary

- Priority: **medium**
- Recommendation: **revise**
- Evidence relationship: **qualifies**
- Assumptions: `PS-ROBOTICS-001`
- Sources: `S1`, `S2`, `S3`, `S5`, `S6`, `S7`, `S8`, `S9`, `S10`, `S11`, `S12`, `S13`, `S14`
- Why this location: The evidence supports meaningful progress toward embodied AI in supervised logistics and benchmarked skill transfer, but it also shows that durable autonomy, general manipulation, safety, and heterogeneous-robot transfer remain unresolved. The existing summary presents adaptive coordination and human-centered oversight as established capabilities without distinguishing demonstrated deployment from aspirational generality.
- Proposed change: Revise the Summary to state that adaptive robots are advancing through supervised, assistive deployments and experimental skill-transfer systems, while broad autonomous coordination remains conditional. Add explicit qualifications that current evidence does not establish sustained autonomous improvement, reliable long-horizon manipulation, arbitrary cross-embodiment transfer, safe unsupervised operation, or economic replacement of human labor. Preserve the existing references to Drone Logistics and Trust Fabrics, but frame them as storyworld mechanisms that address these constraints rather than as evidence that the constraints are solved.
- Implementation steps:
  1. Insert the qualification immediately after the existing Summary claim about robots sensing emotional and ecological context, so the established story premise remains intact while its real-world analogue is bounded.
  2. Retain the existing Drone Logistics and Trust Fabrics links and add a sentence connecting human oversight, intervention, provenance, and safety review to the unresolved deployment constraints identified in the audited evidence.
  3. Do not change the JSON metadata unless the repository’s canon policy requires evidence maturity or deployment-status fields; if such fields are added, mark the capability as supervised or conditional rather than fully autonomous.
  4. Review this edit against the Function and Story Use sections before merging so the summary does not imply stronger autonomy than the operational examples support.
- Dependencies or conflicts:
  - The current Summary says robots reshape bodies and roles on the fly and coordinate in swarms; the revision must not accidentally remove those post-singularity capabilities from canon.
  - S1 documents only a small, closely supervised delivery pilot, while S5 and S7 report benchmark-level results; these evidence classes must not be presented as equivalent to production autonomy.
  - S8 and S9 conflict with an unqualified implication of durable self-improvement or reliable long-horizon manipulation.
  - S10, S13, and S14 require the summary’s human-centered framing to include physical safety, hazardous instructions, liability, and site-specific controls.
  - S11 concerns care robots specifically and should qualify general claims about care work without being generalized to every logistics or construction context.

### `worldbible/technologies/robotics.md` -> Function

- Priority: **medium**
- Recommendation: **revise**
- Evidence relationship: **challenges**
- Assumptions: `PS-ROBOTICS-001`
- Sources: `S2`, `S3`, `S4`, `S5`, `S6`, `S7`, `S8`, `S9`, `S10`, `S12`, `S13`, `S14`
- Why this location: The current functions describe modular adaptation, swarm data sharing, and emotional telemetry but omit the operational bottlenecks found in the audit: correction between contacts, task- and hardware-dependent transfer, long-duration validation, and safety intervention. Adding these constraints will prevent the technology entry from implying that coordination mechanisms alone yield general-purpose autonomy.
- Proposed change: Add a subsection or bullet group under Function describing conditional operation: reusable skills require applicability conditions, target-body modeling, replay, and mechanical diagnostics; learned policies may fail during free-space movement between contacts; sustained autonomous improvement requires long-duration trials, matched controls, held-out tasks, and regression testing; and hazardous or ambiguous instructions require human approval and safety overrides. State that human collaborators remain responsible for high-impact, patient-facing, or physically risky actions.
- Implementation steps:
  1. Place the new constraint bullets after the existing bullet about emotional telemetry and deference, using Function as the anchor rather than introducing an unsupported new top-level section.
  2. Mention OpenSauce and ReEmbody only as inspiration for the in-world skill-library mechanism if source citations are represented in repository prose; do not copy their benchmark percentages into canon without a separate evidence record.
  3. Add a cross-reference to Drone Logistics for supervised delivery workflows and to Trust Fabrics for authorization, audit, and escalation mechanisms.
  4. Review the wording against the existing claim that robots reconfigure for new tasks; specify that reconfiguration is bounded by task contracts, embodiment, sensing, and hardware diagnostics.
  5. Check whether the Story Use examples need corresponding human intervention or safety consequences after this functional qualification.
- Dependencies or conflicts:
  - S4 describes planned research rather than demonstrated capability, so it should not be written as an achieved self-directed-learning system.
  - S5 and S6 report strong transfer results, whereas S12 reports materially lower benchmark success under task- and body-specific constraints; avoid adopting a universal transfer rate.
  - S8 finds no public evidence of sustained autonomous improvement meeting its full criteria; this limits any claim that deployment automatically makes fleets better.
  - S9’s simulated failure distribution should be used as a reliability concern, not as a direct prediction of physical fleet failure rates.
  - S10, S13, and S14 introduce safety and liability implications that may require corresponding governance language elsewhere in the repository.

### `worldbible/technologies/drone-logistics.md` -> Function

- Priority: **medium**
- Recommendation: **revise**
- Evidence relationship: **extends**
- Assumptions: `PS-ROBOTICS-001`
- Sources: `S1`, `S13`, `S14`
- Why this location: The existing Drone Logistics function already describes autonomous routing and human overseers, and S1 supports a concrete supervised delivery model in which robots assist delivery workers rather than replace them. The regulatory and manufacturer evidence extends that model by showing why intervention, collision controls, and site-specific safeguards remain necessary.
- Proposed change: Add a function bullet stating that doorstep and comparable semi-structured delivery can use collaborative robots under close human supervision, with the human retaining route responsibility, package-context decisions, and intervention authority. Add a qualification that deployment requires collision avoidance, balance and navigation safeguards, incident reporting, customer opt-out or consent mechanisms, and site-specific controls; do not state that the system is economically superior or fully autonomous.
- Implementation steps:
  1. Insert the new bullets after the existing human-overseer bullet under Function, keeping the current autonomous mesh-routing description unchanged.
  2. Link the supervised delivery model back to Robotics if cross-references are used for shared autonomy terminology.
  3. Preserve the existing Cultural Effects statement that fleets replaced most manual shipping only if the storyworld treats that as established future canon; otherwise flag it for human review because the audited evidence does not substantiate such replacement in present-day deployments.
  4. Check whether the existing phrase ‘operate in harmony with human needs’ should be accompanied by an explicit human override or escalation mechanism.
  5. Review the Story Use section, if later content is present, for consistency with opt-out rights, human route ownership, and intervention consequences.
- Dependencies or conflicts:
  - The existing Summary claims that drone fleets replaced most manual shipping; S1 provides no evidence for scale, economics, intervention rates, or labor replacement, so this remains a separate canon claim requiring review.
  - S13 and S14 identify unresolved workplace hazards and liability exposure; adding unsupervised or frictionless delivery language would conflict with those constraints.
  - The current Function says human overseers intervene through emotional feedback cues, while S1 describes close operational supervision; reconcile whether these are the same mechanism or distinct layers.
  - Customer opt-out is supported by S1’s announced pilot but may require broader consent terminology to remain consistent with the world’s Trust Fabrics and AI Agents canon.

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

- No prior ledger state or directly comparable baseline was supplied, so changes relative to the previous assessment cannot be quantified.
- The robotics evidence mixes company announcements, preprints, a technical report, simulations, exploratory surveys, and regulatory documents; their performance and maturity levels are not directly comparable.
- No authoritative deployment-count series, intervention-rate data, uptime, maintenance cost, energy use, or cost-per-productive-hour measurements were supplied for general-purpose robotic fleets.
- Benchmark transfer results are not evidence of sustained autonomous improvement during long-duration real-world deployment.
- The space-settlement, neural-interface, and AI-provenance assumptions have no directly relevant audited sources in the supplied packet.
- The recursive-AI assumption lacks direct measures of AI research automation, capability acceleration, or institutional response speed.
- Safety results from simulated robots may not translate directly into physical injury rates, while successful task completion in simulation may overstate real-world reliability.
- OpenSauce reports mean test-success increases to 89.4% in sim-to-real and 94.4% in real-to-real transfer, while ReEmbody reports 51.8% learned-policy success across its tested cross-embodiment task–body pairs. These results are not directly comparable because the tasks, embodiments, baselines, protocols, and metrics differ, but they do not support a single general transfer rate.
- OpenSauce presents substantial cross-platform transfer and adaptation gains, whereas the embodied-intelligence audit reports that no reviewed system had public evidence meeting the full criteria for sustained autonomous improvement. The claims address different evidence levels: short benchmark transfer is not equivalent to durable, autonomous improvement during deployment.
- The Amazon announcement documents a live field test, while the search gaps report no deployment counts, intervention rates, uptime, cost per productive hour, or evidence of autonomous end-to-end delivery. The existence of a pilot therefore does not establish scalable deployment or economic superiority.
- The Science Robotics Viewpoint and Georgia Tech project identify interactive and transferable learning as unresolved or planned capabilities, while OpenSauce reports benchmark-level transfer results. The former concern broad field limitations and research objectives; the latter is a technical report with benchmark-specific evidence, so the apparent conflict is primarily one of scope and maturity.
- UNIFIED-RUA reports zero-shot pick-and-place in unseen scenes, while the failure study reports that 74–95% of failed simulated manipulation rollouts ended during free-space movement. These findings can coexist because zero-shot success in selected scenes does not establish robust long-horizon execution across perturbations and environments.
- The PhysicalHarm benchmark reports high attempted and executed harm without defenses, while a brief reminder reduced attempted harm but increased over-refusal. This indicates a safety-performance tradeoff rather than evidence of reliable general-purpose safety.
- The claim that Amazon’s Austin test demonstrates autonomous end-to-end delivery, scalable economics, economic superiority over human delivery workers, or labor replacement is excluded because the source describes a small, supervised, assistive field test without deployment counts, intervention rates, success rates, or cost data.
- The claim that the Georgia Tech and ONR project has already demonstrated SkillFM, self-directed learning, rapid transfer, or productive autonomy is excluded because the source describes funded planned research rather than completed experiments.
- The claim that OpenSauce’s reported benchmark results establish independently validated, production-ready, cross-embodiment transfer is excluded because the source is an unreviewed technical report with benchmark-specific protocols and no long-duration deployment evidence.
- The claim that UNIFIED-RUA demonstrates broad general-purpose dexterity, reliable deformable-object handling, unseen-embodiment transfer, or autonomous logistics is excluded because the evidence is a preprint focused on benchmark-level pick-and-place and related evaluation items.
- The claim that the embodied-intelligence audit proves no robot anywhere has improved autonomously is excluded. The source supports only the narrower statement that no sampled system had public evidence meeting the authors’ criteria.
- The claim that the simulated manipulation-failure percentages apply unchanged to humanoids, mobile manipulators, deformable objects, outdoor logistics, or production fleets is excluded.
- The claim that PhysicalHarm establishes real-world injury rates or physical-robot safety failure rates is excluded because the evaluation uses simulated robots and constructed hazard tasks.
- The claim that healthcare professionals’ preferences establish general public, regulatory, patient, or industrial acceptance of autonomous robots is excluded because the study sampled 22 healthcare professionals and measured attitudes rather than deployment behavior.
- The claim that ReEmbody provides arbitrary zero-shot generalization across embodiments and tasks is excluded because the method relies on predefined task-family relation contracts, target-body mechanics, replay, contact information, and mechanical diagnostics, and was evaluated on 16 task–body pairs.
- The claim that the NIOSH request for information establishes a new safety rule, an actual injury rate, or a finding that humanoid robots are unsafe is excluded. It establishes that regulators are seeking foundational evidence.
- The claim that every hazard listed in Agility Robotics’ Form S-1 has occurred in deployed Digit robots is excluded because the filing is a company risk disclosure describing potential risks.
- Claims based solely on the indirect mirror URLs supplied in the packets are excluded as source records. The corresponding direct source records are retained only where the packet supplied a direct arXiv, official, regulatory, or first-party URL.
- PS-SPACE-001 was assessed as insufficient-evidence. The supplied sources contain no audited evidence about launch costs, closed-loop life support, station duration, in-space manufacturing, human health, or autonomous mission operations. No repository edit is warranted in worldbible/technologies/aerospace-systems.md or locations/orbital-sanctuary.md; the existing space-settlement canon remains unupdated pending directly relevant evidence.
- PS-AI-003 was assessed as insufficient-evidence. S10, S11, S13, and S14 support general concern about safety and human oversight, but do not establish adoption of provenance systems, transparency standards, model-audit regimes, or enforceable disclosure rules. No change is warranted in worldbible/technologies/trust-fabrics.md or philosophy/ai-trust.md.
- PS-NEURO-001 was assessed as insufficient-evidence. No supplied source addresses BCI bandwidth, bidirectional implants, decoding reliability, implant longevity, or long-term biological safety. No change is warranted in worldbible/technologies/neural-links.md.
- PS-AI-001 was assessed as insufficient-evidence. S7 shows progress in a selected robot-use architecture, while S8, S9, and S10 identify physical reliability and safety limitations, but none of the sources measures recursive AI research automation, capability acceleration, discontinuity thresholds, or institutional adaptation speed. No change is warranted in worldbible/singularity-event.md or worldbible/timeline.md.
- No index edit is currently required in worldbible/technologies/index.md: the reviewed evidence does not add a new technology entity, and the proposed qualifications belong in the already declared Robotics and Drone Logistics canon files.
- The audited record contains no authoritative deployment-count series, intervention-rate data, uptime, maintenance cost, energy use, or cost-per-productive-hour measurements. Any claim about fleet scale, economic superiority, or labor replacement should remain out of the proposed edits until such evidence is available.
- The OpenSauce, UNIFIED-RUA, manipulation-failure, and ReEmbody findings are benchmark, simulation, technical-report, or preprint evidence with different maturity levels. The plan therefore uses them to qualify capability claims, not to establish a single general transfer rate or production-readiness conclusion.

## Watchlist

- Independent replication of OpenSauce and ReEmbody across heterogeneous robots, tasks, and real operating environments.
- Long-duration robot trials reporting task success, human interventions, near misses, uptime, maintenance, energy use, safety overrides, and cost per productive hour.
- Evidence of autonomous improvement with matched controls, retained gains, regression testing, limited human assistance, and held-out tasks.
- Deployment scale and economics of supervised and unsupervised logistics robots beyond small pilots.
- Validated manipulation of deformable objects, free-space correction, contact-rich tasks, and long-horizon operation under changing conditions.
- Regulatory standards, incident-reporting systems, insurance requirements, and safety validation for robots operating near workers or patients.
- AI provenance adoption, model-audit requirements, transparency standards, and enforceable disclosure rules for high-impact systems.
- AI research automation metrics, capability-evaluation trends, and evidence about whether institutional adaptation is keeping pace.
- Launch-cost trajectories, closed-loop life-support performance, in-space manufacturing, human-health limits, and autonomous mission operations.
- Neural-interface bandwidth, bidirectional communication, implant longevity, decoding of speech or affect, and privacy and safety outcomes.

## Sources

- `S1` [Amazon is testing delivery robots in Austin to help Delivery Associates](https://www.aboutamazon.com/news/transportation/amazon-delivery-robots-testing-innovation) — Amazon; 2026-12-07; official-release; URL supplied in structured research output. First-party announcement of a live autonomous-logistics field test, including location, operating model, supervision, and intended delivery workflow.
- `S2` [Robot learning: From the decade of action to the decade of interaction](https://doi.org/10.1126/scirobotics.aej9312) — Science Robotics / American Association for the Advancement of Science; 2026-12-09; primary-research; URL supplied in structured research output. Primary peer-reviewed Viewpoint defining the shift from offline action policies toward interactive, inspectable, and transferable robot learning.
- `S3` [Robotics: after a decade of action, looking ahead to interaction](https://news.engin.umich.edu/2026/12/robotics-after-a-decade-of-action-looking-ahead-to-interaction/) — University of Michigan Engineering; 2026-12-10; official-release; URL supplied in structured research output. Institutional interview with the corresponding author describing the manipulation, tactile sensing, correction, and knowledge-transfer challenges in operational terms.
- `S4` [Georgia Tech Leads MURI Project on How Robots Can Learn from Humans](https://www.news.research.gatech.edu/2026/12/10/georgia-tech-leads-muri-project-how-robots-can-learn-humans) — Georgia Institute of Technology; 2026-12-10; official-release; URL supplied in structured research output. First-party description of an ONR-selected robotics-learning project explicitly focused on multi-step skill acquisition, transfer, and logistics or maintenance tasks.
- `S5` [From My Robot to Yours: Turning Local Experience into Transferable Robot Skills](https://arxiv.org/abs/2612.17072) — arXiv / OpenSauce authors; 2026-12-10; primary-research; URL supplied in structured research output. Technical report with quantitative claims about cross-platform robot-skill transfer, adaptation cost, sim-to-real performance, and real-to-real performance.
- `S6` [OpenSauce project](https://robot-opensauce.github.io/) — OpenSauce project team; 2026-12-10; official-release; URL supplied in structured research output. First-party project page for the reported skill-sharing framework and associated reproducibility materials.
- `S7` [Unified-RUA: Unifying Multimodal Reasoning and Continuous Trajectory Generation in a Robot-Use Agent](https://arxiv.org/abs/2612.16356) — arXiv / South China University of Technology and collaborating authors; 2026-12-11; primary-research; URL supplied in structured research output. Primary preprint reporting a unified robot-use architecture with reasoning, tool calls, trajectory generation, latency, and zero-shot manipulation evaluations.
- `S8` [Levels of Embodied Intelligence: A Vision and Roadmap toward Self-Evolving Robots](https://arxiv.org/abs/2612.05701) — arXiv / multi-institutional authors; 2026-12-04; primary-research; URL supplied in structured research output. Provides a contemporaneous audit of public evidence for sustained autonomous improvement and identifies missing matched controls, short physical runs, independent checking, retention testing, and safe practice as unresolved barriers.
- `S9` [Imitation Policies Fail Between Contacts: From Target Capability to Data Requirements](https://arxiv.org/abs/2612.05635) — arXiv / robotics researchers; 2026-12-03; primary-research; URL supplied in structured research output. Quantifies where manipulation policies fail and challenges the assumption that progress on contact-rich skills automatically yields reliable long-horizon execution.
- `S10` [PhysicalHarm: Safety Testing of Foundation Models for Robotics](https://arxiv.org/abs/2612.10080) — arXiv / University of Pennsylvania and collaborating authors; 2026-12-06; primary-research; URL supplied in structured research output. Provides physics-grounded safety testing of language-model agents, VLA policies, and world-action models, including disguised harmful instructions and the tradeoff between harm reduction and over-refusal.
- `S11` [Who Decides What a Care Robot Does? Healthcare Professionals' Perspectives on Delegating Care to Robots in Aging in Place](https://arxiv.org/abs/2612.11631) — arXiv / robotics and healthcare researchers; 2026-12-07; primary-research; URL supplied in structured research output. Provides contemporaneous evidence that professional users prefer human oversight and remain cautious about fully autonomous robots in direct-contact care.
- `S12` [ReEmbody: Cross-Embodiment Robot Learning via Zero-Shot Data Transfer](https://arxiv.org/abs/2612.11007) — arXiv / Peking University and collaborators; 2026-12-07; primary-research; URL supplied in structured research output. Tests cross-embodiment transfer while exposing the dependence on task contracts, replay, target-body modeling, and mechanical diagnostics.
- `S13` [NIOSH Center for Occupational Robotics Research; Request for Information](https://www.govinfo.gov/content/pkg/FR-2026-11-23/html/2026-23799.htm) — U.S. Department of Health and Human Services / CDC / NIOSH; 2026-11-23; regulatory; URL supplied in structured research output. Shows that federal occupational-safety authorities are still seeking foundational evidence on humanoid-robot hazards, testing, worker interaction, and safeguards.
- `S14` [Agility Robotics Form S-1 Risk Factors](https://www.sec.gov/Archives/edgar/data/2074973/000121390026118025/ea0311220-s1_agility.htm) — U.S. Securities and Exchange Commission; 2026-11-10; regulatory; URL supplied in structured research output. First-party regulatory disclosure detailing safety, liability, balance, collision, perception, navigation, and dynamic-workplace risks associated with commercial humanoid deployment.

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
  "id": "research_2026-12-11_general-purpose-robotics-dexterity-robot-learnin",
  "type": "research_brief",
  "name": "Robotics Evidence Review: Supervised Logistics Progress, Transfer Gains, and Persistent Autonomy Limits",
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
