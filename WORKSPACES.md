# 🗺️ Workspaces Registry

This registry tracks all known active agentic workspaces managed across the ecosystem, their technology profiles, primary rule files, and agent skills.

---

## 🏢 Core & Internal Workspaces (`Documents/ChDev/`)

| Workspace | Technology Profile | Agent File | Skills Directory | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **ChDev-agentic-workspaсe** | Workspace Templates & Library | `meta-rules.md`<br>`workspace-templates/Basic/AGENTS.md` | `agent-library/skills/` | Master template and central agent library source of truth. |
| **FreeMount** | Native macOS (Swift, Apple File Provider, rclone) | `AGENTS.md` | `.agents/skills/` | Open-source native macOS cloud storage manager. |
| **Freeer** | Next.js 16, React 19, Tailwind v4, Neon Postgres, Stack Auth | `AGENTS.md`<br>`.agents/rules/meta-rules.md` | `.agents/skills/` | Upwork proposal and automation orchestration platform. |
| **Portfolio Web** | Semantic HTML5, CSS3, Vanilla JS, Cloudflare Workers | `AGENTS.md` | `.agents/skills/` | Personal engineering and portfolio website. |
| **Calendar** | React, Cloudflare Pages, Wrangler | `.agents/rules/meta-rules.md` | `.agents/skills/` | Work and availability calendar web app. |
| **family-budget** | React SPA, Vite, Supabase Postgres/Auth, Firebase Hosting | `.agents/rules/meta-rules.md`<br>`agent.md` | `.agents/skills/` | Personal and family finance tracking application. |
| **SimpleTask** | Android Native, Kotlin, Jetpack Compose, Linear GraphQL | `AGENTS.md` | `.agents/skills/` | Personal Linear task client with list, board, quick add, and widget. |

---

## 🤝 Client Workspaces (`Documents/Clients/`)

| Client / Workspace | Technology Profile | Agent File | Skills Directory | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **Issac B / InventorySystem** | FlutterFlow, Supabase, Firebase Hosting | `AGENTS.md` | `.agents/skills/` | Candy inventory management system. |
| **Pontus Rydberg / ContentPlan** | FlutterFlow, Firebase Firestore/Auth/Storage | `AGENTS.md` | `.agents/skills/` | Ad and social media content planning application. |
| **Scott / remember-when** | Netlify, GCP Audio, Web | `AGENTS.md` | `.agents/skills/` | Memory and voice storytelling platform. |
| **Airtable — Nu.Liv** | Airtable, Make.com, Webhooks | `AGENTS.md` | `.agents/skills/` | Supply chain and inventory allocations architecture. |
| **ohne-makler-n8n** | n8n, AI Agent Nodes, IMAP/SMTP, Web Scraping | `agent.md` | `.agents/skills/` | Automated real estate viewing scheduling agent. |
| **Kennies** | Next.js, Python, MintSoft API | `.agent/rules/meta-rules.md`<br>`GEMINI.md` | `.agent/skills/` | Warehouse and shipping automation management. |

---

## 📋 Synchronization Checklist for Workspaces

When updating global rules or capabilities, sync the following across all listed workspaces:
- [x] **Human-Facing Text Rule:** Mandatory use of `humanizer` skill for human-intended texts.
- [x] **Strict Relative Paths Rule:** Mandatory relative links/paths; absolute paths and `file:///...` links forbidden.
- [x] **`humanizer` Skill:** Installed in each workspace's `.agents/skills/` (or `.agent/skills/`).

