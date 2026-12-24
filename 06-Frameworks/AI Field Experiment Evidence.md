# AI Field Experiment Evidence

## December 24, 2026 — Claim–measure matching before outcome claims
[Yang, Kleinman and Harteveld's scoping review](https://arxiv.org/abs/2612.38000) traced 1,741 claims in 202 CHI creativity-support papers to supporting evidence. The authors found 88% directly aligned, but many claims were narrowly about participant perceptions; lasting effects were rarely supported by later evidence. **Direct alignment is not proof of durable benefit.** An education contrast is [ArgueSpark](https://arxiv.org/abs/2612.39477): its N=41 controlled comparison reports different in-session dialogue acts and written uptake of opposing views, not delayed retention or broad K–12 effects. For any [[Education]] pilot, pre-register separate endpoints for observed behavior, product quality, student perception and later unaided performance; never promote a short-term proxy into a learning claim. See [[AI Tutor Evaluation Checklist]] and [[00-Daily-Digests/2026-12-24]].

## Core Idea
AI field experiment evidence is empirical research that tests AI tools in realistic work or learning settings, measuring changes in quality, speed, learning, teamwork, or decision-making rather than relying only on benchmarks or anecdotes.

## Why It Matters
A Superagency-style knowledgebase needs optimism that can survive measurement. Field experiments such as customer-support AI, consultant tasks, team product work, tutoring pilots, and software-development studies help separate genuine agency expansion from novelty effects, hype, and vendor claims. They also reveal the jagged frontier: AI can help dramatically on some tasks while hurting performance on others.

## Best Supporting Sources
- [Generative AI at Work](https://www.nber.org/papers/w31161), Brynjolfsson, Li, and Raymond, NBER, 2023 — studies AI assistance in customer support and finds larger gains for less-experienced workers, suggesting democratization of tacit expertise.
- [Navigating the Jagged Technological Frontier](https://mitsloan.mit.edu/sites/default/files/2023-10/SSRN-id4573321.pdf), Dell’Acqua et al., 2023 — shows large gains for consultants inside the AI frontier and worse performance outside it.
- [The Cybernetic Teammate](https://www.nber.org/papers/w33641), Dell’Acqua et al., NBER, 2025 — examines generative AI in team settings and expertise formation.
- [AI tutoring outperforms in-class active learning](https://www.nature.com/articles/s41598-025-97652-6), Scientific Reports, 2025 — randomized education study showing tutoring gains in one authentic setting.
- [Impact of Generative AI in Software Development](https://services.google.com/fh/files/misc/dora-impact-of-generative-ai-in-software-development.pdf), Google/DORA, 2025 — emphasizes feedback loops, trust, and measuring software-delivery outcomes rather than assuming AI improves everything.

## Practical Examples
- Before expanding an AI pilot, define baseline quality, time, satisfaction, learning, error, and review metrics.
- Segment outcomes by novice/expert users, task type, and risk level; averages can hide who gains and who loses.
- Treat negative or null results as design information: redesign prompts, training, workflow boundaries, or escalation paths.

## Risks / Limits
- Field studies can be context-specific; do not generalize across domains without replication.
- Short-term productivity gains may mask long-term deskilling, overreliance, or hidden review costs.
- Sponsored or vendor-adjacent studies need extra attention to methods, incentives, and measured outcomes.

## The Shadow Evaluation (2026-08-05)

**The experiment:** A consortium (Princeton, Cornflower Labs, UK AI Security Institute, Toronto, UC Berkeley, Georgetown CSET, Johns Hopkins, Golden Gate Institute for AI, AI Digest, Stanford) ran Claude Opus 4.8 in an OpenClaw harness against **two unpublished NeurIPS 2026 submissions** — a shadow evaluation: can a frontier agent do the research, as opposed to the engineering?

**The result:** Personas paper scored **2 ("Reject")**; TabPFN paper scored **1 ("Strong Reject")**. Jack Clark's reading of the failure mode: the agent **committed to narrow research paths early, ignored synthetic feedback, and could not reverse out of unpromising approaches** — "good engineers, poor researchers." The result rhymes with earlier Anthropic shadow evals and Import AI's own "First Proof" (#445) and RSI (#455) threads: "the singularity could be delayed" — unverifiable research craft, not formalizable capability, is the frontier bottleneck.

**Why it's a field experiment:** This is field-experiment methodology applied to *agent capability* rather than human outcomes: real (unpublished) task materials, an instrumented harness, blinded evaluation, and an institutional consortium to make the measurement repeatable. The design lesson for AI field experiments: **evaluate the agent on the task class you actually care about (creative research), not the benchmark that exists.** The finding also validates the wiki's existing negative-result discipline: null results are design information — here, they locate taste, problem selection, and reversal-of-commitment as the human comparative advantage.

→ Source: Import AI 467 (Jack Clark, 2026-08-03). See [[00-Daily-Digests/2026-08-05]] (Good Engineers, Poor Researchers) and [[Pacing the Frontier]].

## Related Pages
- [[Agency Expansion Framework]]
- [[AI Use Case Evaluation Rubric]]
- [[Work]]
- [[Education]]
- [[AI Tutors]]

### The Unit of Evidence Is the Human–AI Team (2026-08-17)

Two sources expand the field-experiment frame beyond solo-model outcomes. "AI Evaluation Should Work With Humans" (2608.13577) argues the dominant paradigm — evaluating superhuman autonomous performance — implicitly optimizes for replacing humans, and that the evaluation target should be human–AI team performance instead; that is a measurement-level restatement of this page's premise that the interesting outcomes live in the interaction. BCM (2608.13598) contributes method: ~9,000 trajectories across six software-engineering agents, with behavioral-consistency measurement as a distinct axis from task success — a reminder that field evidence should track *consistency* (does the intervention behave like a stable treatment?) as well as *effect*.

**Why this belongs on the field-experiment page:** an intervention's measured effect depends on the evaluation target you choose. If the target is team performance, the experiment design changes at every layer — outcome variables, treatment arms, and the baseline (human alone vs. human+AI) all follow.

**Implications:**
1. **Specify the team as the unit.** For AI-adoption experiments, the primary outcome should be team-level (quality, speed, learning) with the human in the loop, not model-standalone benchmarks ([[Superagency]]).
2. **Measure consistency as a covariate.** BCM's cross-task vs. within-task distinction suggests field studies should report stability across task variants, not just mean effects ([[Agentic Verification]]).
3. **The paradigm choice is a values choice.** Eval targets encode which future the field optimizes for — replacement or augmentation — so experimenters should state theirs ([[Human Agency]]).

→ Sources: [AI Evaluation Should Work With Humans](https://arxiv.org/abs/2608.13577), [BCM: Measuring Cross-Task Behavioral Consistency in Language Model Agents](https://arxiv.org/abs/2608.13598) — arXiv, 2026-08-17 ([[00-Daily-Digests/2026-08-17]])

### Evaluator precision is part of the intervention (2026-09-25)

[When Evaluators Cry Wolf](https://arxiv.org/abs/2609.28478) reports an internal production evaluation program at MagicSchool, not an independent learning-outcome trial. Across 21 deployed LLM-as-judge evaluators, the authors report that repeated-run unanimous-fail panels, judge-model selection, and softened rubrics cut confirmed false-positive flags by 99% and improved per-flag precision from 0.6% to 49%. An **egregious-failure set** still registered 100% capture for all 21 evaluators. These are promising operational metrics, but the benchmark and egregious cases are synthetic; 100% capture on that set is not proof of perfect real-world safety.

This is a measurement design lesson for [[AI Tutors]] and [[Agentic Verification]]: a flagging system that overwhelms reviewers with false alarms consumes the attention needed to find consequential failures. Before scaling an educational AI pilot, track reviewer time, confirmed precision, and recall on an independently reviewed, privacy-safe local sample; keep severe-case checks separate. Do not translate a cleaner alert queue into a claim that students learned more.

## Assisted Performance Is Not Retained Capability (2026-10-02)
[Welsch's two preregistered simulated-factory experiments](https://arxiv.org/abs/2610.00163) (N=200 and N=198) separate immediate outcomes from what users can do after an LLM advisor leaves. Participants with AI reported more confidence and understanding at lower effort; the first study improved company value but found no detectable prediction-accuracy difference. After withdrawal, an advantage depended on the comparator (repeating prior choices, not default settings). In the second study, fewer assisted participants went bankrupt; a small registered knowledge advantage was largely tied to remaining solvent. Within assisted groups, *altering* recommendations more often predicted stronger later unaided performance or knowledge; that association is not proof that altering advice causes learning.

**Pilot design:** predeclare three distinct outcomes—task result while assisted, explanation/prediction quality, and delayed unaided performance—with the same baseline and a fair comparator for each. Record when a participant challenges or changes the AI recommendation. This turns [[Cognitive Surrender]] and [[AI Coding Agents]] from intuitions into testable transfer questions. Simulation results do not establish K–12 classroom effects or production productivity gains.

## Benchmarks of Human Impact Still Need Field Validation (2026-10-16)

[ImpactBench](https://arxiv.org/abs/2610.20690) proposes expert-guided wellbeing metrics for simulated multi-turn teen/adult conversations: 809 metrics drawn from 26 benchmarks, applied to ten frontier LLMs across 48,540 conversations. The authors report desirable-behavior promotion in 68.7% of evaluations and harm avoidance in 53.1%; majority expert ratings agreed with an automated judge in 83.3% of reviewed cases (Cohen's kappa = 0.667). These are **benchmark evaluations**, not observed improvements or harms in real people. A public metric-to-transcript trail is valuable for checking a score's meaning, but judge agreement is not clinical or educational validity.

Use the benchmark as an *upstream screening* layer for [[AI Use Case Evaluation Rubric]], not a substitute for field evidence: predeclare the local outcome, stress-test teen/adult and contextual differences, independently inspect flagged conversations, then compare real assisted outcomes with an appropriate baseline and delayed unaided outcomes where learning is the goal ([[AI Tutor Evaluation Checklist]]). Do not upload identifiable student or staff conversations to an unapproved benchmark. The distinction between simulated behavior and lived impact is the core measurement boundary.

## Idea quality, judge preference and learning must be separate endpoints (2026-10-23)

[Chen and colleagues' scientific-ideation preprint](https://arxiv.org/abs/2610.30568) compares human–AI and human–human research teams using human and model evaluators, provenance analysis and participant surveys. Its abstract reports **no significant human-rated idea-quality advantage** for AI collaboration, while iterative revision improved quality. AI judges approximated human scores but disagreed on rankings and favored AI-assisted proposals without a parallel human-rated advantage. Participants associated firsthand collaboration with greater perceived usefulness but smaller efficiency gains than expected. These are reported findings in one research setting, not a general productivity estimate or evidence that AI never helps science.

For a pilot, predeclare separate outcomes: blinded human-rated final quality, revision gain from draft to final, judge–human ranking agreement, time spent, participant expectations and delayed unaided performance. Record collaboration provenance but do not assume readers can reliably infer it from output. An AI judge's favorable score should never be the only success criterion; [[Agentic Verification]] and [[The Judge Problem]] explain why the evaluator itself needs checking. In a peer-learning setting such as the [Aged Intelligence Society interview](https://www.wired.com/story/aged-intelligence-society-interview/), the same rule distinguishes compelling stories from demonstrated gains: measure whether participants can complete the task and catch a consequential error afterward ([[Family and Personal Life]]). No identifiable research, student or patient material belongs in an unapproved pilot.

## Preparedness Is Not a Clinical Outcome (2026-11-02)

[Tan and colleagues' prospective randomized preprint](https://arxiv.org/abs/2610.41437) compares a structured clinical-visit preparation agent with a minimally prompted chatbot using the same LLM. In the consented Google Health app study, 802 U.S. adults held 866 health conversations. Among 272 clinician-reviewed completed sessions, comprehensive preparation was 67.2% versus 50.6%; among 460 patient post-surveys, reported readiness was 73.8% versus 57.0%. These are percentage-point differences of 16.6 and 16.8 respectively, but from **different evaluation subsets**. Clinician and participant metrics were not significantly correlated. The authors report safety/appropriateness across arms; the abstract does not establish improved diagnoses, treatment or longer-term health outcomes.

Pilot rule: preregister both an independently rated task outcome and a participant-reported experience outcome, report denominators and missing responses separately, and do not collapse the two into one success score. A structured question list may improve the *visit handoff* while clinical benefit remains untested. Apply this measurement distinction to [[Healthcare]] and [[AI Use Case Evaluation Rubric]]; never copy private patient conversations into a district or unapproved evaluation system. **Why this matters:** agency means arriving with better questions, but confidence and clinical effect are different claims.

## Reliability Withdrawal and Team Assistance (2026-11-24)

[Liu's resilience framework](https://arxiv.org/abs/2611.28006), originally submitted September 7 and newly reviewed here, reanalyzes five public human–AI studies (1,074 analytic participants) to measure functional loss and recovery as AI advice becomes unreliable. It is a proposed measurement framework using existing study data, not a new K–12 trial. Add a planned challenge condition to field pilots: compare performance before advice degrades, during the challenge, and after the participant has a chance to recover; measure error recognition separately from confidence. Never intentionally degrade live advice in a consequential setting.

[Schumann and colleagues' September 8 team-forecasting preprint](https://arxiv.org/abs/2611.28009), also newly reviewed, reports a 34-baseball-game controlled task: proactive scouting agents improved winner-prediction accuracy for small teams but did not show a statistical change for run-total predictions. Domain, task and baseline skill matter; these results cannot establish benefits in school meetings or general workplace decisions. For a low-risk rehearsal, compare human-only and source-checking-agent discussions on a public-information task, recording claim accuracy, interruption burden and whether humans still catch a planted *practice-only* bad claim. [[Work]] and [[AI Use Case Evaluation Rubric]] should evaluate the team, not the bot's fluency.

### Audit the instrument and the reasoning interface (2026-12-01)

[Safety Benchmarks as Measurement Instruments](https://arxiv.org/abs/2611.39000) crossed five benchmark prompt sets with five scoring protocols for 13 open-source models. Its abstract reports more variation from scorers than prompt sets, shifting rankings for mid-ranked and domain-tuned models, and weaker agreement for contextual harms such as privacy. In a pilot, retain prompts, rubric, scorer version and reviewer disagreements alongside the score; do not treat one safety number as a stable property of a model. This is preprint benchmark evidence, not a deployment safety guarantee. [Glassbox](https://arxiv.org/abs/2611.38626) reports inspectable argument maps and user contestation, with no systematic accuracy loss versus chain-of-thought across its three benchmarks and two models. An argument map makes *stated* reasoning easier to challenge; it does not prove the map faithfully reveals the model's actual internal decision process. Test whether a human can identify and correct a planted error using public practice material, and measure time and error correction separately. See [[The Judge Problem]], [[Human Review Checkpoints]] and [[Balanced Governance]].

## Benchmark support versus student benefit (2026-12-17)

[StatValidBench](https://arxiv.org/abs/2612.26972) reports a gain from 320/432 supported answers to 369/432 on 72 simulated tasks across six models under a design-aware agent scaffold, plus comparisons on 20 public-data tasks. The denominator reflects repeated model-task evaluations, not 432 independent real-world users. Measure conclusion support against the underlying design before using AI-generated statistics in a decision brief; then separately measure whether a human reviewer catches errors and whether the decision improves. This preprint benchmark cannot establish field impact. [[Co-Intelligence]] needs an auditable inference, not just executable code.

[Learner Insight Tracing](https://arxiv.org/abs/2612.27012) evaluates whether short natural-language descriptions of a student's knowledge predict future work, with reported evaluation across 2,240 students and deployment of insights for 5,449 students to 451 volunteer teachers in a programming course. Prediction of future work and teacher access are distinct from accuracy for an individual student, teacher usefulness, changed instruction, or improved learning. A prospective, privacy-reviewed pilot should compare teacher decisions with/without an insight and measure errors and student outcomes; do not upload identifiable student work to an unapproved tool. See [[Education]] and [[AI Tutor Evaluation Checklist]].

## Tags
#research #practical-ai #augmentation #responsible-ai
