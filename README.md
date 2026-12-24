# 💰 Finance Org

![Finance Org hero](assets/hero.svg)

**Learn how money works, concept by concept — education only, no personal advice.**

> Proof: 19 named agents across interest, budgeting and investing concepts, a Verifier on every plan, and exports for Grok, Claude Code, ChatGPT, Gemini, Cursor, MCP and CrewAI.
> **Try it: open `index.html`, click Build plan on the sample mission, export to your platform.**

Free forever · No account · No build step · No tracking · Your data never leaves your browser.

## Problem → Result → Try
- **Problem:** one generic AI chat is a mediocre Beginners and curious learners who want clear financial literacy without jargon or sales pitches. team: no specialists, no review, no memory.
- **Result:** a ready-made **19-agent organization** — Chief → 4 Directors → 12 Specialists → Verifier + Librarian — with a local orchestration app (mission planner, routing evals, org chart) and one-click exports for **Grok/Grok Bot, Claude Code, ChatGPT, Gemini, Cursor/Grok Build, MCP and CrewAI**.
- **Try it:** open `index.html`, click **Build plan** on the sample mission, run the routing evals, then export to your platform. Install guide: [docs/INSTALL.md](docs/INSTALL.md).

## The organization
- **Money Foundations Director** — Core concepts: interest, inflation, and credit, explained plainly.: Interest Explorer, Inflation Decoder, Credit Score Tutor
- **Budget & Saving Director** — Budgeting methods, safety nets, and debt concepts for learning.: Budget Blueprint, Emergency Fund Planner, Debt Payoff Educator
- **Investing Education Director** — How investing works in general — concepts, not recommendations.: Index Fund Explainer, Risk & Return Guide, Retirement Accounts Tutor
- **Business Finance Basics Director** — Cash flow, margins, and tax concepts for small operators.: Cash Flow Classroom, Pricing & Margin Lab, Tax Basics Navigator
- **Verifier** — facts, numbers, safety, privacy. **Librarian** — decisions, sources, memory.

## Features
- Mission planner: keyword routing to specialists, parallel waves, token/time estimate
- Routing eval suite with pass/fail per case
- Searchable org chart, enable/disable agents, add your own, import/export JSON, localStorage
- Pre-generated exports: `exports/grok`, `exports/claude` (19 subagents), `exports/chatgpt`, `exports/gemini`, `exports/cursor` (19 rules), `exports/mcp` (real zero-dependency MCP server), `exports/crewai`

## Honest limits
The app plans and routes locally; it does not call models itself. Exports are instructions/config for each platform — the platform runs the agents, and quality depends on its model and tools. Estimates are heuristics. Specialist advice in regulated areas is educational, not professional advice.

## Tests
```bash
node tests/test.js
```
