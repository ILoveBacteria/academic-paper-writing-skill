---
name: academic-paper-master
description: Orchestrate academic paper writing and review across nine specialist skills.
version: 0.1.0
author: Moein, Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [academic-writing, paper-review, research, consistency]
    related_skills: [academic-title-writing, academic-abstract-writing, academic-keywords, academic-introduction-writing, academic-methodology-writing, academic-paper-body-writing, academic-results-writing, academic-conclusion-writing, academic-references-and-appendices]
---

# Academic Paper Master Skill

Use this workflow to write a research paper from supplied study materials or review an existing paper. It coordinates nine specialist skills and performs a cross-section audit; it does not replace expert judgment, verify unseen data, or authorize invented claims. Load each named specialist skill before its pass and apply its own checklist.

## When to Use

- Drafting a research paper from a proposal, protocol, dataset, results, and verified sources.
- Reviewing an existing manuscript for section quality, evidence, and internal consistency.
- Don't use this as a substitute for peer review requiring domain-specific experiments or primary-source verification.

## Inputs

Collect: mode (write/review); manuscript or study materials; research question/objectives; methods and dataset; results; target venue/style and constraints; verified references and supporting files; requested language and output files. For review, a manuscript alone is sufficient to begin, but unavailable evidence is marked unknown. For writing, stop at unsupported sections and list missing inputs rather than filling them in.

## Procedure

1. Establish scope and evidence. Locate/read the full source; record version, provenance, missing sections, and whether tables/figures/references were extractable. Build a claim ledger: question/objective, method, data, metric, result, interpretation, limitation, source location. Mark each as manuscript-supported, externally verified, or unknown.
2. Detect blockers. Ask for missing critical writing inputs (question, methods, results, sources, venue rules). In review mode, proceed with caveats; never infer unavailable facts. Keep a list of uncertainties and claims requiring author confirmation.
3. Run the nine specialist passes in dependency order, loading each skill and supplying its relevant manuscript passages plus the claim ledger:
   - Methodology: design, corpus/sample, tools, procedures, analysis, ethics where applicable, reproducibility and limitations. Output methods strengths, omissions, and claims not reproducible from text.
   - Results: metrics, tables/figures, accuracy, interpretation, uncertainty, and method-result coverage. Output evidence-backed findings and unsupported generalizations.
   - Paper body: argument type, section/paragraph coherence, terminology, voice, tense, grammar, figures and transitions. Output clarity/organization revisions.
   - Conclusion: objective answered, synthesized findings, negative results, limitations, implications, future work, and no novel unsupported claims.
   - Introduction: M1 importance, M2 relevant literature, M3 gap, M4 objective/contribution, M5 optional structure; check references and cautious gap claims.
   - Abstract: BPMRC (Background, Purpose, Method, Results, Conclusion), concise and faithful; check that its numbers and claims match the body.
   - Title: identify product, objective, method/characteristic, and context; check accuracy, scope, length, and abstract alignment.
   - Keywords: identify main topics, refine specificity/discoverability, remove unsupported terms, and defer to venue limits when known.
   - References/appendices: match citations to entries, check available metadata/DOIs/URLs and style, and ensure supplements are cited. State what was not verifiable.
   For each pass, save a distinct output containing skill name, input scope, criteria applied, evidence locations, findings, revisions, and unresolved items. In writing mode, honor dependency order but draft title/abstract after validated results; keywords follow topic/title stabilization.
4. Integrate, do not average. Deduplicate overlapping observations while retaining their originating skill. Prioritize factual contradictions and validity threats, then missing evidence/reproducibility, then structure/clarity/style. Distinguish observed defect from suggested improvement.
5. Run the consistency matrix: research question/objective ↔ method/design/data; method ↔ analyses reported; analyses ↔ results/tables; results ↔ discussion/claims; results and limitations ↔ conclusion; title/abstract/keywords ↔ actual scope and outcomes; every cited claim ↔ reference entry; appendix/artifact claims ↔ available files. Log each mismatch with both locations, severity, and a concrete repair that does not invent evidence.
6. Produce a structured report: scope/provenance; executive assessment; contributions; strengths; major and minor issues with evidence locations; methodology/results assessment; consistency matrix; nine skill-pass records; prioritized revision plan; limitations of this review. Keep separate individual skill outputs and the integrated report. For Persian, preserve RTL formatting consistently.
7. Verify deliverables: reopen every output, confirm all nine passes are present, ensure no unsupported numbers/references were added, and record exact paths. If an input or tool blocks a pass, mark it blocked instead of claiming completion.

## Output Record Template

- Skill and criteria:
- Input passages/materials:
- Evidence locations:
- Findings (strengths / issues):
- Recommended change:
- Missing or unverified information:

## Safety and Integrity Rules

- Never fabricate participants, datasets, procedures, findings, citations, bibliographic metadata, or venue requirements.
- Quote or paraphrase the manuscript faithfully; preserve denominators, units, metric definitions, and comparison conditions.
- Separate manuscript claims from independently verified facts. Do not label an artifact or URL verified unless actually accessed.
- A score is optional and must be explicitly labeled editorial, not a validated metric; explain criteria and avoid false precision.
- Absence in an extracted text is not proof of absence in the PDF; inspect the source when layout or figures matter.
- Do not silently rewrite scientific claims. Present proposed wording separately and qualify uncertainty.

## Verification

Completion requires nine recorded specialist passes, a filled consistency audit, explicit missing-input notes, a prioritized report, persistent distinct files, and a reopened-file check. Confirm every numerical claim against the manuscript's table/section and retain provenance for the manuscript used.
