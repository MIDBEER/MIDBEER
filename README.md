# Hi, I'm Waramet (Beer) 👋

**IT & systems officer who automates the repetitive parts.** I run IT single-handedly for an international school in Hat Yai, Thailand, and turn recurring manual work into workflows and AI agents that staff use every day.

- 🛠️ 3.5 years in IT · sole IT owner since September 2026: network, devices, Google Workspace, internal systems, vendors
- 🤖 Building with n8n, Google Apps Script and AI agents on Claude Code
- 🎓 B.Tech. in Information Technology, Prince of Songkla University (in progress, expected 2027)
- 📫 beerwaramat@gmail.com · open to IT roles in Bangkok

| 9 | 40+ | 170 | 30+ |
|:---:|:---:|:---:|:---:|
| workflow systems, most in daily use | tickets closed since Aug 2026 | parent ID cards in 4 working days | costed IT project proposals |

---

## Selected work

Work projects belong to my employer, so they are described here without code or screenshots.

### 1. Email-to-ticket pipeline with AI agents

Incoming IT requests used to live in inboxes. Now an AI agent reads each email, files it as a ticket, and keeps staff updated in Google Chat. A morning watchdog checks every automation and re-runs any that failed; it caught a real crash on its first day.

```mermaid
flowchart LR
    A[Staff email] --> B[AI agent<br/>reads and classifies]
    B --> C[(Ticket log)]
    C --> D[Dashboard]
    B <--> E[Two-way assistant<br/>in Google Chat]
    F[Morning watchdog] -. re-runs failed jobs .-> B
```

- Morning and evening briefs, meeting reminders and urgent-mail alerts from the same agents
- Urgent classroom issues fixed in as little as 45 minutes

### 2. Nine workflow systems on Google Workspace and n8n

Built for IT, finance, academics and facilities, most of them in daily use:

IT ticket log and dashboard · student invoicing · official document generator · field-trip tracker · A/C maintenance · student roster sync · new-student alerts · purchase-order tracker

Stack: Apps Script, Google Sheets, n8n (self-hosted on Docker, upgraded 1.79 → 2.21 with a daily status notice)

### 3. 170 parent ID cards in 4 working days

```mermaid
flowchart LR
    A[Parent form] --> B[177 photos matched<br/>to entries by file ID]
    B --> C[Card layout]
    C --> D[Print]
    D --> E[Bilingual sign-off sheet]
```

105 families, no mismatches, with an SOP so the process can be repeated.

### 4. IT operations that document themselves

- **Monthly IT audit** of the website, cameras and building signage that produces a Word report and an evidence folder every month
- **Live IT asset register** combining a network scan, camera and Wi-Fi controller data, and the ticket log
- **IT handover set:** a systems map of 104 items, a register of 40 systems, and an organisation-wide password vault rollout
- **45-step staff onboarding process** tied to an intake form, measured at 327 minutes of work per new hire

---

## Open source

**[gridcraft-thai-patches](https://github.com/MIDBEER/gridcraft-thai-patches)** · patches, reproduction workbooks and CI for Thai-language bugs in GridCraft, an open-source spreadsheet written in Rust. Every Thai bug is logged with evidence and root cause, and a GitHub Actions workflow builds and tests each patch.

## Personal AI system

A personal knowledge system synced across two machines: 10+ specialised Claude Code agents (research, critique, tutoring), hook scripts for daily and weekly reviews, and NotebookLM as a retrieval layer. One command turns a research topic into a written page, a source notebook and a slide deck.

---

## Tools I use

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)
![Google Apps Script](https://img.shields.io/badge/Apps_Script-4285F4?style=flat-square&logo=googleappsscript&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=claude&logoColor=white)
![Google Workspace](https://img.shields.io/badge/Google_Workspace-34A853?style=flat-square&logo=google&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-DD2C00?style=flat-square&logo=firebase&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

Also: Windows 11, Omada network and Wi-Fi, CCTV, printers and AV, asset and vendor management.
