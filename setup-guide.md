# Setup Guide for Browser Automation

To use this skill, you need to set up the **Stagehand** framework and **Browserbase** (optional, for cloud browsing).

## Prerequisites

- Node.js 18+ or Python 3.10+
- An API Key for an LLM provider (Anthropic or OpenAI)
- (Optional) A Browserbase API Key for cloud execution

## Installation

### TypeScript / Node.js (Recommended)

1.  **Install Stagehand**:
    ```bash
    npm install @browserbasehq/stagehand zod dotenv
    # or
    pnpm add @browserbasehq/stagehand zod dotenv
    ```

2.  **Configure Environment**:
    Create a `.env` file or export variables:
    ```bash
    export ANTHROPIC_API_KEY="sk-..."
    # or
    export OPENAI_API_KEY="sk-..."
    
    # Optional: For cloud browsing
    export BROWSERBASE_API_KEY="bb-..."
    ```

### Python

1.  **Install Stagehand**:
    ```bash
    pip install stagehand-sdk
    ```

2.  **Configure Environment**:
    ```bash
    export OPENAI_API_KEY="sk-..."
    export BROWSERBASE_API_KEY="bb-..."
    ```

## Configuration

Initialize Stagehand in your code:

```typescript
import { Stagehand } from "@browserbasehq/stagehand";
import { z } from "zod";
import dotenv from "dotenv";

dotenv.config();

export async function getBrowser() {
  const stagehand = new Stagehand({
    env: "LOCAL", // or "BROWSERBASE"
    // verbose: 1,
    // debugDom: true,
  });
  
  await stagehand.init();
  return stagehand;
}
```
