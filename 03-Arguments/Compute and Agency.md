# Compute and Agency

## Core Idea
Compute and agency asks how access to chips, cloud infrastructure, models, and deployment platforms shapes who can build, audit, govern, and benefit from AI.

## Why It Matters
AI can democratize expertise at the user level while still concentrating power at the infrastructure level. A serious [[Superagency]] view has to track both: who gets useful tools, and who controls the compute, data, distribution, and policy chokepoints behind those tools.

## Best Supporting Sources
- [Computational Power and AI](https://ainowinstitute.org/publications/compute-and-ai), AI Now Institute, 2023 — argues that compute control shapes AI power and policy.
- [[AI and Inequality]] — broader page on who benefits from AI adoption.
- [[Balanced Governance]] — governance frame for access, accountability, and public-interest capacity.

## Practical Examples
- Prefer interoperable tools and exportable data when possible so users are not trapped in one vendor’s workflow.
- Track whether local, open, or smaller models are good enough for privacy-sensitive or community-scale use cases.
- Treat public-interest AI infrastructure as part of civic capacity, not only as a private market question.

## Risks / Limits
- Compute concentration arguments can become too abstract if they are not tied to concrete user harms and policy choices.
- Local/open models are not automatically safer or fairer; they still need evaluation and responsible deployment.
- Large-scale infrastructure can also enable beneficial services that smaller systems cannot provide.

## Chip Shortage Access Barrier (July 2026)

AI-driven semiconductor demand is creating a chip shortage that's pushing consumer electronics prices to record highs. WIRED reports that phones, computers, and consoles are all affected by what's being called the "AI-driven chip shortage."

**Why it matters for compute and agency:** Compute access is a prerequisite for agency in AI-augmented environments. When hardware prices rise because AI demand consumes chip manufacturing capacity, the gap between those who can afford to participate and those who can't widens. This creates a new dimension of compute inequality: not just who controls the infrastructure, but who can afford the endpoint devices.

**The dual concentration problem:** AI infrastructure concentrates at the data-center level (cloud providers, frontier labs) while simultaneously making endpoint hardware more expensive. This double-squeeze — concentrated control at the top, rising barriers at the bottom — is a structural threat to the democratization that Superagency envisions.

**Source:** "All Your Favorite Gadgets Are Getting Way More Expensive… Again," WIRED, July 3, 2026. https://www.wired.com/story/we-are-in-the-knockout-round-of-price-increases-for-consumer-electronics/

## AI Feature Subscription as Enclosure (July 2026)

Meta's new smart glasses subscription — charging a recurring fee for "expanded access" to the most advanced AI features on hardware users already own — extends the compute access barrier into a new dimension: **subscription enclosure.** (WIRED, July 2, 2026)

The chip shortage (above) gates compute access at the hardware level: can you afford the device? Subscription enclosure gates it at the feature level: can you afford the device AND the monthly fee for its most capable features? This is the shift from "buy once, own forever" to "buy hardware, rent AI."

**Why it matters for compute and agency:** The three dimensions of compute access now are:
1. **Hardware access** — can you afford the device? (chip shortage)
2. **Feature access** — can you afford the subscription for advanced features? (subscription enclosure)
3. **Infrastructure control** — who owns the cloud, the models, the deployment platforms? (traditional compute concentration)

Subscription enclosure is particularly insidious because it converts capability from a capital expense (one-time purchase) to an operating expense (recurring payment). For individuals and small organizations, this makes AI capability conditional on continued income — you don't lose access to the hardware, but you lose access to what makes it most useful. This is the Enclosure Layer in the agency arc: before accountability, before pluralism, before preference formation — there is access. And access is increasingly a subscription product.

**The open-source counterforce:** Open-weight models (Llama, Mistral, Qwen) and local inference (Apple Intelligence, on-device LLMs) provide access outside the subscription model. The question for agency is whether the open/local alternative is good enough for the task or whether capability enclosure creates a meaningful access gap. For many agency-critical applications — preference discovery, analytical variation exploration, persuasion support — open models may already be sufficient, making subscription enclosure a convenience barrier rather than a capability barrier. But for frontier tasks, the gap remains.

**Source:** "Meta Is Charging a Subscription for Smart Glasses Features," WIRED, July 2, 2026. https://www.wired.com/story/why-meta-is-charging-a-subscription-for-on-device-smart-glasses-features/

## Ulanqab and the Geography of Compute (August 2026)

**What happened:** WIRED reports that Ulanqab, Inner Mongolia (~1.5M people), has become the center of China's AI buildout: ~100 data centers opened or begun since 2016, with **12.5 GW of pledged capacity — more than 70% announced in just the last year** — exceeding OpenAI Stargate's 10 GW (Goldman Sachs research note, August 2026). DeepSeek, ByteDance, Alibaba, and Xiaohongshu are building their own infrastructure: the first time Chinese AI companies have invested in own compute rather than renting cloud capacity.

**Why it matters for compute and agency:** The page's dual-concentration thesis (infrastructure control at the top, rising barriers at the bottom) has a geography now. Compute access was assumed to be a Western-cloud question; Ulanqab shows the map being redrawn: 12.5 GW pledged vs Stargate's 10 GW, with the largest Chinese labs moving from renters to owners. The agency stakes follow the substrate — who owns the physical compute determines who can build, audit, and benefit (the sovereignty discount from the 08-21 delegation work, applied at national scale).

**The constraints that keep it honest:** The economics are the point — high elevation and long cold winters for cheap cooling; cheap wind/solar plus abundant coal. The limits are water and grid reality: only ~14 inches of rain a year (as dry as Denver), the local water company cut waterworks seven hours a night last month, and extra cooling water is needed only two months a year. One local expert: "Inner Mongolia has long been the West Virginia of China. It's a coal country"; another: "in three years, maybe it will be completely powered by renewables." The pledges exceed the physics for now.

**Source:** Zeyi Yang & Louise Matsakis, "The Unlikely Place at the Center of China's AI Boom," WIRED, 2026-08-21. https://www.wired.com/story/the-unlikely-place-at-the-center-of-chinas-ai-boom/

### The Physical Footprint of Compute (2026-08-25)

Compute's abstraction meets its meter. **[Data Centers Are Driving an Alarming Gas Power Expansion in the US](https://www.wired.com/story/us-data-centers-drive-gas-power-expansion/)** (Molly Taft, WIRED, 2026-08-25): Global Energy Monitor data — gas capacity in development exclusively for data centers jumped from 4 GW (early 2024) to 97 GW (end 2025) to >189 GW (mid-2026), nearly doubling in under a year, with the US again surpassing China in gas pipelines. Behind-the-meter private plants sidestep grid queues under a voluntary White House pledge (Microsoft, Meta, Google, OpenAI); inefficient turbines permit some plants to emit more annually than small countries; China instead orients its buildout around renewables (Brookings: the US pays "over the long term... in terms of not investing in your own clean energy sector").

The agency angle: compute is power — literalized. The physical footprint is where the abstraction meets voters: 75% oppose local data centers (Zvi, 08-24), and local opposition, moratoriums, financing, and turbine supply all bind the buildout. Compute's constraints are no longer just chips and training runs; they are land, water, grid, and public consent. See [[Public Trust and AI]], [[AI Enclosure]].

## The Backlash Gets a Villain: Scapegoating and the Politics of Compute (2026-09-06)

The physical-footprint story (above) has a new political layer: the explanation war over why Americans oppose data centers. Molly Taft's new WIRED Sunday column "Power Play" (#1, 09-06) documents the boosters' turn to blaming China for the 75% opposition number this page already carries (Zvi, 08-24).

**The claim:** X announced (late August) it identified **200 accounts linked to China** spreading anti-data-center talking points — inside a **200,000-account bot farm** the same purge caught. Axios amplified ("China is secretly fueling America's data center rage"); Trump joined in ("China could not be happier with this anti Data Center movement... let Data Reign!"). Earlier in the spring, right-wing policy shops circulated reports blaming the CCP for seeding opposition; in June, OpenAI banned a cluster of accounts it said were PRC-linked and "testing narratives against AI infrastructure."

**The evidence problem:** OpenAI's own June report acknowledged the cluster was "simply exploiting existing discontent around data centers" — the discontent predated and dwarfed the operation. Graphika, which has tracked data-center sentiment all year, tells Taft "there's still very little evidence of significant foreign intervention"; its June read was that "most of the opposition... was homegrown." The pro-data-center blogger Andy Masley (popular with tech boosters) on the China turn: "as soon as I start talking China, they get quiet. It seems like a very convenient belief." WIRED's China editor Louise Matsakis: "Americans often find it easier to put the blame on a nebulous other, rather than to actually look at themselves."

**Why it matters for compute and agency:** the objection stack behind the 75% (distrust of AI + big tech + data collection + big money + ugly buildings + few jobs — the Zvi 08-24 inventory) is homegrown and legible. Treating it as a foreign influence operation is the [[Public Trust and AI]] "it's a communications problem" fallacy in campaign costume — the Searchlight finding (messaging doesn't move opinions) applied to geopolitics. The scapegoat isn't baseless (the 200 accounts and OpenAI's June cluster are real); it's *disproportionate* — influence operations rode a wave they did not create. When the physical buildout hits local politics, the firms that misdiagnose the objection as manufactured will keep losing the siting fights, because the objection is about them.

**Adjacent datapoints in the same column:** Entergy (Arkansas) sought a restraining order against the Arkansas Democrat-Gazette over records detailing its Google data-center deal — and dragged the young mother who filed the original records request into court (09-01); the Washington Post reports a massive state-level data-center legislative wave forming for the 2026–27 session (09-03); the FT reports AI-driven unemployment among college graduates in Texas, a top data-center state; more than 15 politicians have signed the "AI Pact" pledging data-center and AI regulation. The siting fight is now a midterm issue with its own candidate pledges, livestreams, and litigation — compute's agency stakes have moved from who owns the cloud to who grants the permit.

→ Source: [Molly Taft, "Why China Is the Bogeyman Data Center Enthusiasts Just Can't Quit"](https://www.wired.com/story/why-china-is-still-the-bogeyman-for-data-center-enthusiasts/) (WIRED Power Play #1, 2026-09-06); [[00-Daily-Digests/2026-09-06]]

## AI Load as Grid Behavior (September 2026)

MIT Technology Review's sponsored ON.energy article, "Powering AI is an architecture problem," should be treated carefully because it is vendor-produced content. The product-specific claims are not independent evidence. But the architecture problem it names is now central to compute and agency: AI data centers are not ordinary loads.

**The general claim:** an AI campus can swing a large share of its electrical load in milliseconds during training runs, then trip offline just as fast when upstream conditions change. At gigawatt scale, many rationally self-protecting campuses can become an irrational collective grid actor — synchronized, volatile, and difficult for utilities to model.

**Why it matters for agency:** compute infrastructure is moving from cloud abstraction to civic infrastructure. Local communities are not only deciding whether they want a data center; they are deciding whether they trust an electrical neighbor whose load behavior can affect the grid. The evidence demand shifts from "how many megawatts are you building?" to "how does this load behave during faults, swings, and recovery?"

**Evidence requirements for compute projects:**

| Evidence needed | Why it matters |
|---|---|
| Load-profile transparency | Communities and utilities need to know whether the site is smooth or volatile |
| Fault ride-through testing | The site should stay predictable under upstream disturbance rather than amplifying it |
| Grid-support commitments | A data center can be a liability or a grid asset depending on architecture |
| Public permitting evidence | Claims about density, backup power, and grid benefit need external review |
| Water/energy tradeoff disclosure | Power architecture cannot be separated from cooling and local resource use |

The agency frame is simple: whoever controls compute controls capability, but whoever hosts compute bears the physical consequences. A Superagency-compatible buildout has to make those consequences legible before the permit, not after the outage.

**Source:** [Powering AI is an architecture problem](https://www.technologyreview.com/2026/09/10/1141649/powering-ai-is-an-architecture-problem/), MIT Technology Review / ON.energy sponsored content, 2026-09-10.

## Local Siting Is Not the Whole Climate Ledger (2026-09-27)

Molly Taft's [WIRED reporting](https://www.wired.com/story/data-center-backlash-climate-reckoning/) separates two legitimate objections that a single data-center talking point can collapse: neighbors cite water use, power prices, and local impacts; climate campaigners emphasize emissions from the broader energy buildout. At a Climate Week panel, data-center executives defended potential local tax and grid benefits while protesters objected to gas dependence. Taft cites BloombergNEF projections for electricity demand and *proposed* on-site gas plants; those are scenarios, not measured emissions from completed projects.

**Agency implication:** permit hearings should publish both a local ledger (water, rates, land, jobs, fault behavior) and a system ledger (fuel mix, additional generation, emissions over the project's life). A developer's claim of being a good grid citizen does not answer the climate question; a climate projection alone does not settle local distribution. The accountable unit is the project plus its energy contract, not a generic promise about AI's benefits. See [[AI Enclosure]] for who absorbs capital risk and [[Public Trust and AI]] for why transparent tradeoffs matter more than messaging.

## From Secret Siting to Testable Disclosure (2026-10-03)

[WIRED reports](https://www.wired.com/story/amazon-says-it-is-going-to-stop-using-ndas-for-data-centers/) that Amazon says it has stopped using nondisclosure agreements with county officials on data-center projects and announced a five-year community-investment pledge. The report also documents past deals involving contractors; Amazon did not answer whether its no-NDA promise extends to them. This is a **company commitment**, not verified disclosure for every site. It changes the audit question from whether a firm will talk to whether residents can inspect the actual agreements and project effects.

Extend the existing two-ledger siting test: publish end tenant and contracting parties, proposed energy and water use, ratepayer exposure, tax concessions, backup generation, expected jobs and appeal/records procedures **before** approvals. Then compare the published project with the built project and verify any community benefits independently. Proprietary security details may warrant narrow redaction, not secrecy over public costs. See [[Public Trust and AI]] and [[Balanced Governance]]. **Why it matters:** communities cannot exercise meaningful agency over infrastructure they are forbidden to identify.

## The Permit Becomes a Ballot Question (2026-10-11)

[WIRED's October 11 election survey](https://www.wired.com/story/midterm-races-decide-data-centers-political-fate/) shows local siting disputes entering competitive congressional and gubernatorial campaigns; it reports more than 30 local ballot measures in eight states and cites at least 20 gubernatorial candidates promising some version of a moratorium. These are reported political counts and promises, **not** a forecast of election outcomes or evidence that every proposed facility has identical costs. This extends the October 3 disclosure test: public records are useful only if they arrive before a rezoning, utility agreement or permit becomes irreversible.

For each project, pair a **developer-benefit ledger** (tax base, construction and permanent jobs, contracted grid upgrades) with a **resident-exposure ledger** (rates, water, fuel, land, forgone alternative uses). Add a dated field for the actual decision-maker and whether constituents can change the terms or only hear them. Compare the candidate's campaign position with the adopted ordinance or contract after the vote. Cross-check [[Government and Civic Life]] for the democratic process and [[Public Trust and AI]] for the legitimacy cost of opaque bargains. **Why this matters:** compute access cannot count as public benefit if the people hosting its physical footprint cannot contest its terms.

## The School Tour Is Part of the Siting Strategy (2026-10-18)

[Caroline Haskins reports for WIRED](https://www.wired.com/story/data-center-industry-is-trying-to-woo-kids/) that industry groups supply school materials and organize data-center field trips while developers face local opposition. WIRED counted at least eleven companies and groups publicizing student field trips since 2025; the same report includes a district representative describing genuine career pathways. Those counts describe the outlet's review of public posts, not an exhaustive census or proof of persuasion. This is a new layer of the permit-and-ballot thread above: infrastructure proponents are investing in social legitimacy *before* many future voters can assess the cost ledger.

Add an **education-facing column** to the local/system siting ledger: who funds the school activity, what students see, which costs and alternatives are absent, what commitments the district has made, and whether students can examine independent utility and environmental documents. Separate useful STEM exposure from the developer's claim of public benefit. [[Education]] supplies the classroom safeguard; [[Public Trust and AI]] supplies the legitimacy test. **Why this matters:** a community cannot make an informed infrastructure choice if its youngest members encounter only the industry's side of the evidence.

## Host-Community Consent Is a Compute Input (2026-10-25)

Two WIRED reports make the October siting ledger more concrete. In [Molly Taft's interview with Paris Marx](https://www.wired.com/story/what-the-us-anti-data-center-movement-can-learn-from-everywhere-else/), Marx describes Ireland's Dublin grid-connection moratorium and subsequent interest in on-site gas generation; he also points to a Māori-language speech-recognition effort hosted by local cloud providers in New Zealand as an alternative to purely extractive infrastructure. These are an interviewee's accounts and example, **not** a verified comparison of costs or a claim that all large centers are unnecessary. [Joel Khalili's Germany report](https://www.wired.com/story/europe-data-centers-climate-change/) documents a proposed relaxation of mandatory data-center waste-heat reuse to a feasibility assessment after developers argued viable heat buyers may not exist near sites. The amendment still awaited parliamentary ratification at publication; the 2030 capacity targets are plans, not achieved buildout.

The siting test therefore needs two additional fields beside megawatts and water: **where does displaced load or generation go when a grid connection is refused**, and **who can actually use the recovered heat (and under what contract)?** A moratorium can shift externalities to another community or private gas plant; a blanket heat-reuse rule can be infeasible without an offtaker. Give the host community an independently checkable alternatives sheet, including smaller/local compute for bounded tasks, before the decision. This links [[Government and Civic Life]]'s public decision record with [[AI Enclosure]]'s question of who pays. **Why it matters:** capability for users is not a public benefit if physical burdens are exported to hosts without an effective say.

## Political scarcity is still scarcity (2026-11-05)

[Ben Thompson's November 4 analysis](https://stratechery.com/2026/ai-on-the-ballot/) argues that data-center permitting and local opposition could become a longer-lived constraint than chips, memory or power. His election examples and forecast are **commentary**, not an independently verified nationwide tally here, and a permit decision alone does not establish the project's net public cost. But the mechanism matters: incumbent hyperscalers can repurpose existing sites while smaller competitors need new permissions, so a uniform siting restriction may unintentionally strengthen compute incumbents. A slower buildout might also give workers and communities more adaptation time while making useful AI more expensive to access.

Extend the host-community ledger above with **incumbency effects**: compare existing permitted capacity with new entrants' options, projected user prices, the site's independent grid/water assessments and a real public contest or appeal path. Neither automatic approval nor an automatic moratorium is an agency test. See [[AI Enclosure]] and [[Government and Civic Life]]. **Why it matters:** local veto power and broad access to affordable intelligence can both be valuable; governance must account for the tradeoff rather than hiding either side.

## Efficiency Is Not Access Until It Survives Deployment (2026-11-28)

[WIRED's interview with Q.ANT's CEO](https://www.wired.com/story/a-new-breed-of-chip-runs-ai-models-using-waves-of-light/) describes a photonic coprocessor pilot at IONOS and the company's proposed energy advantage for nonlinear computation. This is a reported **pilot and vendor claim**, not an independently measured reduction in whole-data-center energy or user prices. In a different substrate, the [AscendGYM preprint](https://arxiv.org/abs/2611.17621), discussed in [Import AI 482](https://importai.substack.com/p/import-ai-482-huawei-kernel-benchmarks), offers 48 Ascend NPU kernels, real-workload-shaped tests, correctness checks and a speedup-per-token-cost metric; a benchmark is not proof of deployed savings or unrestricted access.

**Agency test:** for any claimed compute breakthrough, require verified end-to-end energy per completed task, full optimization cost, reproducible correctness, hardware availability and whether savings reach smaller users rather than only infrastructure owners. Pair [[Superagency]]'s access promise with [[The Judge Problem]]'s measurement discipline. **Why this matters:** better compute economics can widen access, but neither a photonic pilot nor a kernel leaderboard demonstrates that distributional outcome by itself.

## Carbon Accounting Is Part of Access (2026-12-03)

[WIRED reports](https://www.wired.com/story/new-human-rights-complaint-targets-openais-emissions/) that ClientEarth and Leitmotiv filed a complaint with UN human-rights mechanisms about OpenAI's emissions disclosure and mitigation. The complaint's climate claims are allegations, not a finding by the UN; the report includes OpenAI's response about clean-energy partners. Leased data-center capacity makes attribution across model developers, infrastructure providers and utilities especially important. When comparing AI services, ask for an auditable emissions boundary (direct operations, purchased power and material supply-chain emissions), the time period, and who bears local grid costs. Lack of comparable disclosure is an evidence gap, not proof of a specific emissions total. Connect [[Responsible Deployment]]'s externality ledger to [[AI and Inequality]]'s distributional question.

## Related Pages
- [[AI and Inequality]]
- [[Balanced Governance]]
- [[Strongest AI Risk Arguments]]
- [[Democratization of Expertise]]
- [[Human Agency]]
- [[The Turing Trap]]

## Report the Distribution, Not Just the Typical Query (2026-12-10)

[WIRED's account of OpenAI's query-level report](https://www.wired.com/story/openai-power-users-water-and-energy-use/) distinguishes median from heavy-use requests: the reported median used 0.002 mL of on-site water and 0.33 Wh of electricity; a 90th-percentile request used about 1 mL and 2.7 Wh. These are OpenAI estimates reported by WIRED, **not** independent measurements of a district deployment, and they omit API use, training, overall company totals, and full local water impact. Ask vendors for a workload distribution, reporting boundary, regional resource impact, and total use before projecting environmental cost. Connect [[AI and Inequality]] and [[Responsible Deployment]]: per-query averages alone cannot tell who receives the benefit or bears the local burden.

## Tags
#risk #governance #human-agency #counterarguments

## Chip controls need a stated outcome test (2026-12-12)

[WIRED's interview with Graham Webster](https://www.wired.com/story/the-nvidia-scandal-is-derailing-the-debate-over-us-chip-controls-on-china/) argues that the Nvidia controversy is crowding out a prior question: which national-security outcome should export restrictions actually deliver, and how would we know? Webster describes the geopolitical lead assumed by some original policy architects; this is an interview about policy rationale, **not evidence that controls have succeeded or failed**. A more useful public test would specify the capability being restricted, how access is measured, the anticipated security benefit, and the cost to research cooperation. Pair [[Balanced Governance]]'s proportionality test with [[AI Enclosure]]'s question of who gains durable control over scarce hardware. **Why it matters:** a dramatic enforcement story cannot substitute for evaluating the policy's results.

## Off-grid compute transfers methane risk (2026-12-19)

[James Temple's MIT Technology Review reporting](https://www.technologyreview.com/2026/12/18/1154010/the-shocking-methane-math-of-the-data-center-development-boom/) describes proposed data centers using gas-fired reciprocating engines instead of waiting for grid connections. It cites Cleanview's project tracking and climate scientist Zeke Hausfather's estimate that this generation can emit **70% more greenhouse gases per megawatt-hour** than average US grid power under his assumptions. This is a comparison of generation pathways, not a measured footprint of every AI query or a claim that all proposed plants will be built. One large West Virginia project had reportedly slowed while financing was finalized. Ask about installed versus proposed capacity, methane leakage and slip, grid alternatives, and local health and climate burdens before claiming that more compute automatically expands agency. See [[AI and Inequality]] and [[Balanced Governance]]: the value of extra capacity and the location of its costs must be assessed together.

## Local consent is part of compute access (2026-12-21)

[Molly Taft's WIRED reporting](https://www.wired.com/story/expired-tired-wired-why-people-hate-data-centers/) describes opposition to data centers as more than a dispute over water: electricity bills, grid reliability, land use, jobs and distrust of AI's beneficiaries also shape acceptance. The article cites a Heatmap News poll and examples of rejected or contested projects; these are **reported examples and a secondary poll citation**, not a causal finding that any one concern drove every local decision. Developer water-saving pledges and proposals to shift infrastructure costs are not verified local outcomes. Before calling a buildout pro-agency, publish the site's projected and actual water/power use, ratepayer protections, land impacts, local benefits, public-comment process and independently checkable commitments. Link [[Public Trust and AI]] and [[AI and Inequality]]: people asked to host the infrastructure should have information and meaningful leverage over its costs.
