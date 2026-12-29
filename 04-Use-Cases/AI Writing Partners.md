# AI Writing Partners

## December 29, 2026 — Revision by escalation rather than default rewriting
[Atmadja and colleagues' staged-feedback study](https://arxiv.org/abs/2612.42116) randomized writers to staged versus immediate feedback while keeping the same argument diagram in both conditions. In the staged condition, writers could inspect a location cue, request a hint, then ask for a direct correction. They **reported** greater calibrated reliance, authorship and voice preservation; interaction logs, interviews and linguistic review provided process context. This supports testing writer-controlled help levels, not a claim of improved long-term writing skill or a verified K–12 effect. In a local writing pilot, compare hint-first with immediate rewrite on the same prompt, preserve drafts and ask writers to explain their revisions unaided. Link this choice to [[The Comprehension Bottleneck]] and [[Human Review Checkpoints]]; see [[00-Daily-Digests/2026-12-29]].

## Core Idea
AI can serve as a writing partner for ideation, drafting, revision, translation, tone adaptation, and reader-perspective simulation. But the *quality of the partnership* — and whether it amplifies or erodes the writer's voice — depends almost entirely on **how** the writer uses AI, not on what the AI can do. The difference between AI as a co-pilot and AI as a replacement is visible in keystroke-level interaction patterns: strategic questioning vs. direct generation.

## Why It Matters
Writing is a craft of thinking. The process of writing — struggling with a sentence, discovering what you actually mean, developing a voice — is inseparable from the quality of the result. AI that short-circuits this process produces fluent output at the cost of understanding, voice, and self-discovery.

Ethan Mollick captures this in his concept of "meaning-shaped attention vampires": AI-generated text that seems intellectual but delivers little real understanding. The risk is not that AI produces bad writing (it often produces very good writing). The risk is that it produces writing that looks like thinking without containing thought.

For the Superagency thesis, AI writing partners are a critical test case: can AI expand a writer's agency (by helping them express ideas they couldn't articulate alone) or does it concentrate agency in platform owners (by letting them scale content production without writers)?

## Best Supporting Sources
- [Setting the Tone: An observational study of style cues in human–AI co-writing](https://arxiv.org/abs/2612.00474), Hsueh et al. (2026) — analysis of 355,844 privacy-redacted English-language Copilot conversations and 510,511 writing artifacts: only about one-quarter of artifacts had explicit human style direction, while Copilot suggested directions 4.2 times as often. Observational platform-specific data show style steering, not proven long-term voice loss or classroom effects. A writer can state audience, voice and constraints before inviting edits; compare to [[Human Agency]] and [[Creativity]].
- ["Choosing to Stay Human"](https://www.oneusefulthing.org/p/choosing-to-stay-human), Ethan Mollick, May 2026 — the definitive essay on intentional AI use in writing. Introduces the "meaning-shaped attention vampires" concept and the friction-intentionality framework.
- ["Tracing GenAI Literacy: Uncovering Student-AI Interaction Patterns in Academic Writing through Epistemic Network Analysis"](https://arxiv.org/abs/2606.00040), Bae et al., 2026 — process-level data from 162 students: high-literacy students use iterative refinement and strategic questioning; low-literacy students rely on direct generation commands.
- ["Know Your Author: Does the AI Penalty Hold in Short Fiction?"](https://arxiv.org/abs/2606.00006), Morris, Brubaker, Garrett, 2026 — preregistered N=254 experiment: AI labels don't change how fiction is evaluated, but they dramatically shape perceived effort and downstream enjoyment.
- [Co-Intelligence](https://www.penguinrandomhouse.com/books/741805/co-intelligence-by-ethan-mollick/), Ethan Mollick, 2024 — the foundational book on treating AI as a collaborator while preserving human judgment and accountability.
- ["It Felt a Bit Eerie"](https://arxiv.org/abs/2605.24729), Yin et al., 2026 — how interaction design (synchronous vs. asynchronous, visible vs. invisible AI) shapes writer experience in collaborative writing.
- ["Adversarial Co-Thinking: Calibration and Triangulation Across Multiple GenAI Tools in HCI Writing"](https://arxiv.org/abs/2606.06702), Anonymous, June 2026 — drafting a paper in parallel with Claude, ChatGPT, and Gemini; using past peer reviews to calibrate tools and setting outputs against one another. Key finding: the skill at stake is **evaluative** (surfacing genuine critique from tools that default to praise), not generative.

## The Two Modes of AI Writing Use

### Mode A: AI as Replacement (Degrades Agency)
- Writer pastes a prompt, accepts AI output as-is
- AI makes the substantive choices (structure, argument, style)
- Writer becomes editor-at-most, often just proofreader
- Result: fluent output, no learning, atrophied craft
- Visible in the GenAI literacy study as "direct generation commands"

### Mode B: AI as Co-Pilot (Expands Agency)
- Writer does the thinking; AI helps with execution, testing, alternatives
- Writer makes substantive choices; AI provides options, not answers
- Writer's voice and judgment remain central
- Result: better output than either could produce alone, writer grows
- Visible in the GenAI literacy study as "iterative refinement and strategic questioning"

## Practical Strategies for Mode B

1. **Draft first, then engage AI.** Externalize your thinking before asking for help. If you can't produce a rough draft, you don't yet know what you think.

2. **Ask AI for alternatives, counterarguments, and weaknesses — not a single "best" answer.** The AI's job is to expand your options, not to narrow them.

3. **Use AI as a reader simulator.** "How would a skeptical reader react to this paragraph?" "What would someone from [discipline/background] find confusing here?"

4. **Share your process, not just your output.** The Know Your Author study shows readers value perceived effort. Transparent process-sharing (drafts, revision notes) builds audience engagement even when AI was involved.

5. **Apply Mollick's intentionality test before every AI writing session:** "If I use AI for this, what am I giving up? What skill, voice, or discovery might I lose?" If you can't answer, do it yourself first.

6. **Use the five-stage AI literacy continuum as a self-check:** Are you at Stage 2 (uncritical use) or Stage 4 (critical evaluation)? The goal is to move rightward over time.

7. **Practice adversarial co-thinking.** For substantive writing, use two different AI tools independently on the same brief. Set their outputs against each other. Ask each: "What would the other AI get wrong, oversimplify, or miss about this?" The goal is not to pick a winner — it's to surface gaps, tensions, and hidden assumptions that neither tool would reveal alone. This is a high-skill practice: it requires evaluative judgment (knowing what good critique looks like) and the discipline to seek disagreement rather than confirmation. See [[Agentic Workflow Patterns]] for the multi-model independent review pattern.

## Adversarial Co-Thinking: The Evaluative Skill

The adversarial co-thinking paper (2606.06702) surfaces a new dimension of Mode B writing: the skill is not using AI well — it's using AI *adversarially*. The author drafted a full academic paper from the first sentence in parallel with Claude, ChatGPT, and Gemini, calibrating each with past peer reviews. The critical pattern: AI tools default to praise and agreement, so the writer must actively engineer disagreement. "Surfacing genuine critique from tools that default to praise is a central practical challenge of working with these tools."

This reframes the Mode A / Mode B distinction. Mode B isn't just "use AI as a partner not a replacement" — it's "use multiple AIs as adversarial critics whose disagreements surface what a single deferential AI would smooth over." The practice amplifies expertise where it exists (the writer can recognize good critique) but masks its absence (novices can't distinguish genuine disagreement from AI hallucinated disagreement). This creates a new dimension of the AI literacy gap: the evaluative skill of knowing when AI disagreement is productive vs. noise.

Key practical takeaways:
- **Don't ask one AI for "feedback"** — it will praise you. Ask two AIs for independent analysis, then ask each what the other would miss.
- **Calibrate with past critique.** The author used past peer reviews to set expectations for what "real" critique looks like. Without calibration, AI critique is indistinguishable from flattery.
- **The output hides the process.** Current disclosure frameworks (e.g., "written with AI assistance") don't capture adversarial co-thinking — the end product may have no visible AI fingerprints, but the process (triangulation across models) is fundamentally different from both pure human writing and single-AI-assisted writing.

## The AI-as-Writing-Teacher Distinction

Mollick's education contrast is essential: AI-as-answer-giver (Turkish math study) made students worse. AI-as-personalized-tutor (Taipei Python study) made students better — equivalent to 6-9 months of additional schooling. The same principle applies to writing: an AI that writes FOR you makes you a worse writer. An AI that pushes you to write better — by questioning your arguments, suggesting structural alternatives, simulating reader reactions — makes you a better writer.

## Platform vs. Creator: The Structural Dimension

Individual intentionality is necessary but insufficient. The Good Advice Cupcake case (Amazon/BuzzFeed licensing a creator's character for AI animation without her consent) shows the structural dimension: even if individual writers choose to use AI intentionally, platforms that own the IP can choose otherwise. See [[AI and Creator Rights]] for the full argument.

### Copyediting PPE: Never Borrow the Phrase (September 2026)

Simon Willison highlighted Thomas Ptacek's practical rule for AI-assisted writing: **"You may not use a single word an LLM suggests to you."** The point is not anti-AI purity. It is voice protection. Use an LLM as a copyeditor — fact-checking, spelling, grammar, ambiguity spotting, reader simulation, and thesaurus-like support — but treat its actual phrasing as off limits.

This rule strengthens the Mode B pattern on this page. A writer can benefit from AI without letting it launder their voice into default-model prose. The workflow is simple:

1. Write the sentence yourself.
2. Ask AI what is unclear, overstated, unsupported, or awkward.
3. Read the diagnosis, not the replacement text.
4. Rewrite in your own words.

The rule is useful because it is enforceable. "Use AI intentionally" is vague. "Do not copy the phrase" is a bright line. It preserves the craft friction that makes writing thinking, while still capturing the accessibility benefits of a tireless proofreader. For educators, this is also a clean policy distinction: AI may critique and diagnose; the writer must produce the language.

→ Source: Simon Willison linking Thomas Ptacek, 2026-09-17; [[00-Daily-Digests/2026-09-19]]

## Risks / Limits
- **The fluency trap:** AI produces confident, polished text that masks substantive errors. Writers who can't distinguish fluent from correct will ship mistakes.
- **Voice atrophy:** Regular AI-as-replacement use causes writing voice to decline — not because AI is bad, but because craft requires practice.
- **The "share your process" strategy may not help if the process IS the AI:** Transparent process-sharing only works if there's a human process to share. "I put in a prompt and accepted the output" is not a compelling creative journey.
- **Intentionality is individually costly:** Using AI intentionally takes MORE effort than using it reflexively (drafting first, asking strategic questions, evaluating alternatives). In environments that reward output volume over quality, the incentive runs the other way.
- **The accountability gap (June 2026):** Parreira et al. (2606.14054) show that even among students who disclose AI use (66% by 2025), explicit attribution of specific AI contributions remains rare. The core finding: "A norm built for episodic, identifiable acts cannot capture continuous, ambient co-creation." When AI is infrastructure rather than a tool — embedded in templates, generating suggestions without being asked — the boundary between human and AI contribution dissolves. This makes the Mode A / Mode B distinction increasingly difficult to verify from output alone. [[Cognitive Surrender]]

## Emerging Tools and Design Patterns

### Fabula: Narrative Storytelling Sidekick (June 2026)
Mirowski et al. (2606.14411) built and evaluated Fabula, an interactive fiction-writing app using participatory AI design. Tested with 42 casual and published writers. Key design choices: (1) structured narrative plans informed by narratological theory — stories are hierarchical (scenes → beats); (2) an LLM-based auto-evaluator optimized on human experts' preferences to assess story quality; (3) convergent iteration over the story plan rather than freeform generation. Writers' feedback revealed tension between control and exploration — some wanted more AI autonomy, others wanted more structured scaffolding. The project demonstrates that writer-AI collaboration is designable: the interface architecture (hierarchical plans vs. freeform chat, auto-evaluator vs. human-only feedback) shapes whether AI expands or constrains creative agency. Source: https://arxiv.org/abs/2606.14411

### GenUI: Rethinking AI-Powered Design Exploration (June 2026)
Chen et al. (2606.13843) ran a comparison study with 24 UX designers and product managers using two AI design tools: a conventional depth-first, high-fidelity GenUI tool (like ChatGPT for UI mockups) and a contrastive breadth-first, low-fidelity, structured-input tool. Key findings: (1) structured input surfaces key facets but raises the barrier to starting; (2) breadth-first workflows reveal more possibilities but previewing multi-screen ideas remains hard; (3) professionals favor high fidelity because GenAI heightens fidelity expectations, even though low fidelity has real exploratory value. **Relevance for writers:** The same design tension applies to AI writing. Freeform chat invites exploration but masks structure. Structured scaffolding (narrative plans, beat-level iteration) requires more upfront work but produces better exploration. The tool that makes writing feel easiest may be the worst for developing craft. Source: https://arxiv.org/abs/2606.13843

### Four Types of LLM Reliance Among Writers (June 2026)

A mixed-methods study at a minority-serving R1 university (arXiv 2606.28749) identifies four distinct patterns of LLM reliance among undergraduate writers, revealing that "AI reliance" is not one behavior but a taxonomy:

1. **Minimal/Strategic Reliance:** Deliberate, bounded use for specific tasks. Writers who use AI to check grammar, generate alternatives for a specific sentence, or simulate a reader — but who do their own drafting and thinking. This maps to Mode B (AI as Co-Pilot).

2. **Efficiency-Driven Reliance:** Heavy use to save time, often substituting AI output for drafting. These writers aren't avoiding thinking — they're optimizing for throughput. The risk is that efficiency becomes the only metric, and craft development is deferred indefinitely.

3. **Anxiety-Driven Reliance:** Reliance born from writing insecurity, not laziness. These writers turn to AI because they fear their own writing is inadequate. The AI becomes a safety behavior — and like many safety behaviors, it prevents the exposure that would build genuine confidence. Intervention here requires addressing the anxiety, not just teaching "better prompting."

4. **Identity-Protective Reliance:** Use patterns that preserve the writer's sense of authorship. These writers use AI heavily but construct narratives about their process that maintain their identity as writers. The gap between actual AI use and self-reported authorship is the defining feature.

The taxonomy matters for the Superagency thesis: different reliance patterns require different interventions. Telling an anxiety-driven writer to "be more intentional" is ineffective without addressing the underlying insecurity. Telling an efficiency-driven writer that "writing is thinking" is ineffective without changing the incentive structure that rewards output volume over quality. One-size-fits-all AI literacy fails — the interventions must match the reliance pattern.

This also reframes the Mode A / Mode B distinction. Mode A vs. Mode B is about *what the writer does*. The Four Types taxonomy adds *why the writer does it* — and the "why" determines which interventions will work. A writer in Mode A because of anxiety needs different support than a writer in Mode A because of efficiency incentives. Source: https://arxiv.org/abs/2606.28749

### Procedural Collapse: The Structural Fix for AI Writing Interfaces (August 2026)

Kim & Mei ([arXiv 2608.17326](https://arxiv.org/abs/2608.17326)) reframe the writing-disengagement debate: the dominant explanation is *dispositional* (students are over-reliant; teach self-regulation), but the mechanism is *structural*. Current LLM writing interfaces induce **procedural collapse** — the replacement of an iterative, self-paced writing process with a single output that shifts the writer's task from generation to comprehensive evaluation. Because that evaluation is costly, shallow engagement becomes the default and the cognitive work writing was supposed to produce goes unperformed.

The fix is interface design, not blame: (1) **decomposed interaction** — break writing into smaller, sequential moves instead of one giant generate-button; (2) **goal elicitation as a default first step** — force the writer to specify what the piece is for before any output; (3) **single-level output** — don't hand over a finished draft that invites passive acceptance. These directions complement metacognitive scaffolding by restructuring the interaction itself — the writing-interface half of the scaffold-don't-substitute principle (Favero et al., 2608.17451).

This is the structural complement to the Four Types of Reliance taxonomy: telling an anxiety-driven writer to "be more intentional" fails when the interface is engineered for collapse. Mode B (co-pilot) is not only a choice the writer makes — it is a property the interface can make nearly impossible. The tool that makes writing feel easiest may be the worst for developing craft (cf. GenUI above) — and now we know why: ease is what collapse feels like. Source: https://arxiv.org/abs/2608.17326

### Faster resumption is not deeper connection (2026-10-12)

In a [two-session study of academic search with 36 participants](https://arxiv.org/abs/2610.12755), steerable AI summaries helped participants resume a search faster and were associated with broader conceptual coverage and higher *self-reported* domain knowledge. Human-authored notes were associated with richer connections among concepts and higher *self-reported* certainty. These are different outcomes, not an overall victory for either condition; the study concerns academic search consolidation, not K–12 writing attainment.

For a writing or research workflow, choose the scaffold to match the learning objective: AI can assemble a revisable evidence map, but the author should write the claim and explain how two sources relate before accepting the summary. Retain the source trail and a next-session note in the author's own words. This adds an observable handoff to the author-first rule and [[Co-Intelligence]] while resisting the mere fluency of [[Cognitive Surrender]]. In school settings, use only approved tools and non-identifiable research material for trials.

## From Discussion to Revision (2026-11-06)

[Favero and colleagues' Maike classroom study](https://arxiv.org/abs/2611.07792) compared a Socratic writing chatbot with a control chatbot sharing the model, interface and Think/Write modes among 65 secondary students. Around 40% of students improved essay scores across the study; the Maike group had more idea-level dialogue (56% versus 44%) and moved iteratively between talking and editing. Movement from discussed ideas into revisions was **associated** with score gains; the abstract does not show that Maike caused higher overall scores than the control. The chatbot diagnoses arguments and asks targeted questions rather than writing essay text.

For a teacher-approved writing trial, collect **student-authored** before/after drafts plus a brief note identifying one claim or piece of evidence changed after dialogue. Evaluate the quality of revision and unaided explanation, not number of chatbot turns. Keep identifiable drafts out of unapproved systems. This makes the Mode B promise observable and connects [[Education]]'s learning-assurance lane to [[Cognitive Surrender]]'s warning against fluent text standing in for thought. **Why it matters:** productive conversation is a means, not the learning outcome; the revised argument is the observable handoff.

## Related Pages
- [[00-Daily-Digests/2026-11-06]] — today's study connects dialogue to student-owned revision
- [[Creativity]]
- [[AI as Copilot]]
- [[Co-Intelligence]]
- [[Cognitive Surrender]]
- [[AI and Creator Rights]]
- [[Human Agency]]
- [[Open Questions]]

## Tags
#creativity #augmentation #practical-ai #human-agency #ai-education
