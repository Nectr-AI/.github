<div align="center">

<img src="https://raw.githubusercontent.com/Nectr-AI/nectr-ai-pr-review-agent/main/nectr-web/public/assets/nectr-icon-72.svg" alt="Nectr" width="72" />

# Nectr

### AI-powered PR reviews, posted as GitHub comments — automatically.

Connect a repo. Every pull request gets a structured AI review with inline suggestions, a verdict, and a confidence score. No bot noise. Just real, actionable feedback.

[![GitHub Repo](https://img.shields.io/badge/nectr--ai--pr--review--agent-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Nectr-AI/nectr-ai-pr-review-agent)
[![Stars](https://img.shields.io/github/stars/Nectr-AI/nectr-ai-pr-review-agent?style=for-the-badge&color=F5C000&labelColor=181717)](https://github.com/Nectr-AI/nectr-ai-pr-review-agent/stargazers)
[![License](https://img.shields.io/github/license/Nectr-AI/nectr-ai-pr-review-agent?style=for-the-badge&color=4ADB4A&labelColor=181717)](https://github.com/Nectr-AI/nectr-ai-pr-review-agent/blob/main/LICENSE)

</div>

---

## What Nectr does

Open a PR → Nectr reviews it in seconds and posts a comment like this:

```
✅ APPROVED  |  Confidence: 87%

Summary
Adds JWT refresh token rotation — correct implementation, edge cases handled.

Issues Found
• [MEDIUM] Missing rate limit on /auth/refresh — could be brute-forced
• [LOW]    Token expiry not logged — hard to debug in production

Inline Suggestions
• app/auth/refresh.py:42 — add @rate_limit(10, per="minute") decorator
• app/auth/refresh.py:67 — log token_id on expiry for audit trail
```

---

## How it works

| Step | What happens |
|------|-------------|
| **1. Sign in** | GitHub OAuth — one click, no password |
| **2. Connect a repo** | Nectr installs a webhook and scans your codebase |
| **3. Open a PR** | AI reviews it instantly and posts a comment |
| **4. Gets smarter** | Neo4j tracks file experts; Mem0 learns your team's patterns |

---

## Built with

`FastAPI` · `Next.js 15` · `Claude Sonnet` · `Neo4j` · `Mem0` · `PostgreSQL` · `GitHub Webhooks`

---

## Self-host in minutes

Nectr is fully open-source. Fork it, add your API keys, deploy to Railway + Vercel.

```bash
git clone https://github.com/Nectr-AI/nectr-ai-pr-review-agent
cp .env.example .env   # fill in ANTHROPIC_API_KEY, GITHUB_PAT, DATABASE_URL
uvicorn app.main:app --reload
```

**→ [Full setup guide](https://github.com/Nectr-AI/nectr-ai-pr-review-agent#fork--self-host)**

---

<div align="center">
  <sub>Built in public · MIT License · PRs welcome</sub>
</div>
