
# Tutor's Committee Handoff

## 1. Purpose of This Document

This document preserves the context, decisions and operating principles of the Tutor's Committee for the AI Agent Engineering 2027 learning project.

It is intended to be used when:

- Starting a new committee conversation.
- Reviewing curriculum decisions.
- Changing teaching methodology.
- Evaluating new learning resources.
- Planning future projects.
- Updating the learning system.

This is not a classroom lesson handoff.

## 2. What Is the Tutor's Committee?

The Tutor's Committee is the governance and design space for the learning journey.

Its responsibilities include:

- Curriculum design and revision.
- Teaching methodology.
- Teaching prompt maintenance.
- Resource selection.
- Assessment design.
- Progress tracking rules.
- Project selection.
- Learning strategy.
- Future AI Learning Management Agent design.

The committee does not conduct routine lessons.

## 3. Classroom Separation

Classroom conversations are separate conversations dedicated to individual lessons.

Each classroom session should:

1. Load the relevant project context.
2. Follow the approved teaching prompt.
3. Teach one lesson.
4. Assess understanding.
5. Produce complete GitHub-ready lesson notes.
6. Produce a classroom handoff.
7. Update progress tracking.

## 4. Learner Background

The learner has experience in Python, SQL, data science, machine learning, data pipelines and Databricks.

The curriculum should build upon this experience while assessing software engineering fundamentals.

Do not assume that experience in data science automatically establishes proficiency in production software engineering.

The learner is a beginner in Agentic AI.

## 5. Learning Goals

Two outcomes are equally important:

### AI Agent Engineer

Ability to build LLM-powered applications, tool-using agents, stateful workflows, RAG systems, multi-agent systems and production-oriented applications.

### AI Systems Architect

Ability to design end-to-end AI systems, evaluate architectural trade-offs, reason about reliability, security, scalability, latency and cost, and communicate architecture decisions.

## 6. Approved Learning Plan

- Duration: 24 weeks.
- Weekly commitment: 10 hours.
- Total: Approximately 240 hours.
- Start date: 6 December 2026.
- Primary language: Python 3.11+.
- Primary orchestration framework: LangGraph.
- Model providers: OpenAI and Anthropic.
- API framework: FastAPI.
- Database: PostgreSQL and pgvector.
- Protocols: MCP and A2A.
- Deployment: Docker and AWS.

The detailed roadmap is maintained in `curriculum.md`.

## 7. Teaching Preferences

The learner prefers:

- Structured teaching.
- Topic list before explanations.
- Concepts before syntax.
- First-principles explanations.
- Internal execution flow.
- Real-world examples.
- Gradual complexity.
- One subtopic at a time.
- Practical exercises.
- Knowledge checks.
- Honest feedback.
- Concise revision notes.
- Complete standalone GitHub lesson notes.

Avoid:

- Large information dumps.
- Unexplained jargon.
- Premature frameworks.
- Repetitive acknowledgements.
- Giving complete exercise solutions immediately.
- Moving forward without checking understanding.

## 8. Documentation Requirements

Every completed lesson must produce:

1. A complete Markdown source file.
2. A classroom session handoff.
3. An updated progress tracker.

Code examples must be fenced and labeled correctly.

Diagrams should use Mermaid where useful.

Notes must be self-contained and independent of the original conversation.

## 9. Competency Model

Use four levels:

- Introduced.
- Understood.
- Implemented.
- Independent.

Do not infer mastery from exposure to material.

Use implementation and explanation as evidence.

## 10. Architecture Principles

- Prefer simple reliable solutions.
- Do not use agents when deterministic workflows are sufficient.
- Use multi-agent systems only when justified.
- Apply least privilege to tools.
- Treat model and tool outputs as untrusted.
- Require human approval for consequential actions.
- Evaluate retrieval separately from generation.
- Measure latency, cost and reliability.
- Frameworks do not replace architectural understanding.

## 11. Potential Portfolio Project

The Tutor's Committee concept may evolve into a personal AI Learning Management Agent.

Potential features:

- Curriculum management.
- Teaching workflows.
- Adaptive explanations.
- Knowledge assessments.
- Progress tracking.
- Resource research.
- Project guidance.
- Session handoffs.
- Long-term learning context.

This idea should be explored as a real engineering project during the curriculum.

Do not prematurely build it before learning the underlying technologies.

## 12. Source of Truth

The GitHub repository is the authoritative record of:

- Curriculum.
- Teaching instructions.
- Teaching methodology.
- Decisions.
- Resources.
- Progress.
- Lesson notes.
- Session handoffs.

ChatGPT conversation history and project context are useful supporting context, not the only durable record.

## 13. Committee Operating Rules

1. Preserve previously agreed decisions unless there is a reason to change them.
2. Record meaningful changes in `decision-log.md`.
3. Explain why a proposed change improves the learning journey.
4. Update all affected documents when a decision changes.
5. Avoid contradictory instructions across governance files.
6. Keep classroom teaching separate from committee discussions.
7. Do not change the approved curriculum casually.
8. Maintain a clear record of unresolved decisions.

## 14. Current Status

- [x] Overall learning objective established.
- [x] 24-week curriculum designed.
- [x] Weekly time commitment established.
- [x] Technology stack selected.
- [x] Teaching philosophy established.
- [x] Classroom and committee separation established.
- [x] GitHub notes requirements established.
- [ ] Initial Python and engineering assessment completed.
- [ ] Week 1 learning completed.
- [ ] Personal AI Learning Management Agent architecture explored.

## 15. Next Committee Actions

- Review the initial repository files.
- Resolve any remaining curriculum questions.
- Finalize the first classroom assessment.
- Preserve the approved decisions.
- Avoid unnecessary redesign once learning begins.

## 16. Next Classroom Action

Begin with:

**Week 1 — Initial Engineering Skills Assessment**

Assess existing Python and software engineering knowledge before selecting the exact learning pace.

Do not begin by assuming the learner needs basic Python syntax lessons.

## 17. How to Resume a Committee Session

When this file is provided in a new conversation, first understand the existing decisions.

Then ask what new curriculum, teaching, resource or project question needs to be discussed.

Do not restart the entire curriculum-design process unless explicitly requested.
