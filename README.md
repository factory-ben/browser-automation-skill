# Browser Automation Skill for Factory

This repository contains a **Browser Automation Skill** for the [Factory CLI](https://factory.ai). It enables your Droids to browse the web, scrape data, and automate interactions using the [Stagehand](https://github.com/browserbase/stagehand) framework.

## What does this skill do?

This skill teaches your Droid how to write and execute browser automation scripts using Stagehand. Instead of just "browsing" via a black box, the Droid writes actual TypeScript code to:
*   **Navigate** to URLs.
*   **Extract** structured data (JSON) using AI.
*   **Act** on pages (click, type, scroll).
*   **Observe** the page state.

## Installation

### 1. Clone into your skills directory
You can install this skill globally (personal) or per-project.

**Personal (available in all projects):**
```bash
mkdir -p ~/.factory/skills
git clone https://github.com/your-username/browser-automation-skill.git ~/.factory/skills/browser-automation
```

**Project-specific (shared with team):**
```bash
mkdir -p .factory/skills
git clone https://github.com/your-username/browser-automation-skill.git .factory/skills/browser-automation
```

### 2. Install Dependencies
The Droid will write scripts that require these packages. Install them in your project:

```bash
npm install @browserbasehq/stagehand zod dotenv
# or
pnpm add @browserbasehq/stagehand zod dotenv
```

### 3. Set Environment Variables
You need an LLM provider key (Anthropic or OpenAI) for Stagehand's AI features.

```bash
export ANTHROPIC_API_KEY="sk-..."
# or
export OPENAI_API_KEY="sk-..."
```

*(Optional)* For cloud browsing (avoiding local Chrome), use [Browserbase](https://browserbase.com):
```bash
export BROWSERBASE_API_KEY="bb-..."
```

## Usage

Once installed, just ask your Droid naturally:

> "Go to news.ycombinator.com and extract the top 5 headlines and links."

> "Login to my-site.com using these credentials and take a screenshot of the dashboard."

The Droid will detect the intent, reference `SKILL.md`, and generate/run a Stagehand script to complete the task.

## Structure

*   `SKILL.md`: The main playbook for the Droid.
*   `setup-guide.md`: Instructions for environment setup.
*   `examples.md`: Code snippets for common automation patterns.

## License

MIT
