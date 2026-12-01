# Day 7–9: Approval Workflow

## Overview

This task focuses on moving the project from **Google Colab to VS Code** and building a safe **human approval workflow using LangGraph**.

### Key Concepts

- **Colab → VS Code:** Work with a real project folder, terminal, `.env` file, and local environment.
- **venv and Secrets:** Use a virtual environment for libraries and `.gitignore` to protect API keys and secrets.
- **Splitting Agents:** Divide work between different agents based on their tools, rules, and permissions.
- **Hand-off:** One node writes a checked state value, and the next node reads it.
- **Checkpoints:** Save the graph state after each step using a `thread_id`.
- **Human in the Loop:** A human approves important actions such as payments or customer messages.
- **interrupt / resume:** Pause the graph using `interrupt()` and continue it using `Command(resume=...)`.
- **Approval Graph:** Important actions can happen only after the required human approval.

## Goal

Build a LangGraph workflow where an order is processed, sent for human approval, and then either approved and continued or declined.

## Flow

```text
Sales → Owner Approval → Approved → Operations
                    ↓
                 Declined
                    ↓
                 Decline
```

## Result

The workflow demonstrates how LangGraph can combine **agents, checkpoints, human approval, and safe decision-making** in a real application.
