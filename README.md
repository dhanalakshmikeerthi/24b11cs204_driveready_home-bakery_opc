# 🎯 CareerCrew AI

### **Your AI Placement Team — Working for You**

CareerCrew AI is a multi-agent AI career assistant designed to help students move from **skill assessment → job matching → skill-gap analysis → interview preparation → application tracking**.

Instead of using one general-purpose chatbot, CareerCrew uses a team of specialized AI agents coordinated by a **Supervisor Agent**.

---

## 🚀 Problem Statement

Students often have to manage their entire job-search process themselves:

- Understanding their current skills
- Improving their resume
- Finding suitable job roles
- Identifying missing skills
- Preparing for interviews
- Tracking job applications
- Following up on opportunities

Existing tools usually solve only one part of this process.

### The problem

> **Students need a coordinated career-support system, not just another chatbot.**

---

## 💡 Solution

CareerCrew AI acts like a **virtual placement team** for every student.

The student interacts with one system, while the Supervisor Agent decides which specialized agent should handle each task.

```text
                         👩‍🎓 STUDENT
                              │
                              ▼
                    🎯 SUPERVISOR AGENT
                         Career Manager
                              │
          ┌───────────────────┼───────────────────┐
          │                   │                   │
          ▼                   ▼                   ▼
    👤 PROFILE AGENT     🔎 JOB MATCH AGENT   🎤 INTERVIEW AGENT
          │                   │                   │
     Resume / Skills      Job Matching        Mock Interview
     Skill Analysis       Skill Gap           Questions
     Profile Building    Requirements        Feedback
          │                   │                   │
          └───────────────────┼───────────────────┘
                              │
                              ▼
                    📊 APPLICATION AGENT
                              │
                     Application Tracking
                              │
                              ▼
                        FINAL RESPONSE
```

---

# 🤖 AI Agents

## 1. 🎯 Supervisor Agent — Career Manager

The Supervisor is the central coordinator.

### Responsibilities

- Understand the student's request
- Identify the required task
- Route the request to the appropriate agent
- Coordinate multiple agents when necessary
- Return the final response

### Example

```text
Student:
"Am I ready for a Java developer role?"

              ↓

        Supervisor Agent

              ↓

     Profile Agent
          +
     Job Match Agent

              ↓

        Final Analysis
```

---

## 2. 👤 Profile Agent

Analyzes the student's career profile.

### Responsibilities

- Extract skills
- Analyze resume information
- Identify strengths
- Identify weaknesses
- Build a structured student profile

### Example

```text
Skills:
Java
SQL
HTML
CSS
JavaScript
React
```

The agent can organize these into a structured career profile.

---

## 3. 🔎 Job Match Agent

Compares the student's skills with job requirements.

### Responsibilities

- Analyze job descriptions
- Match student skills with requirements
- Calculate/estimate match level
- Identify missing skills
- Explain why a job is suitable

### Example

```text
Job Requirements:

Java       ✓
SQL        ✓
Spring Boot ✗
REST API    ✗
Docker      ✗
```

Output:

```text
Match Level: 65%

Missing:
• Spring Boot
• REST APIs
• Docker
```

---

## 4. 🎤 Interview Agent

Prepares the student for interviews.

### Responsibilities

- Generate interview questions
- Conduct mock interviews
- Evaluate answers
- Provide feedback
- Identify weak areas
- Generate follow-up questions

### Example

```text
Interviewer:
"What is the difference between
ArrayList and LinkedList in Java?"

Student:
[Answer]

        ↓

Interview Agent

        ↓

Score: 7/10
Feedback:
Good explanation, but mention
random access complexity.
```

---

## 5. 📊 Application Agent

Helps manage the job-application process.

### Responsibilities

- Record applications
- Track application status
- Store company and role details
- Track interview dates
- Generate application summaries
- Identify pending follow-ups

### Example

```text
Company: ABC Technologies
Role: Java Developer
Status: Interview
Applied: 28 Nov 2026
```

---

# 🧠 Memory

CareerCrew maintains useful student context.

### Example

The student tells the system:

```text
"I prefer backend development."
```

Later:

```text
"Which roles should I apply for?"
```

CareerCrew can use the stored preference when generating recommendations.

### Memory can contain

- Career preferences
- Skills
- Target roles
- Learning goals
- Interview history
- Application information

---

# 📚 RAG / Knowledge

CareerCrew can use Retrieval-Augmented Generation to answer questions using relevant career knowledge rather than relying entirely on the model's memory.

Possible knowledge sources:

```text
Resume guidelines
Interview preparation material
Skill descriptions
Job-role information
Company/job requirements
Career FAQs
```

### RAG Flow

```text
Student Question
       ↓
    Retrieval
       ↓
Relevant Knowledge
       ↓
    Augmented Prompt
       ↓
      LLM
       ↓
    Final Answer
```

### Important principle

> If the required information cannot be found, CareerCrew should clearly say that it cannot find the information instead of inventing an answer.

---

# 🔧 Tools

CareerCrew agents will use tools to perform actual operations.

Possible tools include:

```text
analyze_resume()
extract_skills()
match_job()
calculate_skill_gap()
generate_interview()
evaluate_answer()
add_application()
update_application()
get_application_status()
```

Tools allow the agents to **perform actions instead of only generating text**.

---

# 🔄 Multi-Agent Workflow

CareerCrew uses a workflow to coordinate specialized agents.

```text
                         START
                           │
                           ▼
                    User Request
                           │
                           ▼
                    ┌─────────────┐
                    │ SUPERVISOR  │
                    └──────┬──────┘
                           │
              ┌────────────┼────────────┐
              ▼            ▼            ▼
          PROFILE        JOB MATCH    INTERVIEW
              │            │            │
              └────────────┼────────────┘
                           ▼
                      APPLICATION
                           │
                           ▼
                          END
```

LangGraph will be used to implement the workflow.

---

# 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| **Python** | Core development |
| **Google Gemini** | LLM |
| **LangChain** | LLM and agent framework |
| **LangGraph** | Multi-agent workflow |
| **Pydantic** | Structured data and validation |
| **Vector Database** | RAG / knowledge retrieval |
| **SQLite** | Application and student data |
| **Streamlit** | User interface |
| **Google Colab** | Development and experimentation |
| **GitHub** | Version control and project documentation |

---

# 📅 6-Day Development Plan

## Day 1 — Foundation

Build the basic CareerCrew intelligence layer.

### Topics

- LLM setup
- Gemini
- Prompts
- Messages
- Structured output
- Pydantic
- Intent classification

### Result

```text
User Message
      ↓
LLM
      ↓
Intent
```

---

## Day 2 — Tools

Build CareerCrew's first usable tools.

### Examples

```text
extract_skills()
match_job()
calculate_skill_gap()
add_application()
```

### Result

The AI can perform real operations.

---

## Day 3 — Profile + Job Match Agents

Build the first specialized agents.

### Profile Agent

```text
Resume
  ↓
Skill Extraction
  ↓
Career Profile
```

### Job Match Agent

```text
Job Description
       +
Student Skills
       ↓
Skill Matching
       ↓
Skill Gap
```

---

## Day 4 — Interview + Application Agents

Build:

### Interview Agent

```text
Job Role
   ↓
Interview Questions
   ↓
Student Answer
   ↓
Evaluation
   ↓
Feedback
```

### Application Agent

```text
Company
Role
Date
Status
   ↓
Application Database
```

---

## Day 5 — Supervisor + RAG + LangGraph

Connect everything.

### Build

- Supervisor Agent
- LangGraph StateGraph
- Nodes
- Edges
- Conditional routing
- Memory
- RAG
- Knowledge retrieval
- Agent coordination

### Result

```text
                    SUPERVISOR
                         │
       ┌─────────────────┼─────────────────┐
       ▼                 ▼                 ▼
    PROFILE           JOB MATCH        INTERVIEW
       │                 │                 │
       └─────────────────┼─────────────────┘
                         ▼
                    APPLICATION
```

---

## Day 6 — Final Product

Integrate everything into a polished application.

### Final tasks

- Streamlit UI
- End-to-end testing
- Error handling
- Agent activity display
- Dashboard
- README documentation
- Demo scenario
- Final presentation

---

# 🖥️ Proposed User Interface


┌──────────────────────────────────────────────┐
│                 CAREERCREW AI                │
│          Your AI Placement Team              │
├──────────────────────────────────────────────┤
│                                              │
│  👤 Student Profile                          │
│  Skills: Java • SQL • React • HTML • CSS     │
│                                              │
│  🎯 Career Readiness: 72%                    │
│                                              │
│  Recommended Roles                           │
│  ✓ Java Developer                            │
│  ✓ Backend Developer                         │
│  ✓ Software Engineer                         │
│                                              │
│  Skill Gaps                                  │
│  • Spring Boot                               │
│  • REST APIs                                 │
│  • Docker                                    │
│                                              │
│  Applications: 8                             │
│  Interviews: 2                               │
│  Pending: 5                                  │
│                                              │
├──────────────────────────────────────────────┤
│  Ask CareerCrew:                             │
│  "Prepare me for my Java interview"          │
│                                              │
│                 [ SEND ]                     │
└──────────────────────────────────────────────┘


---

# 🌟 Key Features

- 🤖 Multi-agent AI architecture
- 🎯 Supervisor-based routing
- 👤 Personalized student profile
- 🔎 Job-to-skill matching
- 📚 Skill-gap analysis
- 🎤 AI mock interviews
- 📊 Application tracking
- 🧠 Memory
- 📖 RAG-based knowledge retrieval
- 🛠️ Tool calling
- 🔄 LangGraph workflow
- 📱 Interactive Streamlit interface
- 🌐 Designed for scalable career assistance

---



# 🎯 Project Goal

CareerCrew AI aims to transform the traditional job-search process into an **AI-assisted career workflow** where specialized agents collaborate to provide personalized support.

> **One student. One AI placement team. One career workflow.**

---

# 🔮 Future Enhancements

Possible future versions can include:

- Multilingual career assistance
- Voice-based interaction
- Live job-board integration
- Resume PDF analysis
- LinkedIn profile analysis
- Personalized learning plans
- Company-specific interview preparation
- Automated application reminders
- Analytics and career-progress tracking

---




# 🏁 Final Vision

CareerCrew AI is designed as more than a chatbot.

It is a **virtual AI placement team** where multiple specialized agents collaborate to help a student understand their skills, discover suitable opportunities, prepare for interviews, and manage applications.

### **CareerCrew AI**
> **Your AI Placement Team — Working for You.**
