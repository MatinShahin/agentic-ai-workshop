<div align="center">

<img src="assets/ai-innovators-logo.jpg" alt="AI Innovators" width="340">

# Agentic AI Workshop · Oil & Gas

**A bilingual (English / فارسی) hands-on lab: from a well-written prompt to a safe, tool-using AI agent, with every example drawn from production, reservoir and drilling work.**

[![Open the lab](https://img.shields.io/badge/Open%20the%20lab-live-2563EB?style=for-the-badge)](https://matinshahin.github.io/agentic-ai-workshop/)
![Single file](https://img.shields.io/badge/single%20HTML%20file-no%20install-0891B2?style=for-the-badge)
![Bilingual](https://img.shields.io/badge/EN%20%7C%20FA-bilingual-7C3AED?style=for-the-badge)
![Offline](https://img.shields.io/badge/works-offline-059669?style=for-the-badge)

</div>

<p align="center"><img src="assets/hero.jpg" alt="Agentic AI Workshop lab, home screen" width="92%"></p>

---

## What this is

This is the companion lab for the lecture **Agentic AI for the Oil and Gas Industry**, given at the **Petroleum University of Technology (PUT)** on **12 December 2026**. The lab is one HTML file: open it in any browser and it works, with no install, server or account.

**Lecture slides (PDF, 82 slides):** [Agentic-AI-Oil-Gas-Lecture-Slides-2026-12-12.pdf](docs/Agentic-AI-Oil-Gas-Lecture-Slides-2026-12-12.pdf)

It teaches in four levels, and each level builds on the one before:

| Level | Question it answers | Example in the lab |
|---|---|---|
| **1 · Prompt engineering** | How do I tell the model exactly what I want? | Summarise a daily drilling report for the superintendent |
| **2 · Context engineering** | What should the model see, and what should it not see? | Ground an answer in the right SOP pages, with citations |
| **3 · Loop engineering** | How do I chain, check and correct the model's work? | Draft → check → revise a well-test interpretation |
| **4 · Harness engineering** | How do I give an agent tools, limits and human approval? | A production-surveillance agent that drafts, but never acts alone |

## Inside the lab

### 34 worked exercises
- **20 foundation patterns (F1–F20).** Zero-shot, few-shot, role, delimiters, structured output, decomposition, chain-of-thought, self-consistency, self-critique and more. Each one has a weak prompt, a strong prompt, the answer you should expect and why it works.
- **14 advanced exercises (A1–A14).** Agent system prompts, approval tiers, indirect prompt-injection red-teaming, LLM-as-judge, eval sets and reflective prompt optimisation (GEPA).
- Every example is about **production, reservoir or drilling**: ESP failures, well tests, NPT, kill sheets, Norne well data.

### Playground: prompt → code → working app
Each tab shows the prompt given to the AI, the code it wrote, and the app that code runs. Nothing runs until you press **Run**.

<p align="center"><img src="assets/playground-mcp.jpg" alt="Playground: Norne field-development agent" width="88%"></p>

| # | App | What it does |
|---|---|---|
| 1 | **Decline-curve forecast** | Upload Excel/CSV, or load real Norne well E-1H data. Fits Arps, shows P90/P50/P10 and checks the forecast against what really happened |
| 2 | **Norne field development (MCP agent)** | Watch an agent call tools step by step, place candidate wells on the real Norne grid, rank cases and stop for the reservoir engineer's approval |
| 3 | **RAG search** | Ask a question over 12 field documents. Tune top-k, filter by well, see relevance scores and an answer with sources |
| 4 | **Drilling-report (DDR) agent** | A free-text daily report becomes JSON, code checks it against the plan, and an alert reaches the phone only when it should |
| 5 | **STOIIP with uncertainty** | Monte Carlo volumetrics with P90/P50/P10 and the main driver |
| 6 | **Kill sheet** | KMW, ICP = SIDPP + SCR, FCP = SCR × KMW / OMW, with every term defined |

### Also included
- **Prompt scorer.** Paste a prompt and get a score out of 100 against the nine prompt components. This needs an [OpenRouter](https://openrouter.ai) key, which you paste into the page. It is kept only in memory and is never saved.
- **Quality checklist.** Ten questions to ask before you press Enter.
- **Present mode** for teaching from a projector, plus **light and dark** themes.
- **Full Persian mode**, right-to-left, with Persian digits and petroleum terms translated.

<p align="center"><img src="assets/lab-exercise.jpg" alt="An advanced exercise: production-surveillance agent system prompt" width="88%"></p>

## Quick start

```bash
git clone https://github.com/MatinShahin/agentic-ai-workshop.git
cd agentic-ai-workshop
# then open index.html in your browser (double-click it)
```

Or use the live page: **https://matinshahin.github.io/agentic-ai-workshop/**

## Repository contents

```
agentic-ai-workshop/
├── index.html                              the whole lab (self-contained, works offline)
├── docs/
│   ├── Agentic-AI-Oil-Gas-Lecture-Slides-2026-12-12.pdf  lecture slides
│   ├── Norne_E-1H_monthly_rates.xlsx       sample data for the decline-curve app
│   └── Daily_Drilling_Report_Agent_n8n.json  n8n workflow from the workshop demo
└── assets/                                 images for this README
```

### Using the n8n workflow
In n8n go to **Workflows → Import from file**, choose `docs/Daily_Drilling_Report_Agent_n8n.json`, then add your own credentials for e-mail, the LLM and the messaging step. The workflow contains no keys.

## Data and credits

- **Norne field data** comes from the open Norne benchmark published by the [Open Porous Media (OPM) initiative](https://github.com/OPM/opm-data), courtesy of Equinor and partners. The map and well E-1H history in the lab come from that model. The ranked development cases in the MCP demo are illustrative, not simulation results.
- **[SheetJS](https://sheetjs.com) Community Edition** (Apache-2.0) is embedded, so Excel files load with no internet connection.
- Company names and logos in the workshop belong to their owners and are used for reference only.

## Author

<table>
<tr>
<td width="150"><img src="assets/matin-shahin.jpg" width="140" alt="Matin Shahin"></td>
<td>

**Matin Shahin**

- Founder, Chairman & CTO, **AI Innovators** (نوآوران هوش مصنوعی ژرفا)
- Principal Applied AI Research Scientist
- AI Entrepreneur
- Co-founder & Research Director, **Geoenergy Engineering Research Lab**

</td>
</tr>
</table>

If this lab helps you or your team, a ⭐ on the repository is appreciated.
