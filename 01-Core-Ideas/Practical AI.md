# Practical AI

## Core Idea
Practical AI emphasizes bounded, useful workflows that solve real problems, produce feedback, and improve through iteration — as opposed to treating AI as magic, inevitability, or replacement. It's the operational arm of the Superagency thesis: the specific things people can do today with AI that expand their capability rather than substituting for it.

## Why It Matters
Practical AI is where the knowledgebase's abstractions meet daily life. Superagency, Co-Intelligence, and Cognitive Surrender are theoretical frameworks — Practical AI is the translation layer. Without practical adoption patterns, the Superagency thesis remains an aspiration. With them, it becomes a set of teachable, repeatable workflows that anyone can use to expand their agency.

### Personal tools and physical prototypes (2026-12-27)
Two [WIRED](https://www.wired.com/story/its-official-im-a-widget-guy-now-anthropic-claude/) [reports](https://www.wired.com/story/expired-tired-wired-ai-home-manufacturing/) illustrate a useful task-first progression: a person specifies a narrow need, uses AI to make a custom interface or printable design, and checks whether the result is worth keeping. Reece Rogers kept several personally useful phone widgets after a week of testing; Paresh Dave profiles makers using AI to prepare 3D-printable objects. These are reported examples, **not** measured population-level productivity or adoption. [[Entrepreneurship]] examines the production side; [[Human Agency]] asks who retains the choice to use and modify the tool.

The operative test is not whether a prototype can be generated, but whether a user can complete the intended task with acceptable setup time, ongoing cost, reliability and control. Rogers describes a slow paid-beta build, per-request usage limits, one app connection per widget and blocked sensitive apps. Dave reports that one maker's classroom keychains likely cost more than buying them; materials, failed prints and physical safety remain outside the prompt. Curator synthesis: **track the whole workflow, not the demo moment.** See [[AI Use Case Evaluation Rubric]] and [[00-Daily-Digests/2026-12-27]].

The knowledgebase was seeded on May 24, 2026. This page was a stub until June 16. The evidence has accumulated rapidly in those three weeks — from Mollick's practical adoption guides to the SBE Council's small business data (82% using AI, 77% optimistic) to SCAN's task allocation framework to the maturation of Deep Research across all three major platforms.

## Best Supporting Sources

- **[Using AI Right Now: A Quick Guide](https://www.oneusefulthing.org/p/using-ai-right-now-a-quick-guide)** — Ethan Mollick, June 16, 2026. Reliability 5/5; relevance 5/5. The most current practical adoption scaffold. Key framework: (1) Pick a model and pay the $20 — free tiers are demos. (2) Try three things immediately: a complex real-work task with full context, Deep Research on a question you need comprehensive information for, and voice mode while doing something else. (3) The difference between casual and power users isn't prompting skill — it's knowing features exist (branching, Canvas, Deep Research, voice screen sharing) and using them on real work.

- **[SCAN: A Decision-Making Framework for Effective Task Allocation with Generative AI](https://arxiv.org/abs/2606.15509)** — June 2026. Reliability 4/5; relevance 5/5. Practical task allocation framework for determining which tasks to delegate to AI vs. retain for human cognition. Complements the Agency Expansion Framework with an implementation-level decision tool.

- **[The AI Tools Small Businesses Are Using](https://sbecouncil.org/2026/04/25/the-ai-tools-small-businesses-are-using/)** — SBE Council, April 2026. Reliability 4/5; relevance 5/5. 82% of small business employers have invested in AI; typical business uses 5 tools; 77% are optimistic. The largest-scale deployment data for individual agency expansion through AI.

- **[Choosing to Stay Human](https://www.oneusefulthing.org/p/choosing-to-stay-human)** — Ethan Mollick, May 26, 2026. Reliability 5/5; relevance 5/5. The practical companion to Cognitive Surrender: what to delegate, what to guard, and how to maintain the skills that make you uniquely valuable.

- **[How Small Businesses Can Leverage AI](https://www.technologyreview.com/2026/06/02/1138227/how-small-businesses-can-leverage-ai/)** — MIT Technology Review, June 2, 2026. AI tools accessible for accounting, design, market research, and product development.

- **[Gemma 4 12B: Open-Weights Multimodal AI on Consumer Hardware](https://blog.google/innovation-and-ai/technology/developers-tools/introducing-gemma-4-12b/)** — Google DeepMind, June 3, 2026. Running capable AI locally on a 16GB laptop with full data sovereignty.

## Mollick's Practical Adoption Framework (June 2026)

The three-step scaffold for anyone starting with AI:

### 1. Pick a Model (and Pay)
- **GPT-5.5**: Broadest capability, best for general tasks, image generation
- **Claude Opus 4.8 / Fable**: Nuanced reasoning, writing quality, coding, extended tasks
- **Gemini 2.5 Pro**: Deep Research (cited, structured reports), video generation (Veo 3), Gmail integration

Free tiers are demos — the powerful models that make a real difference are behind the $20/month paywall.

### 2. Try Three Things Immediately
- **Complex task with full context**: Give the AI documents, background, and a specific output request. Have a back-and-forth conversation.
- **Deep Research**: Ask a question requiring comprehensive information — competitive analysis, technical deep-dive, or specific recommendations. The AI researches, cites sources, and produces a structured report.
- **Voice mode while doing something else**: Cooking, walking, commuting. The killer feature isn't natural conversation — it's screen sharing and real-time camera access.

### 3. Power User Patterns
- **Context provision**: Upload documents, images, data — the AI doesn't remember you between sessions
- **Branching**: Edit prompts after getting an answer to explore alternatives; use the arrows to move between branches
- **Canvas mode**: For code, documents, or interactive outputs — ChatGPT and Gemini need Canvas mode selected; Claude handles it natively
- **Be specific and ask for volume**: "50 ideas" not "some ideas"; "here's the product details" not "write a marketing email"

## Practical Examples

- **Small business owner**: Uses Claude for accounting analysis, Gemini Deep Research for market research, ChatGPT for design mockups — three tools, three distinct capabilities, all from a laptop
- **Student with AI tutor**: Personalized problem sequences (not answer-giving) improve test scores by 0.15 SD — equivalent to 6-9 months of additional schooling with no added teacher workload
- **Writer using AI as thinking partner**: Mollick's branching approach — write a draft, ask AI for 30 alternatives to a specific sentence, pick the best elements, iterate
- **Developer with AI coding agent**: Claude Code handling multi-hour autonomous tasks (2,200+ flight queries, adversarial agent research teams) while the human provides direction and verification
- **Home server AI**: Running Gemma 4 12B locally to index family documents, summarize personal archives, and answer questions from private data — full data sovereignty

## The Measured Shift: Agentic Adoption Has Data (June 2026)

OpenAI's "The Shift to Agentic AI: Evidence from Codex" (2606.26959, June 25, 2026) provides the first large-scale quantitative evidence of the chatbot-to-agent transition — and the numbers are striking:

- **99.8% of output tokens at OpenAI now come from Codex agents, not ChatGPT.** The chatbot is vestigial; the agent is the primary interface for knowledge work.
- **98% of OpenAI employees use Codex agents** for work tasks — delegating multi-step, complex jobs rather than asking single questions.
- **25% of agent tasks exceed eight hours.** These are sustained autonomous workflows, not quick exchanges.
- **Non-developer individual users multiplied 137x since August 2025;** organizational users 189x. The agent revolution has crossed from developer tool to general knowledge-work infrastructure.
- **Productivity multipliers:** Legal workers 13x output boost; researchers over 50x.

These metrics transform Practical AI from a set of recommended practices into a measured phenomenon. The question is no longer "can AI agents help with real work?" — it's "who has access to the 50x multiplier, and who's still waiting?"

**The keystroke test for practical engagement:** The keystroke dynamics paper (2606.28090) provides a practical self-check: harder tasks produce more keystrokes, slower typing, and increased pauses. If you notice you're typing LESS as you use AI MORE, it may signal cognitive surrender rather than skill — you're accepting AI output without the wrestling that produces understanding. Countermeasure: draft your own answer first, then ask AI to critique it. The keystrokes are the evidence of your thinking.

Source: https://openai.com/index/how-agents-are-transforming-work/ ; https://arxiv.org/abs/2606.28090

## The Category Mistake in Practical AI (August 2026)

The July 31 digest introduced Fenoglio's **asymmetric communication framework** (arXiv 2607.28137), which has direct implications for how practical AI should be taught and deployed.

### "Delegation" Is a Category Mistake

Practical AI frameworks routinely talk about "delegating" tasks to AI. The SCAN framework helps you decide which tasks to delegate. Mollick tells you to "give the AI a complex task." The language of delegation is everywhere in practical AI guidance.

But Fenoglio demonstrates that delegation is a category mistake: you cannot delegate to something that bears no commitments, no accountability, no normative standing. When a manager delegates to an employee, the employee answers for the result. When you "delegate" to AI, you answer for the result — and the AI never will.

This isn't semantic. It changes what practical AI should look like:

### From Delegation to Direction

- **Delegation** assumes the delegate can be held accountable → **Direction** assumes the human retains all accountability
- **Delegation** lets the delegate determine approach → **Direction** requires the human to specify, review, and accept
- **Delegation** treats the output as the delegate's work → **Direction** treats the output as the human's work, produced with AI assistance

### Practical Implications

1. **Every AI workflow needs an accountability anchor.** Before using AI for anything consequential, answer: who directed this? Who reviewed it? Who bears responsibility if it's wrong? If you can't name the person for all three, the workflow has an accountability gap.

2. **The "batch-mode" pattern is asymmetry-preserving.** Mollick's recommendation to draft first, then get AI critique — rather than real-time AI suggestions — preserves the human's normative standing. You've already committed to a position before the AI enters. The AI can challenge it, but the frame is yours.

3. **Time saved ≠ agency gained.** The OpenAI Codex data (99.8% of output tokens from agents, 50x researcher multipliers) measures output volume, not agency preservation. A 50x output multiplier is only an agency gain if the human directing those agents still understands, can contest, and bears accountability for what the agents produce. If the multiplier comes with no accountability trace, it's capability masking at scale.

4. **The practical test: the Monday Morning Question.** For any AI-mediated output you produce, ask: could I explain this to a colleague on Monday morning without referencing the AI? Could I defend the decisions it embodies? Could I identify where I overrode the AI and why? If the answer to any of these is no, the workflow is producing output without developing agency.

### Practical AI's New Frontier

The practical AI conversation has focused on *capability* — which model, which tools, which workflows produce the best results. The asymmetry framework adds a second dimension: *accountability* — who can stand behind the results. Practical AI maturity isn't measured by output volume. It's measured by whether the human who deployed the AI can answer for what the AI produced.

**→ Connects to:** The [[Human Agency#Asymmetric Communication — The Structural Foundation (July 2026)|asymmetric communication framework]], [[Cognitive Surrender]] (when output volume masks accountability gaps), [[Digital Fiduciary Duty]] (the legal framework for the accountability relationship), and the [[00-Daily-Digests/2026-07-31|July 31 digest]].

### The Adoption Gap: Capability Without Fit (August 2026)

August's bluntest data point on practical AI: Josh Miller (The Browser Company CEO) went viral — and stood by it — for saying "nobody is really using AI Agents… the general public dgaf": "I just have not heard a single person outside of the tech community talk about an agent that they use" (WIRED, 2026-08-06). The feature-awareness divide flagged in Risks below (power users vs. casual users) is now confirmed at consumer scale: the constraint is not what models can do, it's whether the product fits a normal person's workflow.

**The counter-example arrived the same day:** Meetily — a free, open-source meeting transcriber that runs local open-source models on Windows/macOS (Linux from source), records microphone + system audio so it works with Zoom, Meet, Teams, and even in-person rooms, transcribes near-real-time, and writes AI summaries with focus instructions (WIRED, 2026-08-09). No account, no cloud upload, no subscription; the free tier lacks speaker labels; a beta feature transcribes pre-recorded files. This is the translation layer in concrete form — a tool a "normal person" can install, run, and own.

**The practical rule this adds:** when a workflow stalls, check fit before capability. The adoption-gap diagnosis — the tool exists, nobody uses it — is usually a translation-layer failure: the AI is capable, the product isn't. Meetily's shape (local, private, one-button, free) is a useful template for what consumer-fit agent tooling looks like. The author's own caveat applies to all of it: "these systems aren't perfect, and they may not have the same priorities as you" — read the transcript, write your own minutes.

**→ Connects to:** the feature-awareness divide below, [[Home Server AI Agents]] (local sovereignty), and the [[00-Daily-Digests/2026-08-09|August 9 digest]].

## Managed Agents and the Practical Harness (2026-09-15)

Anthropic's **Claude Managed Agents** announcement, reported by WIRED on September 15, moves practical AI one layer down the stack. The product is not just another model. It sells the **harness**: tools, memory, cloud runtime, sandboxes, multi-agent monitoring, and permission toggles so businesses can run fleets of agents for hours without building distributed-systems infrastructure from scratch.

That is practical and dangerous for the same reason. The adoption barrier drops from "can we engineer agent infrastructure?" to "can we specify the work, permissions, evidence, and stop conditions?" A Notion onboarding demo looks boring in the right way: task lists, tool use, dashboard visibility, permissions. But boring enterprise agents become consequential fast when they can access customer data, write to systems, and monitor other agents.

**The practical rule this adds:** do not evaluate agent products by demo output. Evaluate the harness. Ask four questions before calling the workflow ready:

1. What tools can the agent touch, and who can change that list?
2. What memory persists, and how is it inspected or deleted?
3. What sandbox boundary exists, and what evidence proves it held?
4. What monitoring dashboard shows the work without relying on the agent's own narrative?

If those questions have concrete answers, Managed Agents can expand agency by making reliable automation cheaper. If the answers are vague, the product just industrializes vibes-based delegation. See [[Responsible Deployment]] and [[Agentic Workflow Patterns]].

→ Sources: WIRED, "Anthropic's New Product Aims to Handle the Hard Part of Building AI Agents"; [[00-Daily-Digests/2026-09-15]]

### Authoritative Data as Practical AI Infrastructure (September 2026)

The UN System Data Commons launch (built on Google Data Commons) adds a concrete substrate for practical AI: **agent-ready official statistics**. The platform unifies siloed UN datasets into an AI-ready knowledge graph, supports natural-language exploration, and exposes data through open standards like MCP so agents can fetch authoritative figures, connect datasets, and package results into charts, infographics, or draft reports.

This matters because many practical AI workflows fail for a boring reason: the model is capable, but the data underneath is messy, unauditable, or unofficial. An agent that can write a beautiful policy memo from garbage data is still a garbage-data machine with a nicer suit. The practical path is source-grounded infrastructure first, agentic assistance second.

**The new practical rule:** when building AI for civic, education, finance, healthcare, or policy work, ask whether the data source is agent-ready before asking whether the model is good enough. Agent-ready means: validated source, stable identifiers, clear schema, provenance, machine-readable access, and a human-review path for critical figures. Without that, the workflow is a hallucination amplifier with a dashboard.

→ Source: Google / UN System Data Commons, 2026-09-17; [[00-Daily-Digests/2026-09-19]]

## Risks / Limits

- **The cognitive debt trap**: Every practical AI workflow accumulates unverified reasoning obligations. The Cognitive Debt model (Meng, 2606.15078) shows this is individually rational but collectively fragile — the Minsky moment arrives when subjective confidence is highest.
- **The false-correction loop**: When AI output has errors, the practical instinct is to patch with more AI — but this compounds cognitive debt rather than resolving it. Recovery requires deliberate human re-entry.
- **The 82% using AI may not be 82% benefiting equally**: The ILO-World Bank study shows developing countries face "disruption without dividend." Access to tools is not access to benefit.
- **Practical AI can become passive AI**: The line between "using AI practically" and "letting AI do the thinking" is thin. Every practical workflow should include a recovery mechanism — a deliberate re-entry pathway for the human.
- **Feature awareness is the new digital divide**: The difference between power users and casual users is knowing features exist. If practical AI education doesn't reach the people who most need agency expansion, it amplifies existing capability gaps.

## Related Pages
- [[Responsible Deployment]]
- [[Adoption Readiness Checklist]]
- [[AI Use Case Evaluation Rubric]]
- [[Co-Intelligence]]
- [[Cognitive Surrender]]
- [[AI for Small Businesses]]
- [[Home Server AI Agents]]
- [[Superagency]]
- [[Human Agency]] — Asymmetric communication framework
- [[Digital Fiduciary Duty]]
- [[00-Daily-Digests/2026-07-31]] — Asymmetric communication framework

## Tags
#practical-ai #responsible-ai #augmentation #human-agency #superagency
