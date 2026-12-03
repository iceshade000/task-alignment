# Sources and selection decisions

Search and reading date: December 2, 2026. These public skills informed the design; they are not scholarly evidence for statistical conclusions. The main file was independently written for this task, without copying external scripts or entire rule sets. Remote content may change.

## neuromechanist research-skills

- [Entry point](https://github.com/neuromechanist/research-skills/blob/main/plugins/manuscript/skills/paper-review/SKILL.md)
- [Review principles](https://github.com/neuromechanist/research-skills/blob/main/plugins/manuscript/skills/paper-review/references/review-principles.md)
- [Review procedure](https://github.com/neuromechanist/research-skills/blob/main/plugins/manuscript/skills/paper-review/references/review-procedure.md)

Ideas retained: check whether methods address the research question, include genuine strengths in the overall assessment, prioritize by impact, and make criticism locatable and actionable.

Not adopted: default independent agents, stopping when plugins are absent, and statistical or graphical thresholds applied without distinguishing study conditions. Distribution architecture is not scientific judgment; simplified rules may require separate verification of their methodological basis.

## K-Dense scientific-agent-skills

- [peer-review](https://github.com/K-Dense-AI/scientific-agent-skills/blob/main/skills/peer-review/SKILL.md), read with version marker 2.4.

Ideas retained: distinguish reporting completeness from research quality, match major claims with evidence, make requests proportionate to claims, and do not call unexecuted analyses reproduction.

Not adopted: mandatory JSON intake forms, multiple automated audit scripts, and fixed tool dependencies. Preserve basic confidentiality and human responsibility boundaries without mistaking workflow status for academic evaluation.

## DELONG-L Academic-Paper-Skills

- [paper-review](https://github.com/DELONG-L/Academic-Paper-Skills/blob/main/paper-review/SKILL.md)

This skill explicitly targets author self-review, responses, and revision, rather than formal invited peer review. Ideas retained include distinguishing observed defects from questions needing clarification, limiting revision scope, and checking actual changes rather than promises. Its author-response workflow was not applied to reviewer deliverables.

## Originating user feedback

Across multiple review discussions, the user requested balanced assessment, necessary background first, precise identification of added contributions, distinctions between facts and inferences, and removal of defensive digressions. Applicable requirements were integrated into the main file; the cases below support maintenance checks.

## Parts of reader-first-writing applicable to review

On December 2, 2026, the local reader-first-writing/SKILL.md and references/source-grounded-writing.md were specifically discussed with Claude and tested in the explanatory materials and formal comments for the paper being reviewed.

Relevant writing principles were integrated into drafting, independent content-selection review, and final checks in the main file.

Preserve review boundaries: plain-language explanations must not invent undescribed procedures; assessments of value must stay within evidence; overviews and detailed discussion may repeat where necessary. A comment may span multiple paragraphs without fixed paragraph counts. Handle terminology and English according to the audience rather than translating word for word. Selectively check sources when edits affect facts, subjects, conditions, or conclusion strength; do not expand wording edits into a full reread each time. Unrelated narrative, tutorial, and work-planning branches were not adopted.

## Test cases for independent content-selection review

Use these when maintaining the skill or correcting execution. Judge contextually rather than turning example sentences into forbidden templates. Before calling a passage a digression, ask whether the authors use that analysis to support the disputed claim and whether removing the explanation would impair understanding. Two analyses appearing together does not automatically require explaining their differences.

| Situation | Expected treatment and reason |
| --- | --- |
| Authors use LASSO only to analyze selection stability and do not claim it validates Cox screening. The formal comment already notes that Cox screening was excluded from validation, then adds that LASSO retained 15 and 2 variables under two parameter settings and cannot substitute for validation. | Delete the digression: variable-count changes do not directly support the judgment that validation does not match the procedure, and the main issue remains complete without them. If the explanatory document needs the supplementary analysis, describe it objectively in the results section. |
| Authors explicitly claim LASSO validates the main-text Cox screening procedure and use this to support the central conclusion. | Retain assessment of that actual claim and explain what each analysis tests. The previous case does not justify deleting all LASSO discussion. |
| Explain why a patient followed for eight months cannot be treated as recurrence-free at twelve months. | Retain: this is necessary to understand censoring and evaluation data, not a defense against an imagined objection. |
| Authors claim two risk groups are equivalent but report wide intervals. | Retain the intervals and assessment of the claim. Do not delete substantive criticism merely because it says equivalence cannot be established. |
| A source note ends by saying the authors need not explain shared patients, after that suspicion has been resolved. | Delete that sentence; retain the verification history internally if needed. Appendices should keep sources and their relevance to current judgments. |
| The opening summarizes a validation issue and the body explains its effect on performance estimates. | Retain explanation at different levels. Merge only repetition at the same level rather than aiming for a shorter review. |
| A formula lacks a parameter needed to calculate a probability. | Identify the parameter and blocked calculation. Retain necessary recalculation requests without escalating this to the entire study being irreproducible. |
| Data collection is broadly reasonable, but one exclusion rule is unreported. | Acknowledge the design and separately request clarification of that rule; do not generalize a local reporting omission to the whole design. |
| A test is not significant. | Assess the effect, interval, and research objective together rather than treating nonsignificance alone as grounds for rejection. |
| The user requests only one reference-wording correction. | Edit it and directly related wording; do not reopen the whole review, rewrite every file, or add approvals. |

Apply the same judgment to explanations for the reader's background: clinical examinations first produce images, clinicians interpret or measure features, and modeling follows; preserve the pairing of two examinations from the same patient. Explain only when needed, rather than applying these clinical examples to every paper.
