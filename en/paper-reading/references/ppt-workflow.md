# From an original paper to slides suitable for discussion

Use only for close-reading slides or advisor presentations. Help an audience that has not read the paper understand the research question, methods, and evidence, so they can discuss contributions and limits. Complete these requirements before delivery without relying on the user to identify omissions slide by slide. Let the paper and known presentation duration determine slide count, figure count, and section order; do not reuse a fixed template from one example.

## 1. Establish materials, audience, and scope

First read task requirements, the original paper and supplements, existing outputs, and handoff notes in the specified directory. An existing deck is an output to review, not an authoritative source for paper facts. A new session must not depend on memory of an old chat. Establish the version read, concepts familiar to the audience, presentation purpose, and known duration. Continue with reasonable assumptions when missing details do not prevent progress; do not repeatedly seek confirmation for routine steps.

For a whole-paper presentation, first read the abstract, introduction, methods, results, discussion, and relevant supplements to understand the task and evidence before selecting main presentation material. For a local revision, preserve scope and check affected similar slides and surrounding transitions.

## 2. Build source and evidence notes before selecting figures

Use notes for verification and organization, not as text to copy directly into slides. Compact notes or structured records are sufficient; the workflow does not require many extra files.

### Paper identity and terminology

- Keep the complete original title and a faithful English translation when needed. Check core nouns, modifier relationships, and scope. Label shortened titles as short forms; do not replace the title with an interpretive slogan or omit core concepts such as “foundation model” or “virtual.” Separate literal translation from explanation. English originals need no duplicate translation.
- Verify the paper version, first public release, date of the version read, journal or conference, and publication status. Do not present a preprint as a journal publication.
- Introduce major authors whose roles help explain the work, usually first or co-first authors and principal corresponding or responsible authors. Select by contribution rather than listing everyone's biography. Verify positions or roles, affiliations, relevant research areas, and contributions separately; affiliation is not a job title. Consult official personal or institutional pages when necessary and record the verification date. Distinguish current positions from roles at publication; state when a role cannot be confirmed. Put key facts on visible slides, with links for verification.
- Keep a consistent terminology mapping: original term, English wording, its specific role in the paper, source, and first explanation. Preserve the authors' task categories. Add a separate scope explanation when clarifying what an evaluation can establish instead of silently renaming the task.

### Inventory figures and tables throughout the paper

A complete close-reading presentation should inventory all main-text and supplementary figures and tables, including continuation pages. Save retrievable original images or screenshots of research-bearing figures and tables in a dedicated subdirectory. Retain numbers, captions, table notes, page numbers, and continuation pages. Save crops for the main presentation separately and keep the complete originals. State actual coverage if materials are missing.

For each figure or table, record:

1. The research question it answers and the conclusion the authors draw from it.
2. Subjects, data scope, experimental conditions, comparisons, metrics, and necessary uncertainty.
3. Axes, legends, colors, symbols, groups, abbreviations, and labels needed to read it.
4. The most important observation, counterexample, or heterogeneity, and the scope of conclusions it supports.
5. Whether it belongs in the main presentation, a discussion appendix, or only the figure archive, and why.

Figure count is not coverage. Check that every core claim has evidence and that important evidence types and limits are represented. Select representative examples from repeated figures; additional figures must add a conclusion, scope, counterexample, or prerequisite for understanding. Split complex multipanel figures by argument and retain panel labels. Cropping must not hide counterexamples, comparisons, or qualifications that change the conclusion. A complete inventory does not mean putting everything in the deck.

## 3. Establish the argument order before layout

Internally identify each slide's specific takeaway, evidence, prerequisites, and relation to neighboring slides. This is a way of thinking, not a four-column template for the audience.

A natural sequence can be adapted from: paper identity → principal authors → key title concepts → concrete task → needs, prior research, and gaps from the introduction → objectives → data and methods → experimental design and results → contributions, limitations, and discussion. Move concept explanations if presenting the task first is easier to understand. Do not mechanically copy this order or follow figure numbers slide by slide.

- The cover includes the title, a reliable English translation when needed, and important bibliographic details. “Paper reading and advisor discussion” cannot replace them.
- Explaining the title should lead to the concrete task: what is studied, what problem is addressed, what the method produces, and how it is used. Avoid a dictionary page detached from the task.
- Reconstruct the introduction's relationships among needs, significance, existing capabilities, specific gaps, and the paper's response. Do not invent background from general knowledge or open with a slogan about the method's contributions in place of defining the problem.
- Explain data, event or sample organization, input representations, construction or training, readout, and use in dependency order. Do not introduce an output's metrics before the audience knows what the output is.
- Keep each experimental branch's question, setup, results, and interpretation together. Define baselines before showing their scores. Prediction ablations and attribution usually follow prediction results before moving to retrieval or another task; actual argument relationships determine the order.
- Check dependencies between neighboring slides. Move definitions earlier or add a minimal explanation when the next slide needs an unfamiliar concept. Bring an experiment's setup and results together when separated. Merge slides answering the same question with repeated evidence. Move material outside the main argument into the appendix when useful for discussion, and delete slides with no useful role. Once the order works, use brief transitions to state actual connections.

## 4. Present takeaways and evidence, with prerequisites for reading figures

A title is the audience's entry into the explanation. First state in one complete, natural sentence what the slide does, compares, or finds; then condense without losing relationships or qualifications. A result slide gives an evidence-supported conclusion in its title or opening sentence. Background, definition, method, and evaluation-setup slides explain the actual question or operation rather than forcing an abstract conclusion. A question title may guide attention, but the slide must answer it substantively.

### Titles must make sense before the explanation

Using what the audience has already heard, state the necessary subjects, actions, and relationships. Avoid compressing a complete meaning into a chain of abstract nouns or using generic verbs such as “present,” “support,” or “depend on” to omit the actual operation. These words are not banned: check whether readers can say who does what, which two things are compared, and what scope the conclusion covers. Prefer a slightly longer title over removing these relationships for a single line or academic tone.

Technical terms belong in titles only when the audience already understands them or the slide itself explains the concept. At first introduction, bridge through the term's concrete function without stacking other unexplained terms. For example, “Patient retrieval uses rule-defined cohort membership as reference answers” can become “Retrieval results are evaluated by matching diagnosis and medication criteria.” “Freeze patient representations and probe prognostic information with task heads” can become “Keep APOLLO unchanged and train downstream models to predict patient outcomes.” These illustrate expression principles, not titles to copy into presentations on other papers.

Plain language must preserve facts and evidence strength: freezing applies to model parameters, not to patient states remaining unchanged forever; method settings are not demonstrated performance advantages; population attribution is not a finding about every patient or disease causation. A neighboring subtitle may carry key qualifications, but the main title itself must not mislead. Do not freely rewrite complete paper titles and faithful translations as if they were ordinary content-slide headings.

Match claims to evidence: case observations remain case evidence, and two-dimensional visualizations show qualitative relationships. Verify the relevant statistical scope for “most,” “all,” “average,” and “significant.” Do not turn associations into causal claims or clinical decision benefits. Present the authors' conclusions faithfully before separately labeling your evidence assessment; do not replace their argument with your evaluation.

Explain at least the following for figures:

- What points, lines, bars, colors, and groups represent; axes, units, positive and negative directions, error bars, and statistical symbols.
- The actual inputs, processing, and comparison conditions of every principal method and baseline in the legend. For example, explain which record “last progress note” selects, how it is represented, and how it differs from using the full history; expanding or translating the name is insufficient.
- How tasks and metrics connect: prediction start, observation window, outcome, reference labels, scoring unit, and aggregation scope. Follow the paper's metric definitions. If a formula is unspecified, retain the metric name and known explanation instead of supplying a conventional definition.
- Necessary meanings of clinical cases, diseases, drugs, and specialized symbols, adapted to the audience. Expanding an abbreviation is not a complete explanation.

Check whether every displayed key term and fact can be explained from this slide, prior slides, or a precisely referenced terminology appendix. Prerequisites essential to the current conclusion must appear on this slide or earlier, not only in speaker notes or external links. Detailed terms in dense cases can go in an appendix with clear references. If details do not participate in the argument, use a suitable crop to reduce irrelevant labels while retaining access to the original. Do not repeat already explained concepts on every slide.

Give principal values with their subjects, timing, sample definitions, comparators, and necessary intervals. If captions, methods, and tables differ, check filtering, populations, endpoints, versions, and units first. Retain unresolved discrepancies honestly, do not mix denominators, and do not infer that an experiment was absent from missing information alone. Distinguish external queries, external test sets, and independent healthcare-system validation by their actual scope.

## 5. Give the main presentation, appendix, and internal materials distinct roles

- **Main presentation:** Retain what is needed to establish the problem, understand the method, and judge core results and limits. Separate author contributions, future directions, and reviewer discussion. For advisor discussions, offer concrete research questions supported by sources when appropriate.
- **Discussion appendix:** Provide additional evidence, parameters, complete comparisons, or detailed terminology with clear access points. It is not a dumping ground for unselected content.
- **Internal notes / figure archive:** Keep source locations, coverage records, discrepancies, and verification history. Slides must not contain production labels such as “purpose of this slide,” “connection to the previous slide,” or “why this figure is retained.” Content and ordering provide natural transitions. Sources and necessary qualifications belong to the finished result; do not delete them while removing process narration.
- Put key facts and limits in visible content. Speaker notes cannot compensate for missing slide information, though they may add oral elaboration, detailed sources, and further explanation.

## 6. Complete three content checks, then verify the final file

For a complete presentation, perform these checks before delivery rather than handing the user a checklist to complete. Fix the source and output when issues are found, then recheck affected slides.

### Fidelity and importance

Check title translations, bibliographic details and author roles, task categories, key numbers, claim strength, contributions, and limitations. Core information must have sources. Preserve necessary conditions and negative or heterogeneous evidence. Do not present author aspirations as results or your judgments as author conclusions. Match major claims to the full figure inventory without unjustified omissions of important evidence types.

### Self-contained figures

Read each figure as an audience member unfamiliar with the paper. Identify principal comparisons, every visual encoding, and metric meanings, and explain why the figure supports the slide title. Supply prerequisites or change the selected image when a baseline name, color, abbreviation, unit, or label cannot be explained. If the figure does not support the title, narrow the conclusion or change the evidence rather than merely adding a caption.

### Whole-presentation logic and selection

First read only the titles in slide order, without body text or notes. Check whether prior knowledge established in the deck is enough to understand each slide's subject. Then add opening sentences and check for a continuous argument. If a title requires a long explanation, write the most direct sentence from that explanation and refine it into the title. Do not leave a difficult title unchanged while adding dictionary definitions to the body. Do not repeat every definition just to make a title independent of prior slides.

Next read the body text for prerequisites at each transition, repetition, abrupt shifts, and undefined concepts. Make actual decisions to retain, merge, move, move to the appendix, or delete questionable slides rather than only smoothing their wording. Keep internal review and production narration out of the body.

Finally, render every slide as required by the authoring tool and check readability, figure clarity, occlusion, overflow, page numbers, and appendix references. Verify file integrity. Visual checks do not replace content checks; state honestly when the deck was not played in native PowerPoint. Retain editable sources and a brief handoff identifying the current deliverable, version, evidence directory, and unresolved source discrepancies for later sessions. The audience should not need the handoff file to understand the deck.
