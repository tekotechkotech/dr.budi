# Doctor Budi — Project Overview

> **Your Medical Journey Buddy**

## 1. Project Overview

**Doctor Budi** is a Telegram-based AI medical learning companion. Its purpose is not merely to answer medical questions, but to support a learner's medical journey through structured learning, clinical discussion, assessment, and long-term progress tracking.

The assistant persona is **Budi**: a friendly, knowledgeable learning companion. The name connects naturally with the English word *buddy*.

### Product principles

- Learning companion, not just a question-answering chatbot.
- Evidence-grounded answers using curated medical references.
- Personalized to the learner's education stage, current learning context, goals, and demonstrated progress.
- Structured learning sessions that can be resumed across conversations.
- Clear separation between established medical facts, interpretation, uncertainty, and unsupported assumptions.
- Educational support only; not a substitute for professional clinical judgment.

## 2. Target Users

The product should support medical learners at different stages, including:

- Preclinical medical students.
- Clinical clerkship students / co-assistants.
- Graduates preparing for professional or national competency examinations.
- Medical learners who want to study a specific topic independently.

The onboarding flow must adapt to the learner's answer rather than assume everyone is a co-assistant or exam candidate.

## 3. Main Learning Tracks

Both tracks use the same learner profile and medical knowledge base. Progress in one track can inform the other.

### A. Current Learning / Clinical Companion

Supports the learner's current academic or clinical stage.

Potential capabilities:
- Explain concepts relevant to the current block, module, or clinical rotation.
- Discuss clinical cases for educational purposes.
- Review anatomy, pathophysiology, investigations, diagnosis, and management principles.
- Practice clinical reasoning and decision-making.
- Prepare for practical activities and assessments.

### B. Competency Journey / Exam Preparation

Supports long-term preparation for professional and competency examinations.

Potential capabilities:
- Map learning topics to the relevant competency framework.
- Identify knowledge gaps through assessments.
- Generate practice questions and case-based exercises.
- Schedule topic reviews and spaced repetition.
- Track performance by topic and competency domain.

The exact examination terminology, official blueprint, and current competency framework must be verified against authoritative sources before implementation.

## 4. Learning Modes

The system should support multiple modes, selected by the learner or suggested based on context:

1. **Concept Explanation** — explain a topic progressively, from fundamentals to clinical relevance.
2. **Clinical Case Discussion** — work through a case and guide the learner's reasoning.
3. **Knowledge Challenge** — short quizzes and recall exercises.
4. **Exam Arena** — structured exam-style practice with scoring and explanations.
5. **Review Session** — revisit weak or previously studied topics.
6. **Clinical Skills / Simulation** — guided practice for relevant clinical procedures or decision-making, where suitable references and learning objectives exist.

These are product capabilities to develop incrementally, not a requirement to build everything in the first release.

## 5. Medical Knowledge Base and RAG

A curated knowledge base is a core requirement. The model must not be treated as the sole source of medical truth.

### Intended flow

1. Collect trusted medical textbooks, guidelines, official curricula, and other authoritative references.
2. Store source metadata, including title, author or institution, edition, publication year, and applicable section/page when available.
3. Extract and preprocess text while preserving useful document structure.
4. Split content into retrieval-friendly chunks with source metadata.
5. Generate embeddings and index them in a vector database.
6. Retrieve relevant passages for a learner's question or session.
7. Generate an answer grounded in retrieved sources.
8. Show citations or source references, including page/section and edition when available.

### Source quality rules

- Prefer current official guidelines and recognized medical references.
- Track edition and publication date; medical recommendations can change.
- Do not fabricate citations, page numbers, or source claims.
- If sources disagree or evidence is insufficient, state the uncertainty.
- Respect copyright and licensing. Do not commit copyrighted textbooks or restricted PDFs to a public Git repository.

## 6. AI Learning Session Engine

A key differentiator is the ability to run structured, persistent learning sessions rather than relying only on isolated chat messages.

Each session should preserve:
- Session type and learning objective.
- Topic, competency, or case being studied.
- Current step and session state.
- Relevant conversation context and retrieved references.
- Questions, learner responses, and feedback.
- Assessment results and session summary.
- Next recommended step, where appropriate.

Sessions should be resumable after the learner returns to Telegram or starts a later conversation.

The orchestration layer should control the learning flow: when to explain, ask a question, wait for an answer, evaluate, retrieve more references, or conclude the session.

## 7. Learner Profile and Progress

The learner profile should contain only information that materially improves learning.

Potential profile fields:
- Education level / training stage.
- Current block, module, or clinical rotation.
- Learning goals.
- Preferred learning modes.
- Topics studied and learning history.
- Assessment attempts and results.
- Topic-level progress or mastery evidence.

### Progress principles

- Mastery must be based on demonstrated performance, not the model's impression from casual conversation.
- Keep assessment history so progress can be compared over time.
- Distinguish exposure to a topic from successful demonstration of knowledge.
- Do not present an AI-generated score as proof of clinical competence.
- Allow learners to skip optional onboarding questions and update their profile later.

## 8. Onboarding Conversation

Onboarding should feel like a natural conversation, not a long form. Ask one question at a time and adapt follow-up questions to the learner's response.

### Introductory message

> Hai, aku Budi, teman perjalanan belajar medis kamu. Kalau kamu lagi menjalani pendidikan kedokteran, mempersiapkan ujian, atau sekadar ingin memahami sesuatu tentang kedokteran, kita bisa belajar dan berdiskusi bersama.

### Suggested flow

1. Ask the learner's current education or training stage.
2. Adapt the next question:
   - Preclinical student: ask about current block or subject.
   - Clinical clerkship student: ask about current rotation.
   - Exam candidate: ask about examination goals and preparation stage.
   - Other learner: ask what they want to learn.
3. Ask about the learner's current learning goals.
4. Ask which learning approach they prefer: concept explanations, case discussions, practice questions, or a combination.
5. Save useful answers to the learner profile and let the learner correct them later.

Do not assume the learner is tired, on duty, in a particular rotation, or facing a specific problem.

## 9. Proposed Technical Architecture

Start with a modular monolith. Avoid splitting into microservices before there is a demonstrated scaling or operational need.

| Component | Responsibility | Initial direction |
|---|---|---|
| Telegram Bot | Learner-facing interface | Telegram Bot API |
| Backend | Users, profiles, sessions, progress, orchestration | Laravel |
| AI Gateway | Access to different AI providers and models | 9Router |
| RAG pipeline | Ingestion, retrieval, context assembly | Backend module initially; separate service only if needed |
| Vector database | Embedding storage and semantic retrieval | Qdrant |
| Core database | Relational application data | MariaDB or PostgreSQL |
| Queue / cache | Background ingestion, jobs, caching | Redis |
| Deployment | Runtime and service management | Docker |

### High-level request flow

Telegram → Laravel backend → session orchestrator → RAG retrieval (when needed) → 9Router / selected model → response validation and formatting → Telegram.

9Router is an AI API gateway, not a medical knowledge base. The reference documents and retrieval index must be managed separately.

A dedicated Python AI service is optional. Introduce one only if the ingestion, embedding, or retrieval workload benefits from a separate runtime or ecosystem. Do not add it solely because the project uses AI.

## 10. Development Roadmap

### Phase 1 — Foundation
- Initialize Laravel application and repository structure.
- Configure environment variables and deployment baseline.
- Integrate Telegram Bot API.
- Implement user identity and basic conversation handling.
- Integrate 9Router through a configurable provider/model layer.

### Phase 2 — Learner Profile and Sessions
- Build conversational onboarding.
- Persist learner profile and preferences.
- Implement session lifecycle and resumable state.
- Add basic session summaries and history.

### Phase 3 — Knowledge Base and RAG
- Define source metadata and ingestion workflow.
- Ingest a small, high-quality initial reference collection.
- Set up embeddings and Qdrant.
- Implement retrieval, grounded responses, and source citations.
- Evaluate retrieval quality and answer faithfulness.

### Phase 4 — Structured Learning
- Implement concept explanation and knowledge challenge.
- Add clinical case discussion.
- Store attempts, feedback, and topic-level assessment results.
- Build review sessions based on demonstrated gaps.

### Phase 5 — Competency Journey
- Integrate a verified official competency framework or examination blueprint.
- Map topics and assessments to competency domains.
- Add longer-term preparation plans and progress views.
- Validate the learning experience with actual users.

Build and validate one useful learning loop before expanding the feature set.

## 11. Medical Safety, Privacy, and Reliability

- Clearly position Doctor Budi as an educational companion, not a diagnostic or treatment authority.
- Encourage qualified clinical supervision for real patient care.
- Never invent references or imply certainty beyond the evidence.
- Distinguish educational case scenarios from real patient data.
- Do not submit identifiable patient information to external AI providers.
- Minimize personal data collection and protect learner records.
- Keep API keys, tokens, credentials, and environment files out of Git.
- Review provider data handling and retention policies before sending sensitive content.
- Do not use learner quiz scores as a proxy for clinical competence.

## 12. Repository and Engineering Conventions

- Repository: `tekotechkotech/dr.budi`.
- Start with one repository (monorepo) while the product is small.
- Laravel is the initial backend foundation.
- Keep project documentation under `docs/`.
- Keep secrets in local environment files; commit only safe example configuration such as `.env.example`.
- Do not commit copyrighted source PDFs, patient data, API keys, or production credentials.
- Add separate services or packages only when the implementation justifies them.

Suggested structure as the project grows:

```text
dr.budi/
├── app/                  # Laravel application code
├── bootstrap/
├── config/
├── database/
├── docs/
│   ├── project/
│   ├── architecture/
│   └── decisions/
├── public/
├── resources/
├── routes/
├── tests/
├── docker/               # Deployment and local development files
├── .env.example
├── .gitignore
├── artisan
└── composer.json
```

This is a target direction, not a requirement to create empty folders immediately. Use the standard Laravel project skeleton at the repository root.

## 13. Decisions and Open Questions

### Decisions established so far
- Product name: **Doctor Budi**.
- Tagline: **Your Medical Journey Buddy**.
- Interface: Telegram bot.
- Initial backend direction: Laravel.
- AI access: 9Router as gateway to model providers.
- Product scope: persistent medical learning companion with structured sessions, RAG, learner profile, and progress tracking.
- Initial repository approach: one monorepo.

### Still to be decided or validated
- Exact initial target segment and MVP learning workflow.
- Initial set of medical references and their licensing.
- Official curriculum / competency framework and examination nomenclature.
- Choice between MariaDB and PostgreSQL for the core database.
- Embedding model and vector search configuration.
- Assessment design and reliable topic-mastery criteria.
- Deployment, backup, monitoring, and data-retention policies.
- Whether and when a separate Python AI service is justified.

---

**Document status:** Initial product and architecture notes based on the planning discussion. Treat proposed technologies and roadmap items as working decisions until validated during implementation.
