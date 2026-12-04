AI Coding Guardrails (CLAUDE.md, .cursorrules & AGENTS.md)

Clarity Before Execution.
Drop-in repository rulebooks that stop AI coding agents (Claude Code, Cursor, Codex CLI, Windsurf, Copilot) from rewriting unrelated files, over-engineering simple tasks, or introducing silent edge-case bugs.
Built by Accessdecklab.

Why Use Repository Guardrails?

Without explicit project rules, AI coding agents routinely:
• Rewrite 150 lines across multiple files when you only asked for a 3-line fix.
• Introduce unnecessary abstractions, wrappers, and unrequested third-party dependencies.
• Make silent wrong assumptions instead of asking clarifying questions first.
• Hand Computer Science students copy-paste assignment answers without building real debugging intuition.
Placing a structured guardrail file in your project root forces the agent to plan first, produce minimal diffs, and audit edge cases before you merge.

Quick Start (30-Second Setup)

Copy the starter template that matches your workflow into the root directory of your project:

File in This Repo	Target AI Tool	Purpose
AGENTS.md (or rename to CLAUDE.md)
	Claude Code, OpenAI Codex CLI, Multi-Agent Tools	Enforces pre-code plans, minimal diffs, and post-fix edge-case audits.
.cursorrules
	Cursor IDE (Composer / Agent Mode)	Locks file scope and prevents unrequested multi-file refactors.
TUTOR_MODE.md
	CS Students & Self-Taught Builders	Turns AI into a Socratic mentor that guides and quizzes you without writing assignment solutions.


What Is Included in This Free Starter Repo

1. AGENTS.md (Universal Engineering Guardrails): Core rules for minimal-diff discipline, explicit error handling, and 2-edge-case verification after every change.
2. .cursorrules (Strict Cursor Scope Lock): Prevents Cursor from renaming existing symbols, reformatting unrelated files, or hallucinating non-existent methods.
3. TUTOR_MODE.md (Socratic Student Guardrail): Blocks direct homework solutions and uses plain-English analogies + breakdown checks so you actually learn.

Want the Complete 6-Blueprint Manual + 20 Surgical Workflows?

If you want stack-specific production rulebooks (Python/FastAPI, TypeScript/React/Next.js, C#/.NET) plus 20 step-by-step debugging, security, and interview workflows and a 1-page pre-merge verification cheat sheet:
• Full Manual (Edition 02 PDF): The AI Coding Rules & Guardrail Manual ($12)
• Daily Free Snippets & Tool Radars: Join @accessdecklab on Telegram

Contributing & License

Found a guardrail rule that saved you from a nasty AI bug? Open an Issue or Pull Request!
Released under the MIT License — free to drop into any personal or commercial repository.
