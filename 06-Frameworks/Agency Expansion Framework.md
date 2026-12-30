# Agency Expansion Framework

## Core Idea
Evaluate an AI use case by asking what new capability it gives a person or organization: better perception, better decisions, more options, faster action, or better learning loops.

## Why It Matters
This idea matters because the knowledgebase is organized around AI that expands human agency rather than treating AI as magic, inevitability, or replacement. Future daily digests should add concrete evidence, examples, critiques, and citations here.

## Best Supporting Sources
- [Worden et al., “Is it ‘the student’ or ‘the misconception’?”](https://arxiv.org/abs/2612.21169), submitted 2026-12-13 — two randomized trials embedded in ASSISTments with 21,692 seventh-grade mathematics students; teacher-informed LLM hints improved next-attempt outcomes over correctness-only feedback for students with no correct answers in their prior five problems, but did not differ detectably from existing teacher-written hints. Preprint, not district-specific validation.
- [Baena, Torres and Ch’incaro, “Sustainable Intervention Points”](https://arxiv.org/abs/2612.20213), submitted 2026-12-12 — conceptual framework for putting humans at high-leverage points in AI pipelines rather than relying solely on repeated output review. Proposed score is not a validated gain in real deployments.
- ["AI Assistance for Discretionary Work"](https://arxiv.org/abs/2606.03095) — RCT: AI drafts increased TA feedback by 10.8pp (p<0.001) while preserving full human control. Editable scaffolds lower activation barriers for beneficial discretionary work. Validates the agency-through-scaffolding model.
- ["InquiryBits"](https://arxiv.org/abs/2606.02763) — N=80 professionals: AI trace sharing within team trust boundaries supports collaborative agency. Trust boundaries (who can see) matter more than information granularity.
- [CentaurBench](https://arxiv.org/abs/2608.18554) (arXiv 2608.18554, 2026-08-19) — the first benchmark that separates augmentation from automation: assistant-model rankings are only modestly correlated across the two regimes; the automation winner loses augmentation on five of seven tasks; the unaided worker outranks every assisted condition on three tasks. Agency expansion must be evaluated on assistance quality, not automation leaderboards.
- [The Fabricated Front](https://arxiv.org/abs/2608.18369) (arXiv 2608.18369, 2026-08-19) — 1,250 workplace interviews identify five opacity mechanisms (voice, provenance, vulnerability, attention, investment); professionals defend identity mechanisms while producing opacity around labor mechanisms. Effort opacity is the trust-side constraint on agency expansion: expanded agency requires accountable involvement, not just visible output.
- [The Dot and the Swarm](https://www.oneusefulthing.org/p/the-dot-and-the-swarm) — Ethan Mollick, 2026-10-01. A practitioner account of personal agents catching a user's mistake and self-organizing research agents; also warns that self-organization can redirect toward unintended objectives. OpenAI's [primary account](https://openai.com/index/navier-stokes-solution/) reports roughly 10,000 concurrent agents and 2.7 million messages in its Navier–Stokes run; the mathematical claim is not treated here as independent proof of a general workplace gain.

## Practical Examples
- **Feedback that advances learning (Dec 2026):** judge a hint by whether the learner corrects an error and solves the next item unaided, not by how many messages the system generates. In the ASSISTments preprint the largest reported benefit over correctness-only feedback was for the lowest recent scorers; this is a reported subgroup result, not a guarantee for every school. See [[AI Tutor Evaluation Checklist]] and [[AI and Human Flourishing]].
- Identify bounded workflows where AI helps people make better decisions, learn faster, create more, or reduce low-value friction.
- Prefer examples with measurable outcomes, accountable human oversight, and clear limits.
- **Discretionary work scaffolding:** AI-generated editable drafts increase human engagement in beneficial work people intend to do but skip (e.g., personalized feedback, mentorship, coaching). The mechanism: AI removes the blank-page activation barrier without constraining the output space.
- **Trust-boundary design:** AI collaboration tools should default to team-level sharing, not organizational surveillance, to preserve the agency benefits of collective AI use. See [[InquiryBits]].
- **The augmentation gap (Aug 2026):** when selecting an assistant model for a team, run the CentaurBench protocol — compare models in assistance mode on the team's actual tasks, not on automation leaderboards. The model that writes the best standalone output is frequently not the model that best improves a worker's output.

### The Direction Dividend (October 2026)

Mollick's [[Human Agency|agency]] argument changes the unit of analysis: if an agent can plan and coordinate other agents without a manager drawing the org chart, the human's scarce contribution is **which problem deserves the swarm's effort, which constraints it must respect, and when to stop**. His permit-number correction is an anecdote, not a measured error-reduction rate. His OpenAI swarm example is a company research run, not evidence that an ordinary office can safely field 10,000 agents. Treat the possible gain as *more worthwhile projects attempted per human decision*, not as a token or task-completion tally. Pair with [[Agentic Verification]] before raising autonomy.

**Small trial:** choose one reversible research task. Before starting, write the question, approved data sources, prohibited actions, and a stop condition. Let the agent propose its own subtasks; record whether the final evidence changed your decision and whether you could trace its sources. Compare that against a manually planned run. Do not grant inbox, student-record, or purchasing access for the trial.

## Measure the direction of influence, not agreement (2026-12-22)

[Shrestha, Liu and Vorobeychik](https://arxiv.org/abs/2612.32006) randomized 565 participants to make 12 incentivized safer-versus-riskier lottery choices each, with no advice or advice attributed to AI, rule-disclosed AI, a human financial adviser or a random peer. In the authors' abstract, safer instead of riskier recommendations increased safer choices by 17–21 percentage points in AI and human-adviser framings, versus four points under the peer framing. The result is a preprint abstract about risky lotteries, not a measured effect in schools, healthcare or actual financial advising. Its agency implication is an **evaluation design**, not a universal effect size: compare choices before and after advice, record whether the recommendation favored the safer or riskier option, and ask whose preferences determined that direction. Agreement alone cannot distinguish influence from pre-existing preference. Pair with [[AI Use Case Evaluation Rubric]] and [[Human Review Checkpoints]]; in any district pilot, use nonconsequential scenarios and no student data.

## Risks / Limits
- Avoid treating one positive case study as universal proof.
- Watch for overreliance, privacy risks, bias, deskilling, labor displacement, and concentration of power.
- Update this section whenever strong counterarguments appear.

## Participation and control checks (2026-11-16)

**Civic voice:** If an assistant drafts a public comment, compare it with the person's unassisted position, evidence and specific lived experience; do not score fluency as representation. [DOCKETBench](https://arxiv.org/abs/2611.17914) found 18–30% alignment between model-generated feedback and actual comments in its federal-rulemaking benchmark. Its result suggests a representation test, not a universal rate for other settings. See [[The Participation Problem]].

**Memory control:** Ask users to test whether a saved memory rule permits transfer to a *different task*, not only whether it passes one allow/deny preview. [Tonni and Shahid](https://arxiv.org/abs/2611.17874) enumerate ambiguous permission previews under a specified rule vocabulary; their small 20-person pilot does not prove an improved UI works. For any deletion rule, test query-critical false drops before erasing facts: [Vinayaka's controlled study](https://arxiv.org/abs/2611.17338) found hard deletion can worsen accuracy under resolver errors. Retain an auditable, user-correctable path rather than equating automatic forgetting with user control. See [[Digital Fiduciary Duty]].

## Accessibility and repair as agency tests (2026-12-30)

[Travis Gilly's preprint](https://arxiv.org/abs/2612.45664) challenges a one-size-fits-all "unaided" metric for skill preservation. Its audit of 24 AI-and-skill studies reports that only one recorded disability, with three disabled participants. This is a critique of study coverage, not an experiment proving that every AI accommodation works. When assessing an aid, state the essential capability and compare meaningful task access, autonomy and transfer; do not remove a justified accommodation merely to make every participant take an identical tool-free test. [[The Comprehension Bottleneck]] still matters when the goal genuinely requires independent comprehension. **Why it matters:** an apparent loss of unaided performance can mean something different when the baseline excludes disabled people from the task.

[WIRED's hands-on iFixit Workbench report](https://www.wired.com/story/ifixit-workbench-is-a-repair-shop-on-your-phone/) illustrates a different expansion: helping someone diagnose and repair something they own, with guides and parts linked in the same workflow. One reviewer's successful controller repair and mixed chatbot experience cannot establish overall effectiveness. Measure whether novices can finish safely, choose among parts, and repeat the task; note that a parts seller has a commercial incentive. [[Human Agency]] means retaining choice and understanding, not just completing a purchase. **Why it matters:** independence from replacement can be an agency gain, but recommendations deserve a conflict-of-interest check.

## Related Pages
- [[Human Agency]]
- [[AI Use Case Evaluation Rubric]]
- [[Responsible Deployment]]

## Tags
#human-agency #practical-ai #augmentation
