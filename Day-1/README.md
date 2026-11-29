# CareerCrew AI — Day 1

## Task 1: CareerCrew Foundation

CareerCrew AI is an AI-powered virtual placement team designed to help students with career-related activities such as job matching, interview preparation, skill analysis, and application tracking.

## Day 1 Objective

The objective of Day 1 is to build the basic foundation of CareerCrew using Gemini and structured output.

## What I Built

- Connected Google Gemini with Python
- Created a system prompt for CareerCrew
- Created a structured CareerCrew state
- Used Pydantic for structured output
- Built an intent classifier
- Classified student requests into different categories
- Created a basic response and routing system

## Intent Categories

| Intent | Purpose |
|---|---|
| `profile` | Resume and skill analysis |
| `job_match` | Job matching and skill gap |
| `interview` | Interview preparation |
| `application` | Application tracking |
| `general` | General career questions |

## Day 1 Workflow

```text
Student Message
       ↓
Gemini LLM
       ↓
Intent Classifier
       ↓
CareerCrew Intent
       ↓
Basic Response
```

## Technologies Used

- Python
- Google Gemini
- LangChain
- Pydantic
- Google Colab

## Output

CareerCrew can identify the type of career request made by a student and route it to the appropriate future agent.

## Status

✅ Day 1 Completed

## Next Step

**Day 2:** Build CareerCrew tools for skill extraction, skill-gap analysis, job matching, and application tracking.
