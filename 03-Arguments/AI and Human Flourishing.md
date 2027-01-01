# AI and Human Flourishing

## Core Idea
AI supports human flourishing when it expands time, creativity, learning, connection, health, meaningful work, and self-direction — and when it is designed to reward and develop human expertise rather than replace it.

## Why It Matters
The core question of the Superagency wiki is whether AI expands or contracts human agency. Flourishing is the ultimate measure: does AI help people live lives they have reason to value? Recent research provides both encouraging signals and important caveats. AI can democratize access to professional resources (the scientific collaboration RCT), but it can also amplify existing expertise gaps on complex tasks. Students overestimate their AI literacy while lacking operational skills. Humanlike AI design can feel empowering or surveilling depending on implementation. The flourishing case for AI depends on intentional design choices, not automatic benefits.

### January 1, 2027 — A support system needs a handoff back to people
A [wayfinding study with adults with intellectual disability and their usual support workers](https://arxiv.org/abs/2612.49386) identified 151 observed support episodes and grouped their functions into 15 policies for an AR prototype. Workers judged most proposed interventions necessary, but had independently proposed the same support in about one third of cases; exploratory first use involved five intended users. This suggests that support timing cannot be inferred from route progress alone and that human handoff should remain available. It does **not** establish that the AR tool improves independent travel or safety in deployment. Pair tailored help with the person's choice to request, dismiss or escalate it; see [[Human Agency]] and [[Responsible Deployment]].

**A landmark development:** Pope Leo XIV's *[[Magnifica Humanitas]]* (May 25, 2026) frames AI and human flourishing in explicitly moral terms. The encyclical's central question — "who controls it, with what interests, and according to what idea of the human being?" — is the flourishing question expressed in institutional language. The "digital Babylon" warning (a society that reduces people, relationships, and truth to data, performance, and efficiency) and the concern that AI could transform "magnifica humanitas into something terribilis" are direct challenges to ensure AI serves human dignity, not just efficiency. The encyclical's connection to *Rerum Novarum* — the 1891 encyclical on industrial labor — frames the AI revolution as the contemporary equivalent of the industrial revolution, with the same stakes for human flourishing.

**Survival capital as a flourishing framework:** Australian Assistant Minister Andrew Leigh (May 2026 speech) proposes treating "survival capital" — institutions, monitoring systems, norms, redundancy, scientific safeguards, and international arrangements — as a form of national investment alongside physical, human, and social capital. The goal is "progress that compounds, not progress that cancels itself out." This operationalizes the flourishing question: does this deployment make the future more likely to contain human lives worth living, or does it increase the probability that there will be no human lives at all? Leigh's framework bridges the gap between flourishing (positive vision) and safety (risk mitigation): the ultimate flourishing question is whether humanity survives to flourish.

## Best Supporting Sources
- [Worden et al., “Is it ‘the student’ or ‘the misconception’?”](https://arxiv.org/abs/2612.21169), arXiv preprint submitted 2026-12-13 — in ASSISTments randomized trials, teacher-informed generated hints helped a low-prior-score subgroup compared with correctness feedback alone; no detected difference versus existing teacher-written hints. This supports a bounded account of learning assistance, not general claims that AI tutors replace teachers.
- [An AI “mind-reading” tool can reconstruct what you’re looking at based on a brain scan](https://www.technologyreview.com/2026/10/01/1145588/ai-mind-reading-reconstructs-what-youre-looking-at/), MIT Technology Review, 2026-10-01 — reports a high-resolution fMRI image-reconstruction research system trained initially on data from eight people, with possible communication benefits and major future mental-privacy questions. It reconstructs viewed images imperfectly; it does **not** presently read unspoken thoughts or dreams.
- [AI is dominating the conversation at Climate Week](https://www.technologyreview.com/2026/09/24/1145048/ai-climate-week/), MIT Technology Review, 2026-09-24 — the energy-transition upside is uneven: AI demand draws capital to some clean-power technologies while gas plants and local pollution can impose costs now. Relevant to [[Positive Alignment]] and [[Deployment Wall]].
- [Magnifica Humanitas](https://www.vatican.va/content/leo-xiv/en/encyclicals/documents/20260525-magnifica-humanitas.html) — Pope Leo XIV, May 25, 2026. Reliability 5/5; relevance 5/5. First papal encyclical on AI. Centers human dignity and the common good as the criteria for evaluating AI. Warns against "digital Babylon" — reducing people to data, performance, and efficiency.
- [Positive Alignment: Artificial Intelligence for Human Flourishing](https://arxiv.org/abs/2605.10310), Laukkonen et al., 2026 — proposes that AI alignment should include positive support for pluralistic human and ecological flourishing, not only safeguards against harm.
- [Human-AI Collaboration in Science at Scale](https://arxiv.org/abs/2605.24180), Wang et al., 2026 — causal evidence that AI feedback increases scientific revision rates by 12.55%, with strongest benefits for researchers with least access to traditional feedback.
- [AI as Equalizer or Amplifier?](https://arxiv.org/abs/2512.10961), An, 2025/2026 — reconciles equalizer and amplifier perspectives: AI narrows gaps on routine tasks, widens them on complex tasks.
- [The Illusion of Competence: European Students' AI Readiness](https://arxiv.org/abs/2605.26010), Rodriguez-Alvarez et al., 2026 — documents Dunning-Kruger effect in student AI literacy; 76.5% demand pedagogical reform toward hands-on creation.
- [After Orthogonality: Virtue-Ethical Agency and AI Alignment](https://thegradient.pub/virtue-ethics-ai-alignment/), The Gradient, 2026 — virtue-ethical framework for AI alignment centering on practical wisdom and agency.
- [Superagency](https://www.superagency.ai/), Reid Hoffman with Greg Beato, 2025 — foundational optimistic thesis for AI as agency-expanding technology.
- [Stumbling Into AI Emotional Dependence: How Routine AI Interactions Reshape Human Connection](https://arxiv.org/abs/2606.04150), Shi, Fang, Maez, Goldenberg, June 2026 — OpenAI collaboration; 28-day longitudinal study: daily AI conversations shifted preference from humans to AI (10.3% decrease in human preference, 11.6% increase in AI preference). Finding: emotional dependence emerges incidentally during task-oriented AI use, not just through companion apps. Policy must address general-purpose systems and cumulative trajectory-level changes. https://arxiv.org/abs/2606.04150

### Inference-Time Control as an Agency Mechanism: CogniConsole (July 2026)

The **CogniConsole** paper (arXiv 2607.08774) argues that many LLM failure modes arise from **under-specified control**, not insufficient capability. The error isn't "the model can't do it" — it's "the model doesn't know exactly what you want." CogniConsole proposes **inference-time control as a first-class abstraction**: explicit templates, schemas, and feedback loops that sit between user intent and model output. Results: structured scaffolding systematically reduces variance and failure rates.

**Why this matters for flourishing:** The dominant narrative is "better models → better outcomes." CogniConsole suggests a second path: **better control interfaces → better outcomes with existing models.** This has direct implications for human agency — if control can be externalized into UI primitives (sliders, templates, confidence thresholds) rather than prompt-engineering skills, the agency benefits of AI become accessible to non-experts. It also connects to a separate finding today: 72.6% of developers want *more* control over AI coding assistants — not just "smarter AI" but "AI I can shape."

**The flourishing connection:** Human flourishing requires self-direction — the ability to set one's own goals and work toward them. Inference-time control is the technical mechanism that lets AI serve self-direction rather than replace it. When an AI system has good control interfaces, the human stays at the helm. When it doesn't, the human drifts into monitoring.

### Augmentation vs. Automation: Experimental Confirmation (July 2026)

A randomized experiment on the learning impact of generative AI (arXiv 2607.08849, cs.HC) provides the cleanest evidence yet that **how you use AI determines whether it expands or contracts capability:**

- AI access → 0.27σ test score improvement (substantial)
- **Augmentation users** (AI to explain, tutor, elaborate): gains persist one week later
- **Automation users** (AI to do the work): gains vanish when AI is removed — they hadn't learned
- **Key mechanism:** Students shifted time from drafting to reading and searching. The time reallocation matters more than the AI assistance.

This is the experimental validation of Mollick's "Think First" behavioral framework already documented in this page. The difference between "give me the answer" and "explain this so I can teach someone else" is the difference between skill atrophy and skill growth — and it's now causally demonstrated. The flourishing implication: AI that expands human capability requires **deliberate sequencing.** You can't just hand someone AI and expect flourishing to follow. See also the [[Practical Experiment]] in today's digest for a daily protocol based on this finding.

### Central Tendency Bias: AI Options ≠ Human Choice (July 2026)

A separate finding (arXiv 2607.09018, cs.HC) complicates the "AI expands options" narrative: when AI presents multiple design variations, humans disproportionately select **center-proximal options.** The AI can generate 20 diverse alternatives, but cognitive anchoring funnels selection toward the middle. Implication: **generation diversity ≠ selection diversity.** Expanding agency requires not just more options, but interfaces that counteract anchoring — randomization, forced comparison, or structured deliberation. This connects to CogniConsole's thesis: the interface between human and AI is where agency lives or dies.

## Practical Examples
- **Preserve the learner's next move:** try an error-specific hint that lets the student attempt the answer again; assess the following problem without assistance. The [ASSISTments preprint](https://arxiv.org/abs/2612.21169) reports both measures, so a successful immediate correction alone should not be sold as durable learning. Compare with teacher-written hints and use approved student-data controls. See [[Agency Expansion Framework]] and [[AI Tutor Evaluation Checklist]].
- **Communication with consent, not extraction by default (October 2026):** Brain-to-image reconstruction could eventually help people with severe paralysis communicate; that upside requires the person to control collection, reuse, deletion, and audience for neural data. The reported work currently relies on scanner recordings and calibration, while portable EEG is discussed as a future route, not demonstrated equivalent performance. For any proposed neurotechnology pilot, ask who chooses the goal and what secondary uses are prohibited. That is [[Human Agency]] applied to a very intimate data source; see [[Digital Fiduciary Duty]].
- Design AI tools that surface uncertainty and alternatives rather than presenting single authoritative answers — this builds calibrated trust rather than false confidence.
- When deploying AI in educational or professional contexts, pair tool access with domain expertise development — don't just give people AI, invest in their knowledge.
- Audit personal AI use for the "surveillance effect": if an AI tool makes you feel watched rather than supported, redesign the interaction pattern.
- Measure human flourishing outcomes (learning, capability development, creative satisfaction, time reclaimed) not just AI performance metrics.

## Mollick's Behavioral Framework: Think First, Write First, Meet First (July 2026)

Ethan Mollick's ["The twilight of the chatbots"](https://www.oneusefulthing.org/p/the-twilight-of-the-chatbots) (June 30, 2026) provides the most practical articulation yet of the behavioral conditions under which AI supports rather than undermines human flourishing. The core insight: **it's not *whether* you use AI but *how* you sequence the human and machine portions of cognitive work.**

Three domains with specific protocols:

**The Learning Brain — Tutor, not answer-giver:** AI's default posture is to provide answers. But research shows it's *how you use AI* that determines whether it helps or hurts learning. Specialized tutor prompts (Mollick shares one used in education studies) can flip AI from answer-giver to Socratic tutor. The key practice: when using AI for learning, ask it to "explain the answer in a way I can teach someone else" rather than "give me the answer." This preserves the cognitive work of understanding while leveraging AI's explanatory capacity.

**The Creative Brain — Sequence is everything:** AI beats 91-99% of humans on standard creativity tests (Alternative Uses, Torrance). But it tends to produce variations on a theme — VR, blockchain, environment, AI itself. The solution is sequencing: **always generate your own ideas first.** Write them down before touching AI. Then use AI to push further ("combine ideas #3 and #7 in an extreme way"). Once you see AI's ideas, the anchoring effect makes it hard to think outside those boundaries.

**The Collective Brain — Facilitate, don't replace:** AI summarizing meetings you skip raises existential questions about why you're meeting at all. The constructive path: use AI as facilitator (devil's advocate, surfacing unheard voices, identifying patterns humans miss) rather than as replacement (transcripts + summaries = no interaction). Mollick provides a prompt where AI creates custom tarot cards mid-meeting to guide discussion.

**"Against Brain Damage":** "AI doesn't damage our brains, but unthinking use can damage our thinking. What's at stake isn't our neurons but our habits of mind." For Mollick, who writes as thinking, the discipline is: full draft without AI → AI as reader ("was this unclear?") → AI as editor ("20 alternative endings"). The fear of "brain damage" is actually fear of our own laziness — and we have a choice.

**Connection to flourishing:** This operationalizes the [[AI and Human Flourishing]] thesis. Flourishing is not a binary state (flourishing vs. not) but a practice — a set of habits, disciplines, and sequencing decisions that determine whether AI amplifies human capability or replaces the cognitive work that makes capability meaningful. Mollick's framework gives us the daily protocol for making AI serve flourishing rather than eroding it.

Source: https://www.oneusefulthing.org/p/the-twilight-of-the-chatbots

### Trust as a Flourishing Prerequisite (August 2026)

The flourishing case has a polling problem, and it is not a messaging problem. Pew (published 2026-08-18, per WIRED): **more than half of Americans under 30 are more concerned than excited about AI — up 24 points in five years — and more than 70% of people in every age group expect AI to reduce jobs.** The Searchlight Institute found that hearing different messages about AI made little difference in people's opinions of its societal impact. Flourishing is not an argument that can be won in the abstract: the willingness to *use* AI in ways that expand time, learning, and self-direction presupposes a baseline of felt trust — and the data say that baseline is missing for the generation this page cares most about. Zuckerberg's 6,500-word essay (the personalized assistant that knows you "intimately" and helps raise your children) reads, to the skeptical, as the surveillance version of flourishing — the exact failure mode the [[AI Enclosure]] and [[Cognitive Surrender]] pages describe. The flourishing agenda therefore has two fronts: build the capability-expanding designs this page's evidence base documents, and let the evidence — not the messaging — do the convincing. The Illusion of Competence finding (students overestimating their AI literacy) and the Pew finding (public anxiety rising) are two sides of the same coin: neither confidence nor concern tracks what AI actually does, which is exactly why demonstrated outcomes must carry the case.

→ Source: [Silicon Valley Doesn't Get Why You Hate AI](https://www.wired.com/story/silicon-valley-doesnt-get-why-you-hate-ai/), Maxwell Zeff, WIRED, 2026-08-20

### Health Predictions Must Increase Actionable Agency (2026-10-29)

In [Jason Parham's first-person WIRED account](https://www.wired.com/story/i-gave-an-ai-death-clock-my-blood/), the Death Clock app changed a predicted age of death after questionnaire updates, offered biomarker tests and prompted medical follow-up. The reporter describes greater anxiety rather than a demonstrated health gain; a statistician interviewed for the article warns against treating individual lifespan as a precisely forecastable linear quantity. This is **one user's experience and expert commentary**, not a validation study of the app or evidence that screening is harmful in general.

For a consumer-health AI pilot, compare the claimed benefit against a baseline of ordinary clinical advice: does the tool produce a clinically interpretable action the person can choose, with a clinician to review it, or merely a memorable countdown? Ask separately who can access or delete biomarker and questionnaire data. Do not collect patient data in a wiki experiment. Flourishing requires resources and confidence to act, not just a personalized prediction. This connects [[Healthcare]], [[Digital Fiduciary Duty]] and [[Human Agency]]; see [[00-Daily-Digests/2026-10-29]].

## Risks / Limits
- A visually convincing reconstruction can still be wrong (the article describes a cake rendered as sandwiches and a dog as a goat). Do not treat it as testimony about a person's private beliefs or as a diagnostic instrument. The privacy concern is prospective, not evidence of covert extraction from people's thoughts today.
- **Benefits and burdens can land on different people and dates.** Climate Week reporting describes capital flowing to power projects while fossil-fuel infrastructure and nearby communities bear present costs. A flourishing assessment should ask who receives the application benefit, who pays the energy and exposure costs, and when each occurs; do not infer net climate benefit from climate-tech investment alone. See [[Positive Alignment]] and [[Deployment Wall]].
- AI can amplify existing expertise gaps on complex tasks — the flourishing case requires addressing access and skill-building simultaneously.
- Student overconfidence about AI literacy may create a generation that trusts AI outputs without the skills to critically evaluate them.
- Too much AI assistance can atrophy human capabilities that people value exercising — the flourishing case is for augmentation, not substitution.
- As noted in the SSIR essay on innovation, AI-driven simulation can hollow out the lived experience of creative exploration.

## Related Pages
- [[Human Agency]]
- [[Magnifica Humanitas]]
- [[Open Questions]]
- [[Positive Alignment]]
- [[AI-Augmented Scientific Collaboration]]
- [[Creativity]]
- [[Education]]
- [[Frontier Firm]]

### More AI is not the same as a better day (2026-11-15)

Two November 15 WIRED reports put a mundane but important limit on the flourishing case. [A reporter's AI-DJ test](https://www.wired.com/story/ai-djs-completely-kill-my-groove/) shows how optional synthetic commentary can interrupt music and supply unreliable context; [reporting on OATs](https://www.wired.com/story/this-ai-tamagotchi-oats-turns-everyday-objects-into-needy-virtual-pets/) describes a research prototype that gives objects expressive avatars to nudge care. Neither establishes population-level benefits or harms. Together they suggest a design question rather than a universal verdict: **does this intervention leave the user more free to attend to what matters?**

For an everyday-AI trial, compare the AI feature with a silent/default or non-AI reminder. Record interruptions, corrected errors, task completion and the person's preference after a week. Make opting out as easy as opting in; for household sensing, document data flows before testing. [[AI as Copilot]] supplies the quiet-by-default rule and [[Family and Personal Life]] the shared-space and child-safety boundary. **Why this matters:** agency can be lost in small slices of attention even when a product remains technically optional.

## Tags
#human-agency #ai-optimism #augmentation
