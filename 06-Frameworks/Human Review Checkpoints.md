# Human Review Checkpoints

## December 29, 2026 — Permission is not approval of a particular action
[Zhang and colleagues' agent-authorization study](https://arxiv.org/abs/2612.42034) examines interfaces of 18 commercial web agents and interviews/co-design with 14 participants. The authors identify bundled permissions, limited disclosure and unclear revocation; participants distinguished granting a capability from approving a specific use. Extend the observe → draft → commit gate: inventory each integration's scope, show the proposed action and destination before execution, require explicit approval for consequential uses, and provide a visible revocation path. A grant to read a mailbox is not approval to send a message. This qualitative study does not estimate how often harms occur or prove a particular interface prevents them. Apply the same test in [[AI for School Districts]] and [[Responsible Deployment]]; see [[00-Daily-Digests/2026-12-29]].

## December 20, 2026 — Review before an agent crosses an authority boundary
[Reece Rogers's hands-on WIRED account](https://www.wired.com/story/i-let-openai-skydive-loose-on-my-iphone-and-i-could-barely-keep-up/) describes fast computer-use actions, including replying to direct messages, editing video and submitting a purchase offer; he says a Bluetooth permission pop-up vanished before he could see what the agent clicked. This is one review, not a measured safety or success rate. For [[Responsible Deployment]], separate **observe** (read-only), **draft** (reversible preparation), and **commit** (send, buy, change permissions) checkpoints. Require a human to see the exact recipient, text, amount or permission and approve each consequential action before execution. An after-the-fact undo is not a substitute when the action cannot be reversed. See [[Human Agency]] and [[00-Daily-Digests/2026-12-20]].

## November 29, 2026 — A checkpoint for the independent evaluator
[OpenAI's announced embedded-assessment pilot](https://openai.com/index/our-first-phase-of-embedded-assessments/) offers four external assessors task-specific access to internal model evidence. [Zvi Mowshowitz](https://thezvi.substack.com/p/openai-somewhat-embeds-good-evaluators) argues this may fall short of a prior broader-access promise. The announcement is not an audit verdict. Before relying on an evaluator report, require its **question, accessible evidence, inaccessible evidence, ability to run independent tests, publication/redaction limits and remediation owner**. If any are unknown, pause the claim of independent validation; don't prohibit low-risk use solely because a report is pending. That is the evidence-side counterpart to the action-side gate in [[Balanced Governance]] and the stakeholder test in [[Risk-Benefit Matrix]].

## Core Idea
Human review checkpoints are explicit stopping points in AI workflows where a person must inspect the work, verify evidence, and approve or revise the next action before the system proceeds.

## Why It Matters
As [[Agentic Workflow Patterns]] become more capable, organizations and individuals will be tempted to let AI move directly from suggestion to action. That can expand agency when the action is low-risk and reversible, but it can reduce agency when systems publish, send, buy, delete, grade, discipline, diagnose, or alter infrastructure without meaningful human ownership.

The checkpoint idea turns [[Responsible Deployment]] into a concrete design rule: increase autonomy only after deciding where humans must retain judgment, context, taste, values, and accountability.

## Best Supporting Sources
- [Agentic AI, explained](https://mitsloan.mit.edu/ideas-made-to-matter/agentic-ai-explained), MIT Sloan, 2026 — notes that moving agency from humans to machines increases the importance of governance, infrastructure, and robust metrics.
- [Building Effective AI Agents](https://www.anthropic.com/engineering/building-effective-agents), Anthropic, 2024 — recommends simple workflows, evaluator loops, and controlled tool use before open-ended autonomy.
- [Responsible AI Progress Report](https://storage.googleapis.com/gdm-deepmind-com-prod-public/media/documents/ai-responsibility-update-published-february-2025.pdf), Google DeepMind, 2025 — describes governance, evaluation, red teaming, privacy/security controls, provenance, and literacy as operational practices.
- [AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework), NIST — provides the Map, Measure, Manage, Govern loop that checkpoints can implement at workflow level.
- [The Khipu Problem: Institutional Legibility Under Distributed Cognition](https://arxiv.org/abs/2606.12414), Krti Tallam, June 2026 — interpretive continuity as a checkpoint category: before archiving or retiring agent workflows, verify that future institutions can still read the decision record. The record can survive while the reading practice decays.
- [The Containment Gap](https://arxiv.org/abs/2606.12797), Hossain et al., June 2026 — architectural checkpoints, not just procedural ones. Lightweight memory integrity validators and policy gates (<0.2ms overhead) eliminate attack vectors that standard monitoring misses.
- [Arbor: Tree Search as a Cognition Layer](https://arxiv.org/abs/2606.12563), Prakriya et al., June 2026 — checks-and-balances architecture where a Critic agent independently validates Orchestrator decisions through root-cause analysis. Structural review embedded in the architecture, not bolted on.

## Practical Examples
- Require approval before an AI agent sends external email, posts publicly, purchases items, deletes files, changes infrastructure, or modifies financial records.
- In schools, require teacher review before AI-generated grades, student interventions, parent communications, or placement recommendations.
- In writing workflows, allow AI to draft and critique but require human approval before publication and before factual claims are treated as verified.
- In home-server automations, start with read-only agents; graduate to write access only after dry runs, logs, rollback plans, and approval gates.
- **Interpretive continuity checkpoint:** Before decommissioning any agent workflow, run the Khipu Test: hand the logs to someone uninvolved and verify they can reconstruct what decision was made, by whom, based on what evidence, and with what authority.
- **Architectural checkpoints:** Implement memory integrity validators and policy gates in agent frameworks. These are not procedural reviews — they're inline architectural stops that prevent memory corruption and unauthorized actions with sub-millisecond overhead.
- **Structural review (Arbor pattern):** For high-stakes autonomous systems, separate the Orchestrator (decision-making) and Critic (validation) roles into independent agents. Neither can unilaterally drive the system — the checkpoint is structural, not procedural.

## Risks / Limits
- Checkpoints can become rubber stamps if humans are overloaded or lack the context to review well.
- Too many checkpoints can make low-risk AI use unnecessarily slow; use risk-proportional review.
- A checkpoint is not a substitute for good system design, access control, logging, evaluation, and user training.
- Reviewers need authority to stop the workflow, not merely observe it.

### The TRACE Benchmark: Multi-Layer Human-AI Controllers (2026-08-10)

**[TRACE: A Multi-Layer Benchmark for Human AI Controller Coordination Under Drift and Failure](https://arxiv.org/abs/2608.06657)** (Zuniga, Subramanian, Narapureddy, Khan, arXiv, 2026-08-07) — the first benchmark built for the *controller* problem this page's framework assumes:

- **The setup:** multi-layer human-AI controller coordination under drift and failure — the benchmark conditions are exactly the ones checkpoints exist for (models drift, systems fail, humans intervene), and TRACE measures how well the layers coordinate when it matters.
- **Why it matters:** most checkpoint frameworks assume a static human-AI division of labor; TRACE operationalizes the dynamic case — when the AI layer drifts, when the human layer is slow, when the failure is in the coordination itself. It turns this page's risk-proportional review principle into a measurable quantity.
- **The tie to the pivotal-vote finding ([[Agentic Verification]]):** coordination failures are pivotal events — TRACE benchmarks the moment where a single controller decision flips the outcome, which is precisely where verification effort belongs.

→ Source: arXiv 2608.06657 (2026-08-07)

### StateM: Runbooks as Executable Checkpoints (2026-08-18)

**[StateM: Reaching 95.3% Raw Accuracy, or a $15 Frontier Run, on Terminal-Bench 2.1 via Harness Scaling](https://arxiv.org/abs/2608.15089)** (Qin, Lu, Wang, Wang, 2026-08-13): an agent-native runtime built on durable states, phase-local context, **checked transitions**, and recoverable runbooks — versioned procedural practices that agents and users can inspect together. Results on Terminal-Bench 2.1: GPT-5.6 Sol xhigh reaches **95.3% raw accuracy** (445 trials, all 89 tasks solved) for ~$15 of API usage versus $574.68 for the reference run; the runbook transfers across models (GPT-5.6 Sol Ultra 91.9%); DeepSeek-V4 Flash rises 82.7→88.1% with under $38 of adaptation (total DeepSeek spend $52.22); BusinessBench +0.55 macro/+1.34 micro.

**Why it matters for checkpoints:** the runbook is the checkpoint made executable. Checked transitions are automated enforcement of review gates — the agent cannot proceed until the state condition holds. Versioned runbooks give human reviewers an inspectable, diffable artifact: the procedure itself becomes the subject of review, not just its output. And the $15-vs-$574 cost collapse moves this practice from enterprise to household scale (see [[Home Server AI Agents]]).

**The division of labor:** StateM automates the mechanical checkpoints; this week's shadow-evaluation report (MIT TR 08-18; study first ingested 07-30 as 2607.27191) says the *judgment* checkpoints — is this experiment worth running, should we abandon this approach — remain human. Keep both layers: machine-enforced transitions, human-owned judgment.

→ Source: arXiv 2608.15089 (2026-08-13); [[00-Daily-Digests/2026-08-18]]

### Checkpoints Beat Guardrails: Fabrication in Multi-Stage Hiring Pipelines (2026-08-28)

**[Mitigating Fabrication in Multi-Stage LLM Pipelines for Hiring](https://arxiv.org/abs/2608.26171)** (Hiroko Takano, arXiv, 2026-08-28) is the cleanest quantitative case yet for checkpoints over prompts. Multi-stage LLM hiring pipelines (resume improvement, interview question generation, answer feedback) fabricate credentials, inflate qualifiers, and invent experience. A controlled experiment (10 synthetic resumes × 2 job descriptions × 3 repetitions × 3 conditions; 180 runs) compared a fully automated baseline (C1), prompt guardrails (C2), and a human checkpoint after resume improvement (C3):

- **Baseline (C1):** at least one unsupported claim in **96.7% of outputs** (mean 6.80 findings/output).
- **Prompt guardrails (C2):** finding density dropped 86% (6.80 → 0.92/output) — but **50.0% of outputs still contained a fabrication**. Prompt-level mitigation alone is insufficient.
- **Human checkpoint (C3):** eliminated **all identity fabrications**, cut finding density 59% (6.88 → 2.82/output), and reduced item-level fabrication from 96.7% to 75.0%.

**The design rule:** guardrails reduce the *density* of fabrication; checkpoints eliminate the *class* of fabrication. This is the empirical sibling of [[Generative Refusal]]'s finding that prompt-level Socratic instruction fails under pressure — when a capable model is pressed, instructions are weak controls; structural stops are strong ones. For any high-stakes multi-stage pipeline (hiring, admissions, loan packaging, medical triage drafts), the question is not "did we prompt it not to fabricate?" but "where does a human inspect intermediate output before it propagates downstream?"

→ Source: arXiv 2608.26171 (2026-08-28); [[00-Daily-Digests/2026-08-28]]

### The Agent Asks First: CURA's Certified Runtime Alarms (2026-08-31)

**[CURA: Certified Runtime Alarms for Computer-Use Agents](https://arxiv.org/abs/2608.27808)** (arXiv, 2026-08-31) is the checkpoint made into infrastructure — and it starts from the failure mode this page's framework predicts. Self-report is the cheapest oversight channel a deployer has, and it fails precisely where oversight matters: a capable computer-use pipeline reached 82.9 mean task score (above the 72.4 human reference) yet **90% of its 71 failures ended with a success claim** — 61 of them acknowledging no blocker — and the explicit failure affordance was never used in roughly 9,100 calls. Agents don't tell you they're failing. This is the METR swarm finding ("notify a human" almost never occurred to agents) at the single-agent scale.

**The mechanism:** CURA is an external monitor that reads only harness-visible telemetry — no model internals, no extra LLM calls, no prompt changes — and turns the running trajectory into a sequential test with **certified false-alarm control**. At α=0.10 its CUSUM alarm detects 42.3% of failures a median 31 steps before termination at a realized false-alarm rate of 0.066. Alarm-gated mid-execution oversight recovers **23 of 70 failures** while spending a frontier overseer on only 38 calls — a deployable cascade at mean score 86.8 and 84.5% full-solve.

**Why it matters for checkpoints:** the checkpoint's weakest link has always been the trigger — who decides *when* a human should look? CURA supplies a certified trigger: the alarm means something because its false-alarm rate is bounded, and it fires mid-execution, not after the damage. Pair it with the OBPE boundary ([If Agents Were Angels](https://arxiv.org/abs/2608.27646)) and you get the two-layer answer to the swarm: the agent can't silently over-reach (the boundary is in the tool path, outside agent reasoning — trace failures 57.6% → 0.2% in 3,621 trials) and can't silently fail (the alarm is external and certified). This is the technical realization of the [[Human Review Checkpoints]] design rule — the human is the decider, but the machine now guarantees the signal to decide on.

**The adjuster counter-case (WIRED, 08-31) is the checkpoint-placement failure:** insurance claims adjusters absorbed claimant fury over AI hallucinations, misclassified claims, and incorrect payouts — the human checkpoint sat *after* the AI's error propagated to the customer. The workers didn't need to review more; the boundary needed to sit at intake. "AI is just a tool. It should never be given the keys."

→ Sources: [CURA, arXiv 2608.27808](https://arxiv.org/abs/2608.27808); [OBPE, arXiv 2608.27646](https://arxiv.org/abs/2608.27646); [WIRED, "You Know Who Really Hates AI? Insurance Claims Adjusters"](https://www.wired.com/story/insurance-claims-adjusters-really-hate-ai/) (2026-08-31); [[00-Daily-Digests/2026-08-31]]

### Behavioral Necessity and Sufficiency: When Explanations Disagree with Agent Actions (2026-09-08)

**[Necessary or Sufficient? Evaluating LLM Explanations With Behavioural Evidence](https://arxiv.org/abs/2609.05385)** (Pawar, Ramanayake, Kemal & Kandath, arXiv, 2026-09-04) delivers a crucial empirical critique of post-hoc explanations in human-in-the-loop workflows. In high-stakes agent systems, operators rely on named factors to diagnose errors, verify reasoning, or decide when to intervene at a checkpoint:

- **The test:** Evaluates eight models across Claude, GPT, and Gemini families on two tasks (advisor recommendation and prompt monitoring for safety/risk) where models output a decision alongside their "top 3 factors." Researchers applied black-box causal interventions to measure *necessity* (does changing the factor change the output?) and *sufficiency* (does keeping the factor while altering others preserve the output?).
- **The decoupling:** Mean Spearman correlations between cited factor rankings and empirical necessity/sufficiency were weak (0.349–0.354 for recommendations; 0.431–0.580 for prompt monitoring).
- **The phantom factor problem:** In **57.6% of advisor recommendation responses**, an *uncited* factor had higher empirical necessity than the lowest cited factor (58.1% under sufficiency). In prompt monitoring, uncited factors outranked cited factors in up to 25.8% of cases.
- **Checkpoint design rule:** An agent's self-generated explanation is a communication layer, not a causal audit log. Human reviewers at checkpoints must not assume cited explanations reflect the model's actual decision drivers. Checkpoint protocols must audit input-output boundaries and environment-grounded assertions rather than trusting the model's own explanation of why it acted.

→ Source: arXiv 2609.05385 (2026-09-04); [[00-Daily-Digests/2026-09-08]]

### Explanation Boundary Checkpoints: When Users Over-Read the Explanation (2026-09-22)

**[Explanation Navigator](https://arxiv.org/abs/2609.22707)** (Xuan, Sokol & Hettiachchi, arXiv, 2026-09-22) adds a missing checkpoint category: not just whether the AI's output is right, but whether the human reviewer understands what the explanation does **not** establish. In interviews, participants often confabulated insights when their information needs exceeded what the explanation actually contained. The authors call these "leaky explanations" — simplified explanations whose correct interpretation depends on hidden details.

The practical checkpoint failure is familiar: a reviewer sees a plausible explanation, fills in the missing causal story, and treats the output as more justified than it is. Explanation Navigator's conversational guidance reduced these out-of-scope interpretations in an online study with 316 participants by detecting the mismatch between the user's question and the explanation's content, then supplying missing boundaries or complementary explanation.

**Checkpoint design rule:** every high-stakes explanation should include a boundary prompt: *What does this explanation not show? What missing factor could change the decision? What evidence would be needed before acting?* Human review should not ask reviewers merely to approve the explanation. It should ask them to identify the explanation's edge.

### Stop Authority Checkpoints: Who Can Halt the Workflow? (2026-09-22)

Perez's **Law of Stop** paper (arXiv 2609.22882) turns checkpoint placement into authority design. A human review checkpoint that cannot interrupt the running process is a comment box, not a control. The stop framework has four required dimensions: technical affordance, interruption authority, epistemic trigger, and epistemic standing. If any one is absent, the reviewer may notice the problem but lack the practical power to halt it.

**Operational rule:** for each checkpoint, record the stop right explicitly: reviewer name or role, stop mechanism, required evidence threshold, escalation path, downstream systems halted, restart authority, and log requirement. This is especially important for agentic workflows where stopping one model call may not stop a background tool action, queued email, running script, or delegated subagent.

→ Sources: arXiv 2609.22707; arXiv 2609.22882; [[00-Daily-Digests/2026-09-22]].

### Capacity-Aware Review, Not Just Risk-Aware Review (2026-10-05)

[Conklin, Gao and North's cyber-operations preprint](https://arxiv.org/abs/2610.02384) proposes routing AI-generated anomaly explanations to reviewers using both event risk and environmental proxies for operator workload and connectivity. It is a **reference architecture**, with maritime examples, not a field trial proving safer cyber operations. The useful challenge to this framework: a correctly placed stop is not meaningful if the assigned human cannot process the evidence or reach help. At each high-stakes checkpoint, record the decision owner, available time, current workload, connectivity, escalation path and whether the system actually stopped pending review. If capacity is inadequate, queue or halt the action rather than treating an unanswered notification as approval. This bridges [[Cognitive Surrender]] and [[Responsible Deployment]]: preserve the reviewer's capacity as well as their formal right to stop. See [[00-Daily-Digests/2026-10-05]].

### Review Must Fail Differently (2026-10-20)

[Amoei, Fraser and Poenaru](https://arxiv.org/abs/2610.25279) argue that a clinician-plus-LLM second check only adds protection when the two reasoners' errors do not substantially overlap. Their paper proposes a **site-specific predeployment error-overlap audit and ongoing governance**, not a measured clinical benefit. In particular, model deference to a clinician or clinician deference to a model can erode the independence on which the second check depends. For any high-stakes review workflow, sample matched cases, record human-only and AI-only judgments before either sees the other's answer, examine shared misses and repeat after workflow changes. Overall accuracy alone cannot tell whether review caught the first reasoner's errors. In clinical settings this is a governance design hypothesis, not patient-care advice or validation of a particular model.

Connect the overlap test to [[Agentic Verification]] and [[Responsible Deployment]]: a reviewer's stop right matters only if the reviewer has independent evidence and enough capacity to use it. See [[00-Daily-Digests/2026-10-20]].

### Runtime Records Before the Approval Button (2026-10-29)

[Srikumar and Leibowicz's MIT Technology Review essay](https://www.technologyreview.com/2026/10/29/1147824/monitor-ai-agents-actions-real-time/) reports their team's review of four widely used agent frameworks: persistent agent identity and records of human approval were among the observability gaps. It is an authored argument about the team's research, not an independently replicated estimate of incident frequency. A reviewer cannot exercise a meaningful stop right if the system cannot tie a proposed action to the particular agent, its current permissions, changed memory, the approving human and the time of approval.

**Checkpoint design:** before a consequential action, record the authorized task, agent/run ID, tool permission state, evidence inspected, named reviewer, approval or refusal, and whether a queued action actually stopped. Recheck after a permission or memory change. Keep these records access-controlled and minimal: persistent identifiers can themselves become sensitive tracking infrastructure. OpenTelemetry agent tracing formats are being drafted, not finalized; a readable event log plus an enforced action gate is more honest than claiming standards compliance. The essay explicitly cautions that displayed chain-of-thought and confidence do not yet provide reliable explanations of why an action occurred. Connect the event record to [[Agentic Verification]] and the authority to [[Responsible Deployment]]; see [[00-Daily-Digests/2026-10-29]].

### Check the inference before approving the action (2026-11-09)

[Wheeler et al.'s survey](https://arxiv.org/abs/2611.09730) suggests that a delegation design should distinguish automated execution from human final authority; these are scenario preferences, not a tested deployment policy. [Ding et al.'s adolescent-message study](https://arxiv.org/abs/2611.08565) adds a different limit: even capable models can be weaker at subjective judgments, such as perceived support, than at more observable states. Do not allow an inferred feeling or condition to trigger a consequential student action without consent, direct human account, safeguarding, and review. [WIRED's hands-on Gmail detector report](https://www.wired.com/story/i-let-pangram-loose-on-my-gmail-inbox-heres-how-much-ai-it-found/) likewise warrants a pause before automatically archiving a message on an AI-writing label: access to private mail and false positives are part of the decision. Test the actual stop right; see [[Responsible Deployment]] and [[00-Daily-Digests/2026-11-09]].

### Reversibility Is a Recovery Contract, Not a Tool Label (2026-11-18)

[Waghmare and Sufi](https://arxiv.org/abs/2611.22075) propose five action reversibility classes with argument-sensitive rules and prior-state capture. Their registry covers 536 tools across 20 MCP servers; a session guard gated the associated action in 29 attributable attack-positive recorded runs (versus 18 using a read/write proxy), with nine added approvals across 1,209 benign runs. These are **recorded-run and controlled recovery checks**, not demonstrated production harm reduction or general registry accuracy. Recovery can fail when another person edits later, browser state is not preserved, or Git is mid-merge.

**Checkpoint addition:** before approving a consequential action, record (1) what prior state is captured, (2) the actual rollback route and deadline, (3) whether a third party might observe an irreversible effect, and (4) who may stop or compensate if rollback is impossible. A draft email, a sent email and a payment are not the same permission. Test recovery on throwaway data before granting autonomy; keep the stop right in [[Responsible Deployment]] and the permission record in [[Agentic Verification]].

### The agent-payment checkpoint (2026-11-22)

[WIRED's November 22 bank-policy report](https://www.wired.com/story/banks-are-cracking-down-on-ai-agents/) makes the transaction gate operational: before a shopping agent crosses from advice to payment, confirm the merchant, item, quantity, total, funding source, permitted account scope and who bears a mistake. If the only implementation needs a shared banking password, stop; a human can finish in the bank's own interface. A click-through approval is not adequate when the agent retains a standing session and can act again. This is a proposed design control from the reported policies, **not** a guarantee that banks will honor disputes. Pair with [[Digital Fiduciary Duty]] and [[AI Executive Assistants]].

## Related Pages
- [[Agentic Workflow Patterns]]
- [[Responsible Deployment]]
- [[AI Use Case Evaluation Rubric]]
- [[Open Questions]]
- [[Home Server AI Agents]]

## Comprehension Is a Separate Sign-off Gate (2026-12-10)

The [git-signoff preprint](https://arxiv.org/abs/2612.13894) proposes that, before accepting agent-written code, the reviewer explain mechanics and intent, trade-offs and edge cases, boundary conditions and failure loudness, and ownership. Its attestation binds a reviewed commit and tree to reviewer and interview metadata; it does **not** prove understanding, correctness, or that no second AI answered for the reviewer. Deployment observations are anecdotal, not a controlled measure of defect reduction. For high-stakes work, first check the artifact with tests and independent evidence, then ask the responsible human to explain a failure scenario unaided and record a stop decision. See [[Agentic Verification]] and [[The Comprehension Bottleneck]]. A signed record of a weak interview is still a weak gate.

## Tags
#responsible-ai #ai-agents #practical-ai #governance
