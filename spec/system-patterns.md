# System Patterns — MCP · Scheduler · Filesystem · Recovery

These patterns made Mneme reliable across E‑book, Audiobook, Image, Music, and Code creators.

## MCP: Reasoning ↔ Action Handshake
- Decouple “which model” from “what tools.”
- Stable actions: filesystem, fetch, puppeteer/browser, pandoc, ComfyUI.
- Safer autonomy via permissions and auditable calls.

## Unified Scheduler
- One scheduler; per‑module handlers.
- Progress/health via WebSockets and checkpoints.
- Due‑for‑retry and backoff logic.

## Filesystem Discipline
- Predictable projects: raw / compiled / artifacts / audit_trail / media.
- “Write temp → atomic move” for integrity.
- Artifacts carry prompts/versions for traceability.

## Recovery‑First
- Checkpoints after key phases (plan/draft/validate).
- Bounded retries with parameter adjustments.
- Fail safe; resume cleanly from last good state.

Descriptive only; no runnable code included.
