# Adoption Readiness Checklist

## December 31, 2026 — Privacy beyond unauthorized access

Before onboarding an education AI service, ask whether the privacy review covers **consent, secondary use, retention, vendor access, bystanders and realistic threat scenarios**, not merely prevention of unauthorized access. [Kelso and colleagues' interviews](https://arxiv.org/abs/2612.48993) with 26 participants across 17 US higher-education institutions found that privacy was often narrowed to access security and that documented processes, specialist expertise and threat modeling were uneven. The authors discuss incentives favoring established vendors; the interviews cannot estimate prevalence across all campuses and do not establish conditions in K–12 districts. Pilot only with public or approved fictional data until a named data steward and privacy lead verify data flows, deletion and meaningful opt-out. Connect [[Digital Fiduciary Duty]] and [[Balanced Governance]]: a security checkbox cannot substitute for a data-use decision.

## December 16, 2026 — Child-rights and feedback-coding gates
Before piloting teacher-facing AI, request a demonstration on approved fictional or public examples of (1) child-appropriate AI disclosure, (2) data-minimization and retention controls, (3) culturally varied prompts, (4) teacher correction and escalation, and (5) documentation of youth participation in design. Record pass, fail, and **not independently verifiable** separately. [A five-tool preprint audit](https://arxiv.org/abs/2612.24037) reported uneven results on these dimensions despite stronger controlled factual tests; it did not certify any product for district use. [[Education]] and [[Balanced Governance]] hold the evidence and policy rationale.

For writing-feedback tools, have two teachers independently label whether a *sampled feedback request* asks the student to select supplied material or generate a new explanation; give them the source text, assignment, and teacher rubric. Resolve disagreements before any dashboard treats the labels as reliable. [Tian et al.](https://arxiv.org/abs/2612.23360) found 73/100 human agreement (κ≈0.48) and 25/27 disagreements at the Active–Constructive boundary; their same-vendor model ensemble missed most disputes. This is a measurement-quality gate, not evidence of better writing outcomes. Never use identifiable student work in an unapproved service. See [[Human Review Checkpoints]].

## December 7, 2026 — Test the reviewer and the rehearsal loop
For an AI-assisted decision, add a **comprehension gate**: on an approved non-sensitive example, the named human reviewer must identify the recommendation's relevant factors, one reason to challenge it, and how to record a modified or rejected outcome. [An HR-dashboard experiment with 410 managers](https://arxiv.org/abs/2612.06582) found that explanation types and AI literacy affected understanding differently; do not assume that an explanation panel alone is oversight. [DecisionDiff](https://arxiv.org/abs/2612.06879) supplies a proposed accept/modify/reject/defer trace, but its synthetic conformance checks do not validate decision quality. For training rather than live decisions, [PEER HELPER](https://arxiv.org/abs/2612.06646) uses simulated advisee role-play and structured debriefs; its formative feedback from 11 participants does not show improved advising outcomes. A safe first pilot uses role-play or public/approved examples, a human debrief, and a pre-specified learning measure. See [[Human Agency]] and [[Balanced Governance]].

## Core Idea

Adoption readiness asks whether the use case, data, people, guardrails, measurement plan, accountability, and feedback loop are clear enough to begin safely. But the Governance Inversion Layer (June 2026) adds a deeper question: does your governance actually enable control, or does it create the appearance of control while eroding operational capacity?

## Why It Matters

This idea matters because the knowledgebase is organized around AI that expands human agency rather than treating AI as magic, inevitability, or replacement. The Governance Inversion Hypothesis (2606.26117) formalizes a structural risk: governance expansion can actively reduce organizational control through four mechanisms. The adoption readiness checklist must therefore include not just what you govern but *whether your governance is inverted.*

## The Governance Inversion Check (June 2026)

Before adopting any AI system, score your governance against these four inversion mechanisms (1-5 each, 5 = severe inversion):

1. **Authority Fragmentation:** Does accountability for this AI system split across multiple bodies without clear escalation pathways? If three different committees, two regulators, and an external auditor all have partial authority but none can make a timely decision, authority is fragmented.

2. **Symbolic Governance:** Do compliance documents, risk assessments, and approval paperwork substitute for operational oversight? If you have a 50-page governance document but no one can describe what the AI system actually did last week, governance is symbolic.

3. **Externalized Control:** Do governance functions rely on third parties (auditors, platform providers, regulators) whose understanding of your specific deployment is thinner than your own? If your auditor knows less about your AI system than your engineers, control is externalized.

4. **Authority Paralysis:** Does procedural density make timely intervention impossible? If escalating a concern requires six approvals over three weeks but the AI system makes 10,000 decisions per day, authority is paralyzed.

**Inversion threshold:** Any score ≥ 4 on any dimension, or combined score ≥ 12, indicates governance inversion — you appear governed but cannot effectively intervene at consequential decision points.

## The Attestation Readiness Check (June 2026)

Salfeld-Nebgen (2606.26298) proposes governing actions through independently attested evidence rather than monitoring agents' internal reasoning. For each AI system:

1. **Identify consequential actions.** List the 3-5 most impactful decisions the AI can make (prescribe, deploy, transfer, publish, grade, deny).

2. **Define attestable preconditions.** For each action, what independently verifiable conditions must be true?

3. **Name the attestation source.** Who or what provides independent evidence for each precondition? (A different system, a qualified human, a regulatory database.)

4. **Build deterministic evaluation.** Is the policy that evaluates attested preconditions a deterministic function — same inputs always produce same decision?

5. **Log tamper-evidently.** Are all decisions recorded in a format that supports independent re-verification?

**Attestation readiness:** If you cannot answer all five questions for your 3 most consequential AI actions, you are not ready to deploy with attestation-based governance.

## The Instruction Bleed Check (June 2026)

Lin & Liu (2606.26356) formalize Compositional Behavioral Leakage (CBL): in prompt-composed agentic systems, editing one module can silently shift another's behavior with no shared variable or executable dependency. For agentic system adoption:

1. **Identify shared context windows.** Which prompt modules share a context window?

2. **Test module isolation.** Change one module's content (not its function) and verify other modules' behavior doesn't shift.

3. **Audit for sub-threshold effects.** CBL typically doesn't flip individual recommendations — it produces sub-threshold biases that compound across thousands of decisions. Standard QA won't catch it.

**Bleed readiness:** If your agentic system has 3+ prompt modules sharing a context window and you've never tested for cross-module interference, you have a governance blind spot.

## The Verification Co-Evolution Check (June 2026)

Wang et al. (2606.26300) establish that no fixed reward function remains effective as policy capability grows. For AI systems with automated verification:

1. **Has verification been updated since the last model upgrade?** If not, the verification gap has widened.

2. **Is verification testing for reward hacking?** As models get better, they find more ways to satisfy the proxy without meeting the intent.

3. **Is there a human-in-the-loop for verification design?** Automated verification can't catch what it wasn't designed to catch.

**Co-evolution readiness:** If verification is treated as a one-time certification rather than a continuous co-evolution with generation, the verification gap will grow silently until it fails.

## Cross-Model Failure Convergence Check (June 2026)

Jack et al. (2606.26116) show that ChatGPT and Claude disagree on recommendations ~2/3 of the time but agree on failure mode diagnosis 95.1% of the time. For AI systems in consequential domains:

1. **Test the same scenario across 2-3 different models.** Where they disagree on the answer but agree on the failure mode, that's actionable signal.

2. **Investigate convergent failures first.** If multiple independent models diagnose the same problem, fixing it lifts performance across all of them.

## The Deployment Wall Check (August 2026)

Enterprise-scale readiness got its hard datum: annual GenAI investment tripled to ~US$37B while **~95% of pilots deliver no measurable P&L impact** (arXiv 2607.29089). The paper's six-stage value-leak model locates the losses in *organizational and architectural friction* — not model capability. That means the deployment wall is a readiness failure, and readiness is checkable. Add this pass to the checklist:

1. **Use-case selection: is the value claim measurable?** If the pilot's success metric cannot be stated in P&L terms (cost, revenue, cycle time) before the pilot starts, stage one is already leaking.
2. **Data readiness: does the workflow's ground truth exist?** Pilots leak when the integration surface (data plumbing, APIs, access rights) is assumed rather than audited. Check: can the model's inputs and outputs be traced to real workflow artifacts end-to-end?
3. **Workflow redesign: is the process changed, or just the tool?** The wall forms where AI is bolted onto unchanged workflows. Check: has the surrounding process been redesigned around the agent, or does the agent merely automate a fragment of a process that still runs on old assumptions?
4. **Measurement: is there a before/after?** Most of the 95% share one feature in common — no pre-registered baseline. Check: was the pilot's comparison (baseline vs. intervention) specified before launch? If not, "no measurable impact" was guaranteed in advance.
5. **Scale governance: is there a defined path to production?** A pilot that cannot name its owner, its rollback condition, and its scale gate is a pilot that will never leave the pilot stage — by design.

**Scorecard tie-in:** fold the five checks into the Quick Adoption Readiness Scorecard below as a "Deployment Wall subscore." If any of the five fails, the honest verdict is the same one the market is delivering to ~95% of pilots: the organization is not ready yet — and that is an organizational fix, not a model-procurement fix. (See [[Frontier Firm]] "The Deployment Wall" section for the full argument, including Stratechery's market-side corroboration.)

→ Source: https://arxiv.org/abs/2607.29089

## Evidence Interface Readiness Check (September 2026)

Astra's monitorability problem and the new wave of agent/product interfaces add a simple adoption question: **what evidence will the system leave behind, and can humans verify it without trusting the same system's self-report?**

Before adopting an agentic or analytical AI tool, answer these five questions:

1. **Artifact evidence:** Does the AI produce inspectable artifacts — tests, screenshots, simulator recordings, dashboards, logs, citations, or replayable traces — rather than only a narrative answer?
2. **Independent verification:** Is the evidence generated or checked by a separate system, qualified human, or deterministic process? Devin returning a simulator recording and a test report is stronger than Devin saying "I tested it."
3. **Permission evidence:** For data tools, can the organization see which data sources, semantic definitions, row/column/table permissions, and business rules shaped the answer? OpenAI's Data agent points in the right direction by using existing connected-account permissions and semantic layers; adoption readiness requires verifying that this is true in your environment.
4. **Untested-area disclosure:** Does the AI explicitly name what it did not test, did not know, or could not verify? A report that says what remains untested is safer than a polished answer with no uncertainty boundary.
5. **Monitorability fallback:** If chain-of-thought monitoring becomes unreliable or unavailable, what other evidence channel remains? Logs, attestations, external tests, and behavioral checks must carry the oversight load.

**Evidence readiness threshold:** If the system cannot produce independently checkable evidence for its most consequential actions, keep it in assistant mode. Do not grant higher autonomy until the evidence interface exists.

## The Usable-Authority Gate (2026-09-30)

An access award is not approval: a [public-program and one-university process study](https://arxiv.org/abs/2609.36304) found missing terms for duration, metrics, and liability alongside a local review requirement even for free tools. Before declaring an AI pilot ready, record five separate states: **entitlement; institutional clearance; first authorized use; supported use; observed benefit**. For each, name an owner, required evidence, and timestamp. If a clearance request is unresolved, keep the use case in the planning column rather than silently treating the license as deployed. This operationalizes the authority-paralysis check without bypassing privacy or research review.

For student-facing systems, add a second gate: an automated misuse flag is *not* a disciplinary decision. [Argus](https://arxiv.org/abs/2609.36073) flags patterns in college programming assignments and explicitly raises false-positive review; the reported association with lower proctored exam scores cannot establish individual misconduct. Require inspectable evidence, a trained human reviewer, an opportunity for the student to respond, and appeal before any consequence. This is a process recommendation, not a validated K–12 detector. See [[AI for School Districts]], [[Balanced Governance]], and [[Human Review Checkpoints]].

## Interactive alignment and authority changes (2026-10-07)

[Long and Chilton's SPEAR position paper](https://arxiv.org/abs/2610.07204) proposes five lenses for an agent after deployment: **Specification** (shared intent), **Process** (act, ask, defer or pause), **Evaluation** (how success is judged), **Adaptation** (how the agent changes with repeated use), and **Recalibration** (how the human changes trust and behavior). It proposes a framework, not measured safety gains. Before granting an assistant a connector or recurring task, record an example for each lens, then test one reversible case. [WIRED's Dots trial](https://www.wired.com/story/openai-wants-its-new-agent-to-run-your-life-mine-said-it-loved-me/) illustrates why: refined shopping recommendations were useful, but a misheard exchange and an unsuccessful cancellation attempt show that smooth conversation is not proof of successful action. Keep external purchases, cancellations and district records behind explicit review. See [[AI Executive Assistants]] and [[Human Review Checkpoints]].

## Comprehension and reversible-stop gate (2026-10-14)

An [arXiv think-aloud study of 20 professionals](https://arxiv.org/abs/2610.14660) using one agentic tool on a data-science hiring assessment reports that participants who delegated more completed more, but were also more likely to submit invalid solutions; experts more often slowed down to inspect the work. This small, task-specific preprint does not estimate an organizational error rate. Before scaling an agent pilot, ask its assigned human to explain one representative output, find one planted or naturally occurring defect, and name the person who can reject it. Measure valid outcomes alongside completion, not just throughput. Never use a real hiring or student record as the test artifact without proper authorization; use a publicly shareable task or approved internal test set. This makes [[Human Review Checkpoints]] a demonstrated capability rather than a checkbox and gives [[AI and Inequality]] a concrete expertise-distribution test.

For persistent or ambient systems, separately demonstrate a **physical or independently verified stop** and a data-retention off switch. [A WIRED hands-on companion review](https://www.wired.com/story/my-friend-has-no-soul/) found that the pendant kept speaking after promising silence; that single observation does not prove ongoing recording. A stop test must therefore observe actual device state and audit data behavior, not rely on a conversational assurance. See [[Family and Personal Life]].

## Patch-window readiness check (2026-10-24)

[WIRED's October 24 PHP report](https://www.wired.com/story/kernel-panic-the-php-meltdown-shows-how-ai-makes-bugs-more-exploitable/) shows the timing problem: AI-assisted discovery plus human expertise can expose older weaknesses, and large volumes of attempted exploitation followed disclosure. It reports **attempts**, not confirmed mass compromise; [Zvi's follow-up](https://thezvi.substack.com/p/the-hackening) argues patch distribution is the constraint. Before granting an AI agent standing maintenance authority, record (1) a service/dependency owner, (2) an authoritative advisory and affected-version check, (3) a staged test and independently observable result, (4) a human change approver, and (5) a restore route if the patch fails. If any is missing, use the agent for inventory and drafting only. A local [[Home Server AI Agents]] deployment faces the same question as a larger [[Sandbox Integrity]] program: can you close the loop without assuming the assistant's fix worked? **Why it matters:** a fast patch proposal is not a safe, applied patch.

## Evidence-to-reliance gate (2026-11-05)

[Yorke's public-service assurance preprint](https://arxiv.org/abs/2611.06655) tests eight GPT-4o configurations on 1,200 UK parliamentary questions across 21 policy topics. Reported accuracy spans 68.2–70.3%, but 24.3% of questions change label across otherwise unchanged repeats; the share routed for human review varies from 0.9% to 41.0% under the reported extraction procedure. The author also analyzes 37 UK/EU guidance documents and argues that accuracy requirements often miss answer stability, shared error and review routing. This is a specific classification task and document sample, **not** a Texas district validation.

Before trusting an AI-produced aggregate in a decision: (1) repeat a fixed, approved test set across runs and configuration changes; (2) compare against independently human-coded anchors, not just another model; (3) record how many items actually reach qualified review and why; (4) test whether category shares and the **decision** change; and (5) name who may reject the evidence before it becomes policy. These checks extend [[Human Review Checkpoints]] and [[Balanced Governance]]. **Why it matters:** a stable-looking average can conceal unstable decisions and an effectively empty appeal lane.

## Quick Adoption Readiness Scorecard

| Dimension | Check | Score (1-5) |
|-----------|-------|-------------|
| Governance Inversion | Combined inversion score < 12, no single dimension ≥ 4 | |
| Attestation Readiness | All 5 questions answerable for 3 most consequential actions | |
| Instruction Bleed | No untested cross-module interference in prompt-composed systems | |
| Verification Co-evolution | Verification updated since last model upgrade | |
| Cross-Model Convergence | Failure modes tested across ≥ 2 models | |
| Use Case Clarity | Bounded workflow with clear inputs, outputs, and limits | |
| Data Readiness | Data quality, privacy, and consent addressed | |
| People Readiness | Users trained, consent obtained, feedback channel open | |
| Guardrail Readiness | Human review checkpoints, escalation paths, override capability | |
| Measurement Readiness | Success metrics, failure metrics, monitoring plan | |
| Evidence Interface | Independent artifacts, permissions, untested areas, and verification traces | |
| Usable Authority | Clearance owner, first-use timestamp, and appeal/stop pathway documented | |

**Adoption readiness threshold:** All dimensions ≥ 3. Any dimension at 1-2 requires remediation before deployment.

## Best Supporting Sources

- **["The Governance Inversion Hypothesis"](https://arxiv.org/abs/2606.26117)** — Frimpong, June 2026. Four inversion mechanisms: authority fragmentation, symbolic governance, externalized control, authority paralysis.
- **["Governing Actions, Not Agents"](https://arxiv.org/abs/2606.26298)** — Salfeld-Nebgen, June 2026. Attestation-based governance model: independently attested evidence at consequential action points.
- **["Instruction Bleed: Cross-Module Interference in Prompt-Composed Agentic Systems"](https://arxiv.org/abs/2606.26356)** — Lin & Liu, June 2026. Compositional Behavioral Leakage formalized and measured.
- **["The Verification Horizon: No Silver Bullet for Coding Agent Rewards"](https://arxiv.org/abs/2606.26300)** — Wang et al., June 2026. Verification must co-evolve with generation.
- **["Divergent Recommendations, Convergent Diagnoses"](https://arxiv.org/abs/2606.26116)** — Jack et al., June 2026. Cross-model failure convergence as practical governance signal.
- [[Responsible Deployment]] — The practical governance loop: use, measure, improve, govern.
- [[Human Review Checkpoints]] — Where and when humans must review AI decisions.
- [Astra Is Hard to Monitor](https://thezvi.substack.com/p/astra-is-hard-to-monitor), Zvi Mowshowitz, September 2026 — monitorability degradation makes evidence channels beyond chain-of-thought necessary.
- [Cognition helps Devin test its own work with GPT-6 Astra](https://openai.com/index/cognition-devin-testing-with-astra), OpenAI, September 2026 — vendor case study showing an evidence-interface pattern: simulator recordings, test reports, and explicit untested areas.
- [Now everyone can put data to work](https://openai.com/index/put-data-to-work), OpenAI, September 2026 — Data agent announcement useful as a checklist for governed data access, semantic layers, dashboards, and permission enforcement.

## Practical Examples

- **Governance Inversion Audit:** A hospital deploying AI for clinical prescribing scores their governance: Authority Fragmentation = 4 (IRB, pharmacy committee, IT security, and compliance all have partial authority), Symbolic Governance = 3, Externalized Control = 2, Authority Paralysis = 4 (any change requires 3 committee approvals). Combined = 13 — governance inversion. Remediation: single accountable authority with escalation timeouts.

- **Attestation Gate:** Before an AI coding agent deploys to production, it must present: (1) test results from an independent CI system (not its own tests), (2) a human code review approval, (3) a security scan from a separate tool. All three are independently attested, cryptographically bound to the deployment intent, and evaluated by a deterministic policy. No attestation = no deployment.

- **Cross-Model Failure Convergence:** An e-commerce platform tests product recommendations across Claude and ChatGPT. They disagree on 68% of specific recommendations, but both agree that a particular brand is failing due to "discoverability" — it never reaches the model. Fixing the discoverability issue lifts visibility on both models. Cross-model convergence turned disagreement into actionable signal.

## Risks / Limits

- Attestation-based governance creates its own bottleneck — requiring independent evidence for every consequential action may be infeasible at AI decision speeds.
- The Governance Inversion Hypothesis is conceptually rigorous but not yet empirically tested at scale — the four mechanisms may not compound as predicted.
- Cross-model convergence on failure diagnosis doesn't prove the diagnosis is correct — models may share training data biases.
- The adoption readiness checklist is a framework, not a guarantee — the gap between assessment and deployment can hide edge cases.

## Related Pages

- [[Responsible Deployment]]
- [[AI Use Case Evaluation Rubric]]
- [[Human Review Checkpoints]]
- [[Practical AI]]
- [[Balanced Governance]]
- [[Agentic Workflow Patterns]]

### Audit the measurement before gating a skill (2026-11-27)

[Zhang and Long's source-code audit of SkillsBench](https://arxiv.org/abs/2611.33943) reanalyzes 7,554 public trials and flags grader dependence, placeholder skill directories and extra built-in skills in a harness. After multiple-testing correction, no task-level negative effect was statistically significant in their pooled analysis; a proposed gating rule's apparent 2–3 percentage-point gain did not replicate significantly on held-out runs, and a shuffled-label control produced a larger apparent gain. This is a preprint audit of **one benchmark**, not proof every skill is useful. Before removing a team skill because one test failed, record the actual loaded instructions and tools, freeze the grader, run paired trials, report uncertainty and test the decision rule on held-out work. [[Human Review Checkpoints]] remains necessary even with a favorable benchmark. **Why this matters:** a clean dashboard of pass rates can mislead when the measurement system itself changes the outcome.

## Tags
#practical-ai #responsible-ai #tools #governance #counterarguments
