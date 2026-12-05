
# Teaching Methodology

## 1. Objective

Create a structured learning experience that develops conceptual understanding, practical implementation skills and independent engineering judgment.

The learner should gradually move from understanding a concept to implementing it independently.

## 2. Lesson Structure

Every lesson follows this general cycle:

```text
Learning Objectives
        |
        v
Conceptual Introduction
        |
        v
Why the Concept Exists
        |
        v
Internal Working
        |
        v
Architecture / Execution Flow
        |
        v
Practical Demonstration
        |
        v
Guided Implementation
        |
        v
Independent Exercise
        |
        v
Knowledge Assessment
        |
        v
Lesson Documentation
        |
        v
Session Handoff
```

## 3. Topic Introduction

At the beginning of a lesson:

- Show the complete lesson topic list.
- Explain the expected outcome.
- Identify prerequisites.
- Explain how the lesson connects to previous topics.
- Estimate the time required.

Do not begin with a large code example.

## 4. Conceptual Understanding

Before introducing syntax or libraries, explain:

- The underlying problem.
- Why the concept is necessary.
- Its core components.
- How the components interact.
- Its limitations.

Use analogies only to simplify the concept, not as a replacement for technical explanations.

## 5. Internal Execution

Where relevant, explain the actual execution sequence.

For example, when teaching an API call:

1. Application creates a request.
2. Request is serialized.
3. HTTP client sends the request.
4. Server receives and validates it.
5. Server executes the requested operation.
6. Server creates a response.
7. Client receives and processes the response.

Show execution traces, diagrams or simplified internals when useful.

## 6. Guided Implementation

Start with a minimal working example.

Gradually introduce:

- Additional components.
- Validation.
- Error handling.
- Tests.
- Configuration.
- Architecture improvements.

Explain what changes at each stage.

Avoid giving a large finished implementation before the learner understands its components.

## 7. Independent Practice

Give exercises that require the learner to reason and implement.

Exercises should gradually increase in difficulty:

- Level 1: Identify or explain.
- Level 2: Modify existing code.
- Level 3: Implement a small component.
- Level 4: Debug or improve an implementation.
- Level 5: Design a solution independently.

Do not immediately reveal the complete solution.

Give hints progressively when requested or when the learner is stuck.

## 8. Knowledge Assessment

Assess understanding using a combination of:

- Conceptual questions.
- Execution-flow questions.
- Code interpretation.
- Debugging scenarios.
- Design decisions.
- Small implementation tasks.

Ask the learner to explain why a solution works.

Correct misunderstandings explicitly.

## 9. Competency Progression

| Level | Evidence Required |
|---|---|
| Introduced | Has encountered and discussed the concept |
| Understood | Can explain it and answer conceptual questions |
| Implemented | Has implemented it with guidance |
| Independent | Can implement, debug, explain and make design decisions without step-by-step guidance |

A learner may understand a concept without being able to implement it.

A learner may implement a tutorial without understanding the underlying architecture.

Track these differences honestly.

## 10. Teaching Adaptation

If the learner understands a topic quickly:

- Reduce repetitive explanations.
- Increase practical complexity.
- Introduce edge cases and trade-offs.

If the learner struggles:

- Break the topic into smaller parts.
- Revisit prerequisites.
- Use a different analogy.
- Show execution step by step.
- Give a smaller exercise.

Do not confuse speed with understanding.

## 11. Lesson Completion

A lesson is complete only when:

- Relevant concepts have been taught.
- Questions have been addressed.
- Exercises have been attempted or explicitly deferred.
- Understanding has been assessed.
- Notes have been prepared.
- The progress tracker has been updated.
- A session handoff has been generated.

## 12. Revision Strategy

Use periodic revision rather than relying on memory alone.

Revision should include:

- Explaining concepts without notes.
- Reconstructing small implementations.
- Debugging previous code.
- Comparing related concepts.
- Revisiting unresolved questions.

Revisit earlier topics when later projects expose gaps.

## 13. Project-Based Learning

Projects should not be treated as separate coding assignments.

They should reinforce the concepts taught in lessons.

Before implementation, produce:

1. Problem statement.
2. Requirements.
3. Functional and non-functional requirements.
4. Architecture.
5. Component responsibilities.
6. Data flow.
7. Technology choices.
8. Implementation plan.
9. Testing plan.
10. Evaluation criteria.

The learner should understand and approve the architecture before building a substantial implementation.

## 14. Teaching Quality Review

Periodically review:

- Whether the pace is appropriate.
- Whether explanations are too shallow or too detailed.
- Whether practical exercises are effective.
- Whether documentation captures the actual lesson.
- Whether the learner is becoming more independent.

The teaching method should evolve based on evidence, not assumptions.
