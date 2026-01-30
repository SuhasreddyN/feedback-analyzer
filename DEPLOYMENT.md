# Deployment Guide

## Step-by-Step Deployment Instructions

### Prerequisites
- Node.js installed (v16+)
- Cloudflare account (free tier is fine)
- Wrangler CLI installed

### Step 1: Clone/Setup Project

If you haven't already created the project:

\`\`\`bash
# Create new directory
mkdir feedback-analyzer
cd feedback-analyzer

# Copy all the files from this repository
# Or if starting fresh with CLI:
npm create cloudflare@latest feedback-analyzer
\`\`\`

### Step 2: Install Dependencies

\`\`\`bash
npm install
\`\`\`

### Step 3: Login to Cloudflare

\`\`\`bash
npx wrangler login
\`\`\`

This will open your browser to authenticate with Cloudflare.

### Step 4: Create D1 Database

\`\`\`bash
npx wrangler d1 create feedback-db
\`\`\`

**Important**: Copy the output that looks like:

\`\`\`
[[d1_databases]]
binding = "DB"
database_name = "feedback-db"
database_id = "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
\`\`\`

### Step 5: Update wrangler.toml

Replace the database_id in \`wrangler.toml\`:

\`\`\`toml
[[d1_databases]]
binding = "DB"
database_name = "feedback-db"
database_id = "YOUR-ACTUAL-DATABASE-ID"  # Paste your ID here
\`\`\`

### Step 6: Initialize Database Schema (Remote)

\`\`\`bash
npx wrangler d1 execute feedback-db --remote --command "CREATE TABLE IF NOT EXISTS feedback (id INTEGER PRIMARY KEY AUTOINCREMENT, source TEXT NOT NULL, content TEXT NOT NULL, user TEXT, timestamp TEXT NOT NULL, sentiment TEXT, themes TEXT)"
\`\`\`

### Step 7: Test Locally (Optional)

\`\`\`bash
npm run dev
\`\`\`

Visit http://localhost:8787 to test locally.

**Note**: You'll need to initialize local D1:

\`\`\`bash
npx wrangler d1 execute feedback-db --local --command "CREATE TABLE IF NOT EXISTS feedback (id INTEGER PRIMARY KEY AUTOINCREMENT, source TEXT NOT NULL, content TEXT NOT NULL, user TEXT, timestamp TEXT NOT NULL, sentiment TEXT, themes TEXT)"
\`\`\`

### Step 8: Deploy to Production

\`\`\`bash
npm run deploy
\`\`\`

This will:
1. Build your Worker
2. Upload to Cloudflare's edge network
3. Give you a live URL like: \`https://feedback-analyzer.YOUR-ACCOUNT.workers.dev\`

### Step 9: Test Your Deployed App

1. Visit your deployed URL
2. Click "🚀 Initialize System"
3. Click "📥 Load Mock Data"
4. Click "🤖 Run AI Analysis"
5. View the results!

## Common Issues & Solutions

### Issue: "No such module"
**Solution**: Make sure all files are in the correct locations:
- \`src/index.ts\` - main Worker code
- \`wrangler.toml\` - configuration
- \`package.json\` - dependencies

### Issue: "D1 binding not found"
**Solution**: 
1. Verify your database ID in wrangler.toml
2. Make sure you ran \`wrangler d1 create feedback-db\`
3. Deploy again with \`npm run deploy\`

### Issue: "AI binding not found"
**Solution**: Workers AI should be automatically available. If not:
1. Check your Cloudflare account has Workers AI enabled
2. Verify \`[ai]\` binding exists in wrangler.toml

### Issue: "Rate limit exceeded" on AI calls
**Solution**: The free tier has limits. The app only analyzes 5 feedback items to stay within limits.

## Verification Checklist

Before submitting, verify:

- [ ] App is deployed and accessible via workers.dev URL
- [ ] "Initialize System" button works
- [ ] "Load Mock Data" button populates feedback
- [ ] "Run AI Analysis" button shows sentiment analysis
- [ ] Dashboard displays charts and metrics
- [ ] No console errors in browser

## Screenshots to Take

For your submission PDF, capture:
1. Dashboard with analysis results
2. Cloudflare Workers dashboard showing your deployment
3. Bindings page showing AI and D1 connections
4. D1 database in Cloudflare dashboard

## Getting Your GitHub Repository Ready

\`\`\`bash
# Initialize git
git init

# Add files
git add .

# Commit
git commit -m "Initial commit: Feedback Analyzer for Cloudflare PM assignment"

# Create GitHub repo and push
gh repo create feedback-analyzer --public --source=. --push
# OR manually create on GitHub and push
\`\`\`

## Submission Checklist

Your PDF should include:

1. **Project Links**
   - Deployed URL: \`https://feedback-analyzer.YOUR-ACCOUNT.workers.dev\`
   - GitHub: \`https://github.com/YOUR-USERNAME/feedback-analyzer\`

2. **Architecture Overview**
   - Screenshot of Workers Bindings page
   - Text explanation of products used

3. **Friction Log**
   - 3-5 insights from building experience

4. **Optional: Vibe-coding Context**
   - Which tool you used (Claude, Cursor, etc.)
   - Example prompts

## Need Help?

If you run into issues:
1. Check Cloudflare Docs: https://developers.cloudflare.com
2. Join Cloudflare Discord: https://discord.gg/cloudflaredev
3. Email assignment support: pminternassignment@cloudflare.com
