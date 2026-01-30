# Cloudflare Product Insights - Friction Log

**Instructions**: As you build the prototype, document any friction points you encounter. Use the format below for each insight. Aim for 3-5 insights total.

---

## Insight 1: [Title - Brief name of the issue]

**Problem**: 
[Describe what happened. Was it a technical bug, confusing UI element, or documentation gap? How did it slow you down?]

Examples:
- "When I tried to create a D1 database, the CLI output didn't clearly indicate where to copy the database ID"
- "The Workers AI documentation showed examples for text generation but not for structured output/JSON extraction"
- "The Cloudflare dashboard showed my Worker was deployed, but I couldn't find the live URL easily"

**Suggestion**: 
[As a PM, how would you fix this? Propose specific improvements: UI changes, documentation sections, better error messages, or new features]

Examples:
- "Add a 'Copy Database ID' button right in the CLI output with clear instructions on what to do next"
- "Create a dedicated cookbook section showing common AI use cases like sentiment analysis with example code"
- "Add a prominent 'View Live' button on the Workers deployment success page"

---

## Insight 2: [Title]

**Problem**: 


**Suggestion**: 


---

## Insight 3: [Title]

**Problem**: 


**Suggestion**: 


---

## Insight 4: [Title] (Optional)

**Problem**: 


**Suggestion**: 


---

## Insight 5: [Title] (Optional)

**Problem**: 


**Suggestion**: 


---

## Additional Context (Optional)

Add any other observations about:
- Onboarding experience
- Documentation quality
- Developer experience (DX)
- Dashboard UI/UX
- Error messages
- Performance
- Pricing clarity

---

## Example Insights (for reference)

### Example 1: D1 Database ID Confusion

**Problem**: 
After running \`wrangler d1 create feedback-db\`, I received a database ID in the output, but it wasn't immediately clear that I needed to manually copy this ID into my wrangler.toml file. The CLI output showed the binding configuration but didn't provide clear next steps or indicate this was a manual step. I spent 10 minutes troubleshooting "binding not found" errors before realizing I forgot this step.

**Suggestion**: 
1. Add an interactive prompt: "Would you like to automatically add this binding to wrangler.toml? [y/n]"
2. If yes, automatically update the file
3. If no, show a prominent message: "⚠️ IMPORTANT: Copy the database_id above into your wrangler.toml file under [[d1_databases]]"
4. Include a link to relevant docs for manual setup

### Example 2: Workers AI Model Discovery

**Problem**: 
When setting up Workers AI, I wasn't sure which AI model to use for sentiment analysis. The documentation lists all available models, but doesn't categorize them by use case (sentiment analysis, text generation, image processing, etc.). I had to read through individual model descriptions to find \`llama-3.1-8b-instruct\` was suitable for my needs.

**Suggestion**: 
Create a "Model Selector" tool on the Workers AI docs page:
- User selects their use case from a dropdown (e.g., "Sentiment Analysis", "Text Summarization", "Code Generation")
- Tool recommends 2-3 best models with pros/cons
- Show expected latency and token costs for each
- Include copy-paste ready code snippets for each use case

### Example 3: Local vs Remote D1 Testing Confusion

**Problem**: 
When running \`wrangler dev\`, my D1 queries failed because I had only created the database remotely. The error message "D1_ERROR: no such table: feedback" didn't indicate whether this was a local vs remote issue. I wasn't aware I needed to separately initialize the schema for local development. The documentation mentioned this but it was buried in a separate page.

**Suggestion**: 
1. When \`wrangler dev\` detects a D1 binding, show a check: "✓ Remote D1 database found" or "⚠️ Local D1 database not initialized"
2. Add a \`--init-local-d1\` flag that auto-creates local database with same schema as remote
3. Include a prominent callout in the D1 quick start guide: "💡 Remember: Local dev requires separate database initialization"
4. Show a helpful error: "D1_ERROR: Table not found. Did you initialize your local database? Run: wrangler d1 execute DB --local --file=schema.sql"
