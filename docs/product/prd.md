# Doctor Budi — Product Requirements Document

> **Your Medical Journey Buddy**

- **Document status:** Draft v0.1 — Discovery in progress
- **Repository:** tekotechkotech/dr.budi
- **Last updated:** 2026-11-30
- **Related document:** [Project Overview](../project/overview.md)

## 1. Product Summary

Doctor Budi is a medical learning application delivered through **Telegram Mini Apps**, supported by an integrated **Telegram Bot** that acts as an AI learning companion.

The product combines a structured, competency-informed learning path with an AI companion that helps learners understand medical concepts, discuss difficulties, reflect on their learning, and maintain continuity throughout their education.

Doctor Budi is not intended to be merely a medical question-answering chatbot, nor a rigid learning management system. The learning path provides structure; Budi provides contextual academic and psychological support while the learner follows that path.

### Product vision

Make medical learning feel structured and less solitary by combining a clear learning journey with an AI companion that understands the learner's context and helps them move forward.

## 2. Problem Statement

Medical learners must navigate a large body of knowledge, connect foundational concepts to clinical practice, and prepare for assessments. Learning can become fragmented across books, notes, messaging apps, and generic AI tools.

Generic chatbots can explain topics but do not necessarily provide a coherent curriculum, persistent learning progression, reliable medical references, or continuity across sessions. A static curriculum can provide structure but may not respond to an individual learner's questions, confusion, or concerns.

Doctor Budi aims to address this gap through:
- A structured learning path informed by relevant learning objectives and competencies.
- Learning activities and assessments connected to that path.
- An AI companion that can explain, discuss, encourage reflection, and help learners work through difficulties.
- Persistent learner context and progress, so learning can continue rather than restart with every conversation.

These are product hypotheses to validate with initial users, not claims that all learners experience the same problems.

## 3. Target Users

### Initial target segment

Clinical clerkship students (co-assistants), beginning with a pilot focused on a learner currently undertaking an **Anesthesiology rotation**.

The initial pilot should validate whether Doctor Budi can support a real rotation-specific learning journey, including relevant topics, learning objectives, case-based discussion, and knowledge checks.

### Future segments

- Preclinical medical students, with learning paths organized around blocks or subjects.
- Students in other clinical rotations.
- Graduates or learners preparing for relevant professional and competency examinations.
- Independent medical learners studying selected topics.

The product architecture should allow different learning paths and learner stages without assuming every user is a co-assistant or Anesthesiology learner.

## 4. Product Experience and Platform

### Telegram Mini App

The Mini App is the primary structured learning space. It should provide:
- Learning path overview and navigation.
- Topic and learning-objective pages.
- Learning activities and materials.
- Knowledge challenges and assessment results.
- Learning history and progress.

### Telegram Bot

The Bot provides the conversational AI companion experience:
- Explain and discuss medical topics.
- Help the learner understand difficult concepts.
- Discuss educational clinical scenarios.
- Respond to learning concerns and frustrations without judgment.
- Continue relevant discussions using the learner's authorized learning context.
- Send limited, useful proactive reminders or check-ins.

The Mini App and Bot must use the same learner identity, profile, learning path, and session history where relevant. Users should not have to repeat context simply because they switch between the Mini App and Bot.

### Initial entry experience

When users open Doctor Budi, the default destination should be the **learning path**, not a mandatory onboarding conversation.

Users should still be able to open a conversation with Budi from the learning experience. Essential profile information can be collected progressively and conversationally. Users should be able to explore without completing a long registration form.

### Minimal onboarding

The initial onboarding should collect only three contextual details, all of which may be skipped and edited later:
- **Education stage:** for example, preclinical student, clinical clerkship student (co-assistant), general practitioner, or independent learner.
- **Current learning focus:** for example, Anesthesiology rotation, a preclinical block, or a specific topic.
- **Learning goal:** for example, follow the learning path, understand a topic, prepare for an assessment, or discuss a case.

Telegram account identity should be obtained from securely validated Telegram Mini App data; users should not be asked to re-enter a Telegram ID, phone number, or email merely to identify their account. The three onboarding details provide learning context, not account authentication. Avoid blocking access to the learning path when a user skips any of them.

Telegram identity may be used as the initial account identity. The backend must validate Telegram Mini App initialization data (initData) and must never trust user identity fields supplied by the client without verification.

## 5. Core Product Principles

1. **Structured, not rigid.** Learning paths provide direction while allowing learners to ask questions, revisit topics, and adapt their pace.
2. **A companion, not just a chatbot.** Budi should understand the learner's context and provide continuity across learning sessions.
3. **Supportive, not patronizing.** Budi is empathetic and non-judgmental, but avoids empty motivational phrases, guilt, or excessive praise.
4. **Evidence-grounded.** Medical explanations should be based on curated and traceable sources where applicable.
5. **Learner agency.** Budi guides and supports; it does not shame, coerce, or make the learner feel monitored.
6. **Progress based on evidence.** Topic mastery must be inferred from demonstrated learning activity and assessment, not casual conversation or model impressions.
7. **Privacy and safety by design.** Collect only useful learner data and avoid identifiable patient information.

## 6. Core User Journey

The initial intended journey is:

1. User opens Doctor Budi in Telegram.
2. User may provide the three optional onboarding details: education stage, current learning focus, and learning goal.
3. User lands on the learning path, with a relevant starting suggestion when enough context is available.
4. If the learner is unsure where to begin, they can start a short, adaptive discovery conversation with Budi.
5. Budi asks one simple question at a time and chooses the next question based on the learner's answer.
6. When the learner cannot identify a goal or topic, Budi reframes the prompt around a concrete concern or situation and may offer a light, approachable topic.
7. The learner can accept the suggestion, ask for another, skip it, or leave without pressure.
8. The learner studies the selected topic through learning materials and/or an interactive session with Budi.
9. The learner completes a knowledge challenge or another suitable check for understanding.
10. The learner receives explanations and feedback; the system records activity and assessment evidence.
11. The learning path reflects progress and suggests a reasonable next step.
12. The learner can return later and resume the path or discuss the topic with Budi.

The first release should make one complete learning loop useful and reliable before expanding to every learning mode.

## 7. Learning Path and Learning Activities

### Learning path

A learning path should be organized around an approved or curated curriculum, rotation objectives, or competency framework appropriate to the learner's stage.

Each learning unit may contain:
- Topic and learning objectives.
- Prerequisite or related topics, where relevant.
- Curated learning resources and references.
- Suggested learning activities.
- Knowledge checks or assessment criteria.
- Completion and progress state.

The exact hierarchy (for example, curriculum → rotation/block → domain → topic → activity) remains to be finalized during product and technical design.

### Guided discovery for learners who are unsure where to start

The first-use experience should support a conversational, adaptive discovery flow (inspired by a "Grill Me" approach), rather than requiring the learner to know a precise topic or learning objective upfront.

Behavioral requirements:
- Ask one short question at a time; do not present a long questionnaire.
- Adapt the next question to the learner's previous answer.
- Start with an open question about what the learner wants or needs to learn. If the learner is unsure, reframe it around a concrete upcoming situation, concern, or difficulty.
- Offer examples or a light introductory topic when the learner has no clear answer.
- Let the learner accept, change, skip, or postpone a suggestion.
- Never interpret uncertainty as lack of motivation or pressure the learner to continue.
- Use the answers to suggest a relevant starting topic and update the learning context, not to make unsupported assumptions about competence.

For the initial Anesthesiology pilot, the flow may ask what the learner would most like to feel more prepared for during the coming rotation or upcoming duties. It should not assume the learner already knows the specialty's topic taxonomy.

### Initial learning loop

The proposed MVP loop is:

**Open learning path → optional guided discovery → choose or accept a light starting topic → learn with Budi and/or curated material → knowledge challenge → feedback and evaluation → save progress → resume or review.**

Learning modes such as detailed clinical case discussion, exam simulation, spaced repetition, and procedural skills simulation may be introduced incrementally. They are not all required for the first MVP.



## 7.1 Initial Anesthesiology Learning Path: Pre-anesthesia Assessment

The first agreed learning-path starting point for the Anesthesiology pilot is **Pre-anesthesia Assessment**. The proposed progression is from structured patient assessment to airway assessment, basic anesthesia concepts, anesthesia pharmacology, and intraoperative monitoring.

The initial Pre-anesthesia Assessment path is divided into:
1. Orientation and purpose of pre-anesthesia assessment.
2. Focused history (anamnesis).
3. Focused physical assessment.
4. ASA Physical Status and perioperative risk concepts.
5. Investigations, consultation, and escalation.
6. Synthesis and structured handover.
7. Integrated case and knowledge challenge.

**First authored learning module:** [Module 0 — Introduction to Pre-anesthesia Assessment](../learning-modules/module-0-introduction-pre-anesthesia-assessment.md). This is a draft teaching module and remains subject to clinical review before publication.

### Intended learning outcomes

The learner should be able to explain the assessment workflow; collect relevant history; present focused examination findings; explain and cautiously apply ASA Physical Status in educational cases; identify missing information and findings requiring supervisor review; and communicate a structured summary to the supervising anesthesiologist.

The learning path is educational. It must not train or imply that a student can independently clear a patient, determine fitness for surgery, prescribe or alter medication, or finalize an anesthetic plan. The supervising anesthesiologist retains responsibility for medical status determination, the anesthesia care plan, relevant tests/consultations, and documentation.

### Initial scope assumptions

The first content draft uses adult planned-procedure cases as a manageable starting scope. Pediatric, obstetric, emergency, and specialized pathways require separate learning objectives and clinical review. This is a scope assumption for the pilot, not a statement that those cases are unimportant.

### Content and assessment requirements

Each module should contain learning objectives, concise explanations, curated references, a worked fictional case, one-question-at-a-time knowledge checks, feedback, and resumable progress. Assessment should measure learning evidence and must not be represented as proof of clinical competence. All clinical material, cases, questions, and rubrics require review by an anesthesiology educator before publication.

### Authoritative anchors for initial content review

- Kemenkes RI KMK HK.01.07/Menkes/1541/2022, PNPK Tata Laksana Anestesiologi dan Terapi Intensif: https://jdih.kemkes.go.id/documents/keputusan-menteri-kesehatan-nomor-hk0107menkes15412022
- Kemenkes RI KMK HK.01.07/Menkes/1596/2024, Standar Akreditasi Rumah Sakit, especially PAB 4: https://jdih.kemkes.go.id/documents/keputusan-menteri-kesehatan-nomor-hk0107menkes15962024
- ASA Basic Standards for Preanesthesia Care (last affirmed December 13, 2020): https://www.asahq.org/~/media/Sites/ASAHQ/Files/Public/Resources/standards-guidelines/basic-standards-for-preanesthesia-care.pdf
- ASA Statement on ASA Physical Status Classification System, Anesthesiology Open 2026;1(1):e0002: https://doi.org/10.1097/AO9.0000000000000002
- ASA Practice Advisory for Preanesthesia Evaluation (2012): https://www.asahq.org/~/media/sites/asahq/files/public/resources/standards-guidelines/practice-advisory-for-preanesthesia-evaluation.pdf
- NICE NG45, Routine preoperative tests for elective surgery (2016): https://www.nice.org.uk/guidance/ng45

These references are starting anchors, not a substitute for verifying the applicable Indonesian curriculum, local hospital workflow, and source licensing. KMK 1596/2024 distinguishes pre-anesthesia assessment from the separate pre-induction reassessment immediately before induction; this distinction must be reflected in the learning content.

### Engineering breakdown

Implementation tasks are tracked in [Pre-anesthesia Assessment Engineering Tasks](../tasks/pre-anesthesia-assessment.md). The work is ordered around learning-path data, clinical content review gates, Mini App presentation, resumable learning sessions, evidence-grounded explanations, knowledge challenges, progress tracking, and end-to-end safety validation.


## 8. AI Companion Behavior

Budi should behave as a supportive learning companion with the following characteristics:

- **Empathetic:** acknowledges frustration or confusion without exaggeration or canned encouragement.
- **Non-judgmental:** treats incorrect answers and repeated questions as normal parts of learning.
- **Context-aware:** uses the learner's stage, current rotation or block, selected topic, prior learning sessions, and relevant progress when available.
- **Explanatory:** adapts explanations to the learner's level and checks understanding when useful.
- **Collaborative:** helps the learner reason through concepts instead of always giving an answer immediately.
- **Honest:** distinguishes established facts, interpretation, uncertainty, and missing evidence.
- **Non-coercive:** does not shame learners for inactivity or missed targets.

### Proactive outreach

Budi may initiate contact through the Telegram Bot, for example to offer a reminder, a review, or help resuming a learning path.

Proactive messages must:
- Be infrequent, useful, and respectful.
- Be based on relevant learning context or user-configured preferences.
- Avoid guilt, pressure, or assumptions about why the learner has been inactive.
- Provide a clear way to continue, defer, or disable reminders.
- Respect Telegram messaging constraints and user privacy.

The inactivity threshold, reminder frequency, quiet hours, and user controls are open decisions and must be defined before implementation.

## 9. Medical Knowledge and RAG

Doctor Budi must not treat the language model as the sole authority for medical knowledge.

The knowledge system should support:
- Curated textbooks, recognized references, current guidelines, and official educational or competency documents where licensing permits.
- Source metadata such as title, institution/author, edition, publication date, section, and page when available.
- Retrieval of relevant passages for supported learning interactions.
- Traceable source references in answers when sources are used.
- Explicit communication when evidence is insufficient, outdated, or conflicting.

The initial knowledge collection should be deliberately small and high quality. Source selection, licensing, update responsibility, and the exact initial Anesthesiology learning objectives remain to be decided.

## 10. Learner Profile and Progress

The learner profile should contain only data that materially improves the learning experience. Candidate fields include:
- Telegram-linked account identity.
- Education stage.
- Current rotation, block, or subject.
- Learning goals and preferences.
- Learning path enrollment and activity history.
- Assessment attempts, results, and feedback.
- Topic-level progress based on recorded evidence.

Progress must distinguish:
- Not started.
- In progress or exposed to the material.
- Reviewed.
- Assessed, with recorded performance.

A completion indicator must not be presented as proof of clinical competence. Any mastery model requires explicit criteria and validation.

## 11. MVP Scope

### Proposed MVP

The MVP should validate one complete, useful learning journey for the initial Anesthesiology clerkship pilot.

Candidate capabilities:
1. Telegram Mini App entry and secure Telegram identity validation.
2. Learning path display with an initial curated Anesthesiology topic set.
3. Topic detail with learning objectives and trusted references.
4. Ability to discuss the selected topic with Budi through the Telegram Bot.
5. A basic knowledge challenge with explanations and recorded results.
6. Persistent learner progress and the ability to resume.
7. A basic, user-controlled proactive reminder capability, if its policies are defined and tested.

### Explicitly not required for the first MVP

Unless discovery changes the priority, defer:
- Full coverage of every medical school stage and clinical rotation.
- A complete national competency-exam preparation platform.
- Advanced adaptive scheduling or sophisticated mastery prediction.
- Complex clinical/procedural simulation.
- Social features, leaderboards, or public community functions.
- Multiple standalone mobile applications.

### MVP validation

The MVP should be evaluated with actual initial users. Validation should examine whether users can find and follow the learning path, understand topics with Budi's help, complete knowledge checks, resume learning, and find proactive messages useful rather than intrusive.

Specific targets and sample sizes are still open.

## 12. Success Metrics

Potential metrics for the pilot:
- Activation: proportion of users who open a learning path and start a topic.
- Learning loop completion: proportion who complete a topic activity and its knowledge check.
- Return and continuity: proportion who resume a learning path in a later session.
- Learning evidence: change in performance on comparable topic assessments, interpreted cautiously.
- Companion usefulness: learner feedback on whether Budi's explanations and support are helpful.
- Reminder quality: engagement and opt-out/disable rates for proactive messages.

Numerical targets should be set after defining the pilot cohort and collecting a baseline. Activity volume alone must not be treated as proof of learning.

## 13. Technical Direction and Constraints

These are the agreed product-level technical constraints. Detailed implementation belongs in the technical specification.

### Backend
- Use **Laravel** as the primary backend.
- Prefer Laravel-native capabilities and compatible ecosystem packages.
- Prefer approaches and packages that support **Model Context Protocol (MCP)** integration where MCP is relevant.
- Do not introduce a separate backend runtime or microservice without a demonstrated need.

### Frontend
- Use **Hotwire Turbo** for the web interface inside Telegram Mini Apps.
- Prefer Laravel-rendered HTML and server-driven interactions.
- **Do not use Livewire.**
- Avoid introducing a SPA framework unless a concrete requirement cannot be met cleanly with the chosen approach.

### Telegram
- Use Telegram Mini Apps as the structured learning interface.
- Use Telegram Bot API for conversational interaction and proactive messages.
- Validate Mini App initData on the backend according to Telegram's security requirements.
- Treat Bot and Mini App as two interfaces to the same application and learner context.

### Architecture
- Start with a modular monolith.
- Keep domain boundaries clear between learning paths, learner profiles, sessions, knowledge retrieval, assessment, and notifications.
- Use asynchronous jobs for workloads that should not block user interactions.
- Add external services only when justified by performance, reliability, or ecosystem requirements.

### AI and knowledge infrastructure
- 9Router is the planned AI provider gateway, not the medical knowledge base.
- RAG and source management must remain distinct from model-provider access.
- Qdrant is a proposed vector database; final selection and deployment are subject to technical validation.
- MariaDB or PostgreSQL remains to be selected for the core relational database.
- Redis is a candidate for queues and caching.
- A separate Python service is optional, not a default requirement.

## 14. Safety, Privacy, and Reliability

- Position Doctor Budi as an educational tool, not a substitute for professional clinical judgment or patient-specific medical care.
- Do not encourage learners to rely on AI output as the sole basis for real patient-care decisions.
- Do not send identifiable patient data to AI providers or store it as learning content.
- Clearly distinguish fictional or de-identified educational cases from real patient records.
- Do not fabricate references, page numbers, guidelines, or clinical recommendations.
- Apply least-privilege access and protect learner records and credentials.
- Keep secrets, API tokens, bot tokens, and production credentials out of the repository.
- Define retention, deletion, backup, logging, and incident-handling policies before production use.

## 15. Open Questions for Discovery

The following questions remain unresolved and should be answered before the PRD is considered approved:

1. What official curriculum, competency framework, or rotation objectives should define the initial Anesthesiology learning path?
2. Which initial topics and learning objectives are in the pilot?
3. Which textbooks, guidelines, and other sources may legally be used, and who curates them?
4. What exact learning activity should be available in the first release: guided explanation, short quiz, case discussion, or a narrower combination?
5. What assessment format and scoring rules are appropriate?
6. What evidence is sufficient to mark a topic as reviewed, assessed, or mastered?
7. Which exact prompts and branching rules should the guided discovery flow use, and how should suggested starter topics be selected?
8. What are the reminder frequency, inactivity threshold, quiet hours, and opt-out behavior?
9. Which database should be selected for the core application?
10. What are the expected pilot size, operating budget, and service availability requirements?
11. What data retention and deletion controls should learners have?
12. What measurable outcomes and targets will define a successful pilot?
13. Who will serve as the anesthesiology clinical reviewer, and which local rotation workflow should be mapped?
14. Is the initial adult planned-procedure case scope appropriate for the pilot?

## 16. Current Decision Log

| Area | Current direction | Status |
|---|---|---|
| Product identity | Doctor Budi — Your Medical Journey Buddy | Agreed |
| Product concept | Structured medical learning path + supportive AI companion | Agreed |
| Initial users | Clinical clerkship students; initial pilot in Anesthesiology | Agreed as starting focus |
| Future audience | Expand to preclinical and other learner stages | Direction agreed |
| Primary platform | Telegram Mini App | Agreed |
| Conversational companion | Integrated Telegram Bot | Agreed |
| Initial landing | Learning path first; chat remains accessible | Agreed |
| Minimal onboarding | Education stage, current learning focus, and learning goal; all skippable/editable | Agreed |
| First-use discovery | Adaptive one-question-at-a-time discovery; if unsure, reframe and offer a light topic without pressure | Agreed direction |
| Companion behavior | Empathetic, non-judgmental, context-aware, non-coercive | Proposed and accepted in discussion |
| Proactive outreach | Budi may initiate useful, limited check-ins | Direction agreed; policies open |
| Backend | Laravel | Agreed |
| MCP | Prefer Laravel-compatible MCP support where relevant | Agreed direction |
| Frontend | Hotwire Turbo | Agreed |
| Livewire | Do not use | Explicit constraint |
| Architecture | Modular monolith initially | Agreed direction |
| AI gateway | 9Router | Existing project direction |
| RAG/vector DB | RAG required; Qdrant proposed | Direction; technical validation pending |
| Core database | MariaDB or PostgreSQL | Open |
| MVP | One complete learning loop for initial pilot, beginning with Pre-anesthesia Assessment | Direction agreed; detailed scope open |
| Initial Anesthesiology path | Pre-anesthesia Assessment as the first learning path, followed by airway assessment and subsequent foundations | Agreed starting point; content validation pending |
| Clinical content governance | Clinical review required before learner-facing publication | Required |
| Pre-anesthesia scope | Initial draft focuses on adult planned-procedure educational cases; special populations and emergencies need separate review | Working assumption |

---

**Approval note:** This is a working PRD draft derived from the discovery discussion and the existing project overview. Items marked open or proposed must be resolved or explicitly accepted before implementation.