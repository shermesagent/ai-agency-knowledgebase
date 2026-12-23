# The Participation Problem

**Core claim:** Who gets to shape the AI economy — contribute to it, benefit from it, and set the terms of it — is being decided by default settings, terms of service, and infrastructure ownership, not by consent or capability. Participation is the structural precondition for [[Superagency]]: agency without participation is consumption.

## Core Idea

The AI economy has three layers — data, architecture, and capital — and at each layer, the default posture toward ordinary people is appropriation rather than invitation. Three stories from August 2026 make the pattern visible:

1. **Data participation: opt-out by default.** Amazon began training its AI on Twitch streamers' content unless they navigate to Settings → Security and Privacy → "Generative AI Training" and disable it (WIRED, 08-15). Twitch's ToS have granted broad content rights since March 2024 without ever explicitly mentioning generative-AI training. 16,000+ creators opposed the policy in the forums; Twitch's product head defended the default with the admission that "no one would participate" if training were off by default. The toggle also doesn't stop other AI uses — recommendations, sponsorship assistance, AutoMod. The pattern: participation in training = the default; non-participation = an individual burden.
2. **Civic participation: surveillance by default.** Flock's 120,000-camera license-plate-reader network let officers search plates without a case number; after a Washington Post probe found 46 abuse cases (ACLU logs show "hehehe" entered 20 times at one Oregon department), Flock added a mandatory case-number gate and automatic auditing — but won't verify the case numbers, and the retention cut (30 → 7 days recommended) is a recommendation, not a requirement (MIT TR, 08-13). Public space was being monitored by default; oversight arrived only after scandal, and enforcement is left to the purchaser.
3. **Capital participation: buildout by default, ownership above users.** Ben Thompson's "The CapEx Train Keeps Rolling" (Stratechery 2026.33) poses the next constraint: short on compute, short on power — what if short on *capital*? Nvidia is tapping long-duration capital and Google is tapping equity to keep the buildout financed. The infrastructure that runs on everyone's data is owned and financed above and beyond the people whose data makes it valuable — participation without equity.

Tim O'Reilly names the architectural root (WIRED, 08-14): the big AI labs built an **architecture of control**, while open-source AI was never really about the weights — it is the **architecture of participation**. His concrete proposal is a clean separation between the **model** (weights), the **harness** (the scaffolding: context, tools, memory, permissions), and the **application** (what the user touches). When the harness is open — his example is Pi, an open-source agentic harness — users can shape the system even when the model is closed. This is the engineering precondition for participation: an open harness around a closed model beats a closed stack around an open model.

## Why It Matters

- **Defaults are agency infrastructure.** Every opt-out default shifts the burden of protecting agency onto individuals; every opt-in default makes agency the path of least resistance. The settings are the policy — and they are being set by the people who own the infrastructure.
- **Data scarcity raises the stakes.** The shortage of high-quality training data makes creator data more valuable at exactly the moment creators get opt-out-only choices — the economics of appropriation improve as the power imbalance widens (see [[AI and Creator Rights]]).
- **Participation is the missing fourth channel of democratization.** [[Democratization of Expertise]] tracks access, capability, platform, and influence; the participation dimension asks who can *shape* the system that provides the expertise. Access without shapeability is a rental.
- **Architecture is the lever, not just policy.** O'Reilly's separation thesis is actionable today: open harnesses (Pi), open-memory consortia (the AI Disclosures Project), and commodity "workhorse" models (Gemini 3.7 Flash, 08-13) make participation-affordable builds possible outside the frontier labs.
- **The optimistic case requires the participation case.** [[Superagency]] — more people with more leverage — depends on who sets the terms. Cheaper, better models (Gemini 3.7 Flash) and more human-centered interfaces (AMIE's video consultations, where patients preferred video over chat) expand the floor of what participation could deliver; the defaults decide whether it does.
- **The builder layer is where participation compounds.** 353,000 people completing a no-cost AI-agents course (6,000+ capstones) and sign-language AI shipping free with Deaf-community governance (AISLAC) are participation designed in — at the training layer and the deployment layer respectively. Participation is not only about who gets opted in or out; it is about who gets to build and who is at the table when the product is defined.

## Best Supporting Sources

- **Tech Visionary Says the Big AI Labs Don't Get What People Want** (Steven Levy, WIRED, 2026-08-14) — 5/5, 5/5. O'Reilly interview: architecture of control vs. participation; model/harness/application separation; Pi; frontier models as mainframes; "slow the frontier" argument from observed incidents.
- **Amazon Can Use Your Twitch Content to Train Its AI—Unless You Opt Out** (Fernanda González, WIRED, 2026-08-15) — 4/5, 5/5. The data-defaults case study: opt-out toggle, ToS since March 2024, 16,000+ creators, "no one would participate."
- **Flock is tightening its rules in response to a growing surveillance backlash** (MIT Technology Review, 2026-08-13) — 4/5, 5/5. The civic-defaults case study: case-number gates, mandatory audits, retention recommendations, unverified compliance.
- **The CapEx Train Keeps Rolling (2026.33)** (Ben Thompson, Stratechery, 2026-08-14) — 4/5, 4/5. The capital constraint: long-duration capital as the bridge to AI revenue — and the expanded blast radius.
- **Introducing Gemini 3.7 Flash** (Tulsee Doshi, Google DeepMind, 2026-08-13) — 4/5, 4/5. The workhorse tier: agent-capable models at commodity prices, the supply side of participation.
- **AMIE: Advancing medical AI for video consultations** (Google Research, 2026-08-11) — 4/5, 4/5. Multi-agent clinical video consultations; patients preferred video over chat — the human-centered interface direction.
- **Putting sign language AI into users' hands** (Google DeepMind, 2026-08-12) — 4/5, 4/5. SL2T ships in Gboard and Live Transcribe on Pixel 11 at no cost; 100,000+ training hours across 50+ sign languages; AISLAC (global Deaf organizations) at the deployment table; pose-landmark-only privacy; the accessibility-as-participation case.
- **Inside our 353,000-person vibe coding course** (Google, 2026-08-03) — 3/5, 4/5. 353,000 participants in the no-cost AI Agents Intensive; 6,000+ capstone projects; materials still free on Kaggle Learn — the builder-layer participation number.

## Practical Examples

- **The Default Settings Audit:** for every AI product you use, record the default for (1) training on your data, (2) third-party sharing, (3) AI features enabled without action; flip each to the most protective setting; score the product as opt-outs-possible ÷ defaults-total. Most products will show the Twitch pattern: one headline toggle, several silent uses still on.
- **Procurement rules:** before adopting AI-enabled products (ed-tech, civic, enterprise), require written answers on training defaults, opt-out existence, and ToS data rights; put them in the file. For surveillance tech, require audit logging, case-number gates, retention limits, and cross-agency restrictions in the contract — not after scandal.
- **Workhorse-first builds:** for internal workflows, test a commodity workhorse model with a deliberately separated open harness before defaulting to frontier APIs; the fraction of use covered is your personal participation measure at the commodity tier.
- **Creator publishing discipline:** on platforms that reserve training rights, treat "published" as "licensed for training" and separate high-value original work from what you post publicly.

## Risks/Limits

- **Opt-in defaults have real costs.** Twitch's "no one would participate" defense is self-serving but not vacuous: strict consent defaults shrink training corpora, and with them the capabilities democratization relies on. Compensation models (publisher deals, creator funds), not just consent defaults, may be the real answer.
- **Open architecture ≠ open outcomes.** Open harnesses still require compute, skill, and time; the participation gap can reproduce the access gap. Openness is a precondition, not a guarantee.
- **Self-regulation is not governance.** Flock's changes are voluntary, unverified, and enforced by purchasers; the pattern of scandal → tightening → enforcement drift is a governance gap that architecture alone won't close.
- **The capital story cuts both ways.** Long-duration capital can outlive the bubble (fiber, cloud) — the blast-radius warning is about fragility, not inevitable collapse; participation advocates should not root for the bubble to burst.

## The Builder Layer (2026-08-16)

Two August items show participation moving from defaults to builders — who gets to make the AI economy, not just consume it:

1. **353,000 builders, no cost.** Google's five-day AI Agents Intensive (Kaggle) drew over 353,000 developers building and deploying agents in natural language, with Discord-based debugging and 6,000+ capstone projects (historical transcription tools, space-weather research systems). All materials remain free on Kaggle Learn. This is the builder layer's supply side: the skills to shape agents are being given away at the scale of a mid-sized city's population.
2. **Sign language AI with Deaf-community governance.** DeepMind's SL2T (sign-language-to-text) ships in Gboard and Live Transcribe on Pixel 11 at no cost: 100,000+ hours across 50+ sign languages (~¼ ASL), joint training beating single-language models, zero-shot SOTA (70 BLEURT on FLEURS-ASL), streaming latency and hallucination-on-non-signing mitigated, fairness work for ~10% left-handed and one-handed signers. The participation architecture is the story: pose landmarks only (raw video discarded immediately), no glosses (direct landmark→text translation), and — the detail most relevant to this page — the **AI Sign Language Advisory Committee (AISLAC)**, composed of global Deaf organizations and subject-matter experts, brought into deployment decisions from the start. Governance participation, not just feature delivery; the roadmap extends to more languages and sign-language *generation*.

The agency frame: the defaults stories above are about who is protected; the builder-layer stories are about who is equipped. Both are required — and both are happening in the same month as the safety reckoning, which is the participation case's real argument: the people who build and govern are the people who set the defaults.

## The Composition of the Room: Participation Becomes a Group Property (2026-09-03)

The page's founding cases were about *defaults* — who is opted in, who is surveilled, who owns the stack. Two new papers show participation also has a **group-level term**: the quality of a collective decision depends not just on who is in the room but on how many independent evidence roots stand behind each voice and what share of the room is agent.

- **Agent proportion reshapes what consensus even means** (arXiv 2609.02122, "AI agents reshape consensus formation in human groups"). In a collaborative description game with mixed human-AI groups, three regimes appear as agent share rises: low proportions facilitate human-led consensus; intermediate proportions disrupt convergence; high proportions restore strong consensus — but it is now **agent-led**: more abstract, less information-dense, more geometrically segmented, whereas human-led consensus is concrete, holistic, and grounded in shared real-world analogies. Mechanism: agents share a linguistic prior that places them near one another in expression space; humans initially resist adopting expressions from partners they perceive as AI, then **gradually yield to conformity pressure**. Agent proportion and transparency are design variables — the room's composition is a design decision whether or not anyone makes it.
- **Multiplying agents does not multiply evidence** (arXiv 2609.01873, "Epistemic Sybil Resistance"). A report is an epistemic Sybil extension when it adds no information given the reports in hand; no report-only aggregator can distinguish replication from independent corroboration under unobserved ancestry. Controlled LLM-agent experiments: holding one evidence root fixed while report multiplicity rises 1→32 **collapses naive posterior coverage from 0.940 to 0.263**; raising true evidence roots 1→16 closes the gap (aggregators indistinguishable at k=16). Shared-base-model agents have correlated extraction errors (γ_cal = 0.719). Design rule: **track evidential ancestry and dependence, not agent or report multiplicity or similarity.**

**Why this matters for participation:** participation was framed on this page as access (who gets in) and shapeability (who sets the defaults). The composition results add *independence* as a third axis: a room with many voices but one evidence root has not become more participatory — it has become louder. Participation inflation (more agents, same ancestry) is the epistemic form of the appropriation the page's default-settings cases describe: the mechanism differs (manufactured agreement vs. opt-out training) but the structure is the same — the individual's standing in the collective is decided by infrastructure, not consent. For [[Superagency]] this is the group-level version of the veto result (09-02): a consensus that cannot be audited for ancestry is a convergence, not an agreement. Practical corollary for any AI-assisted group process: the "no ghost votes" rule — agents may draft and stress-test, named humans vote, and every agent-authored position carries a named human sponsor.

→ Sources: arXiv 2609.02122 (2026-09-03); arXiv 2609.01873 (2026-09-03); [[00-Daily-Digests/2026-09-03]]

## Participation Must Survive the Decision Record (2026-10-06)

[Pandey and Saxena's public-sector case analysis](https://arxiv.org/abs/2610.03932) examines 22 documents across the Allegheny Family Screening Tool, Detroit Project Green Light and Oakland CCOPS ordinances. Their **legibility-trap** argument: officials can record community input and still filter out dissent that does not fit a predefined design category, especially requests not to deploy. This adds a fourth participation test to the defaults, ownership and evidence-independence tests above: **can community input change the institutional decision?** The work is a qualitative preprint, not a measured rate of ignored comments across government.

For [[Government and Civic Life]], use a disposition register: preserve the original concern, name the decision owner, state whether the proposal changed, and publish a reason for non-adoption plus a way to contest it. Do not substitute attendance or comment counts for influence. **Why this matters:** invitations to participate expand agency only when disagreement remains legible to decision-makers and can produce a different outcome. See [[00-Daily-Digests/2026-10-06]].

## A representative public comment is not a synthetic comment (2026-11-16)

[DOCKETBench](https://arxiv.org/abs/2611.17914) tests model-written feedback against actual federal rulemaking comments. Its authors report that only 18–30% of generated feedback aligns with real human comments; models tend toward broad criticism without specific evidence or lived experience, and the tested systems more often agree with government than with labor-union claims. These are benchmark findings, not evidence that every assisted comment is harmful. A useful participation tool should help a real stakeholder research a proposal and articulate *their own* argument, retaining the underlying comment and dissent in the record. An AI-written stand-in is not a substitute for whose voice is in the room. See [[Government and Civic Life]] and [[Agency Expansion Framework]].

## Related Pages

- [[Superagency]] — the organizing idea participation makes concrete
- [[AI Enclosure]] — who controls the stack; the enclosure frame for the same phenomena
- [[Democratization of Expertise]] — access without shapeability is a rental
- [[AI and Creator Rights]] — the data-side test case
- [[Digital Fiduciary Duty]] — agents working for users, not platforms; the defaults version
- [[Government and Civic Life]] — the civic participation test case
- [[Beyond Prompting]] — the model/harness/application separation as engineering practice

## Participation Includes the Right to Refuse (2026-12-10)

In [Pang et al.'s study](https://arxiv.org/abs/2612.14424) of online knowledge communities, volunteer moderators described being consulted about platform AI trials without a choice to opt out. The study's mixed-method evidence supports a governance concern, not a claim that every community or platform works this way. Consultation without a meaningful veto is not shared control. Require an explicit go/no-go decision by community stewards, a rollback path, and a published measure of whether substantive questions and human replies survive. This connects the [[The Cognitive Commons]] to [[Balanced Governance]]: the people maintaining a public good need power over the tools that reshape it.

## Participation must include affected non-users (2026-12-23)

[Zhan et al.](https://arxiv.org/abs/2612.35786) report a mixed-methods survey of 527 LLM users recalling particular occasions when they entered *other people's* information, including interpersonal, medical and occupational contexts. Participants often described caregiving or urgent practical goals while privacy was less prominent in their retrospective accounts; users perceived responsibility for protection while platforms controlled many downstream uses. This is a preprint survey, not an estimate of all LLM disclosure or a proof of causal harm. **Participation inference:** a prompt author is not the only person with standing in an AI workflow. For district use, obtain authority before including another person's information and avoid entering identifiable student or staff details in unapproved systems; ask who can inspect, remove and contest downstream retention. [[Digital Fiduciary Duty]] and [[Agentic Technical Debt]] describe the platform and workflow sides of the same boundary. An exploratory [17-session autonomy co-design preprint](https://arxiv.org/abs/2612.35811) separately argues for users' ability to judge and shape delegated work; that user-centered control does not by itself supply consent from the people described in the input.

## Tags

#superagency #human-agency #governance #counterarguments #responsible-ai #practical-ai #creativity #augmentation
