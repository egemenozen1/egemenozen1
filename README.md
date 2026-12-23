<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="Egemen Özen: AI quality and automation, Berlin." width="100%">
</picture>

**I speak German, build AI and automation, and prove that it works correctly.**

I am looking for a role in Berlin, or remote in Germany, in one of two areas:

- **AI quality:** LLM evaluation, trust and safety
- **Automation in small firms:** n8n, APIs, LLM workflows

German C1, English fluent, Turkish native. Available now, no visa sponsorship needed.

**[Portfolio](https://egemenozen1.github.io/)** · **[Für kleine Betriebe (Deutsch)](https://egemenozen1.github.io/de/)** · **[Contact](https://egemenozen1.github.io/#contact)** · **[LinkedIn](https://www.linkedin.com/in/egemen-ozen)** · CV: **[English](https://egemenozen1.github.io/cv/Egemen_Oezen_CV_EN.pdf)** · **[Deutsch](https://egemenozen1.github.io/cv/Egemen_Oezen_Lebenslauf_DE.pdf)**

## Demos & walkthroughs

Explore all six projects without signing in. The source code stays private.

| Project | What to explore | Link |
|:---|:---|:---|
| **Ictavo** | See which holdings moved a sample portfolio this week. | [Live demo ↗](https://ictavo.mitoric.com/) |
| **FutureMe** | Compare a past prediction with the actual outcome. | [Live demo ↗](https://futureme-ai-6rgq.onrender.com/) |
| **Genomics Study Intelligence** | Check whether a study can answer its research question. | [Demo studies ↗](https://gsi-demo-55n.pages.dev/) |
| **Gatehouse** | Follow a customer email from pricing to an approved PDF quote. | [Visual tour ↗](https://egemenozen1.github.io/projects/quote-desk/) |
| **EGO AI Studio** | See how I assign work to nine agents and review their output. | [Studio tour ↗](https://egemenozen1.github.io/projects/ego-ai-studio/) |
| **AI Security Evaluation Lab** | Compare two ways to spot hidden instructions in 120 texts. | [Test results ↗](https://egemenozen1.github.io/projects/ai-security-evaluation/) |

<sub>FutureMe may take up to a minute to start. The genomics demo uses precomputed results.</sub>

## Proof 1: Can an AI be tricked?

I tested two ways to catch hidden instructions that try to make an AI leak data or break its rules. The 120 test texts were frozen before the first run.

| Checker | Attacks missed | Harmless texts blocked |
|---|---|---|
| Plain text rules | 40 of 70 | 5 of 50 |
| Language model (Claude Haiku 5.5) | **0 of 70** | **0 of 50** |

Synthetic texts, one run per text, December 2026. The test code is private. [How I tested it](https://egemenozen1.github.io/projects/ai-security-evaluation/)

Before this I was a content moderator at Teleperformance in Berlin for a year and a half (03/2025 to 09/2026). I checked user content against detailed rules that changed often and escalated unclear cases.

## Proof 2: From customer e-mail to quote

**Gatehouse** (formerly Quote Desk) reads a request in German or English, asks for what is missing and writes the offer. The price comes from fixed rules, not from the AI. A person approves every offer before it is sent. Built with Python, LangGraph and n8n.

I gave it 30 messy, invented e-mails that the model (Claude Haiku 5.5) had not seen: it read 28 completely right, and all 30 prices were right.

It is a prototype, tested with invented data only: 704 automated tests pass. No company uses it yet, no real mailbox is connected, and the code is private. [Follow one quote in five pictures](https://egemenozen1.github.io/projects/quote-desk/)

## What I tested

- **[Ictavo](https://egemenozen1.github.io/projects/ictavo/)** shows what happened on the markets this week, with the source and age of every number. In tests of its optional AI texts, one repair step raised the answers that passed every check from 16–19 to 22 of 24. The AI texts are off in the demo.
- **[FutureMe](https://egemenozen1.github.io/projects/futureme-ai/)** helps you think through a hard decision and check later whether you were right. Its filter blocks all 169 promises of a guaranteed outcome in a set of 344 synthetic Turkish sentences, and wrongly blocks 24 of 175 harmless ones (133 before). Most of these sentences were also used to improve it. The demo runs without AI.
- **[Genomics Study Intelligence](https://egemenozen1.github.io/projects/genomics-study-intelligence/)** checks whether a gene study can answer its question before it calculates anything. Compared with the standard R tool DESeq2, 92–100% of the significant genes overlap. For research only, with results calculated in advance.

## How I work every day

**EGO AI Studio** is my own AI office. One page shows my next step and the jobs for the AI; a Director passes each job to one of nine specialist agents. Nothing is sent, published or bought without me. I also tested whether a team of agents beats a single one: on twelve synthetic requests the difference was too small to prove (98.6 against 95.3 of 100, p = 0.5), and the team cost 2.4 times as much. The code is private and I am its only user. [See the start page](https://egemenozen1.github.io/projects/ego-ai-studio/)

## Code you can read

Three free command-line tools (MIT). They run on your own machine and send no data anywhere.

- **[Prepublic](https://github.com/egemenozen1/prepublic)** checks a repository before you make it public and prints, step by step, what to fix. `npx prepublic --demo`
- **[AI Session Doctor](https://github.com/egemenozen1/ai-session-doctor)** shows why Claude Code and Codex sessions use so much context. `npx ai-session-doctor --demo --open`
- **[AI Config Inspector](https://github.com/egemenozen1/ai-config-inspector)** shows what the settings of your coding agent really do. `npx ai-config-inspector demo`

Two data projects:

- **[Air-quality forecast](https://github.com/egemenozen1/pytorch-forecasting-tft)**: 7.8% lower average error than a simple baseline. Its 80% range covered only 43.3% of the real values, and the project says so.
- **[Recommendations with SQL and AI](https://github.com/egemenozen1/Personalized-Content-Recommendation-Systems-with-SQL-AI)**: my master's thesis.

## Background

- MSc Data Analytics, BSBI Berlin, 2023–2024
- BSc Genetics and Bioengineering, Istanbul Bilgi University, 2017–2023

<sub>All 2026 projects are my own independent work since October 2026, built with Claude Code and Codex.</sub>
