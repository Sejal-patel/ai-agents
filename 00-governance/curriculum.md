
# 24-Week Curriculum — AI Agent Engineering & AI Systems Architecture

## Curriculum Overview

| Phase | Weeks | Focus | Main Deliverable |
|---|---:|---|---|
| 1 | 1–2 | Engineering foundations | Modular API starter |
| 2 | 3–4 | LLM foundations | Intelligent Information Extractor |
| 3 | 5–7 | Agent fundamentals | Personal Research Agent |
| 4 | 8–10 | Frameworks, state and memory | Business Operations Assistant |
| 5 | 11–13 | RAG and enterprise knowledge | Enterprise Knowledge Assistant |
| 6 | 14–16 | Multi-agent systems | Multi-Agent BI System |
| 7 | 17–18 | MCP and A2A | Connected Enterprise Agent |
| 8 | 19–21 | Production, evaluation and security | Production-readiness improvements |
| 9 | 22–24 | Deployment, system design and capstone | Enterprise AI Operations Platform |

---

# Phase 1 — Engineering Foundations

## Week 1: Python Project Engineering

### Topics
- Assess existing Python knowledge.
- Python type hints and annotations.
- Functions, classes and modules.
- Imports and package structure.
- Exceptions and error handling.
- Context managers.
- Virtual environments.
- Dependency management using `uv`.
- Configuration and environment variables.
- Git and GitHub workflows.
- Clean code and separation of concerns.

### Practical Work
Create a modular Python project with:

- Clear directory structure.
- Configuration management.
- Logging.
- Error handling.
- Dependency management.
- README and setup instructions.

### Deliverable
A reusable Python project starter.

## Week 2: APIs, FastAPI and Testing

### Topics
- Client-server architecture.
- HTTP fundamentals.
- REST APIs.
- Request and response lifecycle.
- JSON serialization and deserialization.
- Status codes and HTTP methods.
- Pydantic models.
- FastAPI routes and dependency injection.
- Async and await.
- Synchronous versus asynchronous execution.
- pytest.
- Unit and integration testing.
- Mocking external services.

### Deliverable
A tested FastAPI application with request validation and error handling.

---

# Phase 2 — LLM Foundations

## Week 3: Understanding LLMs

### Topics
- AI, ML, deep learning and generative AI.
- What is an LLM?
- Neural networks at a high level.
- Transformer architecture.
- Attention mechanism.
- Tokens and tokenization.
- Context windows.
- Training versus inference.
- Next-token prediction.
- Sampling and temperature.
- Hallucinations and limitations.

### Deliverable
A conceptual LLM execution-flow document and simple API experiments.

## Week 4: Working with LLM APIs

### Topics
- OpenAI and Anthropic APIs.
- Messages and conversation structure.
- System and user instructions.
- Prompt engineering fundamentals.
- Structured outputs.
- JSON schema.
- Function and tool calling.
- Streaming responses.
- Token usage and cost.
- Rate limits and retries.
- Model selection and trade-offs.

### Project
**Intelligent Information Extractor**

Build an application that accepts unstructured text and produces validated structured information.

It should include:

- LLM API integration.
- Pydantic validation.
- Error handling.
- Structured responses.
- Tests.
- Token and cost tracking.

---

# Phase 3 — Agent Fundamentals

## Week 5: Introduction to AI Agents

### Topics
- Chatbot versus workflow versus agent.
- What makes a system agentic?
- Agent architecture.
- Model, tools, observations and state.
- Agent execution loop.
- Goals and task completion.
- Tool selection.
- Stopping conditions.

## Week 6: Agent Reasoning and Tool Use

### Topics
- ReAct pattern.
- Tool schemas.
- Tool calling lifecycle.
- Planning and task decomposition.
- Observation and feedback.
- Context management.
- Retries and error recovery.
- Tool validation.
- Human approval.

## Week 7: Agent Design Patterns

### Topics
- Prompt chaining.
- Routing.
- Parallelization.
- Orchestrator-worker.
- Evaluator-optimizer.
- Sequential workflows.
- Deterministic versus autonomous execution.
- Agent failure modes.

### Project 1
**Personal Research Agent**

Build an agent without an orchestration framework.

Capabilities:

- Accept a research goal.
- Break a task into steps.
- Use a small set of tools.
- Collect observations.
- Produce a structured result.
- Handle failures and stop appropriately.

The project should demonstrate the fundamentals of an agent execution loop.

---

# Phase 4 — Frameworks, State and Memory

## Week 8: LangGraph Fundamentals

### Topics
- Why orchestration frameworks exist.
- Graph-based execution.
- Nodes and edges.
- State schemas.
- Conditional routing.
- Reducers.
- Graph execution.
- Workflow versus agent graph.

## Week 9: Stateful Agents

### Topics
- State persistence.
- Checkpointing.
- Conversation state.
- Short-term memory.
- Long-term memory.
- Memory retrieval.
- Context management.
- Interrupts and human approval.

## Week 10: Advanced Orchestration

### Topics
- Streaming.
- Subgraphs.
- Error recovery.
- Durable execution concepts.
- Framework trade-offs.
- LangGraph versus OpenAI Agents SDK versus smolagents.
- Where LangChain fits.
- When not to use a framework.

### Project 2
**Stateful Business Operations Assistant**

Build an assistant that:

- Handles a multi-step business task.
- Uses tools.
- Maintains state.
- Remembers relevant information.
- Requests approval before sensitive actions.
- Recovers from failures.
- Produces traceable outputs.

---

# Phase 5 — RAG and Enterprise Knowledge

## Week 11: RAG Fundamentals

### Topics
- Why LLMs need external knowledge.
- Retrieval-Augmented Generation.
- Document ingestion.
- Document parsing.
- Chunking strategies.
- Embeddings.
- Vector representations.
- Similarity search.
- Vector databases.
- PostgreSQL and pgvector.

## Week 12: Advanced Retrieval

### Topics
- Metadata filtering.
- Hybrid search.
- Keyword and semantic retrieval.
- Reranking.
- Query transformation.
- Context construction.
- Citation and source attribution.
- Retrieval failure analysis.

## Week 13: Agentic RAG

### Topics
- RAG versus fine-tuning.
- Agentic retrieval.
- Query planning.
- Multi-step retrieval.
- SQL and API tools.
- Retrieval evaluation.
- Generation evaluation.
- Groundedness and answer quality.

### Project 3
**Enterprise Knowledge Assistant**

Build a knowledge assistant that:

- Ingests documents.
- Creates embeddings.
- Stores vectors in PostgreSQL with pgvector.
- Retrieves relevant content.
- Generates grounded answers.
- Includes citations.
- Supports evaluation using at least 30 question-answer examples.

---

# Phase 6 — Multi-Agent Systems

## Week 14: Multi-Agent Fundamentals

### Topics
- Single-agent versus multi-agent systems.
- Why multiple agents?
- Supervisor architecture.
- Specialist agents.
- Handoffs.
- Shared versus isolated state.
- Communication patterns.

## Week 15: Multi-Agent Orchestration

### Topics
- Parallel agents.
- Hierarchical orchestration.
- Subgraphs.
- Shared context.
- Agent coordination.
- Conflicting outputs.
- Failure propagation.
- Termination conditions.

## Week 16: Multi-Agent Evaluation

### Topics
- When multi-agent architecture is justified.
- Coordination overhead.
- Cost and latency.
- Reliability.
- Agent evaluation.
- Debugging multi-agent execution.
- Avoiding unnecessary agent complexity.

### Project 4
**Multi-Agent Business Intelligence System**

Use synthetic customer and order data.

Possible components:

- Supervisor.
- Data analysis agent.
- Research agent.
- Analyst.
- Reviewer.
- Reporting component.

The system should coordinate work and produce a business-oriented report.

---

# Phase 7 — MCP and A2A

## Week 17: Model Context Protocol

### Topics
- Why MCP exists.
- MCP architecture.
- Host, client and server.
- Tools, resources and prompts.
- Transports.
- Lifecycle and discovery.
- Authentication concepts.
- Permissions and security.
- Building an MCP server.

## Week 18: Agent-to-Agent Communication

### Topics
- Why A2A exists.
- Agent interoperability.
- Agent discovery.
- Agent cards.
- Task lifecycle.
- Communication and handoffs.
- MCP versus A2A.
- Enterprise integration patterns.

### Project 5
**Connected Enterprise Agent**

Build an agent that integrates with:

- Document retrieval.
- Read-only SQL access.
- A mock external business API.
- MCP tools.
- A small A2A demonstration.

---

# Phase 8 — Production, Evaluation and Security

## Week 19: Testing and Evaluation

### Topics
- Evaluation datasets.
- Expected outputs.
- Unit testing.
- Integration testing.
- End-to-end testing.
- Regression testing.
- Retrieval evaluation.
- Generation evaluation.
- LLM-as-judge limitations.
- Ragas.
- Custom evaluation metrics.

## Week 20: Observability and Reliability

### Topics
- Logs, traces and spans.
- LangSmith.
- OpenTelemetry.
- Latency.
- Token consumption.
- Cost tracking.
- Timeouts.
- Retries.
- Rate limits.
- Fault tolerance.
- Debugging agent execution.

## Week 21: AI Security

### Topics
- Prompt injection.
- Indirect prompt injection.
- Data exposure.
- Excessive agency.
- Tool permission boundaries.
- Least privilege.
- Authentication and authorization.
- Input and output validation.
- Human-in-the-loop controls.
- Security testing.

Security, testing and evaluation must also be incorporated into earlier projects. They are not topics to postpone until this phase.

---

# Phase 9 — Deployment, Architecture and Capstone

## Week 22: Application Deployment

### Topics
- FastAPI application architecture.
- Docker fundamentals.
- Containers and images.
- Environment configuration.
- Secrets management.
- Database integration.
- Background tasks.
- Application deployment.
- CI/CD with GitHub Actions.

## Week 23: Cloud and AI System Design

### Topics
- AWS fundamentals.
- IAM.
- S3.
- Bedrock.
- Boto3.
- Model deployment considerations.
- Scalability.
- Cost and latency trade-offs.
- Reliability and availability.
- System design for AI applications.

## Week 24: Capstone Integration

### Capstone
**Enterprise AI Operations and Decision Support Platform**

The capstone should combine:

- LangGraph orchestration.
- RAG.
- Read-only SQL tools.
- MCP integration.
- Bounded multi-agent execution where justified.
- Human-in-the-loop approval.
- Evaluation.
- Observability.
- Security controls.
- Docker.
- AWS or a deployment-ready implementation.

### Final Deliverables

- Working source repository.
- Architecture diagrams.
- System design documentation.
- Tests.
- Evaluation report.
- Security report.
- Cost and latency analysis.
- Setup and deployment instructions.
- Demonstration.

---

# Weekly Study Allocation

| Activity | Hours |
|---|---:|
| Instructor videos | 2 |
| Concepts and official documentation | 2 |
| Guided coding | 3 |
| Independent implementation | 2 |
| Revision and knowledge checks | 1 |
| **Total** | **10** |

Adjust this allocation when a topic or project requires more implementation time.

# Milestone Assessments

| Milestone | Week | Expected Outcome |
|---|---:|---|
| M1 | 4 | Build a validated LLM API application |
| M2 | 7 | Build an agent without a framework |
| M3 | 10 | Build a stateful LangGraph application |
| M4 | 13 | Build and evaluate a RAG system |
| M5 | 18 | Integrate enterprise tools through MCP and demonstrate A2A |
| M6 | 24 | Complete the capstone |

# Assessment Rubric

| Area | Weight |
|---|---:|
| Conceptual understanding | 20% |
| Implementation | 30% |
| Debugging and testing | 20% |
| Architecture and trade-offs | 20% |
| Documentation and communication | 10% |

Target: 75%.

A score does not override demonstrated competency. Identify gaps even when the overall score is satisfactory.

# Technology Stack

| Category | Primary Choice |
|---|---|
| Language | Python 3.11+ |
| Package management | uv |
| Version control | Git and GitHub |
| API framework | FastAPI |
| Validation | Pydantic |
| Testing | pytest |
| LLM providers | OpenAI and Anthropic |
| Agent orchestration | LangGraph |
| Database | PostgreSQL |
| Vector search | pgvector |
| Protocol | MCP |
| Interoperability | A2A concepts |
| Containerization | Docker |
| Cloud | AWS and Bedrock |
| Observability | LangSmith and OpenTelemetry |
| Evaluation | Ragas and custom metrics |
| CI/CD | GitHub Actions |

## Framework Comparison

Learn LangGraph as the primary orchestration framework.

Understand the design philosophy and core concepts of:

- OpenAI Agents SDK.
- smolagents.
- LangChain.

Do not attempt to master every framework.

## Curriculum Boundaries

The following are optional extensions rather than mandatory core topics:

- Fine-tuning.
- Reinforcement learning.
- Edge inference.
- Advanced model training.
- Specialized hardware acceleration.

Explore these after the core engineering foundation is established.

## Guiding Principles

1. Prefer the simplest reliable architecture.
2. Do not use agents when deterministic workflows are sufficient.
3. Use multi-agent systems only when there is a clear benefit.
4. Restrict tool permissions.
5. Treat model and tool outputs as untrusted.
6. Use human approval for consequential actions.
7. Evaluate retrieval separately from generation.
8. Measure cost, latency and reliability.
9. Frameworks do not replace architectural understanding.
10. Prioritize independent implementation over tutorial completion.
