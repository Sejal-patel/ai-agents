
# Lesson 01: Introduction to AI Agents

## 1. What Is an AI Agent?

An AI Agent is a system that uses an AI model to understand a goal, decide what actions to take, use available tools, and work towards completing a task.

Unlike a basic chatbot that primarily generates responses, an AI Agent can interact with external tools and perform multiple steps to accomplish a task.

### Real-World Example

Imagine asking an AI system:

"Plan a two-day trip to Bangalore within ₹5,000."

An AI Agent might:

1. Understand the user's requirements.
2. Search for travel options.
3. Compare prices.
4. Find suitable accommodation.
5. Calculate the estimated budget.
6. Prepare an itinerary.
7. Request user approval before making bookings.

This is an example of goal-oriented AI behaviour.

---

## 2. Chatbot vs AI Agent

| Chatbot | AI Agent |
|---|---|
| Primarily answers questions | Works towards completing goals |
| Mainly generates responses | Can perform actions |
| May use conversation context | Can use tools and memory |
| Usually responds to individual requests | Can execute multi-step workflows |
| Does not necessarily execute tasks | Can execute tasks within its permissions |

**Note:** Modern chatbots can also have tools and agentic capabilities. The distinction depends on system architecture and behaviour.

---

## 3. Four Important Components of an AI Agent

### 3.1 Brain (Large Language Model)

The Large Language Model (LLM) is commonly used as the reasoning and language component of an AI Agent.

It helps the system:

- Understand instructions.
- Interpret user requests.
- Decide which action may be appropriate.
- Generate responses.
- Work with structured information.

Examples of LLMs include GPT, Claude, and Gemini.

### 3.2 Tools

Tools allow an AI Agent to interact with external systems.

Examples:

- Calculator
- Web search
- Weather API
- Database
- File reader
- Email service

Without tools, an agent may be limited to the information and capabilities available inside its model and context.

### 3.3 Memory

Memory helps an AI Agent retain or retrieve useful information.

Two basic categories:

- **Short-term memory:** Information relevant to the current task or conversation.
- **Long-term memory:** Information stored for future retrieval.

Not every agent requires a separate long-term memory system.

### 3.4 Goal

A goal describes what the AI Agent is expected to accomplish.

Example:

"Find three affordable hotels in Bangalore and compare their prices."

The agent uses the goal to guide its decisions and actions.

---

## 4. Basic AI Agent Workflow

```mermaid
flowchart TD
    A[User provides a goal] --> B[LLM understands the request]
    B --> C[Agent decides what to do]
    C --> D{Is a tool needed?}
    D -->|Yes| E[Select and use a tool]
    E --> F[Observe tool result]
    F --> C
    D -->|No| G[Generate final response]
    G --> H[User receives the result]
```

This is a simplified conceptual workflow. Real agents may have additional planning, validation, safety and approval steps.

---

## 5. Example: Calculator AI Agent

User request:

"Calculate the total cost of three laptops costing ₹40,000 each."

Calculation:

```python
price = 40000
quantity = 3

total = price * quantity

print(total)
```

Output:

```text
120000
```

An AI Agent could recognize that a calculation is required, select a calculator tool, execute the calculation and return the result.

---

## 6. Important Terminology

| Term | Meaning |
|---|---|
| AI | Artificial Intelligence |
| LLM | Large Language Model |
| Agent | Goal-oriented AI system capable of taking actions |
| Tool | External capability an agent can use |
| Memory | Information retained or retrieved by an agent |
| Workflow | A sequence of steps used to complete a task |
| API | Application Programming Interface |
| Agentic AI | AI systems designed to perform goal-oriented tasks with varying levels of autonomy |

---

## 7. Important Concepts to Remember

- An AI Agent works towards a goal.
- An LLM can act as the brain of an agent.
- Tools allow an agent to interact with external systems.
- Memory can help an agent retain useful information.
- Agents can perform multi-step tasks.
- An agent's autonomy must be controlled through permissions and safeguards.

---

## 8. Common Misconceptions

1. **Every chatbot is an AI Agent.**

   Not necessarily. A chatbot can simply generate responses without performing agentic actions.

2. **Every AI Agent needs memory.**

   Not necessarily. Some agents operate without persistent memory.

3. **An AI Agent is always fully autonomous.**

   No. Agents can operate with user supervision and approval.

4. **An LLM and an AI Agent are the same thing.**

   No. An LLM is a model; an agent is a system that uses a model and potentially other components to accomplish goals.

---

## 9. Revision Summary

An AI Agent is a goal-oriented system that can understand instructions, decide on actions, use tools, observe results and work towards completing tasks.

The four useful concepts to remember are:

- Brain
- Tools
- Memory
- Goal

---

## 10. Practice Questions

1. What is an AI Agent?
2. What is the difference between a chatbot and an AI Agent?
3. What role does an LLM play in an AI Agent?
4. Why do AI Agents need tools?
5. What is the difference between short-term and long-term memory?

---

## 11. Mini Project

### Project: Basic Calculator

**Objective:** Build a simple Python calculator that accepts two numbers and performs addition, subtraction, multiplication and division.

**Concepts to learn:**

- Variables
- User input
- Functions
- Conditional statements
- Arithmetic operators

This is a foundational programming exercise, not yet a complete AI Agent.

---

## 12. Further Learning

- [DeepLearning.AI](https://www.deeplearning.ai/)
- [Hugging Face Agents Course](https://huggingface.co/learn/agents-course/)
- [LangGraph Documentation](https://docs.langchain.com/oss/python/langgraph/overview)

---

## 13. Lesson Metadata

| Field | Value |
|---|---|
| Learning Track | Agentic AI |
| Lesson | 01 |
| Topic | Introduction to AI Agents |
| Difficulty | Beginner |
| Status | Introduction completed; exercises pending |
| Next Lesson | AI vs ML vs Deep Learning |
