# Feedback Analyzer

AI-powered customer feedback aggregation and analysis tool built for Cloudflare PM Intern Assignment.

## Architecture Overview

This prototype demonstrates a feedback analysis pipeline using:

### Cloudflare Products Used:

1. **Cloudflare Workers** (Required)
   - Serverless compute platform hosting the entire application
   - Handles API routes and serves the dashboard UI
   - Processes ~100 lines of TypeScript with zero cold starts

2. **Workers AI** (Required)
   - Runs Llama 3.1 8B model for sentiment analysis
   - Extracts key themes from feedback using LLM
   - Performs natural language processing on customer feedback

3. **D1 Database** (Required)
   - Serverless SQL database storing feedback entries
   - Structured schema for querying and filtering
   - Fast queries for aggregating feedback by source, date, sentiment

4. **Workflows** (Optional - Configured but not fully implemented)
   - Designed for orchestrating multi-step feedback pipeline
   - Would handle: Receive → Store → Analyze → Notify workflow
   - Demonstrates understanding of stateful workflows

## Features

- 📊 **Real-time Dashboard** - Visual feedback analytics
- 🤖 **AI-Powered Analysis** - Sentiment detection and theme extraction
- 📈 **Multi-Source Aggregation** - Combines feedback from support, Discord, GitHub, etc.
- 💾 **Persistent Storage** - D1 database for structured queries
- 🎨 **Beautiful UI** - Clean, responsive interface

## Setup Instructions

### 1. Install Dependencies

\`\`\`bash
npm install
\`\`\`

### 2. Create D1 Database

\`\`\`bash
wrangler d1 create feedback-db
\`\`\`

This will output a database ID. Copy it and update \`wrangler.toml\`:

\`\`\`toml
[[d1_databases]]
binding = "DB"
database_name = "feedback-db"
database_id = "YOUR-DATABASE-ID-HERE"  # Replace this
\`\`\`

### 3. Initialize Database Schema

\`\`\`bash
wrangler d1 execute feedback-db --remote --command "CREATE TABLE IF NOT EXISTS feedback (id INTEGER PRIMARY KEY AUTOINCREMENT, source TEXT NOT NULL, content TEXT NOT NULL, user TEXT, timestamp TEXT NOT NULL, sentiment TEXT, themes TEXT)"
\`\`\`

### 4. Run Locally

\`\`\`bash
npm run dev
\`\`\`

Visit http://localhost:8787

### 5. Deploy to Cloudflare

\`\`\`bash
npm run deploy
\`\`\`

Your app will be live at \`https://feedback-analyzer.YOUR-ACCOUNT.workers.dev\`

## How to Use

1. **Initialize System** - Click "🚀 Initialize System" to create database tables
2. **Load Mock Data** - Click "📥 Load Mock Data" to populate with sample feedback
3. **Run AI Analysis** - Click "🤖 Run AI Analysis" to analyze sentiment and extract themes
4. **View Results** - See aggregated insights, sentiment breakdown, and key themes

## Mock Data

The prototype includes 8 sample feedback items from various sources:
- Support Tickets
- Discord
- GitHub Issues
- Twitter/X
- Email

## API Endpoints

- \`GET /\` - Dashboard UI
- \`GET /api/init\` - Initialize database
- \`GET /api/seed\` - Load mock data
- \`GET /api/feedback\` - Get all feedback
- \`GET /api/analyze\` - Run AI analysis
- \`POST /api/feedback/add\` - Add new feedback

## Technical Implementation

### Workers AI Integration
Uses \`@cf/meta/llama-3.1-8b-instruct\` model for:
- Sentiment classification (positive/negative/neutral)
- Theme extraction from feedback corpus

### D1 Database Schema
\`\`\`sql
CREATE TABLE feedback (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  source TEXT NOT NULL,
  content TEXT NOT NULL,
  user TEXT,
  timestamp TEXT NOT NULL,
  sentiment TEXT,
  themes TEXT
)
\`\`\`

## Why These Products?

- **Workers**: Serverless, global edge compute - perfect for low-latency API
- **Workers AI**: On-demand ML inference without managing infrastructure
- **D1**: SQL database with zero-config, great for structured feedback data
- **Workflows**: (Planned) Perfect for orchestrating feedback pipeline steps

## Time Investment

- ⏱️ 30 min: Cloudflare platform research
- ⏱️ 90 min: Prototype development
- ⏱️ 30 min: Testing and refinement
- ⏱️ 30 min: Documentation

**Total: ~3 hours**

## Future Enhancements

With more time, I would add:
- Real integrations with Zendesk, Discord, GitHub APIs
- Slack notifications for critical feedback
- Historical trend analysis
- Advanced semantic search with AI Search/RAG
- Workflows for automated feedback routing
