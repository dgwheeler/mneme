# Agentic Coding Overview — Plan → Implement → Validate → Fix

Mneme’s Code Creator favors small, verifiable steps over one‑shot generation.

## The Four‑Beat Loop
1. Plan — DevPlan of atomic todos with explicit acceptance criteria.
2. Implement — Task‑scoped edits with a compact context DSL.
3. Validate — Syntax/undefined/import checks; optional unit/integration/lint.
4. Fix — Auto‑create a targeted fix task; bounded retries; checkpoint progress.

## Two‑Tier LLM
- Persona (fast): analyze intent, rank context, draft DevPlan.
- Code LLM (focused): emit structured file ops (write/edit/delete) at low temperature for fixes.

## Compact Context DSL
- Ranked subset of files/interfaces/snippets only.
- ~40–60% token savings reported vs full‑file prompts.
- Deterministic delimiters → simpler parsing and audits.

## Quality Gates
- Fast syntax parse → undefined/import checks → optional tests.
- Auto‑debug: generate a minimal‑scope fix task with a root‑cause hypothesis.
- ≤ 3 retries; checkpoint after meaningful progress.

This document is descriptive; it contains no runnable code and omits sensitive implementation detail.
