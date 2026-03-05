# 🤖 AntiGravity Prompts Library

This document contains the exact prompts you need to copy and paste into Antigravity to orchestrate various levels of autonomous testing. 

Replace all bracketed placeholders (e.g., `[YOUR URL HERE]`) with your specific application details before submitting.

---

## 1. The Swarm Prompt (Massive Parallel Auto-Mapping)
*Best for: Mapping a brand new application as fast as possible utilizing up to 20 concurrent AI agents.*

> **"I want you to act as the primary orchestrator to achieve comprehensive, autonomous QA for my platform at `[YOUR URL HERE]`.**
> 
> **Read the login credentials securely from the `.env` file (`QA_EMAIL` and `QA_PASSWORD`).**
>
> **Your goal is to map the entire application by systematically navigating every accessible dashboard, menu, and user flow, but you must do it FAST.**
>
> **Create a continuous massive-parallel loop where you:**
> **1. Launch up to 20 concurrent AI browser subagents simultaneously. Assign each subagent a different module, page, or link to test on the platform.**
> **2. Instruct these subagents that if they discover deep pages with complex forms, they are allowed to spawn sub-sub-agents to test those specific deep paths simultaneously.**
> **3. Every agent must interact with its assigned page like a real user (try to Create, Read, Update, and Delete data/records).**
> **4. Every agent must take screenshots of what they observe and handle blank pages by reloading.**
> **5. As the agents complete their tasks, they must return the exact Playwright selectors back to you (the manager). You will then consolidate their findings and generate comprehensive Playwright TypeScript tests (`.spec.ts`) inside the `tests/` folder.**
>
> **Keep determining the next un-mapped pages automatically and spawn new waves of subagents for them. Continue this swarm until no new application states or modules are found. Finally, run the entire completed test suite to ensure all generated tests pass and produce artifacts in the `qa-artifacts/` folder."**

---

## 2. The Sequential Full-Sweep Prompt (Careful Single-Agent)
*Best for: Slower, sequential mapping where you want to watch the AI navigate one page at a time without overwhelming the server.*

> **"I want to achieve comprehensive, autonomous QA for my platform at `[YOUR URL HERE]`.**
> 
> **Read the login credentials securely from the `.env` file (`QA_EMAIL` and `QA_PASSWORD`).**
>
> **Sign in using these credentials. Once authenticated, act as an autonomous QA explorer using a single browser subagent. Map the entire application sequentially by navigating every accessible dashboard, menu, and user flow one by one.**
>
> **Create a continuous loop where you:**
> **1. Launch the subagent to click into a new unexplored section of the app.**
> **2. Interact with the page just like a real user (try to Create, Read, Update, and Delete data/records).**
> **3. If a page is blank or hangs, reload it before continuing.**
> **4. Take screenshots of what you observe and analyze the UI.**
> **5. Generate a comprehensive Playwright TypeScript test (`.spec.ts`) inside the `tests/` folder covering the exact clicks, ARIA labels, and data entry you just performed.**
>
> **Keep determining the next steps of testing automatically. Continue exploring and writing scripts sequentially until no new application states are found. Finally, run the entire test suite."**

---

## 3. Specific Workflow Template (Targeted Feature Testing)
*Best for: Testing a specific feature (like a checkout flow, onboarding, or specific form) rather than mapping the whole site.*

> **"I need you to generate an automated Playwright test for a very specific workflow on my platform at `[YOUR URL HERE]`.**
>
> **Read the login credentials securely from the `.env` file (`QA_EMAIL` and `QA_PASSWORD`).**
>
> **Launch a browser subagent and navigate directly to the `[MODULE NAME]` section.**
> **Your specific objective is to test the following flow:**
> **1. [ACTION 1: E.g., Open the Create User modal]**
> **2. [ACTION 2: E.g., Fill out the first name, last name, and role dropdown]**
> **3. [ACTION 3: E.g., Submit the form and assert that a success toast appears]**
>
> **Once the subagent successfully completes and verifies this flow, write the exact steps, robust ARIA selectors, and assertions into a new Playwright file named `tests/[WORKFLOW_NAME].spec.ts`. Execute this single test file to confirm it passes."**
