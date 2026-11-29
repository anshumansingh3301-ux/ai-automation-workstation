# Local AI Automation Workstation

A local-first, zero-subscription agentic automation system built on Python, Ollama and Open Interpreter. It runs document, coding, browser, desktop, multi-agent reasoning and video-generation workflows with scoped permissions, human approvals, backups and retained verification logs.

> **Honest scope:** This is a personal/local automation system, not a hosted product. Cloud providers (Gemini, OpenRouter) are configured with free-only guards; no paid credits were used. Some cloud runs were blocked by verification/quota limits and are reported as such below.

---

## Demo

- [2-minute walkthrough video — add link after recording]
- [Screenshot: Control Center — add `docs/screenshots/control-center.png`]
- [Screenshot: Discussion Room — add `docs/screenshots/discussion-room.png`]

---

## What it does

### 1. Seven role-based local agents
`AI General`, `AI Coding`, `AI Unity`, `AI Documents`, `AI Data`, `AI Research`, `AI Automation` — each is a launcher that opens a workspace-scoped chat using the same local model and tools.

### 2. Safe tool execution
- Ollama serves `qwen3-agent:4b` (alias of `qwen3:4b-instruct`, 16,384-token context) locally at `127.0.0.1:11434` with cloud features disabled.
- `scripts/local_agent.py` is a compatibility adapter: native tool calls plus a strictly validated printed-JSON fallback. Every terminal/Python execution goes through the Open Interpreter 0.0.56 command sandbox.
- File tools reject paths outside the selected workspace and protected credential/control paths; edits are UTF-8 and atomic, with backups under `.ai-backups`. There is no delete tool.
- Shell/Python commands are displayed and require `Run? [y/N]` approval.

### 3. Agent Discussion Room
A five-role pipeline — **Planner → Researcher → Critic → Builder → Moderator** — that refines a user's idea in visible steps.

- Per-role local/cloud model selection; exact model pinning; shared context sent to cloud only with explicit Hybrid consent.
- The Researcher uses isolated browser tools (DuckDuckGo, Bing fallback); search snippets are distinguished from pages actually inspected.
- Provenance checks: `USER_CONTRACT` (verbatim goal + constraints), source-excerpt quotes with IDs/URLs, typed contributions (proposals / assumptions / hypotheses / objections), and retained open objections.
- Drafts pass schema, constraint-drift, invalid-inference and repetition checks, then a sequential Critic review with at most one repair. Weak drafts become `quality_rejected` / `needs_review` instead of a confident answer.
- Pause / Resume / Stop / Summarize, queued user messages, Hinglish / Hindi / English, and DPAPI-encrypted sessions under `control-center/data/discussions/*.enc` that reopen after refresh and restart.

### 4. YouTube Factory — 9-stage offline video pipeline
Topic → script + shot plan → diffusion stills → LTX neural clips → offline narration → SRT subtitles → procedural music → thumbnail → final MP4. No API key needed for normal use.

### 5. Documents, browser and desktop automation
PDF / Word / CSV / Excel / image processing with `pypdf`, `python-docx`, `pandas`, `openpyxl`, `Pillow`; browser automation with Playwright/Chromium; Windows GUI automation with pywinauto; a tested stdio MCP server (`scripts/workspace_mcp.py`) exposing scoped read/write/list functions.

---

## Architecture

```
You (natural-language task, approvals)
        |
  Role launcher / Control Center
        |
  local_agent.py adapter
        |-- tool calls -> scoped file API (guards + backups + undo)
        |-- commands  -> Open Interpreter sandbox (Run? [y/N])
        |-- MCP server -> read / write / list (workspace only)
        |
  Ollama (local Qwen3 4B)  <---- free-only provider guards ----> Gemini / OpenRouter
                                  (exact model pinning, no paid fallback)
        |
  Verification logs (JSONL / JSON) + retained evidence
```

---

## Tech stack

Python 3.11.9 · Ollama 0.40.0 · Open Interpreter 0.0.56 · Qwen3 4B · Git 2.55 · Playwright/Chromium · pywinauto · pypdf · python-docx · pandas · openpyxl · Pillow · Node 24 · .NET SDK 8 · Unity 6000.3.2f1

**Not installed:** n8n, Docker, WSL, C++ toolchain, OCR integration, screenshot vision.

---

## Verification (actual local tests)

| Check | Result |
|---|---|
| Local model / API | PASS — 16K context, ~59 tokens/s, ~3.9 GB VRAM |
| Launcher cold start | PASS — server restarted, model wrote/edited/read files |
| File + MCP protocol | PASS — UTF-8/newlines, backups, outside path and credential-path denials |
| Coding fix loop | PASS — inspected files, ran failing tests, edited, reran, showed Git diff |
| Git undo / reapply | PASS |
| Invoice → CSV/XLSX | PASS after corrective feedback — Office 150, Travel 80, TOTAL 230; originals preserved |
| Browser automation | PASS — offline page fill, click, result readback |
| Desktop accessibility | PASS — disposable Windows form input/button/result |
| C# | PASS — .NET build and run |
| Discussion Room | Functional PASS (state, encryption, controls, mixed providers); **recommendation quality not claimed** — final local run withheld as `needs_review` |
| Cloud probes | OpenRouter `cohere/north-mini-code:free` worked earlier at cost 0; later hit `free-models-per-day` quota. Gemini blocked before inference because a saved key could not prove an unbilled project. No credits bought, no silent fallback. |
| Video demo | 22.07 s, 1280×720 MP4, 6 diffusion stills + 6 LTX clips, offline voice, subtitles, procedural music |

Full evidence: `docs/VERIFICATION.md`, `docs/AGENT_DISCUSSION_VERIFICATION.md`, `docs/CINEMATIC_COMFYUI.md`.

---

## Limitations — read this before trusting any output

- A 4B model can miss requirements, invent results and mishandle large projects. Verification, short tasks and human review are required.
- The same model in five roles is **not** five independent reviewers.
- Exact-quote checks establish provenance, not truth. Search results may be irrelevant.
- The command sandbox restricts writes and network but does **not** enforce workspace-only reads for arbitrary commands — approval is the boundary.
- Scanned PDFs need OCR (not configured). Unity build/tests remain project-specific.
- Native LTX clips are 512×288 / ~2 s; longer scenes repeat them. This is a low-VRAM fallback, not high-end HD.

---

## Roadmap

- [ ] RAG over my own docs: Chroma/FAISS + embeddings + Gemini answers with source links
- [ ] One n8n workflow (email → LLM → spreadsheet)
- [ ] Eval harness for agent outputs; independent reviewer model
- [ ] Cloud deployment with authentication and per-user workspaces

## Contact

Anshu Singh — Computer Science & Engineering (B.Tech coursework), ABV-IIITM Gwalior
GitHub: https://github.com/anshumansingh3301-ux · LinkedIn: https://www.linkedin.com/in/anshu-singh-4a54a2259/ · anshumansingh3301@gmail.com
