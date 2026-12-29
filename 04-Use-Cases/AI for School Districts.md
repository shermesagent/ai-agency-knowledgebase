# AI for School Districts

## December 29, 2026 — Separate assisted scores from independent learning
[Sajjadi Mohammadabadi's preprint](https://arxiv.org/abs/2612.45142) synthesizes 39 randomized and quasi-experimental studies: tests allowing AI showed a positive average effect (Hedges' g = 0.56), while tests without the tool had a small, uncertain effect (g = 0.08; 95% CI −0.11 to 0.26). A reanalysis of a field experiment with 839 high-school mathematics students found higher practice scores with both unrestricted AI and an answer-withholding tutor, but no improvement on a closed-book exam. These are the author's analyses of heterogeneous studies and one earlier experiment, not a new district trial or proof that all AI tutoring fails. For pilots, preregister an unaided, appropriately delayed transfer measure alongside assisted practice and record student/teacher experience. Compare [[AI Tutor Evaluation Checklist]] and [[The Comprehension Bottleneck]]; see [[00-Daily-Digests/2026-12-29]].

## Core Idea
School districts can use AI for teacher support, tutoring pilots, curriculum alignment, translation, family communication, analytics, and operational efficiency — but only inside clear educational goals, privacy rules, and human review.

## Why It Matters
Districts are where AI adoption becomes institutional. A classroom teacher can experiment with prompts, but districts decide policy, procurement, student-data boundaries, assessment norms, parent communication, professional development, and evaluation. If districts wait too long, informal use fills the vacuum; if they adopt too quickly, they can normalize surveillance, weak pedagogy, or vendor lock-in.

The agency goal is to help students and teachers do more meaningful learning work, not to automate schooling.

## Best Supporting Sources
- [AI Guidance for Schools Toolkit](https://www.teachai.org/toolkit-users), TeachAI — practical resource for system leaders developing or updating AI guidance and policy aligned to educational goals and compliance.
- [A Guide to AI in Schools: Perspectives for the Perplexed](https://tsl.mit.edu/wp-content/uploads/2025/08/GuideToAIInSchools.pdf), MIT Teaching Systems Lab, 2025 — educator-facing guide for ethical, instructional, and community conversations about AI.
- [2025 AI in Education: A Microsoft Special Report](https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/bade/documents/products-and-services/en-us/education/2025-Microsoft-AI-in-Education-Report.pdf), Microsoft Education, 2025 — adoption-pattern report emphasizing student agency, classroom conversation, confidence, and curiosity.
- [Artificial Intelligence and the Future of Teaching and Learning](https://www.ed.gov/sites/ed/files/documents/ai-report/ai-report.pdf), U.S. Department of Education, 2023 — broad guidance on teaching, learning, assessment, equity, privacy, and human judgment.
- [AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework), NIST — useful for procurement, pilot design, risk mapping, measurement, and governance.
- [Who Designs the Designer? Behavioural Architecture for GenAI in Education](https://arxiv.org/abs/2606.12416), Sepinoud Azimi, June 2026 — AI in education must adapt to *how* a student learns, not only *what* they learn. The "designer role" — what the system treats as true about the student — is currently unoccupied. Proposes behavioural architecture where the student co-authors, reads, revises, and revokes the behavioral record.
- [Fault Lines: Ethics & Responsible AI in Public Sector Transformation](https://arxiv.org/abs/2606.13039), Lyu et al., June 2026 — UK local authorities case study on SEND (Special Educational Needs and Disabilities). Five challenges: shadow AI usage, market-government asymmetry, insufficient workforce readiness, lack of standardized definitions, and gaps in human accountability.
- [Generativism: Toward a Learning Theory for the Age of Generative AI](https://arxiv.org/abs/2606.12441), Li & Zheng, June 2026 — proposes a learning theory for the GenAI age: epistemic partnership, distributed agency, generative literacy, and adaptive metacognition. Directly challenges the "ban or embrace" binary in education policy.
- [Creating and Evaluating K-12 GenAI Assessment Graders](https://arxiv.org/abs/2606.12422), Tian et al., June 2026 — LLM graders achieve substantial agreement with human raters in math/science but vary in ELA. Teachers and students accept AI narrative feedback but remain skeptical of numerical scores, suggesting hybrid models.

## Practical Examples
- Create a district AI guidance page with allowed uses, prohibited uses, disclosure norms, data privacy requirements, and parent-facing explanations.
- Run one bounded AI tutoring or feedback pilot with pre/post learning evidence, teacher logs, student reflection, and an incident record.
- Offer professional development where teachers redesign one assignment for AI-aware process, revision, and oral defense rather than only policing cheating.
- Use AI to translate family communications and draft individualized supports, with human review before sending.
- Require [[Human Review Checkpoints]] before AI-generated grades, disciplinary recommendations, special education decisions, placement recommendations, or parent communications.
- Maintain a procurement rubric: instructional fit, privacy, accessibility, evidence, bias testing, interoperability, cost, and exit plan.
- **Occupy the Designer role:** Before adopting any AI tool, document who controls what the system treats as true about each student. If the answer is "the vendor," require architectural changes: the student must be able to read, revise, and revoke the behavioral record the system keeps. Use the five empirical questions from Azimi (2606.12416) to test whether the architecture delivers.
- **Plan for shadow usage and workforce readiness:** The Fault Lines paper identifies that AI adoption in public-sector education often happens informally before formal policy catches up. Audit for shadow AI usage among staff; invest in workforce AI literacy before procurement.
- **Use Generativism as a pedagogical filter:** For any AI tool adoption, ask: does this promote epistemic partnership or passive consumption? Does it distribute agency or concentrate it? Does it build generative literacy or hide the AI's role? Does it develop adaptive metacognition or discourage reflection?

## Risks / Limits
- AI policy can become symbolic if teachers lack time, examples, and support.
- Vendor reports may highlight success stories without enough local evidence; districts still need their own pilots and outcome measures.
- Privacy and surveillance risks are especially high with minors.
- Overly restrictive rules can make responsible teachers hide useful experimentation; overly permissive rules can make students and teachers absorb the risk individually.
- AI tools should strengthen teacher agency, not turn educators into passive monitors of automated instruction.

### Curriculum as Code (2026-08-10)

**[Curriculum as Code: An AI-Assisted Architecture for Instructional Design in STEM Education](https://arxiv.org/abs/2608.07364)** (Henrique Mohallem Paiva, arXiv, 2026-08-07) — the most directly actionable AI-for-districts result in weeks:

- **The pattern:** curriculum treated as a version-controlled artifact — AI assists drafting, humans review diffs, every change is traceable, every version is recoverable. The architecture makes the AI the drafting layer and the PLC/teacher team the review layer ([[Human Review Checkpoints]]), with the audit trail built into the artifact rather than bolted on.
- **The evidence:** student ratings of the resulting curriculum **8.5–9.9/10** across STEM courses — strong signal for a first-wave deployment, with the usual caveat that early-adopter novelty effects are real.
- **Why it fits districts:** version control maps onto the curriculum-adoption cycle (adopt → train → implement → revise) better than any prior AI-curriculum pattern; the rollback story (revert to last approved version) is the governance feature school boards actually understand.
- **The procurement angle:** add "version-controlled, diff-reviewable curriculum artifacts" to the district rubric — it converts the AI-curriculum conversation from trust-me to show-me.

→ Source: arXiv 2608.07364 (2026-08-07)

## Configuration Records for Student-Facing AI (2026-09-21)

**[Understanding How Educators Configure GenAI Support for Open-Ended Learning](https://arxiv.org/abs/2609.21019)** gives districts a concrete procurement and pilot artifact: the **AI configuration record**. In interviews and design activities with 15 U.S. educators using K-12 career exploration as the test case, educators were not merely choosing prompts or content. They were deciding:

1. **Inference rules:** when does student behavior become a claim about the student?
2. **Persistence rules:** does that inferred learner information persist across sessions?
3. **Access rules:** who can see, edit, export, or act on that learner information?
4. **Recommendation rules:** how does the information steer future activities, examples, or opportunities?
5. **Contestation rules:** can students or teachers challenge a wrong inference before it shapes the pathway?

For districts, this is the governance layer that most vendor demos skip because, inconveniently, it is where the actual power lives. A career-exploration AI that quietly infers student interests and steers future options is making educational pathway decisions. That may be useful, but it must be visible.

**District move:** require a one-page configuration record for every student-facing AI tool before pilot launch. Attach it to the privacy review, curriculum review, and parent-facing explanation. If a vendor cannot describe inference, memory, access, recommendation, and contestation in plain language, the tool is not ready for students.

→ Source: arXiv 2609.21019; see [[Education]], [[Responsible Deployment]], [[Human Review Checkpoints]], [[00-Daily-Digests/2026-09-21]].

## Award Is Not Authorized Use (2026-09-30)

[Lavinda's study](https://arxiv.org/abs/2609.36304) of ten qualifying frontier-AI academic access programs and one university process trace distinguishes winning access from institutional permission to use it. Public terms often omitted duration, outcome measures, or liability assignment; the local university required review even for a free tool. This is a higher-education preprint, not an audit of K–12 districts. Its transferable *question* is concrete: when a district purchases or receives a free AI license, who clears data use and teaching purpose, who records first authorized use, and what happens when the approval ticket stalls?

Add a five-stage record to the existing configuration record: **offered → privacy/security and curriculum approved → first permitted use → supported teacher/student use → observed instructional outcome**. Record owner and timestamp at each stage. A vendor seat count or announced partnership measures only the first stage; it cannot establish learning gains. Work with [[Education]] on teacher-facing support and [[Adoption Readiness Checklist]] on time-to-clearance and stop authority. Do not put identifiable student data into an unapproved platform to speed a pilot.

### Teacher intent is an artifact, not a prompt (2026-10-12)

[A qualitative study of eight secondary computing teachers](https://arxiv.org/abs/2610.12834) used focus groups and think-aloud sessions with LessonBuilder. Teachers developed instructional intentions *while* creating and inspecting materials, delegated selectively to AI, and retained the judgment of classroom readiness. In computing, that meant checking whether programming tasks and guidance matched students' understanding and the intended learning goal. Eight teachers and one subject area cannot establish effectiveness in Texas K–12 classrooms; this is a workflow-design finding, not a learning-outcome trial.

**District pilot gate:** retain the teacher's target skill and intended misconception, an annotated first draft, the teacher's revisions and a classroom-readiness sign-off. Check standards alignment against the adopted TEKS and local scope and sequence separately; this study does not validate any particular TEKS alignment. Never put identifiable student work in an unapproved drafting tool. [[AI Writing Partners]] describes the parallel author-first pattern; [[Human Review Checkpoints]] supplies the sign-off boundary.

The [WIRED report on Indigenous-language keyboard support](https://www.wired.com/story/how-apple-puts-indigenous-languages-on-the-iphone-keyboard/) is **not an AI study**: it illustrates an upstream access condition. Community-led language representation, usable scripts and input methods must exist before a district can assume AI-based translation or literacy support works for a language. In bilingual/ESL procurement, test input, display and review with speakers and language experts instead of assuming English-language demo performance transfers.

### Search is a source-selection decision (2026-11-02)

[David Nield's WIRED guide](https://www.wired.com/story/when-you-should-and-shouldnt-use-ai-to-search-the-web/) distinguishes synthesis across plentiful sources from precise quotations, recent facts, and high-stakes answers. It cites research on retrieval and authority, but is a reported consumer guide rather than a district accuracy trial. For district curriculum or policy questions, use AI to *discover candidate sources*; a staff member must open the controlling TEKS text, adopted scope and sequence, or current district policy and check the exact citation and effective version before publishing. Record the source URL, retrieval date and human approver. An attractive AI answer with a citation is not evidence that the right source was retrieved. Keep student records out of unapproved search systems. This extends [[Education]] and [[Human Review Checkpoints]] without asserting that the guide validated any specific Texas standard.

### Instructional-design tooling is not instructional evidence (2026-11-12)

[Perspicacious](https://arxiv.org/abs/2611.13549) combines question generation and knowledge-component discovery for instructional designers. Its authors report a cost/time trade-off across 17 production runs and a formative, partly Wizard-of-Oz usability study with eight designers (mean SUS 78.8). This shows a potentially usable *authoring workflow*, not better student learning or correct alignment to Texas TEKS. A district pilot should map each generated question to the exact adopted TEKS student expectation and local scope and sequence, have a content expert inspect the answer key and cognitive demand, and retain the teacher's revision and approval. Do not use student records or unpublished secure assessment items in an unapproved platform. See [[AI Tutors]] and [[Human Review Checkpoints]].

### Shadow-tool adoption is a support problem, not just a prohibition (2026-11-24)

[Kelso and colleagues' educator/admin survey preprint](https://arxiv.org/abs/2611.28280) reports 375 educator and 21 administrator responses spanning K–12 and higher education. Educators named 1,373 app uses (494 unique apps); fewer than one in three reported awareness of institutional shadow-IT policy (30.3% K–12, 24.8% higher ed). These are survey reports, not an AI-only inventory, representative district prevalence estimate, or evidence of specific student-data breaches. Some educators reported continued use of tools they did not trust because alternatives were lacking.

**District implication:** offer an approved-tool path and a non-punitive way to disclose an unapproved tool, then review actual data flows, contracts, accessibility, instructional purpose and alternatives before use. Measure policy comprehension and time to an approved alternative separately from seat count or warnings. Start with a hypothetical tool and no student identifiers; do not collect live classroom app histories in an unapproved AI system. Connect [[Responsible Deployment]] and [[Education]]: a ban without a workable substitute can shift risk out of sight.

### Product-safety tabletop before a district AI pilot (2026-12-13)
In [WIRED's interview](https://www.wired.com/story/kernel-panic-jen-easterly-ai-encryption-security/), former CISA director Jen Easterly argues for product-safety obligations and rehearsed coordination across vendors and defenders. This is an interview expressing her assessment, not evidence that any school AI product has passed a security audit. For a **staff-only, no-student-data** tabletop, simulate an AI tool returning a convincing but altered image in a family communication: identify the approver, original artifact, security escalation contact, publication stop authority, correction channel, and vendor incident notification procedure. Require contract- and policy-specific review before a real pilot; do not upload identifiable student photos or records to an unapproved tool. This operationalizes [[Risk-Benefit Matrix]] and [[Human Review Checkpoints]] without claiming the exercise tests detection accuracy.

## Related Pages
- [[Education]]
- [[AI Tutors]]
- [[AI Tutor Evaluation Checklist]]
- [[Responsible Deployment]]
- [[Human Review Checkpoints]]
- [[Open Questions]]

## Tags
#ai-education #responsible-ai #practical-ai #governance
