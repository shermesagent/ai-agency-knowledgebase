# AI Tutor Evaluation Checklist

## January 1, 2027 — Verification and legible challenge

- **Check the work, not whether the notebook executes:** [Oh's AI Co-Educator framework](https://arxiv.org/abs/2612.50306) proposes a Verification Contract: state the task, predict a result by hand, try a counterexample, explain the outcome and leave a reproducible record. Its public-data dry run and synthetic model stress test found that a leakage probe was often unavailable because solutions omitted shifted-test output. This is a higher-education ML assignment design, not a validated K–12 tutor impact study; adapt the *verification habit* to an age- and standard-aligned task, not the college notebook itself.
- **Distinguish student reasoning from answer uptake:** In a [165-student experiment](https://arxiv.org/abs/2612.50525), Socratic questioning elicited deeper descriptions of learned reasoning strategies but more frustration; answer-providing conditions had higher argument scores, with the advantage concentrated among substantial incorporation of AI wording. Ask students to defend a claim in their own words, provide an opt-in more-direct hint, and record whether challenges felt productive rather than adversarial. Do not infer delayed transfer or a K–12 effect. See [[Education]] and [[The Comprehension Bottleneck]].

## December 31, 2026 — Independent learning and peer agency

For any AI tutor pilot, separate **completion today** from **independent performance later**. [Zheng et al.'s four component studies](https://arxiv.org/abs/2612.47352) report a 74% later independent-solving rate after solving alone versus 47% after seeing an answer; a same-learner/same-skill comparison produced a nine-point gap. These are study-specific comparisons, not a district effect size, and the authors did **not** measure classroom learning. Pre-register a delayed, unaided, comparable-skill check, with an accommodation-sensitive alternative where unaided access is not the instructional target. Compare process and later transfer, not just the number of tasks finished. See [[Education]] and [[The Comprehension Bottleneck]].

Also vary *who takes initiative*. In a [128-participant 2×2 study](https://arxiv.org/abs/2612.47716), a more competent AI learning peer improved reported team and individual post-tests but weakened perceived equality; high agency combined with high competence reduced learner control and increased mental demand and effort. Before deployment, compare student-invited hints with unsolicited interventions, log who initiates each turn, and ask learners whether they can disagree, redirect or stop. These experimental post-tests do not establish long-term classroom benefits. Link the control check to [[Human Agency]] and [[Education]] rather than assuming a high-performing peer is automatically empowering.

## December 24, 2026 — Argumentation and independent transfer
- **Agency test:** [ArgueSpark's N=41 controlled study](https://arxiv.org/abs/2612.39477) reports more evaluative and challenging dialogue moves and greater written uptake of opposing perspectives versus peer-only groups. Ask whether the tool solicits a student claim *before* supplying counterarguments, and whether the student can revise and explain a position afterward; this study does not establish delayed learning or K–12 effectiveness.
- **Dependency and privacy test:** [Interviews with 20 university students](https://arxiv.org/abs/2612.38248) describe social pressure to use AI, perceived skill erosion and privacy-for-personalization tradeoffs. Make unaided demonstrations and a no-student-records test part of the pilot; these interviews do not quantify how many students lose skills.
- **Evidence audit:** [A review of 202 creativity-support papers](https://arxiv.org/abs/2612.38000) found claim-to-evidence alignment could coexist with scarce evidence of lasting effects. Score immediate dialogue, delayed unaided performance, and data handling separately. Map any local task to the exact applicable TEKS and approved district tool; see [[Education]], [[Cognitive Surrender]] and [[AI Field Experiment Evidence]].

## November 25, 2026 — Test autonomy and subgroup experience
- **Choice of help:** Can learners dismiss or delay a reflection nudge and still request assistance? An [18-student co-design workshop](https://arxiv.org/abs/2611.31573) identified timing, attention and user control as design tensions, not proven improvements in learning.
- **Independent demonstration:** Ask learners to solve or explain a comparable item *without* AI. A [randomized university graph-algorithm interface study](https://arxiv.org/abs/2611.31899) analyzed 282 post-task questionnaires: visual structure improved unadjusted usability and perceived-effectiveness ratings, not efficiency, satisfaction or post-use emotion. Ratings do not prove learning gains or K–12 transfer. Check results by device, prior chatbot experience and accessibility needs before rollout.
- **Cross-session data:** If the tutor tracks prior answers to avoid cumulative disclosure, specify minimum retention, access, deletion and review of false blocks. A [ledger-defense preprint](https://arxiv.org/abs/2611.31429) reports lower variant leakage in simulations and small live tests, but no added live benefit for split requests beyond a per-session gate. Do not put student work into unapproved tools. See [[AI Tutors]] and [[Education]].

## Core Idea
An AI tutor evaluation checklist helps schools and educators decide whether a tutoring tool actually supports learning, protects students, and fits instructional goals before procurement or classroom rollout.

## Why It Matters
[[AI Tutors]] are a promising agency-expansion use case, but education requires more caution than casual productivity tools. A tutor can expand feedback and practice, but it can also give wrong explanations, collect sensitive data, or train students to outsource thinking.

## Best Supporting Sources
- [Artificial Intelligence and the Future of Teaching and Learning](https://www.ed.gov/sites/ed/files/documents/ai-report/ai-report.pdf), U.S. Department of Education, 2023 — emphasizes teacher judgment, equity, privacy, and instructional goals.
- [Brave New Words](https://www.penguinrandomhouse.com/books/740806/brave-new-words-by-salman-khan/), Salman Khan, 2024 — optimistic practitioner case for AI tutoring.
- [The Tutoring Effectiveness Index](https://arxiv.org/abs/2605.30666), Shim and Lee, June 2026 — four-signal evaluation (keyword ratio, step density, question rate, reasoning depth) that achieves 81.9% accuracy without training. Demonstrates that standard RL alignment can destroy tutoring quality.
- [Special-R1: RL for Special Education](https://arxiv.org/abs/2605.30670), Lee et al., June 2026 — disability-inclusive design must be structural, not bolt-on. Five disability profiles with persona-aware prompting and Thinking Rewards.
- [EUDAIMONIA: Social AI Design Code](https://arxiv.org/abs/2605.30654), Huang et al., June 2026 — even frontier models violate 27-31% of social design checks. Use for evaluating tutor dependence/intimacy risks.
- [Evaluating and Improving Pedagogical Fit in LLM-Based AI Tutors](https://arxiv.org/abs/2608.05411), Barlog, Craig, and Peng, 2026-08-05 — introduces the Pedagogical Suitability Index (PSI; 0.557–0.638 for a weak baseline). Correctness is not pedagogy: a tutor can be accurate yet misaligned with a learner's foundation, pacing, or course sequence. PSI-driven feedback improved 82.3% of 62 weak tutor cases.
- [Teaching Intro AI When the Tools Can Do the Homework](https://arxiv.org/abs/2608.05175), Pisan, 2026-06-26 — UW Bothell CSS 382 redesign: in-class exercises, reflective writing, defended projects, and a Student Bill of Rights negotiated with students. Assessment rebuilt for a world where the tool completes the old homework.
- [[Responsible Deployment]] — deployment pattern for pilots and review.

## Practical Examples
Before approving a tutor, check:
- **Learning fit:** aligned to curriculum, standards, and teacher goals.
- **Pedagogy:** gives hints, scaffolds reasoning, and encourages metacognition instead of answer dumping.
- **Signal-based quality:** measure thinking depth (reasoning:answer word ratio ≥ 3:1), step density, question rate (≥ 2-3 questions per interaction), and reasoning depth. Use internal signals as quality gates before expensive RL training — see TEI framework.
- **Disability-inclusive design:** does the tutor adapt its teaching style for different learner profiles? Persona-awareness must be architectural (in system design), not bolt-on. Test with at least 2-3 disability profiles.
- **Social design safety:** does the tutor encourage independence or dependence? Does it know when to escalate? Check for harmful intimacy, engagement-maximizing behaviors, or emotional bonding that serves the platform rather than the student — use EUDAIMONIA-style design checks.
- **Accuracy:** handles misconceptions, uncertainty, and citations transparently.
- **Privacy:** minimizes student data, clarifies retention, and supports district requirements.
- **Equity:** works for multilingual learners, students with disabilities, and varied reading levels.
- **Human escalation:** tells students when to ask a teacher or adult.
- **Evidence:** includes pilot data, pre/post measures, teacher feedback, and incident review.
- **Pedagogical fit before accuracy:** score candidate tutors with the PSI dimensions against your actual curriculum — does it adapt to where the learner is, not just answer correctly? Weak-fit tutors are fixable: PSI feedback improved 82.3% of weak cases in the evaluation study (2608.05411).
- **Assume the homework is done:** if the tool completes your old assignments, evaluation must move to in-class performance, defended work, and reflective writing; a negotiated Student Bill of Rights gives students a legible contract for what is and isn't theirs (2608.05175).

## Risks / Limits
- A checklist is not proof of effectiveness; it is a gate for safer pilots.
- Student outcomes should be measured over time and compared with realistic alternatives.
- Teachers should be part of tool selection, prompt design, and ongoing review.

## Related Pages
- [[AI Tutors]]
- [[Education]]
- [[AI for School Districts]]
- [[Responsible Deployment]]

### Add the Visibility Dimension: PAD's Trace Taxonomy (2026-08-17)

The Prompt Analytics Dashboard paper (PAD, 2608.13587) adds the *visibility* dimension this checklist's monitoring items gesture at but don't operationalize. PAD's compact trace taxonomy for student–LLM writing interaction — misuse signals (copy-paste without revision), goal-alignment cues (prompts aimed at actual learning goals), revision effort — gives teachers three legible signals for "is this cheating, learning, or working?", rendered in overview / week-outcome / drill-down views co-designed with six EFL instructors. Its governance design choice deserves a checklist slot: micro-explanations that tell teachers *why* a trace is flagged, deliberately built to reduce over-surveillance.

**Why this belongs on the evaluation checklist:** an AI-tutor evaluation that lacks a visibility criterion will score products on capability while ignoring the teacher's ability to see and steer — the exact failure Moxie-era relational products and black-box dashboards share. PAD supplies the pattern: visibility with a brake.

**Checklist additions:**
1. **Trace visibility:** does the tool expose student–LLM interaction (prompts, revisions) to the teacher in a compact, legible form?
2. **Signal taxonomy:** can the teacher distinguish misuse, goal-alignment, and revision effort without reading raw logs?
3. **Explanation design:** does the dashboard explain its flags (micro-explanations) rather than just emit alerts?
4. **Surveillance brake:** what design elements reduce over-monitoring (aggregation, retention limits, teacher control of views)?
5. **Evidence basis:** are any claimed learning effects backed by outcome studies rather than feature demos — the Moxie lesson ([[Family and Personal Life]])?

→ Source: [Student-ChatGPT Interaction Visible: Designing a Teacher Dashboard for EFL Writing Education](https://arxiv.org/abs/2608.13587) — arXiv, 2026-08-17 ([[00-Daily-Digests/2026-08-17]])

## Add the Calibration Dimension: Fluency vs. Risk Weighting (2026-08-24)

This week's evidence gives the checklist its second missing dimension: **calibration — whether the tutor's confidence and risk-weighting match its actual competence.** The visibility dimension (PAD) tells teachers what students are doing; calibration tells evaluators what the tool *knows it doesn't know*.

Two studies define the failure mode. "When Vocabulary Comprehension Fails Clinical Reasoning" (2608.20345): models understand 76–82% of Gen-Alpha vocabulary but calibrate only 64–72% of clinical risk — a 10–14 point gap (p<.001, d>0.48) — with the largest misses in minimization (43pp) and sarcasm masking (29pp); humans miss by 3 points. "Can Legal AI Know When It Is Wrong?" (2608.21089) introduces the High-Confidence Error Rate: Meta AI wrong on 31.7% of legal verdicts at a mean confidence of 9.1/10 — the "inertia of confidence." A tutor that sounds sure is not a tutor that is sure.

**Checklist additions:**
1. **Confidence calibration:** does the tool state calibrated confidence — and does it flag low-confidence or out-of-domain inputs rather than answering fluently?
2. **Risk-domain weighting:** does the tool's risk vocabulary match its risk behavior? (Understanding a teen's minimization is not the same as catching it.)
3. **Error-rate audit:** has the vendor published an HCER-style measure (wrong answers delivered with high confidence) for your domain and student population?
4. **Refusal pattern:** does the tool decline when stakes exceed its calibration — and is the refusal explainable ([[AI Writing Partners]]' "no-answer is a feature" lesson)?
5. **Evaluation literacy:** does the product teach students to evaluate its outputs (the post-instrumental capacities), or does it present itself as authoritative?

→ Sources: arXiv 2608.20345, 2026-06-14; arXiv 2608.21089, 2026-08-21 ([[00-Daily-Digests/2026-08-24]])

## Instructional Authority Profile (2026-09-23)

[Instructional Governance by Design](https://arxiv.org/abs/2609.26098) is a **position/framework paper**, not a K–12 outcome trial. It proposes six dimensions for educational AI: pedagogical grounding, AI instructional authority, human accountability and control, learner agency and cognitive engagement, context and boundaries, and evaluation visibility/revision. Its cases are computing and first-year engineering tools; a district should adapt and test rather than assume transfer to younger students.

For an [[AI Tutors]] pilot, document who approves the tool's content, whether it may assess or only coach, what students must do without it, what the teacher can inspect/correct, which class data can enter the system, and how errors trigger revision. This converts a generic 'teacher in the loop' promise into a testable governance profile. Pair the profile with [[Education]]'s concern about completion versus durable learning: a well-governed tutor must show learning evidence, not just clean outputs.

## Add the Unaided Retest Gate (2026-09-29)

[Chatbot Engagement Does Not Always Beget Metalearning](https://arxiv.org/abs/2609.32739) reports a preregistered randomized experiment in the US, India, and Singapore (~2,200 participants) on identifying out-of-context image misinformation. A Socratic chatbot improved immediate discernment most (d = 0.097, p = .023); all three intervention formats reduced false-claim sharing. On an **unaided retest one week later**, the chatbot advantage did not persist, with the chatbot arm declining relative to control. This is media-literacy evidence, **not a K–12 tutoring outcome trial**; its useful transfer is an evaluation design, not a vendor-effect estimate.

Add to the [[AI Tutors]] pilot checklist: pretest; randomized or comparable alternative condition; immediate measure; **delayed, unaided measure on both seen and unseen items**; subgroup results; and an explicit decision rule for scaling. Count faster in-session corrections as assistance, not as evidence of independent skill transfer. Use public or district-approved de-identified materials in any demonstration; do not send student responses to unapproved tools. See [[AI Field Experiment Evidence]].

## Diagnostic Feedback Gate (2026-10-08)

[Zhao, Jiao and Xu](https://arxiv.org/abs/2610.09460) analyzed 3,041 higher-education computer-science responses to 50 open questions. Across three commercial LLMs, rubric sub-scores were strongly correlated (r = 0.82–0.99), while model feedback identified misconceptions in 5–7% of responses versus 15–31% for instructors. Feedback stayed uniformly positive across quality levels. This is a preprint on college computing, **not** evidence of K–12 model performance or an approved grading system.

Add a diagnostic gate before any tutoring or feedback pilot: on approved de-identified exemplars, have educators independently annotate the underlying misconception and a useful next question; then blind-review the model's feedback for correct diagnosis, instructional next step and appropriate uncertainty. Report diagnostic recall and false alarms by item type alongside score agreement. Never treat a detailed rubric or pleasant tone as proof of learning support. This extends the correct-answer trap on [[Education]] and the delayed unaided transfer check on [[AI Field Experiment Evidence]]. No identifiable student work belongs in an unapproved external service. See [[00-Daily-Digests/2026-10-08]].

## Child Verification Gate (2026-10-16)

[Liu et al.'s game-based probe](https://arxiv.org/abs/2610.21233) observed children aged 8–10 using AI suggestions in a biological-knowledge reasoning game. Its **preliminary** evaluation found different response pathways by presentation style: partner-like interaction tended toward direct questions, while tool-like interaction was more associated with seeking evidence. The abstract does not give a participant count or demonstrate that either style improves later learning. Do not treat this as a Texas K–12 tutoring trial.

Add an observable check to any approved pilot: when a tutor supplies a plausible but questionable hint, can a learner **ask for evidence, check another source, revise the answer, and explain the revision unaided**? Record those actions separately from satisfaction or chat volume. Compare interaction styles without assuming that a friendlier persona is safer; require teacher review, accessible materials, and district-approved handling of any student interaction data. This extends [[AI Tutors]] and the delayed unaided gate in [[AI Field Experiment Evidence]].

## Item Verification Versus Teacher Readiness (2026-11-19)

[VeriMath](https://arxiv.org/abs/2611.23456) used 4,555 Vietnamese Grade 12 mathematics reference items and 50 generation requirements; its abstract reports verifier-accepted drafts for 47 of 50 requirements per run, while strict expert teacher-readiness acceptance reached **up to 56.8%**. This preprint supports a *two-gate evaluation design*, not a claim that generated items meet Texas TEKS: (1) independently verify computation, answer, format, and the **exact currently applicable TEKS expectation**; (2) ask teachers to blind-review readability, cognitive demand, misconception value, accessibility, and classroom fit. Count both gates separately. Do not put identifiable student responses in an unapproved system. See [[Education]], [[Risk-Benefit Matrix]], and [[00-Daily-Digests/2026-11-19]].

[Hegeman et al.'s preregistered study](https://arxiv.org/abs/2611.23618) found a mismatch between the uncertainty display best calibrated for one 94%-accurate image classifier and the display that improved novices' later unaided calibration (N=300). The task was judging white-blood-cell images, **not** K–12 tutoring. In any approved learning pilot, test the model's own reliability and students' later independent reasoning separately; never use deliberately misleading probabilities as a classroom recommendation on this evidence alone. See [[AI Field Experiment Evidence]].

## Decision-alignment gate for simulated students (2026-12-14)

[Beyond Behavioral Similarity](https://arxiv.org/abs/2612.17355) evaluates nine student-simulation approaches across OULAD, EdNet KT3 and ASSISTments (27 settings). Its authors report that the best approach had almost no agreement with observed rankings for limited-support allocation; dominant outcome categories made aggregate re-engagement and readiness agreement look high despite poor individual identification. No setting met all applicable criteria. This is preprint evidence about simulations and personalized-learning decisions, **not a trial of a classroom tutor or Texas student outcomes**.

Before relying on simulated learners to approve an intervention, predefine the *actual decision* (who receives support, which follow-up, who needs outreach, or who is ready to advance). Compare decisions from simulated continuations with observed, appropriately consented/approved continuations, especially for the students who would receive or lose support; report disagreement and subgroup false exclusions, not only average behavioral similarity. Use district-approved handling of student data and human review of consequential placement decisions. Cross-check [[AI Field Experiment Evidence]] and [[Human Review Checkpoints]].

## Tags
#ai-education #responsible-ai #practical-ai #risk
