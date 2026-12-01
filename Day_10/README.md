# Day 10: Multi-Agent System Design

## Overview

This task focuses on designing a multi-agent system by first understanding the problem, defining clear agent roles, and controlling how agents work together.

## Key Concepts

- **Design from Problems:** Identify pain points, user groups, and required roles before building the system.
- **Role Cards:** Define each agent's job, tools, inputs, outputs, approvals, and limitations.
- **State Contract:** Define shared state clearly, with one responsible writer for each important key.
- **Project Structure:** Organize the project into `tools → agents → team → app`.
- **Supervisor:** Controls which agent should work next and receives the results from each agent.
- **Decision Making:** Use code for fixed rules and use the AI model for judgement-based decisions.
- **Recursion Limit:** Prevent agents from running endlessly by setting a safe execution limit.
- **Logging:** Record important decisions, actions, and reasons for debugging and tracking.

## Goal

Build a clear and controlled multi-agent architecture where each agent has a specific responsibility and the supervisor manages the overall workflow.

## Basic Flow

```text
Problem
   ↓
Roles
   ↓
Agents
   ↓
Supervisor
   ↓
Decision
   ↓
Logging
```

## Result

The system becomes easier to understand, test, debug, and maintain because every agent has a clear role and the supervisor controls the workflow.
