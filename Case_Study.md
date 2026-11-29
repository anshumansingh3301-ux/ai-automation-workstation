# Case Study: A Local-First AI Automation System

**Anshu Singh · Computer Science & Engineering (B.Tech coursework), ABV-IIITM Gwalior**

## 1. Problem

Most fresher resumes show coursework projects. Hiring teams for AI automation roles want evidence that a candidate can make an LLM **use tools safely, recover from errors and prove what actually ran**. My constraint was ₹0: no paid API, no subscription, no cloud bill.

## 2. Approach

I set up a local workstation: Ollama serving Qwen3 4B, an adapter that routes tool calls into an Open Interpreter sandbox, seven role-based launchers, scoped file tools, a small MCP server, browser/desktop automation, a five-role discussion room and a nine-stage offline video pipeline. Every capability was followed by a written verification report with retained logs.

## 3. Key design decisions

| Decision | Why | Trade-off accepted |
|---|---|---|
| Small local 4B model instead of a paid API | Zero cost, private data stays local, ~59 tokens/s on an RTX 4050 | Weaker reasoning → added validators, retries and human review |
| Open Interpreter sandbox + `Run? [y/N]` approval | Model cannot execute arbitrary printed text; user sees the command | Slower, but no silent destructive action; no delete tool exists |
| Scoped file API with atomic edits, backups, undo | Outside-workspace and credential paths are denied; work is reversible | Limited to small source/report files; Python handles larger data |
| `local_agent.py` adapter | Native tool calls were unreliable; validated JSON fallback fixed routing | Extra compatibility layer to maintain |
| Free-only provider guards for Gemini / OpenRouter | Exact model pinning, no dynamic `openrouter/free`, no paid fallback | A failed quota or unverified billing stops the run honestly |
| Critic review + provenance checks in the Discussion Room | Prevent assumptions and hypotheticals from becoming "facts" in the final answer | Weak drafts are withheld (`needs_review`) instead of giving a confident answer |

## 4. Results (verified, not inferred)

- Invoice → CSV/XLSX: Office 150, Travel 80, **TOTAL 230**; originals preserved; first parse was wrong, corrected via a retry loop.
- Coding loop: failing tests → edit → rerun → real Git diff → undo/reapply, all PASS.
- Browser form fill/click/readback and Windows desktop form input: PASS on disposable fixtures.
- MCP protocol: initialization, discovery, exact UTF-8/newlines, backups, outside-path denials: PASS.
- Discussion Room: state, encryption, Pause/Resume/Stop, mixed local + OpenRouter providers: functional PASS; recommendation quality **not claimed**.
- Video: 22-second 1280×720 export with local voice, subtitles and music under a ₹0 budget.

## 5. What failed and what I learned

- Native CLI sometimes printed tool calls or claimed success incorrectly → wrote the adapter.
- Initial invoice parsing split lines wrongly → added assertions and a corrective feedback loop.
- Same-model "Critic" review is not independent; local roles repeated ideas and drifted from Hinglish instructions → added typed claims, provenance and early stopping.
- OpenRouter's free daily quota was exhausted; Gemini was blocked because a saved API key could not prove an unbilled project → no credits were bought and no model was silently substituted.
- Local LTX clips are 512×288 and repeat for longer scenes → documented as a low-VRAM fallback rather than hidden.

## 6. What I would add next

RAG over my own docs (Chroma/FAISS + embeddings + cited answers), one n8n workflow, an eval harness with an independent reviewer model, and authenticated cloud deployment with per-user workspaces.

> Interview line: "I did not try to look perfect — I built the guardrails and the evidence trail. When a provider failed, the system failed honestly instead of quietly switching to something paid."
