[简体中文](README.md) | **English**

## Install with one message

Copy this message into Codex to ask it to install the English edition of reader-first-writing:

```text
Use $skill-installer to install en/reader-first-writing from the GitHub repository iceshade000/task-alignment.
```

Want all six? Copy this message:

```text
Use $skill-installer to install these six English skills from the GitHub repository iceshade000/task-alignment: en/task-alignment, en/reader-first-writing, en/paper-reading, en/innovation-discovery, en/manuscript-review, and en/briefing-ppt. Skip any that are already installed.
```

After installation, use them in your next message. Choose either the English or Chinese edition of each skill; see the [Chinese README](README.md) for Chinese installation instructions.

## Which skill should I use?

| Skill | What it helps you do |
| --- | --- |
| [task-alignment](en/task-alignment/SKILL.md) | Have Codex confirm what you want and what it should produce before starting, and keep agreed requirements when revising a plan. |
| [reader-first-writing](en/reader-first-writing/SKILL.md) | Make answers and articles clear and direct, cut empty wording, and explain unfamiliar terms. |
| [paper-reading](en/paper-reading/SKILL.md) | Understand what a paper investigates, how its methods work, and what its experiments show. Includes English translations of non-English passages when needed. |
| [innovation-discovery](en/innovation-discovery/SKILL.md) | Find product or research ideas worth pursuing, explain how they differ from existing approaches, and decide how to test them. |
| [manuscript-review](en/manuscript-review/SKILL.md) | Assess a manuscript's strengths and problems, write comments grounded in the paper, and check whether revisions address the concerns. |
| [briefing-ppt](en/briefing-ppt/SKILL.md) | Build briefing slides around what the audience needs to understand, with clear conclusions, evidence, and visuals for progress updates, research plans, and proposals. |

## Usage examples

After installation, send any of these messages to Codex with your task or materials:

```text
Use $task-alignment to confirm you understand what I need, then agree with me on what to produce and the steps to get there.
```

```text
Use $reader-first-writing to revise the following text so someone who was not part of our discussion can understand it.
```

```text
Use $paper-reading to help me understand this paper: what problem the authors address, what methods they use, and what their experiments show.
```

```text
Use $innovation-discovery to suggest a few new directions worth pursuing based on these needs and existing work. Explain their benefits and how to test them.
```

```text
Use $manuscript-review to assess this manuscript, explain its main contributions and concerns with evidence, and draft comments for the authors to address.
```

```text
Use $briefing-ppt to create briefing slides from these materials. Explain the goals, existing results, and next steps so an audience outside the project can follow.
```

## Update installed skills

When you want an update, send this message to Codex:

```text
Check the en directory in the GitHub repository iceshade000/task-alignment and update the skills I previously installed from it to their latest versions. Compare local differences first; preserve my custom changes and report conflicts rather than overwriting them.
```

## Update history

### 2026-12-06 · Added briefing-ppt for briefing presentations

Added a skill for executive briefings, project updates, research plans, and proposals. It organizes material, slide-by-slide arguments, and visuals around the judgments the audience needs to make, with worked examples of common problems. Published the main skill, invocation metadata, and examples in both languages, and expanded the installation prompt to all six skills. Continue using paper-reading for close reading of a single paper.

### 2026-12-05 · Improved the other four skills with concrete working methods

- reader-first-writing: clarified content selection, first-use terminology explanations, and treatment of necessary limitations.
- paper-reading: added organization and repair methods, with slide ordering based on prerequisites.
- innovation-discovery: added candidate generation from gaps and ways to narrow claims using evidence and implementation conditions.
- manuscript-review: mapped defects, reporting omissions, insufficient evidence, and open questions to appropriate review requests.

Updated both editions while preserving factual, confidentiality, authorization, and scope boundaries.

### 2026-12-05 · Improved task-alignment: select an execution route by task state

Added opening routes for direct questions, local edits, approved stages, and new complex projects, clarifying when to act and when to confirm. Consolidated authorization reminders and made verification actionable: identify the uncertainty, select a check, then proceed or revise based on its result. Preserved staged confirmations and plan-continuity requirements in both editions.

### 2026-12-05 · Updated paper-reading: a dedicated paper presentation workflow

Added a workflow from original sources and figures to a complete presentation: establish argument order, explain figure terminology, baselines, and metrics, then check fidelity, figure explanations, and continuity. Slides and HTML retain separate structures suited to their uses. Updated both language editions, invocation prompts, and supporting check cases.

### 2026-12-02 · Added manuscript-review and updated reader-first-writing

Added a peer-review skill: assess strengths and concerns, draft for the intended audience, then independently check content selection. Includes source notes and examples. Reading-background and Word-font preferences from the original are retained and can be adapted by users. Updated reader-first-writing with distinct section roles, paragraph focus, and document-wide deduplication. Published both language editions and added the new skill to the all-five installation prompt.

### 2026-11-29 · Updated reader-first-writing: shorter main guidance with purpose-specific references

Reorganized the main skill into establishing the deliverable, obtaining content, and organizing before condensing, merging repeated reminders. Added “Source-grounded writing” and “Summaries and plans” for source checks, output attribution, and realistic stage planning, read only when relevant. Updated the main skill and references in both languages.

### 2026-11-29 · Updated reader-first-writing

Consolidated related rules under “Write substantive content before condensing it”: extract concrete answers from the material and check each claim for actual substance. Added checks on who produced the work and its completion status, so received materials or assigned tasks are not reported as completed work. Updated both language editions.

### 2026-11-27 · Updated task-alignment

Added guidance for preserving and restructuring existing plans: extract confirmed functions and relationships, map them to responsibilities in the new structure, and check both directions before delivery to retain key behaviors, dependencies, and feedback. Preserve existing authorization without item-by-item approvals. Updated both editions, descriptions, and invocation prompts.

### 2026-11-26 · Updated reader-first-writing: answer with established judgments

Present established judgments and approaches directly while preserving genuine unknowns and untested effects. Check generic wording for missing specifics, restore concrete content and relationships, and revise recurring problems at paragraph level. Updated both language editions.

### 2026-11-26 · Updated reader-first-writing: make overcompressed wording concrete

Added guidance for abstract phrases, internal shorthand, and awkward combinations: restore omitted actions, objects, and necessary conditions; clarify before shortening; and preserve the original meaning. Updated first-mention terminology guidance and delivery checks in both language editions.

### 2026-11-26 · Updated reader-first-writing

Added guidance on matching headings to genre: use informative topic or conclusion headings in formal documents, avoid spoken transitions and vague noun clusters, adapt to tutorials and Q&A, and check the full heading hierarchy against the text. Updated both language editions and delivery checks.

### 2026-11-24 · Updated reader-first-writing

Added guidance on framing key questions as testable changes: distinguish tasks, problems, and methods; specify the performance to improve and criteria for judging it; clarify outcomes for each main line of work. Updated the delivery review check and both language editions.

### 2026-11-20 · Updated reader-first-writing and innovation-discovery

- reader-first-writing: State the audience's most important benefit directly in the summary, organize supporting material around reader questions, and retain necessary conditions and evidence.
- innovation-discovery: Assess multiple output-quality dimensions, ground evaluation procedures in prior research, and refine design and validation together. Strengthened core-value expression and revision of recurring problems.

Updated both language editions.

### 2026-11-19 · Updated reader-first-writing

> Author's note: If it doesn't work on GPT6.2 Astra, switch back to GPT6. 6.2 is too stubborn—it just won't follow the skill.

- Added paragraph guidance: state the important point early, explain relationships between facts, and measure information by understanding gained.
- Preserve source arguments rather than inventing motives or causes after compression.
- Align complex material by dependencies in understanding; when one problematic sentence is identified, check and repair the same pattern throughout the authorized scope. Updated both language editions.

### 2026-11-19 · Updated innovation-discovery

- Start from domain consensus and audience needs, define valuable final outputs, then compare existing approaches and project assets to locate important gaps.
- Actively compare alternatives and converge on a few coherent capabilities and selling points, linked to concrete design, strong comparisons, and testable outcomes.
- Added audience-focused selling-point guidance and independent revision checks. Updated both editions and invocation prompts; removed the old discussion case no longer included in the source skill.

### 2026-11-18 · Updated innovation-discovery

Added domain foundations: establish goals, consensus, objects of study, relationships, and evaluation criteria before locating important gaps. Distinguish the domain task from the proposed system, avoiding premature constraints from existing assets or anticipated solutions. Updated both skill editions and invocation prompts.

### 2026-11-19 · Added innovation-discovery

Map key entities and information flows to find innovation opportunities in concrete gaps in understanding, processing, action, and feedback. Useful for finding differentiation, moving beyond similar proposals, or resolving repeated revisions without progress. Both editions include a full discussion case.

[English skill](en/innovation-discovery/SKILL.md) · [中文版 skill](zh-CN/innovation-discovery/SKILL.md)

### 2026-11-17 · Updated reader-first-writing

Require explanations of technical terms and abbreviations at first mention, including their meaning, purpose, and relevance; spelling out an abbreviation alone is insufficient. Use natural, concrete language and avoid invented terms, awkward combinations, and labels readers must guess at. Updated both language editions.

### 2026-11-15 · Updated paper-reading

- Keep excerpts and translations in source-checking notes while allowing coherent paraphrases in the final reading document; add reviewer assessments when requested.
- Explain construction, training roles, and experimental evidence in greater detail, including test data, reference answers, comparisons, scoring, and result conditions.
- Added guidance for multi-paper overviews, individual close readings, and focused comparisons, plus public-resource and delivery checks.

Updated both skill editions and invocation prompts. The English edition defaults to English and translates non-English originals into English only when needed.

### 2026-11-14 · Added paper-reading

Close-read papers through original excerpts and summaries of the authors' reasoning across five parts: task value, field status and objectives, methodological outputs, training, and experimental validation. Keep the authors' argument distinct from the reviewer's assessment.

Available in both languages: the Chinese edition includes Chinese translations; the English edition uses English and translates only non-English passages into English.

[English skill](en/paper-reading/SKILL.md) · [中文版 skill](zh-CN/paper-reading/SKILL.md)

### 2026-11-13 · Updated reader-first-writing

- Reorganize for the final audience, separate discussion history from the deliverable, and preserve the starting point and premises new readers need.
- Limit unsolicited advice. Identify opinions, inferences, and recommendations before elaborating; when removing advice, remove its substance.
- Reassess the whole structure when content is disorganized. Preserve necessary operations and dependencies when shortening, and clear outdated statements throughout after corrections.

Updated both language editions.

### 2026-11-13 · Updated reader-first-writing

- Distinguish source facts from the author's recommendations. Preserve the original conditions, scope, and strength of requirements; do not replace facts readers need with advice.
- Select information before explaining it. Remove irrelevant details instead of continually expanding the background to explain unnecessary material.
- Keep numbers, parameters, and examples relevant to the current question, with a clear subject, measurement basis, and purpose. Do not fill gaps with values from another subject.

Updated both language editions and the corresponding review checks.

### 2026-11-13 · Updated reader-first-writing

Strengthened direct expression: state the subject, scope, conditions, and actions directly; correct misunderstandings only when readers explicitly raise them, reducing defensive wording aimed at imagined misunderstandings. Updated both language editions.

### 2026-11-12 · Added reader-first-writing

Organizes writing around what readers ask and already know, reducing logical gaps, repetition, and mismatched evidence to make answers and articles easier to understand. Use it independently or alongside task-alignment.

[English skill](en/reader-first-writing/SKILL.md) · [中文版 skill](zh-CN/reader-first-writing/SKILL.md)

<details>
<summary>View the reader-first-writing English screenshot</summary>

<sub>The image below is a screenshot of the original SKILL.md.</sub>

![reader-first-writing English screenshot](reader-first-writing-en.png)

</details>

---

## task-alignment

**An all-in-one solution for GPT misunderstanding you, sounding unnatural, writing defensively, reinventing the wheel, and more.**

Other skills I found online made no difference whether GPT read them or not. But an ancient prompt for task alignment and planning from my private collection turned out to work surprisingly well. My guess is that focusing on understanding what the user is saying leaves it no context to wander off on its own. Give it a try.

<details>
<summary>View the task-alignment English screenshot</summary>

<sub>The image below is a screenshot of the original SKILL.md.</sub>

![English](en.png)

</details>
