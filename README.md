# Learning in Public: Documentation & Troubleshooting Journey

**Maintainer:** Vemuri Venkata Subrahmanya Dakshina Murthy (`@dmurthy-dev`)  
**Start Date:** January 6, 2026  
**Focus:** Clear technical documentation, reproducible error logs, and honest open-source notes

---

## 🎯 Mission

Documenting what I actually test, break, and learn while building habits around clear, reader-first technical writing and open-source triage.
> This repository prioritizes clarity, traceability, and evidence-backed learning over speed.

---

## 🤖 AI Assistance Disclosure
AI tools help me with writing clarity, structuring notes, and clarifying CLI commands (such as ADB `logcat`); all testing, error analysis, technical decisions, and commits are my own and executed manually.

---

## 📌 Verified Highlights
- **SimpMusic Android Playback Bug Report (`#1894` → `#2022`):** Reproduced a HyperOS / Android 15 background playback failure on Poco X6 Pro, shared a Recents-lock workaround, and captured ADB `logcat` logs (`contributions/2026-03-24-simpmusic-bug-report.md`). Root-cause Kotlin analysis was completed by `@Dollarius` (`#2022`), and `@maxrave-dev` shipped the fix.
- **1Password Operator Docs PR (`#234`):** Submitted a `USAGEGUIDE.md` link edit (`+4/-2` lines), closed unmerged as already resolved upstream (`contributions/2026-01-13-1password-operator.md`).
- **UiPath Automation Starter & ACME Day 24 Outlook Notes:** Completed `Automation Starter` and documented the Day 24 ACME Part 1 Outlook email and attachment-saving workflow (`daily-logs/2026-02-22-day-24.md`).
- **Integration Error Logs:** Documented an OAuth 403 provisioning payload (`assets/day-02/raw-error.json`) and a Google Drive folder-download limitation (`assets/day-06/gdrive-folder-download-error.txt`).

---

## 📂 Repository Structure
- [`daily-logs/`](daily-logs/) — Dated learning and debugging notes written after work is completed (`2026-01-06` to `2026-03-24`)
- [`contributions/`](contributions/) — External open-source issue and PR records with accurate attribution
- [`courses/`](courses/) — Notes from `UiPath Automation Starter`
- [`assets/`](assets/) — Raw error payloads and supporting screenshots
- [`weekly-reviews/`](weekly-reviews/) — Reflection notes (`week-01.md`)

---

## ⚠️ Constraints & Assumptions
- Labs and templates often assume cloud ecosystems (OneDrive / Excel Online) different from my setup (Google Workspace).
- Some upstream issues may be outdated due to changes on `main`; always check current file state before opening a PR.
- External PRs and bug reports are attempted only when scope, reproduction, and evidence are clear.

---

## 🎯 Open Source Areas of Interest
Repositories I follow and learn from for documentation and troubleshooting patterns:
- [Docusaurus](https://github.com/facebook/docusaurus) — Documentation framework
- [Hugging Face Transformers](https://github.com/huggingface/transformers) — AI/ML
- [LangChain](https://github.com/langchain-ai/langchain) — LLM framework
- [n8n](https://github.com/n8n-io/n8n) — Workflow automation
- [Ollama](https://github.com/ollama/ollama) — Local LLMs

---

## 🤝 Contributing
This is my personal learning journal, and feedback or suggestions via issues are always welcome.

---

Last updated: December 2026