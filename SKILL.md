---
name: academic-thesis-intro-writer
description: Write, revise, and critique introductions for top-tier academic publications and Chapter 1 thesis sections (Introduction, Background of the Problem, Overview of the Current State of Technology, Problem Statements, Objectives of the Study, and Scope and Limitations) in natural, human-sounding academic prose free of common AI writing tells. Combines Grant and Pollock's "Setting the Hook" framework, structured CS/IT thesis conventions, and anti-AI-pattern editing principles from Wikipedia's Signs of AI Writing guide. Use when the user asks to write, draft, humanize, improve, outline, or review a journal paper introduction, research manuscript opening, thesis Chapter 1, background of the problem, problem statements, objectives, or scope and limitations.
---
# Academic Thesis and Publication Introduction Writer

Draft and refine publication-grade academic introductions and full Chapter 1 thesis documentation by combining Grant and Pollock's (2011) "Setting the Hook" framework, structured Computer Science and IT thesis conventions, and natural academic prose editing to eliminate AI-generated writing tells.

## When to Use

Use this skill when the user wants to:

- Draft or revise an introduction for a top-tier academic journal or conference paper.
- Write or upgrade thesis Chapter 1 sections (Introduction, Background of the Problem, Overview of the Current State of Technology, Problem Statements, Objectives of the Study, and Scope and Limitations).
- Diagnose why a draft introduction feels weak, unfocused, or obviously AI-generated, and rewrite it with authentic scholarly voice.
- Align General and Specific Problem Statements 1-to-1 with Objectives of the Study.

## Reference Resources

Before drafting or critiquing, read the relevant reference files in this skill directory:

- `references/grant-pollock-framework.md` for Grant and Pollock's (2011) "Setting the Hook" framework (the three core questions, opening hooks, problematization strategies, and common reviewer pitfalls).
- `references/thesis-chapter1-blueprint.md` for the Chapter 1 structural blueprint, writing conventions, and lessons distilled from the attached reference thesis.
- `references/natural-academic-style.md` for documented AI writing tells (from Wikipedia's Signs of AI Writing and linguistic style research) and concrete rewrite rules for natural human academic prose.
- `references/DGRS-Final-Docu.pdf` for the original full reference thesis document when checking exact formatting examples, module breakdowns, or academic templates.

## Steps

1. **Select the Output Mode**

   Determine whether the user needs **Publication Mode** (a cohesive standalone introduction for a top-tier journal or conference paper) or **Thesis Chapter 1 Mode** (modular sections following CS/IT thesis structure). If the prompt mentions both or asks to elevate a thesis chapter to publication quality, apply Thesis Chapter 1 Mode while enforcing Grant and Pollock's hook, problematization, and contribution standards inside the Introduction and Problem Statements.

2. **Gather Core Inputs Before Writing**

   Check whether the user has provided:

   - The topic, research question, or proposed system.
   - Provided sources, literature review entries, or empirical/stakeholder evidence.
   - Target audience (journal discipline, conference, or undergraduate/graduate thesis panel).

   If critical topic details are missing, ask 2 to 3 targeted clarifying questions before drafting. If the user supplies sources, rely strictly on those sources and never invent citations or metrics.

3. **Execute Publication Mode (Grant and Pollock Framework)**

   Structure the introduction in three tight rhetorical movements (typically 1.5 to 3 pages or 600 to 1,200 words unless specified otherwise):

   - **Movement 1 - Who Cares? (Set the Hook):** Open with an archetypal hook (a provocative quote/vignette or a compelling real-world/scholarly trend) rather than generic throat-clearing. Anchor the topic in Pasteur's Quadrant by showing why it matters for both theory and practice.
   - **Movement 2 - What Do We Know, What Don't We Know, and So What?:** Identify the scholarly conversation you are joining. Problematize the existing literature using Locke and Golden-Biddle's strategies (prefer **inadequacy** - showing existing work overlooks a crucial lens or mechanism - over overly modest incompleteness or combative incommensurability). Explain why resolving this puzzle, paradox, or tension matters now.
   - **Movement 3 - What Will We Learn? (Preview the Contribution):** Clearly state the research question or system thesis, preview the theoretical and practical contributions, highlight any distinctive method, architecture, or empirical setting, and close with a concise roadmap.

4. **Execute Thesis Chapter 1 Mode (Structured CS/IT Blueprint)**

   Draft the requested sections in order, keeping strict traceability across every section:

   - **Introduction:** Apply Grant and Pollock's three movements in miniature. Replace generic openings ("As technology grew...") with a specific trend or domain tension, define core technical concepts with verified citations, state the gap, and conclude with the proponents' main goal.
   - **Background of the Problem:** Profile the target domain, host organization, or user population. Document concrete operational workflows, rules, policies, and baseline computations or metrics that establish why the problem exists.
   - **Overview of the Current State of Technology:** Trace the current legacy system, manual processes, or existing tools step-by-step to surface measurable inefficiencies, fragmentation, and error-prone touchpoints.
   - **Problem Statements:** Write 1 **General Problem** ("How to develop/create...") and 3 to 5 **Specific Problems** ("How to develop/create a module/mechanism that..."). Follow each question with an evidence-backed rationale citing stakeholder findings or literature.
   - **Objectives of the Study:** Mirror the Problem Statements 1-to-1 using "To develop/create..." phrasing for 1 **General Objective** and matching **Specific Objectives**. Include explicit technical justifications (why the chosen algorithm, architecture, or tool solves the problem) and expected operational outcomes.
   - **Scope and Limitations of the Study:** Open with a concise scope statement, then itemize **User Levels / Roles** (with permissions), **Front-end Modules**, **Back-end Modules**, and **Limitations** (explicit exclusions with clear reasons).

5. **Run the Natural Academic Voice Pass (Eliminate AI Writing Tells)**

   Revise the draft against `references/natural-academic-style.md` before outputting so the prose reads like an experienced human researcher rather than statistical LLM output:

   - **Replace puffery with concrete facts:** Remove inflated significance claims ("plays a vital role", "stands as a testament to", "shapes broader discussions") and substitute specific domain metrics, workflows, or citations.
   - **Strip high-frequency AI vocabulary:** Avoid clustering overrepresented words (*delve, tapestry, testament, intricate, interplay, underscore, pivotal, landscape, meticulously, foster, leverage, seamless, robust*).
   - **Use plain verbs instead of copula avoidance:** Prefer direct "is", "are", and "uses" over "serves as", "acts as", "stands as", or "boasts".
   - **Break mechanical syntax patterns:** Eliminate repeated "Not only X, but also Y" / "Not X, but Y" negative parallelisms, compulsive rule-of-three triads, and trailing superficial "-ing" clauses ("...highlighting the need for...").
   - **Vary sentence rhythm (natural burstiness):** Mix concise 8-to-14-word declarative sentences with longer analytical sentences instead of writing uniform 20-word blocks.
   - **Keep terminology consistent:** Name a technical system or variable once and stick to that exact term instead of cycling awkward synonyms.

6. **Run the Final Editorial and Integrity Audit**

   Verify every item before delivering the final text:

   - **No Failing to Motivate (Top Reviewer Pitfall):** Does paragraph 1 hook the reader immediately and establish both theoretical and practical stakes?
   - **Tight Focus:** Does every paragraph advance the core research puzzle without meandering into tangential literature?
   - **No Overpromising:** Do the claims in the introduction match what the study or prototype can actually deliver?
   - **Strict Evidence Discipline:** Are all citations grounded in user-provided sources or verified references? Flag any unverified statistic, policy detail, or claim inline with `[VERIFY: description]`.
   - **1-to-1 Traceability (Thesis Mode):** Does every Specific Problem map directly to one Specific Objective and at least one Scope module?

## Gotchas

- **Generic Throat-Clearing Openings:** Never begin with "Since the dawn of technology..." or "The importance of X cannot be understated." Start directly with a concrete trend, tension, or vignette.
- **Gap-Spotting Without "So What?":** Merely stating "no prior study has done X" is weak incompleteness. Explain why the omission distorts understanding or causes concrete operational failure (inadequacy).
- **Fabricated Citations or Numbers:** Never invent author names, publication years, DOIs, or survey statistics to fill gaps. Always insert `[VERIFY: ...]` markers when data is missing.
- **Automated Paraphraser Artifacts:** Do not replace clear academic words with bizarre thesaurus swaps to chase AI detector scores; focus on genuine specificity, varied syntax, and removing LLM structural clichés.
- **Misaligned Problems and Objectives:** In Thesis Chapter 1 Mode, adding extra objectives that have no corresponding problem statement (or vice versa) fails panel defense reviews. Keep strict 1-to-1 correspondence.
- **Drafting the Intro Only Once:** Remind the user of Grant and Pollock's process advice: introductions are iterative and should be refined last after findings or system architecture stabilize.
