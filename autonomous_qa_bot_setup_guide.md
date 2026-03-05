# Antigravity QA Bot: The "Done For You" Setup Guide

If you just downloaded Antigravity and want it to build an **autonomous testing bot** for your platform—without writing code yourself—this guide is for you.

We are going to give Antigravity a few **Master Prompts**. This tells the AI to create a loop where it orchestrates an entire fleet of AI browser agents, working simultaneously to click through your website, write automated tests, and map everything infinitely faster.

---

## 🛠️ Step 1: Tell Antigravity to Set Up the Environment

First, we need the main AI to install the testing engine (Playwright). Open Antigravity and send this prompt:

> **"Please create a folder called `testbot`. Inside it, initialize a new Node.js project and install Playwright by running `npm init -y`, `npm install -D @playwright/test @types/node dotenv`, and `npx playwright install chromium`. Then, write a `playwright.config.ts` file that saves all test artifacts (screenshots, videos, and traces) into a folder named `qa-artifacts/`."**

Antigravity will run the commands and set up your folder.

---

## 🔒 Step 2: Secure Your Credentials (The Safe Way)

To keep your passwords safe, ask Antigravity to create an environment variables file. Send this prompt:

> **"Please create a `.env` file in the `testbot` directory. Inside it, add `QA_EMAIL=` and `QA_PASSWORD=`. Create a `.gitignore` file and add `.env` to it so it remains private."**

After Antigravity creates the file, manually go into the new `.env` file on your computer and type out your actual email and password next to the equals signs.

---

## 🌐 Step 3: The "Swarm" Master Prompt (Extreme Speed)

Now for the magic. Instead of having one AI slowly click through pages sequentially, we will instruct the main AI to become a "manager" that spawns up to **20 parallel subagents** at the exact same time.

Copy and paste this exact prompt into Antigravity, replacing the brackets `[...]` with your info:

> **"I want you to act as the primary orchestrator to achieve comprehensive, autonomous QA for my platform at `[YOUR URL HERE]`.**
> 
> **Read the login credentials securely from the `.env` file we created (`QA_EMAIL` and `QA_PASSWORD`).**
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

## 🧠 How the AI Swarm Works (For Your Understanding)

Once you send that prompt, Antigravity acts as a project manager:

1. **Orchestration**: It finds 20 different links on your dashboard and fires off 20 invisible browsers simultaneously to explore them all at once.
2. **Deep Delegation**: If Subagent A clicks "Settings" and finds 5 complex tabs, Subagent A spawns 5 more sub-sub-agents to test all the tabs instantly.
3. **Action Testing**: The swarm tries to perform real actions across your entire platform (like filling out forms, creating users, or editing data) at blinding speed.
4. **Codification**: As subagents finish, the main AI writes permanent Playwright regression test scripts mimicking exactly what the agents successfully accomplished.
5. **Iteration**: The swarm continues scanning for anything it missed until the entire platform translates into automated test scripts.
