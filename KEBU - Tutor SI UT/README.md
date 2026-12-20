# KEBU - Tutor UT (AI Tutor Agent)

**KEBU - Tutor UT** is a low-code workflow-based **AI Agent** prototype (built with Langflow) designed to help Universitas Terbuka students (specifically in the Information Systems program) understand course materials based on uploaded documents/modules.

## Project Objective
This project was created as a **Capstone Project submission** for the **Hacktiv8 x IBM** program. Its main objective is to implement a basic *AI Agent* architecture capable of acting as an interactive virtual tutor grounded in the reference files provided by the user.

## Architecture & Workflow
The system is built using **Langflow** with a basic agentic flow:

![KEBU Tutor UT Workflow](assets/Workflow%20KEBU%20-%20Tutor%20SI%20UT.png)

```text
[Prompt Template] ──► (Agent Instructions) ─┐
[Read File]       ──► (Tools / Raw Content) ├──► [Agent (gemini-3.8-flash)] ──► [Chat Output]
[Chat Input]      ──► (User Input)         ─┘
```