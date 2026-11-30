# Engineering Tasks: Pre-anesthesia Assessment Learning Path

> Doctor Budi · Draft task breakdown · 2026-11-30

This breakdown turns the approved product direction into implementation-sized tasks. Clinical content must not be published until reviewed by an anesthesiology educator. Build the first complete learning loop before expanding to advanced simulation.

## Epic outcome

A clinical clerkship learner can open the Pre-anesthesia Assessment path in the Telegram Mini App, study a module, discuss it with Budi, answer a short knowledge challenge, receive evidence-grounded feedback, and resume later with progress preserved.

## Task 1 — Define learning-path domain model

**Goal:** Represent a learning path, modules, learning objectives, resources, activities, and ordering.

**Implementation**
- Define entities/tables for learning paths, modules, objectives, module-resource references, and module ordering.
- Support draft, review, published, and archived states for learning content.
- Store content version and review metadata.
- Support learner-stage and rotation applicability without hard-coding Anesthesiology into the domain model.
- Seed the initial Pre-anesthesia Assessment path from the approved content document.

**Acceptance criteria**
- A path can contain ordered modules and multiple objectives per module.
- Content can be drafted and reviewed without appearing to learners.
- Published content records a version, reviewer, and review date.
- A learner can retrieve the path and its modules in a stable order.

## Task 2 — Build Mini App learning-path and module views

**Goal:** Let learners navigate the path and open a module.

**Implementation**
- Add learning-path overview and module detail routes/controllers.
- Render server-side HTML and use Hotwire Turbo for navigation and lightweight updates.
- Show module objectives, estimated activity sequence, references, and progress state.
- Keep Budi conversation entry accessible from a module.
- Provide responsive layouts suitable for Telegram Mini Apps.

**Acceptance criteria**
- Learner lands on the learning path after opening the Mini App.
- Learner can open each published module and return to the path.
- Draft/unreviewed modules are not exposed as published learning content.
- Core flow works without a SPA framework or Livewire.

## Task 3 — Implement module learning session lifecycle

**Goal:** Make learning resumable and contextual.

**Implementation**
- Create a learning-session model linked to learner, path, module, and session type.
- Persist current step, selected activity, timestamps, and session state.
- Support start, pause, resume, and completion.
- Store a concise session summary and the next suggested action.
- Link Bot conversations to the same learning session where appropriate.

**Acceptance criteria**
- A learner can leave and resume a module without losing their position.
- The Bot can access the current module and objective with appropriate authorization.
- Session state transitions are validated server-side.
- Duplicate Telegram updates do not create duplicate session events.

## Task 4 — Implement evidence-grounded concept explanation

**Goal:** Budi explains module concepts using curated references.

**Implementation**
- Attach approved reference metadata to each module.
- Retrieve relevant passages for questions about the module.
- Preserve source title, edition/date, section/page where available.
- Render citations with generated answers.
- Distinguish sourced facts from explanation and uncertainty.
- Add a safe fallback when retrieval returns no adequate source.

**Acceptance criteria**
- Answers based on retrieved content include traceable citations.
- Budi does not invent references or page numbers.
- Unsupported clinical questions are answered with an explicit limitation and supervisor guidance where appropriate.
- Model-provider configuration remains behind the existing 9Router gateway; RAG/source management remains separate.

## Task 5 — Build knowledge challenge and assessment recording

**Goal:** Check understanding at the end of a module.

**Implementation**
- Support single-best-answer and short response question types initially.
- Store question version, answer options, correct answer/rationale, learner response, and attempt result.
- Provide feedback after submission.
- Map each question to one or more learning objectives.
- Do not label a learner clinically competent based on quiz completion.

**Acceptance criteria**
- A learner can complete a short module challenge.
- Results and explanations are persisted and visible to the learner.
- Assessment items can be versioned and reviewed before publication.
- Progress distinguishes exposure/review from assessed performance.

## Task 6 — Add progress tracking and resume recommendations

**Goal:** Reflect actual learning activity without overstating mastery.

**Implementation**
- Track not started, in progress, reviewed, and assessed states.
- Store assessment attempts separately from module completion.
- Suggest the next module based on path order and learner activity.
- Allow learners to revisit completed modules.
- Avoid inferring mastery from free-form chat alone.

**Acceptance criteria**
- Progress is reproducible from persisted activity and assessment records.
- Reopening a module does not erase prior attempts.
- A module is not marked mastered solely because a learner opened it or chatted about it.
- The UI clearly distinguishes reviewed from assessed.

## Task 7 — Clinical content authoring and review workflow

**Goal:** Ensure clinical content is reviewed before release.

**Implementation**
- Add content status and reviewer metadata.
- Define a review checklist for objectives, clinical accuracy, source currency, licensing, case safety, and assessment quality.
- Keep patient cases fictional or properly de-identified.
- Record review date and next review date.
- Prevent unreviewed content from publication.

**Acceptance criteria**
- Only reviewed content can be published.
- Reviewer and source metadata are recorded.
- Content can be withdrawn or superseded when guidance changes.
- No identifiable patient data is used in test fixtures or seeded content.

## Task 8 — QA, safety, and pilot validation

**Goal:** Verify the full learner journey and educational boundaries.

**Implementation**
- Add feature tests for path navigation, session persistence, assessment submission, and progress state.
- Add authorization tests for learner data isolation.
- Test duplicate Telegram webhook delivery and retry behavior.
- Test unsupported-source and uncertain-answer behavior.
- Run content review with an anesthesiology educator and pilot learners.

**Acceptance criteria**
- End-to-end learning loop passes automated tests.
- Learner records are isolated by authorization checks.
- The system does not present educational completion as clinical clearance or competence.
- Pilot feedback and defects are documented before expanding the path.

## Suggested implementation order

1. Task 1 — domain model.
2. Task 7 — content workflow and review gates (in parallel with the domain design, then integrated).
3. Task 2 — Mini App views.
4. Task 3 — session lifecycle.
5. Task 4 — grounded explanation.
6. Task 5 — knowledge challenge.
7. Task 6 — progress tracking.
8. Task 8 — end-to-end QA and pilot.

## Dependencies and blockers

- Clinical reviewer / anesthesiology educator must be identified.
- Applicable Indonesian curriculum and local rotation objectives must be obtained.
- Approved source list and licensing must be confirmed.
- Hospital-specific workflow must be validated before presenting the path as a local practice guide.
