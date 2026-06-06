# GitHub Profile README Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace the empty default README.md in anasrudin/anasrudin with a polished dark-terminal GitHub profile page.

**Architecture:** Single `README.md` file using GitHub-flavored Markdown with embedded HTML for two-column table layouts. Animated header via `readme-typing-svg` (external service). Tech stack badges via `shields.io`. No build step — push to main and GitHub renders it immediately.

**Tech Stack:** GitHub Markdown, HTML (table/img tags), readme-typing-svg, shields.io

---

## File Map

| File | Action | Purpose |
|---|---|---|
| `README.md` | Modify | Main profile page — full replacement |
| `.gitignore` | Modify | Add `.superpowers/` entry |

---

### Task 1: Update .gitignore

**Files:**
- Modify: `.gitignore` (create if not exists)

- [ ] **Step 1: Check if .gitignore exists**

```bash
cat .gitignore 2>/dev/null || echo "not found"
```

- [ ] **Step 2: Add .superpowers/ to .gitignore**

Append to `.gitignore` (create if missing):

```
.superpowers/
```

- [ ] **Step 3: Commit**

```bash
git add .gitignore
git commit -m "chore: ignore .superpowers/ brainstorm artifacts"
```

---

### Task 2: Write README.md — Header section

**Files:**
- Modify: `README.md`

This task replaces the entire current README with the header block only. Subsequent tasks append each section.

- [ ] **Step 1: Write the header**

Replace the full contents of `README.md` with:

```markdown
<!-- typing svg header -->
<div align="center">

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.herokuapp.com?font=JetBrains+Mono&weight=700&size=28&pause=1000&color=C0CAF5&center=true&vCenter=true&width=600&height=60&lines=Hi%2C+I'm+Annas+Nasrudin+%F0%9F%91%8B;AI+Engineer+%C2%B7+Platform+Builder;Tech+Lead+%C2%B7+Builder+in+Public" alt="Typing SVG" />
</a>

<br/>

![AI Systems](https://img.shields.io/badge/🤖%20AI%20Systems-1f6feb?style=flat-square)
![Cloud & K8s](https://img.shields.io/badge/☁️%20Cloud%20%26%20K8s-6e40c9?style=flat-square)
![Automation](https://img.shields.io/badge/⚙️%20Automation-238636?style=flat-square)
![IoT](https://img.shields.io/badge/🌐%20IoT-0969da?style=flat-square)

</div>

<br/>

> Building AI systems, cloud platforms, and automation products  
> that help businesses reduce costs and ship faster.

---
```

- [ ] **Step 2: Verify render locally**

Open `README.md` in a Markdown previewer or push to a draft branch and check on GitHub.

- [ ] **Step 3: Commit**

```bash
git add README.md
git commit -m "feat: add profile README header with typing animation"
```

---

### Task 3: Write README.md — What I Do section

**Files:**
- Modify: `README.md` (append)

- [ ] **Step 1: Append the "What I Do" section**

Append to `README.md`:

```markdown
## 🚀 What I Do

<table>
  <tr>
    <td valign="top" width="50%">

**🤖 AI & Agent Systems**
- Managed AI Agents
- Multi-Agent Workflows
- RAG & LLM Applications
- MCP Integrations
- Automation Pipelines

    </td>
    <td valign="top" width="50%">

**☁️ Cloud & Platform**
- Kubernetes Platforms
- Developer Portals (IDP)
- CI/CD Systems
- Infrastructure as Code
- Cloud Native Apps

    </td>
  </tr>
  <tr>
    <td valign="top" width="50%">

**⚙️ Automation**
- Browser Automation
- AI-powered Workflows
- Lead Generation Pipelines
- Business Process Automation

    </td>
    <td valign="top" width="50%">

**🌐 IoT Solutions**
- Device Management
- Edge Computing
- Telemetry Systems
- Cloud-connected Devices

    </td>
  </tr>
</table>

---
```

- [ ] **Step 2: Commit**

```bash
git add README.md
git commit -m "feat: add what I do section"
```

---

### Task 4: Write README.md — Current Projects section

**Files:**
- Modify: `README.md` (append)

- [ ] **Step 1: Append the projects section**

Append to `README.md`:

```markdown
## 🏗️ Current Projects

### 🚀 Clouma — Managed AI Agent Runtime

Describe what you want in natural language → Clouma compiles it into an agent spec, spins up an isolated runtime, and streams execution in realtime. Console UI with YAML editor and live stream viewer.

`Python` `Go` `Kubernetes` `MCP` `Claude` `Streaming`

<table>
  <tr>
    <td valign="top" width="50%">

### 🔍 StateLayer

Stateful execution layer for AI agents. Record, replay, fork, and inspect every step — prompts, tool calls, costs. DevTools-style UI for agents.

`AI Infra` `Observability` `DevTools`

    </td>
    <td valign="top" width="50%">

### ⚡ Helix Automation

AI content that runs itself. Automated content creation and distribution pipelines with AI orchestration.

`AI` `Automation` `Pipelines`

    </td>
  </tr>
  <tr>
    <td valign="top" width="50%">

### 🌌 Aura Flow

Private cinematic studio OS powered by an 8-agent council (Rust + Node + Python). Manages lore consistency, automated video rendering, and full production pipeline orchestration.

`Rust` `Multi-Agent` `ComfyUI` `Obsidian`

    </td>
    <td valign="top" width="50%">

### 📊 Azimuth

Python-based IDX daily screener and Streamlit dashboard. Produces deterministic buy/no-trade recommendations from GOAPI IDX historical data with local caching.

`Python` `Streamlit` `IDX` `Quant`

    </td>
  </tr>
</table>

---
```

- [ ] **Step 2: Commit**

```bash
git add README.md
git commit -m "feat: add current projects section"
```

---

### Task 5: Write README.md — Tech Stack section

**Files:**
- Modify: `README.md` (append)

- [ ] **Step 1: Append the tech stack section**

Append to `README.md`:

```markdown
## 🛠️ Tech Stack

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=flat-square&logo=typescript&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)

**AI / LLM**

![Claude](https://img.shields.io/badge/Claude-D97706?style=flat-square&logo=anthropic&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-4285F4?style=flat-square&logo=google&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square)
![CrewAI](https://img.shields.io/badge/CrewAI-FF4B4B?style=flat-square)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square)
![RAG](https://img.shields.io/badge/RAG-BB9AF7?style=flat-square)
![MCP](https://img.shields.io/badge/MCP-7DCFFF?style=flat-square)

**Cloud & Infra**

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![GCP](https://img.shields.io/badge/GCP-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

**Databases**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-FF4B4B?style=flat-square)

---
```

- [ ] **Step 2: Commit**

```bash
git add README.md
git commit -m "feat: add tech stack section with shields.io badges"
```

---

### Task 6: Write README.md — Philosophy and Footer

**Files:**
- Modify: `README.md` (append)

- [ ] **Step 1: Append philosophy and footer**

Append to `README.md`:

```markdown
## 💡 Philosophy

> Build systems that scale.  
> Automate repetitive work.  
> Turn ideas into products.  
> Ship fast and learn faster.

---

## 📫 Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/annas-nasrudin/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/anasrudin)

<br/>

![Open to consulting](https://img.shields.io/badge/Open%20to%20consulting%20%26%20collaboration-30363d?style=flat-square)
```

- [ ] **Step 2: Commit**

```bash
git add README.md
git commit -m "feat: add philosophy and footer — complete profile README"
```

---

### Task 7: Final verification

- [ ] **Step 1: Preview the full README**

Push to `main` and open `https://github.com/anasrudin` to verify the rendered output. Check:
- Typing animation loads (may take a few seconds on first load)
- Two-column tables render correctly
- All badges display
- Links work (LinkedIn)

- [ ] **Step 2: Fix any rendering issues**

GitHub's Markdown renderer occasionally strips HTML attributes. If two-column tables collapse to single column, verify `<table>` tags are on their own lines with no leading spaces. Blank lines between HTML and Markdown content are required for GitHub to render inner Markdown properly.
