# AI Use Case Evaluation Rubric

## Core Idea
A rubric for judging AI use cases by agency gain, user need, evidence, risk, privacy, operational fit, human oversight, cost, and learning value.

## Product-evidence boundary (2026-11-23)

[Palia, Gully and Brooks](https://arxiv.org/abs/2611.26923) distinguish an agent benchmark result from evidence about a *deployed product* with specific tools, permissions, safeguards and users. Their practitioner analysis and twelve illustrative contexts identify six evaluation challenges; the proposed transparency record is a reasoning aid, **not a validated safety certificate**. Add four fields to each rubric decision: exact product configuration and exposure; the harm the test actually measures; how outcomes are checked outside the test harness; and which deployment decision the evidence can support. A model score cannot by itself authorize a connected workflow. Cross-check [[Agentic Verification]] and [[Responsible Deployment]].

## Why It Matters
Use-case selection is where responsible optimism becomes operational. A strong AI use case should expand human capability, have a clear user need, be measurable in context, and preserve accountability. Weak use cases create adoption theater: impressive demos, hidden review costs, brittle workflows, and avoidable risk.

## Best Supporting Sources
- [Worden et al., LLM-generated misconception hints](https://arxiv.org/abs/2612.21169) (2026-12-13 preprint) — randomized comparisons with correctness-only feedback and existing teacher hints; evaluate against both baselines rather than treating the first improvement as superiority to teachers.
- [Baena, Torres and Ch’incaro, Sustainable Intervention Points](https://arxiv.org/abs/2612.20213) (2026-12-12 preprint) — proposes comparing human review locations by downstream leverage, cognitive load, skill retention and error amplification; framework, not a proven scoring instrument.
- [AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework), NIST, 2023/2024 — supports risk-proportional mapping, measurement, management, and governance.
- [Impact of Generative AI in Software Development](https://services.google.com/fh/files/misc/dora-impact-of-generative-ai-in-software-development.pdf), Google/DORA, 2025 — emphasizes feedback loops, trust, and outcome measurement during AI adoption.
- [Navigating the Jagged Technological Frontier](https://mitsloan.mit.edu/sites/default/files/2023-10/SSRN-id4573321.pdf), Dell’Acqua et al., 2023 — shows why every use case needs task-boundary testing: AI can help inside its frontier and hurt outside it.
- [AI Opportunities Action Plan](https://www.gov.uk/government/publications/ai-opportunities-action-plan/ai-opportunities-action-plan), UK Government, 2025 — frames public-sector AI adoption around opportunity, infrastructure, adoption capacity, and safeguards.

## Practical Examples
- For an AI math-hint pilot, preregister the eligible students and compare three conditions where ethical and feasible: correctness-only feedback, existing teacher hints, and teacher-approved generated hints. Track correction on the next attempt and the next unassisted item, plus reviewer time and erroneous hints. The published ASSISTments result is a reason to test locally, not permission to upload student responses to a new vendor. See [[Agency Expansion Framework]] and [[Human Review Checkpoints]].
- Score candidate use cases on agency gain, measurable outcome, data sensitivity, reversibility, human review burden, and learning value.
- Require a baseline before rollout: how is the task done now, how good is it, and what failure modes already exist?
- Start with low-risk augment tasks before high-consequence automation.
- Write a stop condition: when should the AI workflow pause, escalate, or be turned off?

## Risks / Limits
- A use case can be efficient but agency-reducing if it removes human voice, discretion, learning, or appeal.
- ROI claims are often inflated when review time, integration work, privacy risk, and error handling are ignored.
- The rubric should be updated after each pilot; static checklists decay as tools and workflows change.

## Specify the Instrument (August 2026)

The rubric's measurement dimension has a hidden variable: the instrument itself. Two August papers converge on the same lesson — a verdict is a joint property of the system and the measuring stick:

- **2608.21382 (There Is No Neutral Harness):** twelve open-weight models scored 31–89% depending only on which of 26 equally defensible harness configurations was used; config-fragile items carry 95.7% of adjacent-model score gaps; 4 of 12 models reach rank one under some configuration.
- **2608.23641 (instrument vs model):** holding outcomes and models fixed and varying only the prompt-format instrument, measured model preferences shift with the instrument — 15 welfare outcomes × 8 models × 5 instruments × 5 runs.

**Rubric addition — the Instrument Specification clause:** every evaluation record must state the instrument (harness config, prompt format, evaluation protocol, model version) alongside the score. Two use cases with the same score but different instruments are not comparable; a use case whose pilot "failed" under one instrument may be mis-measured, not deficient. Before comparing evaluations across vendors, teams, or quarters, check the instrument is held fixed — if it isn't, the comparison is noise.

This converts the rubric's "measurable in context" criterion from an aspiration into a protocol: measure, and record how you measured.

→ Sources: [There Is No Neutral Harness](https://arxiv.org/abs/2608.21382), [How much of a measured AI preference is the model, and how much is the instrument?](https://arxiv.org/abs/2608.23641)

## Sim-to-Real Validation Gate (2026-09-23)

[A held-out Upworthy headline A/B-test study](https://arxiv.org/abs/2609.25010) compared a ten-persona LLM panel with a plain no-persona LLM prediction on **399 tests with distinguishable outcomes**. The no-persona baseline did better at ranking variants (Kendall tau 0.361 versus 0.084; top-choice accuracy 49.2% versus 34.6%). It is a preprint about aggregate headline clicks, not a verdict on all persona research or individual preference prediction.

**Add to the rubric:** before buying synthetic-persona or AI-simulation tools, name the real-world outcome, retain a no-persona baseline, preregister a held-out test, and report uncertainty and evaluation-set exclusions. If the elaborate simulation cannot beat the simple baseline on actual behavior, do not use its vivid explanations to stand in for evidence. For creative workflows, pair this with [[Creativity]]'s narrative-ownership check and [[AI Field Experiment Evidence]]'s insistence on observed outcomes.

## Outcome Ownership and Parallelism Gates (2026-10-06)

[Didion, Garaialde and Coyle](https://arxiv.org/abs/2610.03722) report two experiments distinguishing the *feeling* of controlling a computer's immediate action from judgments of responsibility for its later outcome. Their abstract reports no pre-reflective sense of agency over the final effect, even where participants judged they caused a meaningful outcome after a specific instruction. Add to the rubric: identify the person accountable for the final effect, show the sequence from command to consequence, and provide time and means to review or stop before externally visible effects. This is a design implication, not a measured safety improvement for deployed agents; pair with [[Human Review Checkpoints]].

[Jack Clark's Import AI 475](https://importai.substack.com/p/import-ai-475-swarm-scaling-google) summarizes Toby Ord's swarm-scaling analysis: parallel agents can trade higher total token use for lower elapsed time, with coordination costs. Before approving a swarm use case, compare **same-task** elapsed time, total tokens/cost, review time, error duplication and quality against one agent. Do not book a theoretical wall-clock gain as a measured productivity gain. **Why this matters:** a fast workflow that obscures responsibility or consumes more review than it saves is not automatically agency-expanding. See [[The Participation Problem]] and [[00-Daily-Digests/2026-10-06]].

## Whose success does the benchmark measure? (2026-10-15)

[Whose Data, Whose Benchmark?](https://arxiv.org/abs/2610.19268) audits 16 evaluation resources. Its abstract reports that all 16 documented source-user context but none operationalized the intended *target user's* context. In paired scoring experiments, meaning-preserving answer variants changed DROP exact-match accuracy from 100.0% to 33.3% under the tested setup. Those are findings about the studied resources and scoring examples, not a universal drop in model capability.

**Rubric amendment:** name both the people who supplied the benchmark's content and the people the deployment is supposed to serve. Before treating a vendor score as fit-for-purpose, run a small, consented local set of equivalent answers and contexts, with human review for meaning rather than exact string alone. Record the benchmark version, scoring rule, subgroup/context coverage and failures. In schools, do not upload identifiable student responses to a vendor benchmark as a shortcut; use approved, de-identified or purpose-built test items with privacy review. Cross-check [[AI and Inequality]] and [[AI Field Experiment Evidence]].

## Count Escaped Defects, Not Just Minutes (2026-10-28)

[Lijo's preprint](https://arxiv.org/abs/2610.35942) argues that the stopwatch alone misprices AI assistance. Its ledger pairs *time saved* with *excess escaped defects* and asks what defect cost would erase a claimed saving. Reanalysis of public METR developer-study data yields a reported slowdown of 19% or 24% depending on the estimand (34% without adjustment for a chance imbalance). In a small prespecified AI-reviewer experiment on SEC-filing briefs, telling the reviewer that the AI drafter made tenfold fewer errors led it to check seven fewer of nine figures and let a wrong figure through in 22.5% of briefs versus none in the comparison described in the abstract. These are the paper's reported results, not a universal rate for human reviewers or school workflows.

**Rubric amendment:** log drafting, review, correction and post-release repair time separately. Predefine consequential error types, review a blinded sample against source material, and compute the *break-even defect cost* for each workflow. If errors can affect student placement, author reputation or public decisions, do not trade quality for seconds saved. The Macmillan staff accounts in [WIRED](https://www.wired.com/story/macmillan-staff-say-the-publisher-threw-a-party-for-a-workplace-ai-assistant-that-was-later-killed/) are a reason to run this test, not themselves a time-savings estimate. See [[Work]] and [[AI Field Experiment Evidence]].

## Time-to-act and consequence gates (2026-11-03)

[Import AI 479](https://importai.substack.com/p/import-ai-479-spacewar-low-latency) summarizes the [Realtime-Bench paper](https://arxiv.org/abs/2610.22155): 50 interactive tasks (30 web, 20 game) under wall-clock, paused-clock and token-clock conditions. The newsletter reports its top model passed 36% under wall-clock conditions, while some high-reasoning models approached 70–80% when time was paused. Those are benchmark results relayed by a newsletter, not observed performance in district operations; the tasks and model mix may not match a local workflow. Add to a use-case review: time from observation to action, how rapidly state can change, whether delay increases loss, who has a manual takeover, and whether the *full workflow* passes a timed local test. A fast answer in a frozen benchmark is not evidence that the agent can act before a deadline.

Pair this with [expert interviews on evaluation-based governance](https://arxiv.org/abs/2611.00465): predeclare the metric that stops or changes deployment and the person empowered to act. Log not just a score but the consequence of crossing it. Check [[Balanced Governance]], [[Human Review Checkpoints]] and [[Task-Level AI Adoption]]. **Why this matters:** an agent can be accurate too late, and an evaluation can be accurate but powerless.

## Related Pages
- [[Agency Expansion Framework]]
- [[Responsible Deployment]]
- [[Risk-Benefit Matrix]]
- [[AI Field Experiment Evidence]]
- [[Task-Level AI Adoption]]
- [[The Expression Gap]] — score what a system expresses, not what it claims to encode; unexpressed capability is unverifiable

### Fix the baseline and watch the judge (2026-11-12)

[Chen, Zheng and Zhu](https://arxiv.org/abs/2611.14333) analyze 1,260,967 blind Chatbot Arena votes from May 2023 to August 2024 on fixed model pairs. The share of votes calling *both* fixed models bad rose by 1.71 percentage points per month while the stronger model's share of decisive votes stayed flat in their comparisons. The authors' interpretation is that evaluators' absolute standard shifted; it does **not** show a specific current model improved or declined, nor does Arena measure district instructional quality. For any institutional AI pilot, keep a stable set of real, approved test cases and a versioned rubric; report absolute pass rates alongside pairwise preference, model version, reviewer and date. An apparent drop in satisfaction may reflect model changes, rater expectations or task-mix changes—investigate rather than assume. See [[AI Tutor Evaluation Checklist]] and [[Human Review Checkpoints]].

## Audit the grader before optimizing the agent (2026-12-25)

[Martin, Hasanbeig and Henley's spreadsheet-agent preprint](https://arxiv.org/abs/2612.40017) reports an audit with five finance experts and 75 dimension-level judgments. The authors' abstract says experts often accepted explicit, evidence-visible rubric verdicts yet distrusted an illegible table that passed four of five dimensions; their revised rubric matched six of seven re-created study verdicts, compared with four for the initial rubric. These are small, specialized assessments, not validated district rubrics. For a consequential use case, first show the task output and criterion evidence to domain reviewers; add a holistic **unusable despite passing components** veto, record disagreements, and version the scoring rules before any optimization loop. For education, independently verify the exact TEKS and student-work boundary rather than borrowing the finance rubric. See [[AI Field Experiment Evidence]] and [[Human Review Checkpoints]]. **Why this matters:** improving a measured score can make the wrong target look more convincing.

## Tags
#practical-ai #responsible-ai #tools

## Three evidence boundaries for a proposed use case (2026-12-21)

[Pei's exploratory mathematics-curriculum audit](https://arxiv.org/abs/2612.30135) used deterministic extraction, a constrained model mapping and a selected O*NET data-scientist skills benchmark. Its 1,463 course-scope-valid rows describe **written** objectives in one five-course pathway, not enacted lessons, student achievement or Texas standards alignment. Before scoring an education use case, record the exact source documents and grade/course TEKS, the comparison benchmark and why it fits, a human-checked sample of mappings and disagreements, and a separate measure of what students actually learn. Do not turn an occupational-skills proxy into a curriculum-quality verdict. See [[Education]] and [[AI Field Experiment Evidence]].

The same boundary discipline applies outside the classroom. [WIRED's wearable-surveillance reporting](https://www.wired.com/story/expired-tired-wired-smartglasses-ethics/) distinguishes accessibility uses from third-party recording: score bystander consent and retention separately from wearer benefit, and verify vendor privacy claims before procurement. [WIRED's data-center reporting](https://www.wired.com/story/expired-tired-wired-why-people-hate-data-centers/) adds local water, electricity, ratepayer and civic-acceptance costs to the infrastructure ledger; reported pledges and contested proposals are not measured outcomes. Cross-check [[Digital Fiduciary Duty]] and [[Compute and Agency]]. **Decision rule:** a use case advances only when its benefit, consent boundary and external costs each have evidence matched to the actual deployment—not a convenient proxy.
