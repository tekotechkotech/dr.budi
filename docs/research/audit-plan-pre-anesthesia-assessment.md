# Doctor Budi — Audit Plan: Pre-anesthesia Assessment (Modules 0–6)

> Plan version: 0.1  
> Created: 30 November 2026  
> Related registry: [Source Registry — Pre-anesthesia Assessment](./source-registry-pre-anesthesia-assessment.md)  
> Scope: Existing seven-module learning path for adult elective-procedure educational cases  
> Status: Audit plan only. No module is marked clinically verified by this document.

## 1. Objective

Review every medically meaningful teaching claim, example, case, answer key, and safety instruction in Modules 0–6. Establish whether each claim is supported by an identifiable, relevant, sufficiently current source and whether its wording accurately reflects that source and the intended learner scope.

The audit is intended to improve traceability and reduce unsupported or outdated content. It does not certify the material as a clinical protocol or replace clinical governance.

## 2. Audit principles

- **Claim-level traceability:** cite the source next to the relevant material and record the exact supporting chapter/section/page or guideline section.
- **No invented references:** never infer page numbers, quotations, editions, authors, or support that has not been checked in the actual source.
- **Right source for the claim:** use Indonesian regulations and national guidance for local requirements; current professional standards/guidelines for recommendations; textbooks for foundational explanations; and peer-reviewed evidence for disputed or evolving claims.
- **Context matters:** record population, setting, procedure type, urgency, and exclusions. Do not generalize adult elective guidance to pediatric, obstetric, emergency, or highly specialized care.
- **Disagreement is visible:** retain conflicting recommendations with dates and contexts; do not silently harmonize them.
- **Safety-first:** prioritize claims that could change patient assessment, testing, escalation, communication, or clinical action.
- **Educational boundary:** describe what a student should recognize, prepare, communicate, and discuss with a supervisor. Do not instruct a student to independently clear a patient or make final anesthetic decisions.

## 3. Priority levels

| Priority | What it covers | Required handling |
|---|---|---|
| P0 — Safety-critical | Red flags, escalation, urgent deterioration, medication/allergy risks, airway/respiratory/cardiovascular concerns, coagulation/bleeding, fasting/aspiration-related claims, thresholds that could trigger action | Audit first. Require direct source support and careful context. Flag unsupported or ambiguous statements; do not publish pending resolution. |
| P1 — Core clinical | Assessment components, history, physical examination, ASA-PS, indications for investigations/consultation, handover | Verify against authoritative sources and record precise section/page. |
| P2 — Educational | Learning objectives, sequencing, definitions, explanatory framing, formative questions | Verify accuracy and ensure questions/answers match the taught material. |
| P3 — Editorial | Wording, consistency, formatting, terminology, links | Correct after substantive claims are stable. |

## 4. Module-by-module audit scope

| Module | Sections to audit | Key source families | Priority focus |
|---|---|---|---|
| 0 — Introduction | Purpose and workflow of pre-anesthesia assessment; records, history, examination, investigations, planning/documentation; distinction between pre-anesthesia assessment and pre-induction reassessment; student role | Kemenkes PNPK 1541/2022; current ASA Basic Standards; Morgan & Mikhail | P0/P1: role boundaries, assessment timing, who is authorized to make decisions |
| 1 — Focused history | Cardiovascular, respiratory/sleep, renal, hepatic, endocrine, neurological/neuromuscular, hematology/thrombosis, infection, functional status; prior anesthesia; medications/supplements; allergies; social/contextual history | Kemenkes PNPK; ASA standards/advisories; Morgan & Mikhail; Barash | P0/P1: medication and allergy risks, prior anesthesia complications, symptom red flags, special-population claims |
| 2 — Physical assessment | General observation; vital signs and measurements; cardiovascular/respiratory examination; hydration/nutrition/function/frailty; airway observation; documentation | Kemenkes PNPK; ASA standards; Morgan & Mikhail; Barash | P0/P1: examination scope, interpretation of abnormal findings, airway wording, thresholds and escalation |
| 3 — ASA-PS and risk | ASA I–VI definitions; E modifier; examples; limitations of ASA-PS; distinction between classification and overall perioperative risk | Current ASA Physical Status statement; Morgan & Mikhail; Barash | P0/P1: exact definitions/examples, correct use of E, avoid presenting ASA-PS as a total risk score |
| 4 — Investigations and escalation | CBC, renal/electrolytes, glucose, coagulation, ECG, chest imaging/respiratory tests, other investigations; interpretation; consultation; escalation | Kemenkes PNPK; NICE NG45 (international reference); current ASA guidance; Morgan & Mikhail | P0: indications, avoid routine-testing overgeneralization, result interpretation, escalation language and local applicability |
| 5 — Synthesis and handover | Case presentation; facts vs interpretation vs unknowns; prioritization; urgent communication; example handover | Kemenkes PNPK; applicable Indonesian hospital standards; ASA standards; specialist textbooks | P0/P1: handover must not turn uncertain findings into facts or imply student authority |
| 6 — Integrated case | Every clinical datum, expected reasoning step, answer key, rubric, and deterioration scenario inherited from Modules 0–5 | All relevant sources from Modules 0–5 | P0: ensure case answers are supported, no hidden assumptions, and escalation takes precedence over completing the exercise |

## 5. Claim audit workflow

### Step 1 — Freeze the review baseline

- Record the Git commit or file SHA for each module before editing.
- Keep a copy of the audited version or use Git history so every change is reviewable.
- Record the date and edition of each source used.

### Step 2 — Extract claims

Break the modules into individual claims. A claim may be a definition, recommendation, risk statement, threshold, example, answer-key explanation, safety instruction, or implied clinical rule.

Do not audit a whole paragraph as one claim if it contains several distinct assertions.

### Step 3 — Classify each claim

Assign:
- Module and section.
- Claim ID (for example, M4-C012).
- Priority P0–P3.
- Claim type: definition, recommendation, factual explanation, threshold, safety/escalation, example, or assessment item.
- Applicable population and setting.

### Step 4 — Locate and inspect source support

For each claim:
- Search the registry's official and publisher sources.
- Inspect the actual chapter, section, page, or guideline recommendation.
- Record exact bibliographic details and access route.
- Capture a short evidence note in our own words.
- If source text is inaccessible, mark it **Not verified**; a search result or abstract alone must not be represented as full-text verification.

### Step 5 — Compare and resolve

- Check whether the source directly supports the wording.
- Check publication date, current status, population, and local applicability.
- Compare with another independent authoritative source for P0 claims where feasible.
- Record conflicts and limitations.
- Rewrite narrowly, qualify, or remove unsupported claims. Do not make a claim sound more certain than its evidence.

### Step 6 — Audit learning design

- Confirm each learning objective is taught and assessed.
- Verify every knowledge-check answer and rationale against the source-backed content.
- Check that fictional cases do not imply a single universal management pathway.
- Ensure the learner is asked to recognize and escalate concerns, not make unsupervised patient-care decisions.

### Step 7 — Publish audit result

For each module, publish:
- Updated module with inline references.
- Claim ledger with status and evidence.
- List of unresolved issues.
- Change log and audit date.
- Explicit status: **Not audited**, **In progress**, **Source checked — clinical review pending**, or **Needs correction**.

Do not use labels such as **Clinically validated**, **Approved**, or **Safe for clinical use** without the appropriate formal review and authorization.

## 6. Claim ledger template

Use one row per discrete claim. This template can later be moved into a database if the volume justifies it.

| Field | Example / instruction |
|---|---|
| Claim ID | M0-C001 |
| Module / section | Module 0, section 1 |
| Claim text | Exact sentence or concise statement being checked |
| Priority / type | P0 / safety-escalation |
| Population / context | Adult, elective procedure; state exclusions |
| Primary source | Full title, author/organization, edition/version, publisher |
| Location in source | Chapter/section/page or guideline recommendation number |
| Supporting evidence note | Concise paraphrase of the relevant passage |
| Cross-check source | Independent authoritative source, if applicable |
| Applicability / conflict | Indonesian vs international, date, disagreement, limitations |
| Decision | Keep / revise / qualify / remove / unresolved |
| Audit status | Not checked / source located / passage verified / conflict unresolved |
| Auditor / date | Name or role and date |
| Module change | Link or commit reference after correction |

## 7. Acceptance criteria

A module can be marked **Source checked — clinical review pending** only when:

1. All P0 and P1 claims have been identified and assigned IDs.
2. Every P0 claim has direct supporting source evidence recorded; a second independent authoritative check is included where feasible.
3. P1 claims have direct supporting sources or are explicitly marked unresolved and excluded from learner-facing content until resolved.
4. No fabricated citation, page, quote, or source detail remains.
5. Guideline versions and dates are recorded accurately.
6. Knowledge-check answers and case rationales have been checked.
7. Unsupported, outdated, conflicting, or out-of-scope claims are revised, qualified, or removed.
8. The module's educational boundary and student role are explicit.

This status is a documentation/evidence status, not clinical approval.

## 8. Proposed execution order

1. **Module 0:** establish the scope, workflow, assessment timing, and student-role boundary used by all later modules.
2. **Module 3:** verify ASA definitions and the distinction between ASA-PS and overall perioperative risk.
3. **Module 4:** audit investigation selection, interpretation, consultation, and escalation; this contains several potentially action-changing claims.
4. **Module 1:** audit history domains, medications, allergies, and red flags.
5. **Module 2:** audit examination components, airway observations, and interpretation.
6. **Module 5:** audit synthesis and handover, especially uncertainty and escalation.
7. **Module 6:** audit all inherited claims, case assumptions, answer keys, and scoring rubric after Modules 0–5 are corrected.

The order prioritizes shared foundations and high-impact claims; it does not imply that later modules are lower risk.

## 9. Roles and limits

- **AI/research assistant:** discover sources, extract candidate claims, map references, compare wording, draft corrections, and maintain the ledger. It must disclose access gaps and uncertainty.
- **Project owner/editor:** approve scope, ensure traceability, manage revisions, and prevent unverified claims from being presented as established facts.
- **Qualified clinical reviewer:** required before formal clinical deployment or use that could influence patient care; resolves clinical ambiguities and confirms alignment with local practice and institutional SOPs.
- **Institution/education program:** confirms curriculum requirements and local policies where applicable.

This plan does not assume that a clinical reviewer has already been appointed or that local SOPs have been supplied.

## 10. Audit tracking

| Module | Baseline fetched | Claim extraction | Source verification | Corrections | Current status |
|---|---|---|---|---|---|
| 0 | 30 Nov 2026 | Not started | Not started | Not started | Not audited |
| 1 | 30 Nov 2026 | Not started | Not started | Not started | Not audited |
| 2 | 30 Nov 2026 | Not started | Not started | Not started | Not audited |
| 3 | 30 Nov 2026 | Not started | Not started | Not started | Not audited |
| 4 | 30 Nov 2026 | Not started | Not started | Not started | Not audited |
| 5 | 30 Nov 2026 | Not started | Not started | Not started | Not audited |
| 6 | 30 Nov 2026 | Not started | Not started | Not started | Not audited |

## 11. Definition of done

The source audit is complete when all seven modules meet the acceptance criteria, all unresolved claims are visibly excluded or qualified, source records are reproducible, and every change is traceable through Git history.

Formal clinical approval remains a separate gate and is not granted by completion of this source audit.
