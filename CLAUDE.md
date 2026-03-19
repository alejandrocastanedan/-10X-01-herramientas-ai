# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repo Is

This is a methodology-only repository — no application code. It contains templates, protocols, and Claude Code configuration for structured AI-assisted software development. Everything is in Spanish.

## Repository Structure

- `01-planning/` — Templates used before and after writing code with AI (briefs, review protocols). Numbered prefix indicates more phases may be added (`02-`, `03-`, etc.).
- `.claude/agents/` — Specialized Claude Code agents (code-review-spanish, qa-test-engineer).
- `.claude/skills/` — User-invocable skills with `SKILL.md` files (TDD workflow, repo explainer). Skills go here, NOT in `.claude/commands/`.

## Key Documents

- `01-planning/plantilla-brief-ia.md` — Master brief template. Defines mandatory constraints ("DE LEY") that apply to all projects: decoupled services, strict TypeScript, 80% test coverage, adapter pattern for external services, no hardcoded values, mobile-first responsive, SSR/SSG for SEO.
- `01-planning/protocolo-review-ia.md` — 5-point code review protocol: hallucinations, business logic, security, brief compliance, stack standards. Used before every commit.

## Conventions

- All content and communication in Spanish.
- Preferred stack (referenced in templates): React + Next.js + TypeScript + TailwindCSS + shadcn/ui + Supabase + n8n + Vercel.
- Workflow philosophy: brief first → AI critique → plan (no code) → negotiate → implement in blocks (Lazy Iteration).
- Review before commit, never after.
