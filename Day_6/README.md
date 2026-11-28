# Day 6 – Workflows, Agents & LangGraph

## 📚 Overview

Day 6 focuses on building AI applications using **workflows, agents, state, nodes, edges, routing, planning, and streaming**.

The key idea is:

> **A workflow controls the path, while an agent can decide what to do within its assigned task.**

---

# 📌 Day 6 Summary

| Idea | One Line | Analogy |
|---|---|---|
| **Workflow vs Agent** | You fix the path vs the model chooses it | Train vs auto-rickshaw |
| **Planning** | CoT, ReAct, Plan-and-Execute | Show working, taste as you cook, wedding checklist |
| **Plain Router** | Classify once, then use if/else | Hospital reception |
| **State** | One shared dict; nodes return only what they change | Job card at a service centre |
| **Nodes and Edges** | Steps and arrows, START to END, then compile | Metro map |
| **Conditional Edges** | A function picks the next node | Traffic police at a junction |
| **Draw and Stream** | Picture of the graph; one update per step | Ball-by-ball replay |
| **Agents in a Workflow** | Workflow routes, focused agents handle | College office departments |

---

# 1. Workflow vs Agent

## Workflow

In a workflow, **you decide the path**.

Example:

```text
START
  ↓
Classify Question
  ↓
 ┌───────────┐
 ↓           ↓
FAQ        Order
 ↓           ↓
Answer     Order
 ↓           ↓
END         END
```

The developer explicitly defines the route.

### Analogy

🚆 **Train**

A train follows a predefined route and stops at specific stations.

---

## Agent

An agent can decide what action to take based on the situation.

```text
User
 ↓
Agent
 ↓
Think / Decide
 ↓
Choose Tool
 ↓
Observe Result
 ↓
Decide Again
```

### Analogy

🛺 **Auto-rickshaw**

You give the destination, but the driver can choose the route.

---

## Main Difference

| Workflow | Agent |
|---|---|
| Developer controls the path | Model decides the next action |
| Predictable | More flexible |
| Easier to test | More difficult to control |
| Good for fixed processes | Good for dynamic tasks |

---

# 2. Planning

Planning means deciding **what needs to be done and in what order**.

There are different approaches.

---

## A. Chain of Thought (CoT)

The model works through a problem step by step.

### Analogy

🧮 **Show your working**

For example:

```text
Question
   ↓
Step 1
   ↓
Step 2
   ↓
Step 3
   ↓
Answer
```

The important idea is that reasoning is performed before reaching the answer.

---

# 3. ReAct

**ReAct = Reason + Act**

The agent alternates between thinking and taking actions.

```text
Question
   ↓
Reason
   ↓
Action / Tool
   ↓
Observation
   ↓
Reason
   ↓
Action
   ↓
Answer
```

### Example

Customer asks:

> "What is the price of a chocolate cake?"

The agent may:

```text
Question
   ↓
Decide price is needed
   ↓
Call get_price()
   ↓
Receive ₹500
   ↓
Answer customer
```

### Analogy

🍳 **Taste as you cook**

You don't prepare everything blindly. You cook, taste, observe, adjust, and continue.

---

# 4. Plan-and-Execute

Here the agent first creates a plan and then executes the plan.

### Flow

```text
User Request
      ↓
   Create Plan
      ↓
 ┌────┼────┐
 ↓    ↓    ↓
Task1 Task2 Task3
 └────┼────┘
      ↓
   Final Result
```

### Example

Planning a wedding:

```text
1. Book venue
2. Arrange food
3. Send invitations
4. Arrange decoration
5. Confirm guests
```

### Analogy

💍 **Wedding checklist**

First make the checklist, then complete the tasks.

---

# 5. Plain Router

A plain router makes a simple decision about where the request should go.

### Example

```text
User Message
      ↓
   Classifier
      ↓
 ┌────┼─────┐
 ↓    ↓     ↓
FAQ Order Other
 ↓    ↓     ↓
FAQ  Order Greeting
```

The classifier decides the category once.

Then normal `if/else` or conditional routing handles the request.

### Example

```python
def route(state):
    if state["intent"] == "faq":
        return "faq"
    elif state["intent"] == "order":
        return "order"
    else:
        return "other"
```

### Analogy

🏥 **Hospital reception**

The receptionist identifies your requirement and sends you to the correct department.

---

# 6. State

**State** is the shared information that moves through the workflow.

Example:

```python
class BakeryState(TypedDict):
    message: str
    intent: str
    reply: str
```

The state may contain:

```text
message → Customer's question
intent  → FAQ / order / other
reply   → Final response
```

---

## Nodes Update State

A node should return only the information it changes.

Example:

```python
def classify(state):
    return {
        "intent": "faq"
    }
```

Another node:

```python
def answer_faq(state):
    return {
        "reply": "Chocolate cake costs ₹500."
    }
```

The shared state becomes:

```text
message
   ↓
intent
   ↓
reply
```

### Analogy

🔧 **Job card at a service centre**

Different employees update different sections of the same job card.

---

# 7. Nodes and Edges

LangGraph represents a workflow using **nodes and edges**.

### Node

A node performs a task.

Examples:

```text
classify
faq
order
other
```

### Edge

An edge connects nodes.

Example:

```text
START → classify → faq → END
```

---

## Basic LangGraph Structure

```python
builder = StateGraph(BakeryState)

builder.add_node("classify", classify)
builder.add_node("faq", answer_faq)
builder.add_node("order", take_order)

builder.add_edge(START, "classify")
builder.add_edge("faq", END)
builder.add_edge("order", END)
```

Finally:

```python
graph = builder.compile()
```

### Analogy

🚇 **Metro map**

- Stations = Nodes
- Railway connections = Edges
- Starting station = START
- Destination = END

---

# 8. Conditional Edges

A conditional edge allows the workflow to choose the next node dynamically.

Example:

```python
def route(state):
    return state["intent"]
```

Then:

```python
builder.add_conditional_edges(
    "classify",
    route,
    {
        "faq": "faq",
        "order": "order",
        "other": "other"
    }
)
```

### Flow

```text
              classify
                  │
             route(state)
                  │
       ┌──────────┼──────────┐
       ↓          ↓          ↓
      FAQ       ORDER       OTHER
       ↓          ↓          ↓
      END        END        END
```

### Analogy

🚦 **Traffic police at a junction**

The traffic officer determines which direction you should take.

---

# 9. Draw the Graph

LangGraph can visualize the workflow.

```python
from IPython.display import Image, display

display(
    Image(graph.get_graph().draw_mermaid_png())
)
```

This produces a visual representation similar to:

```text
START
  ↓
classify
  ↓
 ┌───────┬────────┐
 ↓       ↓        ↓
faq    order    other
 ↓       ↓        ↓
END     END      END
```

### Why visualize?

It helps you:

- Understand the workflow
- Find missing connections
- Debug routing
- Explain your architecture
- Present the project

### Analogy

🗺️ **Metro map**

Instead of reading every instruction, you can see the entire route.

---

# 10. Stream the Graph

Instead of waiting for the entire workflow to finish, you can observe updates as each node executes.

Example:

```python
for step in graph.stream(
    state,
    stream_mode="updates"
):
    print(step)
```

Output may look like:

```text
{'classify': {'intent': 'faq'}}

{'faq': {'reply': 'Chocolate cake costs ₹500.'}}
```

This lets you see what happens **step by step**.

### Analogy

🏏 **Ball-by-ball replay**

Instead of seeing only the final score, you see every ball and what happened during the match.

---

# 11. Agents Inside a Workflow

A powerful architecture combines a **workflow** with specialized **agents**.

The workflow decides **which department should handle the request**.

The agent handles the detailed task.

### Example: Bakery

```text
                    Customer
                       ↓
                 Main Workflow
                       ↓
                 Intent Router
                 /      |      \
                /       |       \
               ↓        ↓        ↓
           FAQ Agent  Order     Other
                      Agent
               ↓        ↓        ↓
          Search FAQ   Tools    Greeting
               ↓        ↓
               └────┬───┘
                    ↓
                  Reply
```

---

## FAQ Agent

The FAQ agent handles:

- Prices
- Timings
- Policies
- Delivery information
- Product information

Possible tools:

```text
search_faq
get_price
is_open
```

---

## Order Agent

The order agent handles:

- Customer name
- Cake item
- Quantity
- Pickup date
- Order total
- Saving the order

Possible tools:

```text
get_price
log_order
```

---

# 12. Why Use Agents Inside a Workflow?

Instead of creating one huge agent that knows everything:

```text
❌ One giant agent
       ↓
Orders + FAQ + Payments + Support + Everything
```

Use focused agents:

```text
                Workflow
                    ↓
        ┌───────────┼───────────┐
        ↓           ↓           ↓
    FAQ Agent   Order Agent  Support Agent
        ↓           ↓           ↓
    FAQ tools   Order tools  Support tools
```

### Benefits

- Easier to understand
- Easier to test
- Easier to debug
- Clear responsibilities
- Better tool organization
- More predictable behavior

### Analogy

🏫 **College office departments**

A student doesn't ask one employee to handle everything.

Instead:

- Admissions → Admissions department
- Fees → Accounts department
- Exams → Examination department
- Certificates → Academic department

The main office routes the student to the correct department.

---

# 13. Workflow + Agent Architecture

A practical AI application can combine everything:

```text
                         USER
                          ↓
                    MAIN WORKFLOW
                          ↓
                    CLASSIFIER
                          ↓
                  CONDITIONAL ROUTER
                 /          |          \
                ↓           ↓           ↓
           FAQ AGENT    ORDER AGENT   OTHER
                ↓           ↓           ↓
             Tools        Tools      Response
                ↓           ↓
           RAG / Search    Database
                ↓           ↓
                 └─────┬─────┘
                       ↓
                    RESPONSE
                       ↓
                      END
```

---

# 14. Workflow vs Agent – Quick Comparison

| Feature | Workflow | Agent |
|---|---|---|
| Path | Fixed by developer | Decided by model |
| Control | High | Lower |
| Predictability | High | Variable |
| Best for | Structured tasks | Dynamic tasks |
| Example | FAQ → answer | Decide which tool to use |
| Analogy | Train | Auto-rickshaw |

---

# 15. Day 6 Key Takeaways

1. A **workflow** follows a predefined path.
2. An **agent** can decide what action to take.
3. **Planning** helps break complex tasks into steps.
4. **ReAct** combines reasoning and actions.
5. **Plan-and-Execute** creates a plan before execution.
6. A **router** directs requests to the correct node.
7. **State** stores shared information between nodes.
8. **Nodes** perform tasks.
9. **Edges** connect nodes.
10. **Conditional edges** choose the next node dynamically.
11. `START` begins the workflow.
12. `END` finishes the workflow.
13. `compile()` turns the builder into an executable graph.
14. `draw_mermaid_png()` helps visualize the graph.
15. `stream()` lets you watch execution step by step.
16. Specialized agents can be placed inside a larger workflow.

---

# 🏁 Day 6 Final Summary

> **Use workflows when you know the path, use agents when the model needs to decide, and combine them when you need both control and flexibility.**

### The overall pattern

```text
Workflow
   ↓
Route
   ↓
Focused Agent
   ↓
Tools / Knowledge / Memory
   ↓
Answer
```

**Day 6 core idea:**

> **The workflow is the manager. The focused agents are the departments.**
