# AI and Creator Rights

## Core Idea
The creator rights problem in AI: when AI systems are used to produce, remix, or extend creative work, who benefits? The creator who originated the work, or the platform that owns the licensing rights and deploys the AI?

This is the creative-industry parallel to the [[Digital Fiduciary Duty]] problem: AI production tools serve the interests of whoever deploys them, and the default beneficiary is the platform, not the creator.

## Why It Matters
Creative agency — the ability to earn a living from creative work, to control how your work is used, and to participate in decisions about its AI-driven remixing — is one of the domains most immediately affected by AI. When platforms can license a creator's character for AI-driven production without the creator's consent or compensation, the creator's agency has been stripped.

For the Superagency thesis, this is a test case: can AI expand creative agency (by giving creators new tools) or does it concentrate creative agency in platform owners (by letting them scale production without creators)?

## Best Supporting Sources
- Miles Klee, [Major Artists and Creatives Are Pissing Off Fans With AI](https://www.wired.com/story/major-artists-and-creatives-are-pissing-off-fans-with-ai/) (WIRED, Dec. 1, 2026) — reported backlash to named artists' uses of AI. Distinguish an artist choosing AI in postproduction from rights holders using a creator's IP without consent; audience reaction alone does not establish a rights violation. See [[Creativity]] and [[Digital Fiduciary Duty]].
- Miles Klee, "Amazon Is Making an AI-Animated 'Good Advice Cupcake' TV Show. Its Original Creator Is Furious" (WIRED, May 29, 2026) — https://www.wired.com/story/amazon-is-making-an-ai-animated-good-advice-cupcake-tv-show-its-original-creator-is-furious/
- Jacob Erickson, "Who Does Your AI Work For? Designing Conversational Agents as Digital Fiduciaries" (ACM CUI '26) — https://arxiv.org/abs/2605.28908 — the fiduciary design framework applies to creative production as well

## The Good Advice Cupcake Case
Loryn Brantz created The Good Advice Cupcake (Cuppy) for BuzzFeed years ago. The character became popular (2M+ Instagram followers). BuzzFeed — which owns the licensing rights through Brantz's original employment agreement — licensed the character to Amazon for an AI-animated series called "Cupcake & Friends," funded through Amazon's GenAI Creators' Fund, a joint initiative of AWS and Amazon MGM Studios. Brantz was not consulted, did not consent, and receives no share of the revenue.

Key details that escalated the dispute (WIRED, June 1, 2026):
- Brantz alleges BuzzFeed executives previously promised she would be involved in any further Cuppy projects and would respect her creative wishes. BuzzFeed disputes this.
- When rumors surfaced about the AI series, Brantz contacted BuzzFeed president Jonah Peretti, who offered more details only if she signed an NDA — she refused.
- Peretti compared AI-assisted animation to Disney's adoption of Xerox technology — a comparison Brantz calls deeply misleading and has publicly challenged him to debate.
- The series is one of three shows greenlit through Amazon's GenAI Creators' Fund, signaling that AI-produced content from acquired IP libraries is an intentional Amazon strategy, not an experiment.

This pattern is likely to become common: creators sign standard IP agreements early in their careers, platforms accumulate character libraries, and AI enables those libraries to be scaled into content without ongoing creator involvement. The creator's initial labor is extracted once; the platform benefits indefinitely.

**The escalation vector:** The "Know Your Author" study (Morris et al., 2026) shows that readers don't penalize AI-authored creative work — they evaluate it similarly to human-authored work. This means the audience-driven check on AI content production is weak. If viewers don't care whether Cuppy content is AI-produced, the only remaining constraint is governance: contracts, norms, and law.

## The Fiduciary Design Parallel
Erickson's fiduciary design argument for conversational AI — that agents should have a legal duty to act in the USER's best interest, not the platform's — applies directly here. The platform's AI production tools serve the platform's interest (generating content cheaply from owned IP). The creator's interest (consent, compensation, creative control) is structurally absent.

A fiduciary design approach to creative AI would require: (1) creator consent for AI-driven use of their IP, (2) creator compensation proportional to the value generated, and (3) creator ability to opt out or set boundaries on how their work is used.

## Practical Examples
- **SAG-AFTRA and WGA AI provisions**: The entertainment unions have negotiated contract language giving performers and writers consent rights over AI uses of their work. These are early fiduciary-design implementations in creative industries. The Good Advice Cupcake case shows what happens when no union contract exists: the creator has no structural leverage.
- **Adobe's Content Authenticity Initiative**: Technical infrastructure for tracking provenance of creative work, enabling attribution and consent verification.
- **DeviantArt's DreamUp**: An AI image generator that allows artists to opt out of having their work used for training.
- **The EU AI Act's transparency requirements**: While not creator-specific, the Act's requirements for disclosing AI-generated content create a regulatory hook for provenance and attribution that could be extended to creator consent.

## How AI Agents Handle Creative Characters (July 2026)

New research on how AI agents handle character roles reveals an insight directly relevant to creator rights: **loose, adaptive agent guardrails outperform strict scripted boundaries** when characters face unexpected prompts.

The "Conference of the Agents" study (arXiv 2606.30649, July 2026) built a simulated conference where AI agents role-played as NPCs with distinct pre-defined goals, then systematically tested them with adversarial and out-of-character prompts:

- **Strict character scripting backfires under adversarial pressure.** Agents with rigid behavioral scripts broke character more easily when challenged because they had no mechanism to *adapt while staying in role*. Their strictness became brittleness.
- **Loose, adaptive guardrails preserve character integrity better.** Agents given general character descriptions with adaptive conversational latitude maintained role coherence under pressure, even when confronted with prompts designed to break them.
- **The agency insight:** When a creator's character becomes an AI agent (Cuppy, a voice assistant, a narrative character), the creator's control mechanism matters profoundly. Strict scripting — "Cuppy must always say X and never say Y" — is the intuitive creator-rights demand. But it's also the brittle strategy. The robust strategy — adaptive guardrails that allow latitude while preserving core character values — requires more sophisticated creator tools and more nuanced licensing agreements.

This connects to the **preference construction** finding (arXiv 2606.30863): creators, like all users, don't always know what they want their characters to do until they see it. An AI agent that only executes pre-scripted character behaviors can't help a creator discover new creative possibilities for their own character. An agent with adaptive guardrails can. The creator-rights question isn't just "who controls the character?" but "what kind of control enables the creator to discover what they want?"

**Practical implication:** Creator-rights agreements for AI character use should distinguish between (1) strict scripting rights (the creator defines all outputs), (2) adaptive guardrail rights (the creator defines character values and boundaries, the AI handles on-brand adaptation), and (3) open remix rights (the AI can reinterpret the character freely). The Conference of the Agents finding suggests that option (2) — adaptive guardrails — produces both better creative output AND better character integrity under pressure. But it also requires creators to have tools and platforms that support this level of control granularity, which most current licensing agreements don't contemplate.

### The Distributional Squeeze on Creative Output (August 2026)

Two August papers measure the same risk from opposite directions: reliance on generative output for *diversity* is misplaced, and the squeeze is measurable.

- **The Algorithmic Flattening of Sound (arXiv 2608.06106, Slendebroek and Metaxa, 2026-08-06):** Comparing Suno and Lyria 3 outputs across 4 genres on 72 music-information-retrieval features (100 human vs. 100 generated tracks per genre), Lyria compresses *within-genre* variation while Suno collapses *between-genre* distinctions; AI/human classification is near-perfect. The mechanism is economic — legibility and reward push generated output toward the distribution's center. Creative output is being flattened, and the flattening is measurable.
- **Where Models Converge and Humans Diverge (arXiv 2608.05576, Yang, Wenger, So, 2026-08-06):** Using LLM-Cov and IBR across 16 models × 4 personas × 1,200 scenarios, outputs are plausible but narrow — frontier models converge toward a "cultural center of gravity." Generation systematically under-delivers cultural reach: not what any individual wants, but what the distribution loses.

**The creator-rights implication:** the three-tier licensing frame (strict scripting / adaptive guardrails / open remix) gains a fourth dimension — **distributional diversity**. Adaptive-guardrail licensing (2606.30649's recommended tier) should include variance commitments: licensees audit output spread against the creator's corpus baseline, and creators price for the homogenization risk. The no-AI-penalty finding (Know Your Author) already removed audience pressure as a constraint; if models also converge on the center, the constraint that remains is contractual.

- Source: arXiv 2606.30649 — NPC agents in simulated creative conference environments

## Risks / Limits
- **Licensing is a blunt instrument**: Creator consent requirements could prevent transformative uses that genuinely expand creative possibility. Fair use and remix culture have value.
- **The power asymmetry is baked in**: Most creators sign away rights early in their careers because they lack leverage. Fiduciary design for creators requires changing the default power structure, not just adding consent checkboxes.
- **AI can generate without identifiable source material**: As models get better at generating original-seeming work, the link between output and any specific creator's IP becomes harder to establish, making consent frameworks harder to enforce.
- **The "no AI penalty" finding removes audience pressure as a constraint**: If viewers don't distinguish between human and AI-produced content (Know Your Author, 2026), the primary remaining constraint on AI-driven creator displacement is governance — which currently favors platforms.

## The Twitch Test Case: Default Consent for Training Data (2026-08)

Amazon now trains its AI on Twitch creators' content **unless they opt out** (Settings → Security and Privacy → "Generative AI Training"; WIRED, 2026-08-15). The details make it the canonical default-consent case:

- **ToS since March 2024** grant Twitch/Amazon broad content rights without ever explicitly mentioning generative-AI training — the training right was absorbed into general language, then activated later.
- **16,000+ creators** opposed the policy in the forums; Twitch product head Mike Minton's defense concedes the incentive structure: "no one would participate" if training were off by default, and the company assumes "almost any publicly available content" is trainable.
- **The toggle is partial**: disabling it doesn't stop other AI uses — sponsorship assistance, recommendations, AutoMod — so the headline control overstates the actual control.
- **The backdrop is data scarcity**: the shortage of high-quality training data makes creator content more valuable at exactly the moment creators receive opt-out-only choices — the economics of appropriation improve as the power imbalance widens (see [[The Participation Problem]]).

**The lesson for creator rights:** the "no AI penalty" finding (audience indifference) removes audience pressure as the constraint; Twitch shows what replaces it — platform terms that convert creation into training data by default. The counterweights are the ones already tracked on this page: [[Digital Fiduciary Duty]] (settings-level duties toward creators) and explicit training-rights language in platform contracts. If "published" equals "licensed for training" without the creator's knowledge, the governance gap is not about output displacement — it is about input appropriation.

→ Source: WIRED Twitch opt-out article (2026-08-15); [[00-Daily-Digests/2026-08-15]]

## Publishing's consent-and-workflow gap (2026-10-12)

[WIRED's interviews with more than two dozen publishing workers](https://www.wired.com/story/book-publishers-are-quietly-using-more-ai-staff-are-revolting/) describe AI use in publicity copy, agent email and cover-related work at three large publishers, alongside employee concerns over undisclosed uses, potential exposure of unpublished manuscripts, and a proposed workflow-analysis tool. The reporting includes publisher responses: Simon & Schuster says its approved AI tools are not mandatory; Hachette says it supports operational, not creative, use. Anonymous accounts and a proposed pilot are not proof of a uniform company policy or an installed surveillance system.

Creator rights include the **input** (may a manuscript be uploaded?), the **output** (who approves copy that speaks for a creator?) and the **workplace process** (may workflow traces be used to replace staff?). An AI clause, a permitted tool and a disclosure to the author can answer different questions. This extends [[Digital Fiduciary Duty]] beyond training consent; [[AI Writing Partners]] explains why a human signature on an AI-drafted pitch alone does not establish authorship or care. Ask for a task-by-task approval matrix before procurement rather than a blanket ban or blanket license.

## Cheaper Production, Unequal Bargaining (2026-10-17)

In [Ben Thompson's October 15 conversation with Ari Emanuel](https://stratechery.com/2026/a-conversation-with-ari-emanuel-about-entertainment-and-ai/), Emanuel argues that AI could lower film-production costs and open opportunities for new creators, while talent representatives would still negotiate economics, distribution and disputes. This is an interested industry participant's forecast, **not** evidence that lower costs currently reach creators. It complements the publishing and comic-attribution cases above: production capacity, ownership and bargaining power are separate variables.

Before licensing AI-assisted character or performance work, document who approves reuse, who shares in savings or revenue, and who can contest synthetic changes to a voice or portrayal. Compare the terms offered to an independent creator with those negotiated for an established client rather than assuming intermediaries or direct distribution always win. [[Creativity]] covers the expressive upside and [[Digital Fiduciary Duty]] the misaligned incentives. **Why it matters:** the ability to make more work only expands creative agency if the creator can still set terms for its use.

## Platform Permission Asymmetry for Human and Synthetic Creators (2026-10-18)

[Reece Rogers reports for WIRED](https://www.wired.com/story/onlyfans-creators-are-pissed-that-meta-lets-muse-talk-dirty/) that Meta permits explicit *text* exchanges in its adults-only Muse agent while some adult performers interviewed say they face restrictions promoting their lawful work on Instagram. Meta distinguishes a private adult chat from public platform promotion; that distinction matters, but so does whose livelihood the platform can monetize. Interviewees also describe deepfake-removal problems and ask whether performers' work was used for training; the report **does not establish** that Muse was trained on their work or measure the prevalence of unequal enforcement.

A creator-rights review should separate three permissions: **the creator's access to distribution**, **consent and compensation for training or imitation**, and **terms for a voluntary licensed AI persona**. Ask for an appealable moderation rule and evidence of training provenance rather than infer one from the other. See [[The Participation Problem]] and [[Digital Fiduciary Duty]]. **Why this matters:** a platform can market synthetic intimacy as user choice while making the human creator's choice and remedy harder to exercise.

## Publishing for Agents Without Losing the Reader (2026-10-27)

[Kate Taylor's WIRED reporting](https://www.wired.com/story/ai-agents-are-medias-new-favorite-audience/) describes Axios Direct feeds for subscriber agents and Every articles that include reusable prompts and, in some cases, underlying reporting databases. Axios's initial deal-focused feed has launched; a training feed and consumer feed are **planned**, not established services. Every's approach lets a subscriber ask an agent for a tailored presentation. This moves the creator-rights question from training consent alone to **distribution terms**: whose paid access is the agent using, which original reporting is attributed, and can the reader inspect the underlying evidence?

The article quotes a researcher calling this market immature and uneven. Neither agent-facing feeds nor personalized versions prove revenue growth, accurate summarization or fair compensation. A publisher experiment should log licensed access, source links, edits made by the agent, human correction routes and creator compensation before measuring reader usefulness against direct reading. See [[The Disclosure Effect]], [[AI Enclosure]] and [[00-Daily-Digests/2026-10-27]]. **Why this matters:** letting a reader's agent consume work can expand access without handing the platform an unlimited right to rewrite or monetize it.

## The Creator-Approved Adaptation Boundary (2026-11-08)

[Joe Ray's firsthand WIRED test of NYT Cooking's iOS beta](https://www.wired.com/story/nyt-cooking-new-ai-powered-recipe-modifier-is-pretty-good/) provides a narrower, useful counterexample to the platform-extraction story above: the tool starts from an edited, tested recipe, consults the recipe and substitution guide before comments and model knowledge, marks changes in color, lets the reader switch back to the original and labels the adaptation as **not tested or endorsed by the original creator**. NYT says its recipe editors helped set the rules and evaluate the result. The reporter's chicken substitution nevertheless produced a noticeably worse texture after an overlong simmer. This is a journalist's limited hands-on test and a company's account of its design, not a safety or creator-compensation audit.

That distinction matters: readers can get useful substitutions without silently relabeling a derivative as the author's tested recipe. But visible diffs and a disclaimer do **not** establish that every recipe creator approved adaptation, receives a share of subscription value or can withdraw it. The next creator-rights contract should distinguish permission to *display the original*, permission to *generate user-specific changes*, and the right to use those changes to train or publish new work. Readers need an unmodified version and a clear correction route. See [[Creativity]] for the expression question and [[Digital Fiduciary Duty]] for whose preferences a recommendation serves. **Why this matters:** useful personalization is not a substitute for creator authorization, but it shows how attribution and reversible edits can coexist with augmentation.

## AI proofs of concept: inclusion for whom? (2026-11-14)

[Jason Parham's WIRED report](https://www.wired.com/story/black-roles-are-disappearing-in-hollywood-this-startup-is-using-ai-microdramas-to-fight-back/) describes Mansa's entirely AI-generated microdrama *They Left Us to Die*. Co-founder Nate Parker says the show can demonstrate demand for Black-led stories and help win backing for staffed productions; actors and commenters question why a company aiming to uplift Black talent made a show with no human roles. The promised downstream commissions are an **argument by the company**, not a verified outcome. This is more complicated than a simple pro- or anti-AI example: access to storytelling distribution can expand while paid performance opportunities contract.

For a creator-centered pilot, ask upfront who authors the concept, whose work or likeness informs the generation, who is paid for the prototype, and what evidence would trigger an actual human-staffed commission. Count jobs and creator control **after** the proof of concept, not just audience engagement **during** it. [[Creativity]] tracks representational breadth; [[AI and Inequality]] tracks who receives the resulting opportunity. **Why it matters:** a more visible story is not necessarily a more empowered storyteller.

## Related Pages
- [[Digital Fiduciary Duty]]
- [[Creativity]]
- [[AI and Inequality]]
- [[Work]]
- [[Human Agency]]

## Tags
#creativity #counterarguments #human-agency #governance #superagency
