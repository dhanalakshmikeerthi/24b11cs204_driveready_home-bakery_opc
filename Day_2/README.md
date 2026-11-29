# CareerCrew AI — Day 2

## Task 2: CareerCrew Tools

Day 2 focuses on building useful tools that CareerCrew can use for student career management.

## Day 2 Objective

The objective is to create tools for skill extraction, skill-gap analysis, job matching, and application tracking.

## What I Built

- Created a skill extraction tool
- Created a skill-gap analysis tool
- Created a job matching tool
- Created an application tracking tool
- Created an application status tool
- Converted important functions into LangChain tools
- Created a CareerCrew tool registry
- Tested each tool with sample student data

## Tools Created

| Tool | Purpose |
|---|---|
| `extract_skills()` | Extract skills from student information |
| `calculate_skill_gap()` | Find matched and missing skills |
| `match_job()` | Find suitable jobs based on student skills |
| `add_application()` | Add a job application |
| `get_application_status()` | Check application status |

## Day 2 Workflow

```text
Student Information
        ↓
CareerCrew Tools
        ↓
Skill Extraction
        ↓
Skill Gap Analysis
        ↓
Job Matching
        ↓
Application Tracking
```

## Technologies Used

- Python
- Google Gemini
- LangChain
- Pydantic
- Google Colab

## Output

CareerCrew can now perform basic career-related operations using reusable tools.
