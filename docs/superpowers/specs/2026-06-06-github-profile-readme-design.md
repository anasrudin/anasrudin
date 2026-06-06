# GitHub Profile README — Design Spec

**Date:** 2026-06-06  
**Repo:** anasrudin/anasrudin  
**Status:** Approved

---

## Overview

Redesign the GitHub profile README (`README.md`) for Annas Nasrudin from the default template into a polished, dark-terminal aesthetic profile.

---

## Design Decisions

| Decision | Choice | Rationale |
|---|---|---|
| Visual style | Dark Terminal (tokyonight palette) | Consistent with existing GitHub stats theme |
| Header | Typing animation via `readme-typing-svg` | Eye-catching, live feel |
| Content density | Balanced — all topics, each section concise | Not too long, nothing omitted |
| Layout | Two-column HTML `<table>` for "What I Do" | More dense and professional than a linear list |
| Stats | None | User requested removal |
| Goals | None | User requested removal |

---

## Structure

### 1. Header
- Name: **Annas Nasrudin** (double n)
- Typing animation: role cycles through "AI Engineer", "Platform Builder", "Tech Lead"
- 4 badge pills: 🤖 AI Systems · ☁️ Cloud & K8s · ⚙️ Automation · 🌐 IoT
- Tagline with left purple accent border

### 2. What I Do (two-column table)
Four boxes in a 2×2 grid:
- 🤖 AI & Agent Systems (Managed Agents, Multi-Agent, RAG, MCP, Pipelines)
- ☁️ Cloud & Platform (K8s, IDP, CI/CD, IaC, Cloud Native)
- ⚙️ Automation (Browser, AI-powered, Lead Gen, BPA)
- 🌐 IoT Solutions (Device Mgmt, Edge, Telemetry, Cloud-connected)

### 3. Current Projects (5 cards, 2-column grid)
- **Clouma** — full-width flagship card — Managed AI Agent Runtime. Natural language → agent spec → isolated runtime → streaming execution.  
  Tags: Python, Go, Kubernetes, MCP, Claude, Streaming
- **StateLayer** — Stateful execution layer for AI agents. Record, replay, fork, inspect. DevTools-style UI.  
  Tags: AI Infra, Observability, DevTools
- **Helix Automation** — AI content that runs itself.  
  Tags: AI, Automation, Pipelines
- **Aura Flow** — Private cinematic studio OS, 8-agent council (Rust + Node + Python). Manages lore, video rendering, full production pipeline.  
  Tags: Rust, Multi-Agent, ComfyUI, Obsidian
- **Azimuth** — Python IDX daily screener & Streamlit dashboard. Deterministic buy/no-trade recommendations.  
  Tags: Python, Streamlit, IDX, Quant

### 4. Tech Stack (grouped by category)
- **Languages:** Python, Go, Rust, TypeScript, Bash, SQL
- **AI/LLM:** Claude, OpenAI, Gemini, LangGraph, CrewAI, Ollama, RAG, MCP
- **Cloud & Infra:** AWS, GCP, Azure, Docker, Kubernetes, Terraform, GitHub Actions
- **Databases:** PostgreSQL, Redis, MongoDB, Qdrant

### 5. Philosophy Quote
> "Build systems that scale. Automate repetitive work. Turn ideas into products. Ship fast and learn faster."

### 6. Footer
GitHub · LinkedIn · Email links + "Open to consulting & collaboration" pill badge

---

## Implementation Notes

- Use `readme-typing-svg` from Herber Chimento for the animated header
- Use HTML `<table>` with `<td>` for two-column sections — GitHub renders this
- Use `shields.io` for tech stack badges (style: `flat-square`, theme-appropriate colors)
- Profile view counter badge optional at top
- All colors should align with tokyonight palette:
  - Purple accent: `#bb9af7`
  - Blue: `#7dcfff`
  - Green: `#9ece6a`
  - Orange: `#ff9e64`
  - Yellow: `#e0af68`
  - Muted text: `#565f89`
- `.superpowers/` should be added to `.gitignore`
