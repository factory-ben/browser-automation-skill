# Browser Automation Examples

Here are common patterns for using Stagehand to automate browser tasks.

## 1. Simple Data Extraction (Scraping)

Extract structured data from a page.

```typescript
import { Stagehand } from "@browserbasehq/stagehand";
import { z } from "zod";

async function scrapePricing() {
  const stagehand = new Stagehand({ env: "LOCAL" });
  await stagehand.init();
  
  try {
    await stagehand.page.goto("https://example.com/pricing");
    
    const pricingSchema = z.object({
      plans: z.array(z.object({
        name: z.string(),
        price: z.string(),
        features: z.array(z.string())
      }))
    });

    const data = await stagehand.page.extract({
      instruction: "Extract all pricing plans and their features.",
      schema: pricingSchema
    });

    console.log(JSON.stringify(data, null, 2));
  } finally {
    await stagehand.close();
  }
}

scrapePricing();
```

## 2. Navigation and Action

Search for something and click a result.

```typescript
import { Stagehand } from "@browserbasehq/stagehand";

async function searchAndClick() {
  const stagehand = new Stagehand({ env: "LOCAL" });
  await stagehand.init();
  
  try {
    await stagehand.page.goto("https://www.google.com");
    
    // Act: Type and Search
    await stagehand.page.act({
      action: "Search for 'Browserbase' and press Enter"
    });
    
    // Observe: Find elements
    // (Stagehand handles waiting automatically)
    
    // Act: Click the first non-ad result
    await stagehand.page.act({
      action: "Click on the first organic result for Browserbase.com"
    });
    
    console.log("Current URL:", stagehand.page.url());
  } finally {
    await stagehand.close();
  }
}

searchAndClick();
```

## 3. Authenticated Workflow (Login)

```typescript
import { Stagehand } from "@browserbasehq/stagehand";

async function login() {
  const stagehand = new Stagehand({ env: "LOCAL" });
  await stagehand.init();
  
  try {
    await stagehand.page.goto("https://github.com/login");
    
    await stagehand.page.act({
      action: "Fill in the username field with process.env.GITHUB_USER"
    });
    
    await stagehand.page.act({
      action: "Fill in the password field with process.env.GITHUB_PASS"
    });
    
    await stagehand.page.act({
      action: "Click the Sign in button"
    });
    
    // Check if login succeeded
    const isLoggedIn = await stagehand.page.observe({
      instruction: "Am I logged in?"
    });
    
    console.log("Logged in:", isLoggedIn);
  } finally {
    await stagehand.close();
  }
}
```

## 4. Using Browserbase (Cloud)

Switch to `env: "BROWSERBASE"` to run in the cloud.

```typescript
const stagehand = new Stagehand({
  env: "BROWSERBASE",
  apiKey: process.env.BROWSERBASE_API_KEY,
  projectId: process.env.BROWSERBASE_PROJECT_ID,
});
```
